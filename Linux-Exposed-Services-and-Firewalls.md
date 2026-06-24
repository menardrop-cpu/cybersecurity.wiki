# Wiki Exposed Services and Firewalls 

> Module : **Linux System Security** 
> Suite de : *Linux Foundations*, *Processes and Execution*, *Linux Storage*, *Linux Kernel*, *Container Security*
> Objectif : comprendre comment un attaquant entre dans une machine depuis le réseau, et comment je referme la porte avec un firewall et le durcissement des services.

Jusqu'ici, le module parlait surtout d'élévation de privilèges **une fois la machine compromise**. Ce module remonte le temps : avant d'élever ses privilèges, l'attaquant a besoin d'**entrer**. Cette page couvre les trois cours : comprendre les services exposés (et comment ils sont découverts puis attaqués), les firewalls (filtrer le trafic avec nftables et ufw), et la défense des services (default deny, durcissement, sécurisation de SSH).

J'écris à la première personne parce que c'est ma fiche de révision. Le fil rouge du jour : un service qui écoute sur un port ouvert annonce sa présence au monde, et les attaquants regardent. S'il est joignable, il peut être scanné, fingerprinté, et potentiellement exploité. Mon objectif de défenseur est simple : un attaquant qui ne peut pas voir mon service, ne peut pas le toucher, et se fait bannir avant d'avoir trop insisté, ira voir ailleurs.

---

## Sommaire

1. [Comprendre les Services Exposés](#1-comprendre-les-services-exposés)
   - [Qu'est-ce qu'un service exposé](#quest-ce-quun-service-exposé)
   - [Voir les services en écoute](#voir-les-services-en-écoute)
   - [De la découverte à l'exploitation avec nmap](#de-la-découverte-à-lexploitation-avec-nmap)
   - [Brute-force SSH et abus d'authentification](#brute-force-ssh-et-abus-dauthentification)
2. [Les Firewalls](#2-les-firewalls)
   - [Ce que fait vraiment un firewall](#ce-que-fait-vraiment-un-firewall)
   - [Filtrage stateful contre stateless](#filtrage-stateful-contre-stateless)
   - [Comprendre nftables](#comprendre-nftables)
   - [Exemples de règles](#exemples-de-règles)
   - [Les autres firewalls : ufw et firewalld](#les-autres-firewalls--ufw-et-firewalld)
3. [La Défense des Services](#3-la-défense-des-services)
   - [Default deny : contrôler l'exposition](#default-deny--contrôler-lexposition)
   - [Durcir les services](#durcir-les-services)
   - [Durcir SSH](#durcir-ssh)
   - [Détecter et monitorer l'activité suspecte](#détecter-et-monitorer-lactivité-suspecte)
4. [Ressources](#4-ressources)

---

## 1. Comprendre les Services Exposés

### Qu'est-ce qu'un service exposé

Si ma machine était totalement isolée de tout réseau, le risque de compromission serait quasi nul : la seule option d'un attaquant serait un accès physique. C'est l'**air-gapping** (isolation physique et logique de tout réseau externe), utilisé dans les systèmes militaires, l'infrastructure critique et la recherche classifiée.

Mais la plupart des machines communiquent. Deux façons : **initier** des connexions (quand je navigue sur le web), ou **recevoir** des connexions entrantes via un service exposé qui écoute sur un port ouvert. Ces services en écoute sont le point d'entrée parfait pour un attaquant.

**Services en écoute et ports ouverts.** Un service décide où écouter en se **liant (binding)** à une interface réseau :

- `127.0.0.1` (localhost) : il n'accepte que les connexions de la **même machine**.
- une IP privée (ex : `192.168.1.10`) : il écoute sur cette interface, ce qui limite en général l'accès au **réseau local**.
- `0.0.0.0` : il écoute sur **toutes les interfaces**, donc tout réseau auquel la machine est connectée. Sans firewall, ça peut exposer le service à **tout internet** sans le vouloir.

> **Le piège à connaître :** beaucoup d'applications, surtout en développement (Jupyter, Flask, serveurs de test), se lient à `0.0.0.0` par défaut. Pareil pour des services de bureau comme SMB (partage de fichiers), CUPS (impression) ou le partage de médias. Ils exposent des ports sans que je m'en rende compte. Le réflexe : toujours vérifier sur quelle interface mes services écoutent.

### Voir les services en écoute

Deux outils pour inspecter les connexions, ports en écoute et sockets : **`netstat`** et **`ss`** (le plus moderne).

```bash
# l = listening, t = TCP, u = UDP, p = processus, n = ne pas résoudre les noms
$ sudo ss -tulpn
$ sudo netstat -tulpn
```

Une sortie type montre par exemple `sshd` écoutant sur `*:22` (toutes interfaces, port 22) et `cupsd` sur `127.0.0.1:631` (local seulement). Lire l'**adresse locale** est essentiel : un service en `127.0.0.1` est sûr, un service en `0.0.0.0` ou `*` est potentiellement exposé.

> **Nuance importante :** écouter sur toutes les interfaces ne signifie pas forcément exposé à internet. Les règles de firewall, le routage et la config du service ajoutent des couches de contrôle d'accès. Mais chaque port ouvert **augmente ma surface d'attaque** : si SSH est joignable, il peut être brute-forcé ; si mon application web a une faille, elle peut être exploitée.

### De la découverte à l'exploitation avec nmap

Les attaquants ne devinent pas, ils **scannent**. Ils balaient des plages d'IP entières à la recherche de ports communs, puis sondent les services trouvés. L'outil de référence est **`nmap`**. Son déroulé :

1. **Host discovery** : nmap vérifie si la cible est en ligne (ping, ARP, autres sondes).
2. **Port scanning** : il envoie des paquets forgés (SYN, ou connexion TCP complète) sur les ports communs.
3. **Analyse des réponses** : il classe chaque port en **open** (un service écoute), **closed** (l'hôte a répondu mais rien n'écoute) ou **filtered** (pas de réponse, probablement un firewall).
4. **Détection de service** (optionnelle) : il tente d'identifier l'application et sa version.

```bash
$ nmap 101.10.10.0/24       # scanner une plage
```

> **Lire la sortie finement :** la mention `conn-refused` (RST/Reset) sur les ports fermés indique qu'**aucun firewall stateful** ne filtre silencieusement. Si nmap affichait `filtered`, ce serait le signe d'un firewall qui drop les paquets.

**Types de scan et options clés :**

| Option | Effet |
|---|---|
| `-sT` | connect scan (handshake TCP complet) : plus fiable mais **bruyant** |
| `-sS` | SYN scan (stealth) : envoie juste un SYN, plus rapide et discret, mais bloquable |
| `-p` | ports : `-p80` un seul, `-p1000-2000` une plage, `-p-` tous |
| `-Pn` | saute le host discovery (utile si la cible bloque le ping) |
| `-sV` | détecte les **versions** des services |
| `-O` | détecte la version de l'OS |
| `-sC` | scan avec les scripts par défaut (certains intrusifs, demander autorisation) |

**Du numéro de version à la vulnérabilité.** La détection de version (`-sV`) repose sur le **banner grabbing** : beaucoup de services annoncent leur nom et version dans leur première réponse (`OpenSSH 9.2p1 Debian 2+deb12u3`). OpenSSH inclut par défaut ces détails pour la debuggabilité ; en environnement durci, on recompile souvent avec une bannière custom ou on retire la version. Une fois la version connue, l'attaquant la cherche dans les bases de vulnérabilités (NVD, CVE, ExploitDB, Metasploit). Si une faille connue existe, surtout avec exécution de code à distance, le service devient une cible prioritaire. Même sans exploit évident, il tentera des **identifiants par défaut**, mots de passe faibles ou mauvaises configs (un vieux FTP autorisant le login anonyme, une base mal configurée). Le processus **identifier, fingerprinter, rechercher, sonder** est la transition de la reconnaissance passive à l'exploitation active.

### Brute-force SSH et abus d'authentification

Parmi les services découverts, **SSH** est une cible de choix : très utilisé pour l'administration distante, souvent sur le port 22 par défaut. L'attaque la plus simple est de **deviner le mot de passe** : essayer des milliers de combinaisons identifiant/mot de passe. Bruyant et inefficace, mais étonnamment efficace contre les configs faibles.

**Brute-force à grande échelle.** Les attaquants n'essaient pas à la main : ils utilisent des outils automatisés et des botnets qui scannent de vastes espaces d'adresses et tentent des logins sur tout serveur répondant sur le port 22. Ils itèrent sur des dizaines d'identifiants (`root`, `admin`, `user`, `test`, `oracle`) avec de multiples mots de passe, ou inversement un identifiant connu sur des milliers de machines. L'outil type est **Hydra** :

```bash
$ echo "developer" > user.txt
$ hydra -L user.txt -P /usr/share/wordlists/fasttrack.txt ssh://101.10.10.4
[22][ssh] host: 101.10.10.4   login: developer   password: P@55w0rd!
```

`-L` essaie chaque identifiant d'un fichier, `-P` chaque mot de passe d'une wordlist. Rapide et efficace sur une machine sans rate-limiting ni détection d'intrusion.

**Les clés SSH.** Pour se défendre, beaucoup d'admins **désactivent les mots de passe** et passent à l'**authentification par clé** : le client prouve son identité avec une clé privée, le serveur la vérifie contre une clé publique autorisée. Plus rapide et plus sûr (brute-forcer une clé privée est pratiquement impossible). Mais les clés ont leurs propres risques : si un attaquant vole une clé privée (phishing, malware, backup exposé, cloud mal configuré), il se connecte sans mot de passe. Sans **passphrase** (qui chiffre la clé sur le disque), rien ne le ralentit. C'est particulièrement dangereux quand les clés sont réutilisées sur plusieurs systèmes, restent autorisées après leur péremption, ou sont partagées sans propriétaire clair. Une seule clé compromise peut devenir un passe-partout pour tout l'environnement. Je gère donc les clés avec le même soin que les mots de passe : clés fortes et uniques, chiffrées par passphrase, auditées et tournées régulièrement.

> **Côté détection :** un brute-force SSH laisse des traces dans `/var/log/auth.log` (Debian) ou `/var/log/secure` (Red Hat) : des dizaines de logins échoués depuis la même IP, des tentatives sur différents identifiants, des attaques sur des comptes backdoor connus. Les mitigations (détaillées en partie 3) : désactiver l'auth par mot de passe, changer le port par défaut (effet limité), utiliser fail2ban ou du rate-limiting, n'autoriser SSH que depuis des IP connues.

---

## 2. Les Firewalls

### Ce que fait vraiment un firewall

Un firewall est un **filtre entre mon système et le réseau**. Il examine les paquets (entrants ou sortants) et décide de les laisser passer ou non selon un jeu de règles. Un serveur peut faire tourner SSH, mais le firewall peut n'autoriser l'accès que depuis des IP de confiance. Ce filtrage limite ce qu'un attaquant peut voir et atteindre, **même si le service écoute toujours**.

Mais un firewall ne résout pas tout : il n'arrête ni le phishing, ni un malware envoyé par HTTPS, ni un développeur lançant un processus qui ouvre un port. Il ne corrige pas une application vulnérable, mais il peut la **cacher** du reste du monde. Bien utilisé, il réduit la surface d'attaque et ajoute une couche essentielle de défense en profondeur.

> **Firewall réseau contre firewall local.** Un firewall réseau comme **pfSense** est une appliance déployée à la bordure du réseau : il filtre le trafic entre segments entiers, gère le routage, le NAT, des règles globales. Ce module parle des **firewalls host-based** : sécuriser **une seule machine** Linux avec `nftables`, en examinant les paquets qui entrent et sortent de sa propre pile réseau. Les deux couches se complètent : même si pfSense bloque le périmètre, ma machine bénéficie de son propre firewall pour les menaces internes.

### Filtrage stateful contre stateless

Un firewall **stateless** examine chaque paquet **isolément**, sans mémoire de ce qui précède. Toute décision se base sur les en-têtes du paquet (IP source, port destination, protocole). Rapide et simple, mais limité, surtout pour TCP qui repose sur un état de connexion.

Un firewall **stateful** suit les **connexions actives**. Il sait qu'un paquet fait partie d'une session établie (un login SSH, une requête web). Je peux écrire une règle "autoriser les connexions établies" qui permet automatiquement le trafic de retour sans définir les deux directions à la main.

Sur Linux, l'inspection stateful est la norme attendue. Autoriser du SSH entrant sans suivre la session bloquerait la réponse sortante et casserait le handshake. Avec du stateful, j'écris simplement :

```bash
tcp dport 22 ct state new accept
ct state established,related accept
```

Le firewall accepte toute **nouvelle** connexion sur le port 22, et laisse passer tout paquet appartenant à une connexion déjà approuvée. Le suivi distingue trois états : **new** (premier paquet d'une connexion), **established** (trafic en cours), **related** (ex : connexion de données FTP déclenchée par la session de contrôle). D'où un filtrage plus précis et moins de risque de trop autoriser "juste pour que ça marche".

### Comprendre nftables

**`nftables`** est le framework de firewall moderne de Linux, conçu pour remplacer les anciens `iptables`, `ip6tables`, `arptables` et `ebtables`. Il offre une syntaxe unifiée (un seul outil `nft`) et une machine virtuelle efficace qui interprète du bytecode pour filtrer les paquets.

Les règles s'organisent en **tables**, qui contiennent des **chaînes (chains)**, qui contiennent des **règles (rules)**. Une table définit une **famille** (`inet`, `ip`, `ip6`), une chaîne définit le **point d'accroche (hook)** (`input`, `forward`, `output`), une règle précise quoi matcher et quelle action prendre.

> **La machine virtuelle nftables.** Quand j'écris une règle comme `ip saddr 192.168.1.0/24 accept`, l'outil `nft` la traduit en **bytecode** que la VM du kernel exécute, ce qui évite les changements de contexte userspace et améliore les performances. Les composants : le **frontend** (`nft`, parse la syntaxe et génère le bytecode), l'interface **netlink** (communique avec le kernel), et le **backend** (le module kernel `nf_tables` qui exécute le bytecode). Le framework **Netfilter** fournit les hooks dans la pile réseau qui redirigent les paquets vers la VM.

```bash
# Voir le ruleset actif (vide par défaut sur Ubuntu)
$ sudo nft list ruleset

# Créer une table (famille inet pour IPv4 + IPv6)
$ sudo nft add table inet my_table

# Créer une chaîne dans cette table
$ sudo nft add chain inet my_table input_chain { type filter hook input priority 0 \; policy accept \; }

# Ajouter une règle (autoriser le réseau 192.168.1.0/24)
$ sudo nft add rule inet my_table input_chain ip saddr 192.168.1.0/24 accept
```

Les clauses de la chaîne : `type filter` (décider d'autoriser/bloquer, contre `nat` ou `route`), `hook input` (quand l'évaluer : ici pour les paquets destinés au système local, contre `output`/`forward`/`prerouting`/`postrouting`), `priority 0` (ordre entre chaînes d'un même hook), `policy accept` (action par défaut si aucune règle ne matche, contre `drop`).

```bash
# Supprimer une règle : il faut son handle (-a pour l'afficher)
$ sudo nft -a list ruleset
$ sudo nft delete rule inet my_table input_chain handle 2

# Supprimer une chaîne : vider puis supprimer
$ sudo nft flush chain inet my_table input_chain
$ sudo nft delete chain inet my_table input_chain
```

### Exemples de règles

**Compter les paquets.** Un compteur s'incrémente à chaque paquet matché, utile pour observer le trafic :

```bash
$ sudo nft add chain inet my_table output_chain { type filter hook output priority 0 \;}
$ sudo nft add rule inet my_table output_chain ip daddr 8.8.8.8 counter
$ sudo nft -nn list ruleset   # voir le compteur grimper après un ping 8.8.8.8
```

**Bloquer le trafic entrant (firewall restrictif).** L'approche logique : tout bloquer par défaut, puis n'autoriser que l'établi et le relié. Un usage normal de navigation marche, car la réponse à une connexion sortante est autorisée en retour (connexion établie).

```bash
# Politique par défaut : drop tout l'entrant
$ sudo nft add chain inet my_table input_chain { type filter hook input priority 0 \; policy drop \; }

# Autoriser l'établi et le relié (réponses à mes connexions sortantes)
$ sudo nft add rule inet my_table input_chain ct state established,related accept

# Indispensable : autoriser la loopback, sinon DNS et IPC locaux cassent
$ sudo nft add rule inet my_table input_chain iif lo accept
```

> **Piège classique :** après le `policy drop`, si j'accède au lab en SSH je suis **déconnecté** immédiatement. Il faut autoriser explicitement le port 22 (`tcp dport 22 accept`). Et oublier la règle loopback (`iif lo accept`) casse la navigation, car les applications utilisent massivement `127.0.0.1` pour le DNS et l'IPC, et ce trafic passe quand même par les règles du firewall.

### Les autres firewalls : ufw et firewalld

Des outils de plus haut niveau s'appuient sur nftables/iptables pour gérer les règles sans la syntaxe brute.

**`ufw` (Uncomplicated Firewall)**, défaut sur Ubuntu, simplifie les tâches courantes :

```bash
$ sudo ufw enable
$ sudo ufw status
$ sudo ufw allow ssh                 # autoriser SSH (port 22)
$ sudo ufw allow 80/tcp              # autoriser HTTP
$ sudo ufw deny 25                   # bloquer SMTP
$ sudo ufw allow from 192.168.1.50  # autoriser une IP
$ sudo ufw default deny incoming     # politique par défaut entrante
$ sudo ufw default allow outgoing
$ sudo ufw status numbered && sudo ufw delete 1   # supprimer une règle
$ sudo ufw reset                     # tout réinitialiser
```

**`firewalld`**, courant sur Red Hat, introduit la notion de **zones** (niveaux de confiance par interface) et supporte les changements de règles dynamiques sans couper les sessions actives. Enfin, des outils applicatifs comme **Fail2Ban** ou **CrowdSec** surveillent les logs et bannissent automatiquement les IP suspectes, en insérant des règles dans iptables/nftables (deuxième ligne de défense, basée sur le comportement).

> **Attention au mélange :** tous ces outils opèrent au final sur le même système kernel. Mélanger `nft` manuel et `firewalld` actif peut marcher temporairement, mais `firewalld` peut écraser mes règles au reload. Pour éviter les conflits, je m'en tiens à **un seul outil** de gestion, ou je coordonne soigneusement.

---

## 3. La Défense des Services

Après avoir vu les services exposés et les firewalls, je défends activement ces services, par les règles de firewall mais pas seulement. L'objectif : un attaquant qui ne peut pas voir mon service, ne peut pas le toucher, et se fait bannir avant d'insister, ira voir ailleurs.

### Default deny : contrôler l'exposition

Le point de départ le plus sûr d'un firewall est de **refuser tout le trafic entrant**. Cela bloque les tentatives de connexion non sollicitées et réduit le risque d'accéder à des services inattendus. Particulièrement efficace sur un serveur, où seuls quelques ports bien définis (SSH, HTTP) doivent être ouverts.

> **Le cas du desktop.** Un default-deny strict est plus délicat sur une machine de bureau : les appels vidéo, le partage d'écran ou la découverte d'imprimante reposent parfois sur du trafic entrant ou de la communication réseau locale, et ces applications échouent rarement proprement. Le compromis pratique : **autoriser tout le sortant** (ce que l'utilisateur initie : navigation, mises à jour, appels vidéo), **autoriser l'entrant établi et relié** (les réponses au trafic sortant légitime), **bloquer l'entrant non sollicité** (tentatives SSH aléatoires, scans). Conséquence à assumer : même un SSH légitime depuis l'extérieur sera bloqué, donc je dois l'autoriser explicitement par IP ou sous-réseau.

### Durcir les services

Chaque service en cours est un point d'entrée potentiel. Le durcissement réduit la surface d'attaque en trois temps : désactiver l'inutile, resserrer la config du reste, contrôler comment et où ces services sont exposés.

**Identifier.** Je liste les services actifs avec `ss -tuln`, `systemctl` ou `netstat`, et je désactive ce dont je n'ai pas besoin. Pas de serveur web ? Aucune raison de garder `apache2` ou `nginx`. Des services comme `cups` (impression) ou `avahi-daemon` (découverte réseau) sont courants sur desktop mais rarement nécessaires en environnement sécurisé. Un service inutilisé ne gaspille pas que des ressources, il étend ma surface de menace.

**Garder à jour.** La plupart des exploits visent des vulnérabilités **connues** qui ont déjà un patch. J'automatise les mises à jour de sécurité du logiciel exposé (SSH, web, bases) avec `unattended-upgrades` (Debian) ou `dnf-automatic` (Red Hat).

```bash
$ sudo unattended-upgrade -v
```

> **Subtilité importante :** `unattended-upgrades` installe les patches mais **ne redémarre pas tous les services**. Sa sortie montre des "Service restarts being deferred" et des "User sessions running outdated binaries" : le patch n'est pleinement effectif qu'après redémarrage des services concernés (ou reboot, ou déconnexion de l'utilisateur). Un binaire patché sur le disque mais toujours chargé en mémoire reste vulnérable. L'outil `needrestart` aide à identifier ce qui doit redémarrer.

**Durcir la configuration.** Une fois certain de ne garder que le nécessaire et à jour, je configure au plus serré : désactiver les fonctions inutiles (l'auth par mot de passe pour SSH), restreindre les adresses d'écoute (binder sur `127.0.0.1` ou une interface précise), limiter les permissions, logs et verbosité d'erreur. Changer un port (security through obscurity) réduit à peine le bruit sans vraie protection ; ce qui compte est le **contrôle d'accès** : restreindre par IP source ou interface (binder une base de données sur `127.0.0.1`, restreindre le panneau admin de nginx au sous-réseau interne). Pour auditer les mauvaises configs, **Lynis** :

```bash
$ sudo apt install lynis
$ sudo lynis audit system
```

> Lynis a une posture de sécurité très stricte, pensée pour serveurs et conformité. Je le traite comme un **linter de sécurité**, pas un test pass/fail : toutes les alertes ne demandent pas une action.

### Durcir SSH

SSH est l'un des services les plus exposés et ciblés. Le durcir, c'est réduire **qui** peut y accéder et renforcer **comment** l'accès est accordé. Dans `/etc/ssh/sshd_config` :

```bash
PermitRootLogin no            # interdire le login root (l'attaquant connaîtrait déjà l'identifiant)
PasswordAuthentication no     # forcer l'auth par clé, désactiver les mots de passe
```

Chaque utilisateur autorisé place sa clé publique dans `~/.ssh/authorized_keys`. Les clés sont bien plus dures à brute-forcer que les mots de passe et ne transitent pas sur le réseau.

**Restreindre l'accès par IP** avec une règle firewall, si seul mon réseau bureau ou un VPN doit se connecter :

```bash
$ sudo nft add chain inet filter input { type filter hook input priority 0 \; }
# Autoriser SSH depuis le sous-réseau interne
$ sudo nft add rule inet filter input ip saddr 192.168.10.0/24 tcp dport 22 accept
# Bloquer toutes les autres tentatives SSH
$ sudo nft add rule inet filter input tcp dport 22 drop
```

**Fail2ban** détecte les brute-force en surveillant les logs et bannit temporairement l'IP fautive :

```bash
$ sudo apt install fail2ban
$ sudo fail2ban-client status          # voir les jails actives (jail = service surveillé)
$ sudo fail2ban-client status sshd     # détail : IP bannies, échecs
$ sudo tail -f /var/log/fail2ban.log   # monitoring temps réel
```

> **Deux réflexes vitaux :** toujours redémarrer SSH après modification (`sudo systemctl restart ssh`), et **ne jamais me verrouiller dehors** : je teste depuis une seconde session avant de fermer la session courante.

### Détecter et monitorer l'activité suspecte

La plupart des attaques commencent par du **scanning** : sonder le système pour trouver les ports ouverts, les services connus, et les points faibles (versions obsolètes, identifiants SSH faibles). Reconnaître ce comportement tôt permet de réagir avant une vraie intrusion. Les scans suivent des motifs : connexions répétées vers des ports inhabituels, multiples tentatives de login, rafales de trafic depuis la même IP.

J'active et je relis régulièrement mes logs avec `journalctl` :

```bash
$ journalctl -u ssh
# Je cherche : échecs répétés, trafic vers des ports fermés, redémarrages inattendus
```

Pour une défense active contre le scanning et le brute-force, j'implémente du **rate-limiting** et du banning. **fail2ban** est l'outil le plus courant : par défaut seule la jail SSH est activée, mais il en fournit d'autres (`apache-auth`, `nginx-http-auth`). Pour un suivi plus structuré, **logwatch** ou **logrotate** résument et surveillent les logs en continu.

---

## 4. Ressources

**Comprendre les Services Exposés**
- What is a Port Scan? (Ivan Novikov, Wallarm) : https://www.wallarm.com/what/what-is-a-port-scan
- Nmap Cheat Sheet (Comparitech) : https://cdn.comparitech.com/wp-content/uploads/2019/06/Nmap-Cheat-Sheet.pdf
- HackTricks: Pentesting SSH : https://book.hacktricks.wiki/en/network-services-pentesting/pentesting-ssh.html

**Les Firewalls**
- Simple rule management (nftables documentation) : https://wiki.nftables.org/wiki-nftables/index.php/Simple_rule_management
- Getting Started with nftables (Red Hat Documentation)
- Uncomplicated Firewall (Debian Documentation) : https://wiki.debian.org/Uncomplicated%20Firewall

**La Défense des Services**
- SSH Server Hardening Guide
- Lynis : https://cisofy.com/lynis/

---

> Fiche de révision personnelle, module Linux System Security, jour 6 (Cybersécurité Fullstack, Jedha). Les sections "Côté sécu" relient chaque notion à son enjeu offensif et défensif. À lire après les wikis *Linux Foundations*, *Processes and Execution*, *Linux Storage*, *Linux Kernel* et *Container Security*.
