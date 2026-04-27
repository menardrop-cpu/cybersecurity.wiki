<html><head></head><body><h1>Wiki Linux — Commandes, Concepts et Répertoires Système</h1>
<blockquote>
<p>Un guide de référence complet sur Linux. Ce wiki couvre toutes les commandes essentielles, les concepts fondamentaux et l'organisation du système de fichiers. Destiné à être consulté régulièrement et enrichi au fur et à mesure de la progression.</p>
</blockquote>
<hr>
<h2>Table des matières</h2>
<ol>
<li><a href="https://claude.ai/chat/646219b3-7cb1-4fe3-9601-ac32a47d7023#concepts-fondamentaux">Concepts Fondamentaux</a></li>
<li><a href="https://claude.ai/chat/646219b3-7cb1-4fe3-9601-ac32a47d7023#organisation-du-syst%C3%A8me-de-fichiers">Organisation du Système de Fichiers</a></li>
<li><a href="https://claude.ai/chat/646219b3-7cb1-4fe3-9601-ac32a47d7023#les-r%C3%A9pertoires-principaux">Les Répertoires Principaux</a></li>
<li><a href="https://claude.ai/chat/646219b3-7cb1-4fe3-9601-ac32a47d7023#navigation-et-exploration">Navigation et Exploration</a></li>
<li><a href="https://claude.ai/chat/646219b3-7cb1-4fe3-9601-ac32a47d7023#gestion-des-fichiers">Gestion des Fichiers</a></li>
<li><a href="https://claude.ai/chat/646219b3-7cb1-4fe3-9601-ac32a47d7023#gestion-des-r%C3%A9pertoires">Gestion des Répertoires</a></li>
<li><a href="https://claude.ai/chat/646219b3-7cb1-4fe3-9601-ac32a47d7023#affichage-et-lecture-de-contenu">Affichage et Lecture de Contenu</a></li>
<li><a href="https://claude.ai/chat/646219b3-7cb1-4fe3-9601-ac32a47d7023#recherche-et-filtrage">Recherche et Filtrage</a></li>
<li><a href="https://claude.ai/chat/646219b3-7cb1-4fe3-9601-ac32a47d7023#permissions-et-droits-dacc%C3%A8s">Permissions et Droits d'Accès</a></li>
<li><a href="https://claude.ai/chat/646219b3-7cb1-4fe3-9601-ac32a47d7023#utilisateurs-et-groupes">Utilisateurs et Groupes</a></li>
<li><a href="https://claude.ai/chat/646219b3-7cb1-4fe3-9601-ac32a47d7023#entr%C3%A9es--sorties-et-redirections">Entrées/Sorties et Redirections</a></li>
<li><a href="https://claude.ai/chat/646219b3-7cb1-4fe3-9601-ac32a47d7023#pipes-et-cha%C3%AEnage-de-commandes">Pipes et Chaînage de Commandes</a></li>
<li><a href="https://claude.ai/chat/646219b3-7cb1-4fe3-9601-ac32a47d7023#commandes-de-texte-avanc%C3%A9es">Commandes de Texte Avancées</a></li>
<li><a href="https://claude.ai/chat/646219b3-7cb1-4fe3-9601-ac32a47d7023#gestion-des-processus">Gestion des Processus</a></li>
<li><a href="https://claude.ai/chat/646219b3-7cb1-4fe3-9601-ac32a47d7023#archivage-et-compression">Archivage et Compression</a></li>
<li><a href="https://claude.ai/chat/646219b3-7cb1-4fe3-9601-ac32a47d7023#variables-denvironnement">Variables d'Environnement</a></li>
<li><a href="https://claude.ai/chat/646219b3-7cb1-4fe3-9601-ac32a47d7023#aide-et-documentation">Aide et Documentation</a></li>
</ol>
<hr>
<h2>Concepts Fondamentaux</h2>
<h3>Le Shell : Ton Interface avec Linux</h3>
<p>Le <strong>shell</strong> est un programme qui interprète tes commandes et les exécute. C'est le pont entre toi et le système d'exploitation.</p>
<pre><code>Utilisateur (tu écris) → Shell (interprète) → Système d'exploitation (exécute)
</code></pre>
<p>Quand tu tapes une commande :</p>
<ol>
<li>Le shell la lit et l'analyse</li>
<li>Le shell cherche le programme demandé</li>
<li>Le shell le lance avec les arguments fournis</li>
<li>Le programme s'exécute et produit un résultat</li>
<li>Le résultat s'affiche (ou est redirigé)</li>
</ol>
<h3>Les Types de Shells</h3>

Shell | Description | Localisation
-- | -- | --
bash | Bourne Again Shell (standard sur Linux) | /bin/bash
sh | Bourne Shell (shell universel) | /bin/sh
zsh | Z Shell (moderne, orienté utilisateur) | /bin/zsh
fish | Friendly Interactive Shell | /usr/bin/fish


<hr>
<h2>Ressources pour Approfondir</h2>
<h3>Commandes à Maîtriser Prioritairement</h3>
<ol>
<li><strong>Navigation</strong> : <code>pwd</code>, <code>ls</code>, <code>cd</code></li>
<li><strong>Fichiers</strong> : <code>cat</code>, <code>less</code>, <code>head</code>, <code>tail</code>, <code>touch</code>, <code>cp</code>, <code>mv</code>, <code>rm</code></li>
<li><strong>Recherche</strong> : <code>grep</code>, <code>find</code></li>
<li><strong>Permissions</strong> : <code>chmod</code>, <code>chown</code>, <code>ls -l</code></li>
<li><strong>Processus</strong> : <code>ps</code>, <code>top</code>, <code>kill</code></li>
<li><strong>Pipes</strong> : <code>|</code>, <code>&gt;</code>, <code>&gt;&gt;</code></li>
<li><strong>Aide</strong> : <code>man</code>, <code>--help</code></li>
</ol>
<h3>Pièges Courants</h3>
<ul>
<li><code>rm -rf /</code> = catastrophe (supprime tout)</li>
<li><code>chmod 777</code> = danger sécurité (accessible à tous)</li>
<li><code>sudo</code> sans réfléchir = risqué</li>
<li><code>/tmp</code> vidé au reboot (ne compte pas dessus)</li>
<li>Les chemins absolus vs relatifs (source d'erreur)</li>
</ul>
<h3>Pour Progresser</h3>
<ul>
<li>Lire les man pages (<code>man ls</code>, <code>man find</code>)</li>
<li>Pratiquer chaque jour sur des vrais projets</li>
<li>Créer des scripts bash pour automatiser</li>
<li>Comprendre l'arborescence (<code>tree /etc</code>, <code>tree /usr</code>)</li>
<li>Étudier <code>/etc</code> et <code>/var/log</code> pour la sécu</li>
</ul></body></html># Wiki Linux — Commandes, Concepts et Répertoires Système

> Un guide de référence complet sur Linux. Ce wiki couvre toutes les commandes essentielles, les concepts fondamentaux et l'organisation du système de fichiers. Destiné à être consulté régulièrement et enrichi au fur et à mesure de la progression.

---

## Table des matières

1. [[Concepts Fondamentaux](https://claude.ai/chat/646219b3-7cb1-4fe3-9601-ac32a47d7023#concepts-fondamentaux)](#concepts-fondamentaux)
2. [[Organisation du Système de Fichiers](https://claude.ai/chat/646219b3-7cb1-4fe3-9601-ac32a47d7023#organisation-du-syst%C3%A8me-de-fichiers)](#organisation-du-système-de-fichiers)
3. [[Les Répertoires Principaux](https://claude.ai/chat/646219b3-7cb1-4fe3-9601-ac32a47d7023#les-r%C3%A9pertoires-principaux)](#les-répertoires-principaux)
4. [[Navigation et Exploration](https://claude.ai/chat/646219b3-7cb1-4fe3-9601-ac32a47d7023#navigation-et-exploration)](#navigation-et-exploration)
5. [[Gestion des Fichiers](https://claude.ai/chat/646219b3-7cb1-4fe3-9601-ac32a47d7023#gestion-des-fichiers)](#gestion-des-fichiers)
6. [[Gestion des Répertoires](https://claude.ai/chat/646219b3-7cb1-4fe3-9601-ac32a47d7023#gestion-des-r%C3%A9pertoires)](#gestion-des-répertoires)
7. [[Affichage et Lecture de Contenu](https://claude.ai/chat/646219b3-7cb1-4fe3-9601-ac32a47d7023#affichage-et-lecture-de-contenu)](#affichage-et-lecture-de-contenu)
8. [[Recherche et Filtrage](https://claude.ai/chat/646219b3-7cb1-4fe3-9601-ac32a47d7023#recherche-et-filtrage)](#recherche-et-filtrage)
9. [[Permissions et Droits d'Accès](https://claude.ai/chat/646219b3-7cb1-4fe3-9601-ac32a47d7023#permissions-et-droits-dacc%C3%A8s)](#permissions-et-droits-daccès)
10. [[Utilisateurs et Groupes](https://claude.ai/chat/646219b3-7cb1-4fe3-9601-ac32a47d7023#utilisateurs-et-groupes)](#utilisateurs-et-groupes)
11. [[Entrées/Sorties et Redirections](https://claude.ai/chat/646219b3-7cb1-4fe3-9601-ac32a47d7023#entr%C3%A9es--sorties-et-redirections)](#entrées--sorties-et-redirections)
12. [[Pipes et Chaînage de Commandes](https://claude.ai/chat/646219b3-7cb1-4fe3-9601-ac32a47d7023#pipes-et-cha%C3%AEnage-de-commandes)](#pipes-et-chaînage-de-commandes)
13. [[Commandes de Texte Avancées](https://claude.ai/chat/646219b3-7cb1-4fe3-9601-ac32a47d7023#commandes-de-texte-avanc%C3%A9es)](#commandes-de-texte-avancées)
14. [[Gestion des Processus](https://claude.ai/chat/646219b3-7cb1-4fe3-9601-ac32a47d7023#gestion-des-processus)](#gestion-des-processus)
15. [[Archivage et Compression](https://claude.ai/chat/646219b3-7cb1-4fe3-9601-ac32a47d7023#archivage-et-compression)](#archivage-et-compression)
16. [[Variables d'Environnement](https://claude.ai/chat/646219b3-7cb1-4fe3-9601-ac32a47d7023#variables-denvironnement)](#variables-denvironnement)
17. [[Aide et Documentation](https://claude.ai/chat/646219b3-7cb1-4fe3-9601-ac32a47d7023#aide-et-documentation)](#aide-et-documentation)

---

## Concepts Fondamentaux

### Le Shell : Ton Interface avec Linux

Le **shell** est un programme qui interprète tes commandes et les exécute. C'est le pont entre toi et le système d'exploitation.

```
Utilisateur (tu écris) → Shell (interprète) → Système d'exploitation (exécute)
```

Quand tu tapes une commande :
1. Le shell la lit et l'analyse
2. Le shell cherche le programme demandé
3. Le shell le lance avec les arguments fournis
4. Le programme s'exécute et produit un résultat
5. Le résultat s'affiche (ou est redirigé)

### Les Types de Shells

| Shell | Description | Localisation |
|-------|-------------|--------------|
| **bash** | Bourne Again Shell (standard sur Linux) | `/bin/bash` |
| **sh** | Bourne Shell (shell universel) | `/bin/sh` |
| **zsh** | Z Shell (moderne, orienté utilisateur) | `/bin/zsh` |
| **fish** | Friendly Interactive Shell | `/usr/bin/fish` |

Pour vérifier quel shell tu utilises :
```bash
echo $SHELL
echo $0
```

### Le Prompt : Comprendre l'Affichage

```
pierre@machine:/home/pierre$
  ↑      ↑       ↑           ↑
 user   host  current dir  privilege
```

* `pierre` = utilisateur courant
* `machine` = nom du serveur
* `/home/pierre` = répertoire courant
* `$` = utilisateur régulier (# pour root)

### Répertoire Courant : Ton Point de Référence

À tout moment, tu es dans un **répertoire courant**. C'est le point de départ pour naviguer.

```bash
pwd                 # Print Working Directory : afficher mon répertoire courant
```

Si tu es dans `/home/pierre/Documents` et que tu dis `cat notes.txt`, le shell cherche le fichier dans `/home/pierre/Documents/notes.txt`.

### Chemins : Absolus vs Relatifs

**Chemin absolu** : commence par `/`, valide depuis n'importe où

```bash
cat /home/pierre/Documents/notes.txt    # Valide peu importe où je suis
```

**Chemin relatif** : ne commence pas par `/`, relatif au répertoire courant

```bash
cat Documents/notes.txt                 # Valide seulement si je suis dans /home/pierre
```

**Notations spéciales** :
* `.` = répertoire courant
* `..` = répertoire parent
* `~` = mon home directory (`/home/pierre`)
* `-` = répertoire précédent

```bash
cd .                # Ne change rien (je suis déjà ici)
cd ..               # Remonte d'un niveau
cd ~                # Va dans mon home
cd -                # Va dans le répertoire précédent
./script.sh         # Exécute le script du répertoire courant
```

---

## Organisation du Système de Fichiers

### Concept : Une Arborescence Hiérarchique

Linux organise tout comme un arbre :

```
/                                    ← Racine
├── bin/                             ← Binaires utilisateurs
├── sbin/                            ← Binaires système (root)
├── etc/                             ← Configurations
├── home/                            ← Répertoires des utilisateurs
│   ├── pierre/
│   ├── alice/
│   └── bob/
├── root/                            ← Home de root
├── tmp/                             ← Fichiers temporaires
├── var/                             ← Données variables
├── usr/                             ← Logiciels et bibliothèques
├── opt/                             ← Programmes optionnels
├── lib/                             ← Bibliothèques
├── boot/                            ← Kernel et bootloader
├── dev/                             ← Périphériques
├── proc/                            ← Processus et kernel info
├── sys/                             ← Système et hardware
└── media/                           ← Points de montage
```

### Concept : Tout est Fichiers

Sous Linux, **tout** est traité comme un fichier, y compris les périphériques :

* `/dev/sda` = disque dur (fichier spécial)
* `/dev/tty1` = terminal physique
* `/dev/null` = bit bucket (discard tout)
* `/dev/random` = nombres aléatoires
* `/proc/cpuinfo` = info processeur (pas un vrai fichier)

C'est l'une des forces de Unix : uniformité et flexibilité.

---

## Les Répertoires Principaux

### `/` — Racine

La racine du système de fichiers. Tout ce qui existe en Linux est sous `/`.

```bash
ls /                # Voir le contenu de la racine
cd /                # Aller à la racine
```

### `/home` — Home Directory des Utilisateurs

Chaque utilisateur régulier a un dossier personnel ici.

```
/home/
├── pierre/         ← Données personnelles de pierre
├── alice/          ← Données personnelles d'alice
└── bob/            ← Données personnelles de bob
```

C'est où tu stockes tes fichiers, projets, documents, etc.

```bash
cd /home/pierre     # Aller au home de pierre
cd ~                # Raccourci pour aller à mon home
```

### `/root` — Home de Root

Le répertoire personnel du superutilisateur (root). Séparé de `/home` pour des raisons de sécurité.

```bash
sudo ls /root       # Voir le contenu (nécessite sudo)
```

### `/bin` — Binaires (Commandes) Essentielles

Les exécutables des commandes essentielles accessibles à tous :

* `ls`, `cat`, `grep`, `sed`, `awk`
* `bash`, `sh`, `chmod`, `chown`
* `cp`, `mv`, `rm`, `mkdir`

```bash
ls /bin             # Voir les commandes disponibles
which ls            # Voir le chemin complet d'une commande
# /bin/ls
```

### `/sbin` — Binaires Système (Root Seulement)

Les exécutables qui nécessitent les droits root :

* `fdisk` (partitionnement)
* `ifconfig` (configuration réseau)
* `iptables` (firewall)
* `systemctl` (gestion des services)

```bash
ls /sbin            # La plupart nécessitent sudo pour exécuter
sudo fdisk -l       # Exemple : voir les disques
```

### `/usr` — Logiciels et Bibliothèques Utilisateurs

Les programmes et ressources pour les utilisateurs.

```
/usr/
├── bin/             ← Commandes supplémentaires (not de base)
├── sbin/            ← Commandes système supplémentaires
├── lib/             ← Bibliothèques partagées (.so)
├── local/           ← Logiciels compilés localement
├── share/           ← Données partagées (docs, icons)
└── src/             ← Code source optionnel
```

C'est là que la plupart des logiciels s'installent.

```bash
ls /usr/bin         # Centaines de commandes
python3 --version   # Cherche python3 dans /usr/bin/
apt install vim     # S'installe généralement dans /usr/bin
```

### `/etc` — Configuration Système

Les fichiers de configuration du système et des services.

**Fichiers importants** :

| Fichier | Contenu |
|---------|---------|
| `/etc/passwd` | Liste des utilisateurs |
| `/etc/shadow` | Hashes des mots de passe (root seulement) |
| `/etc/group` | Groupes d'utilisateurs |
| `/etc/sudoers` | Qui peut utiliser sudo |
| `/etc/hostname` | Nom du serveur |
| `/etc/timezone` | Fuseau horaire |
| `/etc/crontab` | Tâches planifiées système |
| `/etc/ssh/sshd_config` | Configuration SSH |
| `/etc/apache2/` | Configuration Apache |
| `/etc/nginx/` | Configuration Nginx |

```bash
cat /etc/passwd             # Voir les utilisateurs
sudo cat /etc/shadow        # Voir les hashes (root seulement)
cat /etc/hostname           # Nom de la machine
```

### `/tmp` — Fichiers Temporaires

Où les programmes créent des fichiers temporaires. Souvent **vidé au redémarrage**.

```bash
ls /tmp             # Voir les fichiers temporaires
cd /tmp && touch test.txt   # Créer un fichier temporaire
```

**Important** : ne compte pas sur `/tmp` pour la sauvegarde à long terme.

### `/var` — Données Variables

Les données qui changent constamment :

```
/var/
├── log/             ← Logs du système
├── spool/           ← Files d'attente (emails, impressions)
├── tmp/             ← Fichiers temporaires (persiste à l'arrêt)
├── www/             ← Données des serveurs web
└── run/             ← Fichiers PID et sockets
```

**Important en sécu** : `/var/log` contient tous les logs (accès, erreurs, security).

```bash
ls /var/log                 # Voir les logs
tail /var/log/syslog        # Voir les dernières lignes du log système
```

### `/boot` — Kernel et Bootloader

Les fichiers nécessaires pour démarrer le système :

* `vmlinuz-*` = kernel Linux
* `initrd.img` = initial ramdisk
* `grub.cfg` = configuration bootloader

```bash
ls /boot            # Voir les kernels et configs
```

### `/dev` — Fichiers de Périphériques

Les interfaces vers les périphériques matériels.

**Fichiers importants** :

| Fichier | Description |
|---------|------------|
| `/dev/sda`, `/dev/sdb` | Disques durs |
| `/dev/sdX1`, `/dev/sdX2` | Partitions |
| `/dev/tty1`, `/dev/tty2` | Terminaux physiques |
| `/dev/pts/0`, `/dev/pts/1` | Pseudo-terminals (SSH, terminals graphiques) |
| `/dev/null` | Bit bucket (discard tout) |
| `/dev/zero` | Zéros infinis (utilisé pour initialiser) |
| `/dev/random` | Nombres aléatoires vrais |
| `/dev/urandom` | Nombres aléatoires (cryptographiquement sûr) |
| `/dev/stdin`, `/dev/stdout`, `/dev/stderr` | I/O standard |

```bash
ls /dev/sd*         # Voir les disques
dd if=/dev/zero of=fichier bs=1M count=10   # Créer un fichier de zéros
```

### `/proc` — Informations Processus et Kernel

Un système de fichiers virtuel qui expose l'état du kernel et des processus.

**Fichiers importants** :

| Fichier | Contenu |
|---------|---------|
| `/proc/cpuinfo` | Info processeur |
| `/proc/meminfo` | Info mémoire |
| `/proc/uptime` | Temps de fonctionnement |
| `/proc/cmdline` | Paramètres du kernel au boot |
| `/proc/[PID]/` | Info sur processus PID |
| `/proc/[PID]/cmdline` | Ligne de commande du processus |
| `/proc/[PID]/status` | État du processus |

```bash
cat /proc/cpuinfo           # Voir le processeur
cat /proc/meminfo           # Voir la mémoire
ps aux | grep bash
cat /proc/123/cmdline       # Voir la commande du processus 123
```

### `/sys` — Informations Système et Hardware

Interface vers les subsystèmes du kernel.

```bash
ls /sys/class/net           # Interfaces réseau
ls /sys/block/              # Disques
```

### `/opt` — Logiciels Optionnels

Les logiciels installés manuellement ou par l'administrateur.

```
/opt/
├── docker/          ← Si Docker installé
├── node/            ← Si Node.js installé
└── customapp/       ← Logiciel personnalisé
```

### `/lib` — Bibliothèques (Shared Libraries)

Les fichiers de bibliothèques partagées (`.so`).

```bash
ls /lib             # Voir les bibliothèques
ldd /bin/ls         # Voir les dépendances d'un exécutable
```

### `/media` — Points de Montage pour Médias Amovibles

Les clés USB, CD, et autres périphériques externes se montent ici.

```bash
ls /media           # Voir les médias montés
mount               # Voir tous les montages
```

### `/mnt` — Points de Montage Manuel

Où l'administrateur monte manuellement les disques/systèmes de fichiers.

```bash
sudo mount /dev/sdb1 /mnt/backup    # Monter une partition
```

---

## Navigation et Exploration

### `pwd` — Print Working Directory

Affiche le répertoire courant (ton "où suis-je").

```bash
pwd
# /home/pierre/Documents
```

### `ls` — List

Liste les fichiers et dossiers du répertoire courant.

```bash
ls                      # Listing simple
ls -l                   # Format long (permissions, owner, taille, date)
ls -la                  # Avec fichiers cachés (commençant par .)
ls -lh                  # Taille lisible (KB, MB, GB)
ls -lt                  # Triés par date (plus récent d'abord)
ls -lS                  # Triés par taille (plus grand d'abord)
ls -R                   # Récursif (contenu de tous les sous-dossiers)
ls /chemin              # Listing d'un chemin spécifique
ls -d */                # Lister seulement les dossiers
```

### Comprendre la Sortie de `ls -l`

```
-rw-r--r-- 1 pierre groupe 1234 jan 15 10:30 fichier.txt
│└──┬──┘└──┬──┘ │  └─┬──┘└─┬──┘└─────┬─────┘└───────┬───────┘
│   │      │    │    │     │         │              └── Nom
│   │      │    │    │     │         └──────────────── Date/heure
│   │      │    │    │     └────────────────────────── Taille (octets)
│   │      │    │    └─────────────────────────────── Groupe propriétaire
│   │      │    └──────────────────────────────────── Propriétaire
│   │      └──────────────────────────────────────── Nombre de liens durs
│   └─────────────────────────────────────────────── Permissions (autres)
└───────────────────────────────────────────────── Permissions (propriétaire)

Permissions détaillées :
-       = type (- = fichier régulier, d = dossier, l = lien)
rw-     = propriétaire (read, write, pas execute)
r--     = groupe (read seulement)
r--     = autres (read seulement)
```

### `cd` — Change Directory

Change ton répertoire courant.

```bash
cd /home/pierre         # Chemin absolu
cd Documents            # Chemin relatif (depuis /home/pierre)
cd Documents/Projects   # Chemin imbriqué
cd ~                    # Va dans mon home
cd                      # Va dans mon home (sans argument)
cd ..                   # Remonte d'un niveau
cd ../..                # Remonte de deux niveaux
cd -                    # Va dans le répertoire précédent
```

### `tree` — Affiche l'Arborescence

Affiche l'arborescence visuelle d'un répertoire.

```bash
tree /home/pierre       # Arborescence de /home/pierre
tree -L 2 /home         # Arborescence avec profondeur max 2
tree -d /home           # Seulement les dossiers
```

À installer si absent : `apt install tree`

---

## Gestion des Fichiers

### `touch` — Créer un Fichier Vide

Crée un fichier vide ou met à jour la date d'accès.

```bash
touch fichier.txt           # Créer un fichier vide
touch a.txt b.txt c.txt     # Créer plusieurs fichiers
touch "fichier avec espaces.txt"    # Guillemets pour les espaces
```

### `cp` — Copier

Copie les fichiers ou répertoires.

```bash
cp source.txt destination.txt           # Copier un fichier
cp source.txt /chemin/destination.txt   # Copier vers un chemin
cp -r dossier/ copie_dossier/           # Copier récursivement (dossiers)
cp -v source.txt dest.txt               # Verbose (affiche l'action)
cp -i source.txt dest.txt               # Demande confirmation si existe
```

### `mv` — Déplacer/Renommer

Déplace ou renomme les fichiers.

```bash
mv ancien_nom.txt nouveau_nom.txt       # Renommer
mv fichier.txt /home/pierre/            # Déplacer vers dossier
mv -i source.txt dest.txt               # Demande confirmation
```

### `rm` — Supprimer

Supprime les fichiers. **Attention : pas de corbeille, c'est définitif !**

```bash
rm fichier.txt                      # Supprimer un fichier
rm fichier1.txt fichier2.txt        # Supprimer plusieurs
rm -f fichier.txt                   # Force (no confirmation)
rm -r dossier/                      # Supprimer récursivement (dossier)
rm -rf dossier/                     # Force récursif (très dangereux!)
```

**Règles de sécurité** :
* Toujours utiliser `rm -i` pour confirmation
* Jamais utiliser `rm -rf /` (ou on supprime tout)
* Attention à la redirection : `rm fichier > autre` supprime le contenu d'autre

### `shred` — Suppression Sécurisée

Écrase le contenu avant suppression (pour les données sensibles).

```bash
shred -vfz -n 3 fichier.txt    # Écrase 3 fois, puis supprime
```

### `stat` — Informations Détaillées

Affiche les metadata complètes d'un fichier.

```bash
stat fichier.txt                # Voir tous les détails
# Access, Modify, Change timestamps, permissions, owner, etc.
```

### `file` — Identifier le Type

Identifie le type de fichier.

```bash
file document.pdf       # application/pdf
file image.png          # image/png
file script.sh          # Bourne-Again shell script
file archive.tar.gz     # gzip compressed tar archive
```

---

## Gestion des Répertoires

### `mkdir` — Créer un Répertoire

Crée un ou plusieurs répertoires.

```bash
mkdir mon_dossier                   # Créer un dossier
mkdir -p chemin/complet/dossier/    # Créer tous les niveaux manquants
mkdir a b c                         # Créer plusieurs dossiers
```

### `rmdir` — Supprimer un Répertoire Vide

Supprime un dossier vide uniquement.

```bash
rmdir dossier_vide          # Supprimer (seulement si vide)
```

Pour supprimer avec contenu :
```bash
rm -r dossier/              # Supprimer récursivement
```

### `du` — Disk Usage

Affiche l'espace utilisé par des fichiers/dossiers.

```bash
du -sh /home/pierre                     # Taille totale du dossier
du -sh /home/pierre/*                   # Taille de chaque sous-dossier
du -h /home/pierre | sort -hr | head    # Top sous-dossiers
du -sh .                                # Taille du répertoire courant
```

### `df` — Disk Free

Affiche l'espace disque disponible par système de fichiers.

```bash
df -h                       # Tous les montages (humain lisible)
df -h /home                 # Espace du /home
df -i                       # En inodes (nombre de fichiers)
```

---

## Affichage et Lecture de Contenu

### `cat` — Concatenate

Affiche le contenu d'un ou plusieurs fichiers.

```bash
cat fichier.txt                 # Afficher un fichier
cat file1.txt file2.txt         # Concaténer deux fichiers
cat *.txt                       # Tous les fichiers .txt
cat -n fichier.txt              # Avec numéros de ligne
cat -s fichier.txt              # Supprimer les lignes vides multiples
```

### `less` — Paginateur Interactif

Affiche un fichier page par page (pour les gros fichiers).

```bash
less fichier.txt        # Ouvrir en paginateur
# Commandes dans less :
#   Space = page suivante
#   b = page précédente
#   / = chercher (regex)
#   q = quitter
#   G = fin du fichier
#   g = début du fichier
```

### `more` — Paginateur Simple

Ancêtre de less, plus simple.

```bash
more fichier.txt        # Paginateur basique
```

### `head` — Premières Lignes

Affiche les premières lignes (défaut : 10).

```bash
head fichier.txt            # 10 premières lignes
head -n 20 fichier.txt      # 20 premières lignes
head -c 100 fichier.txt     # 100 premiers caractères
```

### `tail` — Dernières Lignes

Affiche les dernières lignes.

```bash
tail fichier.txt            # 10 dernières lignes
tail -n 20 fichier.txt      # 20 dernières lignes
tail -f fichier.txt         # Suivi continu (utile pour logs)
tail -f /var/log/syslog     # Voir les logs en temps réel
```

### `wc` — Word Count

Compte les lignes, mots, caractères.

```bash
wc fichier.txt              # Toutes les stats
wc -l fichier.txt           # Nombre de lignes
wc -w fichier.txt           # Nombre de mots
wc -c fichier.txt           # Nombre de caractères
```

### `strings` — Extraire les Chaînes Lisibles

Extrait les chaînes texte d'un fichier binaire.

```bash
strings /bin/ls             # Voir les strings d'un binaire
strings image.png           # Voir du texte dans une image
```

---

## Recherche et Filtrage

### `grep` — Rechercher des Lignes

Cherche des lignes contenant un motif.

```bash
grep motif fichier.txt              # Lignes contenant "motif"
grep -i motif fichier.txt           # Case-insensitive
grep -v motif fichier.txt           # Inverser (sans "motif")
grep -c motif fichier.txt           # Compter les lignes
grep -n motif fichier.txt           # Avec numéros de ligne
grep "^motif" fichier.txt           # Début de ligne
grep "motif$" fichier.txt           # Fin de ligne
grep -E "(a|b)" fichier.txt         # Regex : a OU b
grep -r motif /chemin/              # Récursif (dossiers)
grep -ri motif /chemin/             # Case-insensitive récursif
```

### `find` — Rechercher des Fichiers

Cherche des fichiers selon divers critères.

```bash
find . -name "*.txt"                    # Fichiers .txt
find /home -type f -name "*.log"        # Fichiers log
find /home -type d -name "backup"       # Dossiers backup
find /home -user pierre                 # Fichiers de pierre
find /home -size +100M                  # Fichiers > 100MB
find /home -mtime -7                    # Modifiés il y a < 7 jours
find / -perm -4000 2>/dev/null         # Fichiers SUID (sécu)
find . -name "*.txt" -delete            # Trouver et supprimer
```

### `locate` — Recherche Rapide

Utilise une base de données indexée (très rapide).

```bash
locate fichier.txt          # Chercher rapidement
updatedb                    # Mettre à jour l'index (root)
```

À installer si absent : `apt install locate`

### `which` — Localiser une Commande

Trouve le chemin d'une commande.

```bash
which ls                    # /bin/ls
which python3               # /usr/bin/python3
which unknowncommand        # Pas trouvé
```

### `whereis` — Info Complète sur une Commande

Affiche le binaire, le source et la man page.

```bash
whereis ls                  # Localisation complète de ls
```

---

## Permissions et Droits d'Accès

### Comprendre les Permissions

Chaque fichier a trois droits :
* **r (read)** = 4 = lire le contenu
* **w (write)** = 2 = modifier le contenu
* **x (execute)** = 1 = exécuter comme programme

Appliqués à trois catégories :
* **u (user)** = propriétaire
* **g (group)** = groupe
* **o (other)** = autres utilisateurs

### `chmod` — Change Mode (Permissions)

**Mode Symbolique** :

```bash
chmod u+r fichier           # Propriétaire : ajouter lecture
chmod g+w fichier           # Groupe : ajouter écriture
chmod o-x fichier           # Autres : retirer exécution
chmod a+r fichier           # Tous : ajouter lecture
chmod u=rwx,g=rx,o= fichier # Définir exactement
chmod 755 fichier           # Mode numérique
```

**Mode Numérique** :

Chaque droit = valeur. Additionne pour chaque catégorie :

```
rwx = 7 (4+2+1)   r-x = 5 (4+1)   r-- = 4   --- = 0

chmod 755 script.sh     # rwxr-xr-x (classique pour scripts)
chmod 644 fichier.txt   # rw-r--r-- (classique pour fichiers)
chmod 600 secret.txt    # rw------- (secret, propriétaire seulement)
chmod 644 ~/fichier     # rw-r--r-- (démarrage sûr)
```

**Récursif** :

```bash
chmod -R 755 dossier/   # Change le dossier et tout son contenu
```

### `chown` — Change Owner

Change le propriétaire et/ou le groupe.

```bash
chown pierre fichier.txt                # Changer le propriétaire
chown pierre:groupe fichier.txt         # Propriétaire ET groupe
chown :groupe fichier.txt               # Groupe seulement
chown -R pierre:groupe dossier/         # Récursif
```

Généralement nécessite `sudo`.

### `chgrp` — Change Group

Change le groupe seulement.

```bash
chgrp developers fichier.txt            # Changer le groupe
chgrp -R developers dossier/            # Récursif
```

### Bits Spéciaux

Au-delà de rwx, il y a des bits spéciaux :

| Bit | Notation | Sur fichiers | Sur dossiers |
|-----|----------|-------------|-------------|
| **SUID** | 4 | Exécute comme propriétaire | Ignoré |
| **SGID** | 2 | Exécute comme groupe | Fichiers créés héritent du groupe |
| **Sticky** | 1 | Ignoré | Seul le propriétaire peut supprimer |

```bash
chmod 4755 script.sh        # SUID + rwxr-xr-x
chmod 2755 dossier/         # SGID + rwxr-xr-x
chmod 1777 /tmp/            # Sticky + rwxrwxrwx
```

### `umask` — Permissions Par Défaut

Définit les permissions par défaut pour les nouveaux fichiers.

```bash
umask                       # Afficher le umask courant
umask 022                   # Défaut : rw-r--r-- pour fichiers
```

---

## Utilisateurs et Groupes

### `whoami` — Qui Suis-je

Affiche l'utilisateur courant.

```bash
whoami
# pierre
```

### `id` — Identité Complète

Affiche UID, GID et groupes.

```bash
id
# uid=1000(pierre) gid=1000(pierre) groups=1000(pierre),4(adm),24(cdrom)

id -u                       # Seulement l'UID
id -g                       # Seulement le GID
id -G                       # Tous les GIDs des groupes
```

### `groups` — Groupes de l'Utilisateur

Liste les groupes de l'utilisateur.

```bash
groups
# pierre adm cdrom

groups alice                # Groupes d'Alice
```

### `sudo` — Superuser Do

Exécute une commande avec les droits root.

```bash
sudo commande               # Exécuter avec droits root
sudo -l                     # Voir ses droits sudo
sudo -u user commande       # Exécuter comme utilisateur spécifique
sudo !!                     # Répéter la dernière commande avec sudo
```

### `su` — Switch User

Change d'utilisateur.

```bash
su pierre                   # Devenir pierre (reste dans répertoire courant)
su - pierre                 # Devenir pierre (charge son environnement)
su -                        # Devenir root
exit                        # Revenir à l'utilisateur précédent
```

### `passwd` — Changer son Mot de Passe

Change ton mot de passe.

```bash
passwd                      # Changer mon mot de passe
passwd pierre               # Changer celui de pierre (root seulement)
```

---

## Entrées/Sorties et Redirections

### Concepts : Les Trois I/O Standard

Chaque programme a trois canaux :

| Canal | Numéro | Description |
|-------|--------|------------|
| **stdin** | 0 | Entrée (clavier par défaut) |
| **stdout** | 1 | Sortie normale (écran par défaut) |
| **stderr** | 2 | Sortie d'erreurs (écran par défaut) |

### Redirection d'Output

```bash
echo "texte" > fichier.txt          # Écrire/écraser stdout
echo "texte" >> fichier.txt         # Ajouter stdout
echo "erreur" 2> erreurs.txt        # Rediriger stderr
echo "test" 2>&1 sortie.txt         # Stderr → Stdout
commande > out.txt 2> err.txt       # Séparer out et err
commande &> tout.txt                # Tout dans un fichier
commande > /dev/null 2>&1           # Discarder tout
```

**Différence** :
* `>` = écraser (overwrite)
* `>>` = ajouter (append)

### Redirection d'Input

```bash
cat < fichier.txt                   # Fichier comme stdin
commande < entree.txt               # Fichier comme input
```

### Heredoc - Texte Multi-Ligne

```bash
cat > fichier.txt << EOF
Ligne 1
Ligne 2
Ligne 3
EOF
```

Crée un fichier avec le contenu.

---

## Pipes et Chaînage de Commandes

### Le Pipe `|` — Connecter les Commandes

Un pipe redirige stdout d'une commande vers stdin de la suivante.

```bash
commande1 | commande2
# stdout de commande1 → stdin de commande2
```

### Exemples Classiques

```bash
cat fichier.txt | grep motif            # Chercher dans le fichier
ps aux | grep bash                      # Processus bash seulement
du -sh /* | sort -hr | head             # Top 10 gros dossiers
ls -la | wc -l                          # Nombre de fichiers
echo "hello world" | wc -w              # Compter les mots
```

### Pipes Multiples

```bash
cat fichier.log | grep "error" | grep "apache" | wc -l
# Compter les erreurs apache
```

### Combinaisons Pipe + Redirection

```bash
cat input.txt | grep motif > output.txt
# Lire, filtrer, écrire

ps aux | grep bash > processus.txt 2> erreurs.txt
# Sauvegarder output et erreurs dans des fichiers séparés
```

---

## Commandes de Texte Avancées

### `sed` — Stream Editor

Édite le texte via le pipe.

```bash
sed 's/ancien/nouveau/' fichier      # Remplacer première occurrence
sed 's/ancien/nouveau/g' fichier     # Remplacer tout
sed 's|ancien|nouveau|g' fichier     # Avec délimiteur différent
sed '5d' fichier                     # Supprimer ligne 5
sed '1,5d' fichier                   # Supprimer lignes 1-5
sed -i 's/a/b/g' fichier             # Éditer le fichier directement
```

### `awk` — Traitement de Texte Columnal

Traite le texte colonne par colonne.

```bash
awk '{print $1}' fichier             # Afficher colonne 1
awk -F: '{print $1}' /etc/passwd     # Utiliser : comme délimiteur
awk '{sum+=$1} END {print sum}' fichier    # Somme colonne 1
ps aux | awk '{print $2}'            # PIDs seulement
```

### `cut` — Extraire Colonnes

Extrait des colonnes d'un fichier.

```bash
cut -d: -f1 /etc/passwd              # Champ 1 avec délimiteur :
cut -c1-10 fichier                   # Caractères 1-10
```

### `sort` — Trier

Trie les lignes.

```bash
sort fichier.txt                     # Trier alphabétique
sort -n fichier.txt                  # Trier numérique
sort -r fichier.txt                  # Trier inversé
sort -k2 fichier.txt                 # Trier par colonne 2
du -sh /* | sort -hr                 # Trier par taille décroissante
```

### `uniq` — Lignes Uniques

Supprime les doublons (entrée doit être triée).

```bash
sort fichier | uniq                  # Doublons supprimés
sort fichier | uniq -c               # Avec compte
sort fichier | uniq -d               # Seulement les doublons
```

### `tr` — Transformer

Remplace ou supprime des caractères.

```bash
echo "hello" | tr a-z A-Z            # Minuscules → majuscules
cat fichier | tr -d '\r'             # Supprimer \r
cat fichier | tr ' ' '\n'            # Espace → nouvelle ligne
```

---

## Gestion des Processus

### `ps` — Process Status

Liste les processus.

```bash
ps                              # Processus de ma session
ps aux                          # Tous les processus détaillés
ps -ef                          # Format différent
ps -eo pid,user,cmd             # Colonnes personnalisées
ps aux | grep bash              # Chercher un processus
```

### Colonnes de `ps aux`

| Colonne | Signification |
|---------|--------------|
| `USER` | Propriétaire du processus |
| `PID` | Numéro unique du processus |
| `%CPU` | % CPU utilisé |
| `%MEM` | % RAM utilisé |
| `VSZ` | Mémoire virtuelle |
| `RSS` | Mémoire physique réelle |
| `STAT` | État (S=sleeping, R=running, Z=zombie) |
| `START` | Heure de démarrage |
| `TIME` | Temps CPU total |
| `COMMAND` | Commande lancée |

### `top` — Moniteur Temps Réel

Affiche les processus en temps réel, triés par CPU.

```bash
top                 # Interactif
q                   # Quitter
shift+p             # Trier par CPU
shift+m             # Trier par mémoire
```

### `htop` — Top Modern

Alternative moderne de top.

```bash
htop                # Interface graphique
# Plus convivial et coloré que top
```

### `kill` — Envoyer un Signal

Envoie un signal à un processus (généralement pour tuer).

```bash
kill PID                        # SIGTERM (arrêt gracieux)
kill -9 PID                     # SIGKILL (tuer immédiatement)
kill -STOP PID                  # SIGSTOP (pause)
kill -CONT PID                  # SIGCONT (reprendre)
kill -l                         # Voir tous les signaux
```

### `pkill` — Tuer par Nom

Tue les processus par nom.

```bash
pkill apache                    # SIGTERM tous les apache
pkill -9 apache                 # SIGKILL tous les apache
pkill -u pierre                 # Tuer les processus de pierre
```

### `jobs` — Voir les Jobs

Liste les jobs (processus) en arrière-plan.

```bash
jobs                    # Voir les jobs
fg %1                   # Ramener job 1 au foreground
bg %1                   # Relancer en background
```

---

## Archivage et Compression

### `tar` — Tape Archive

Crée des archives (sans compression défaut).

```bash
tar -cf archive.tar dossier/        # Créer archive
tar -xf archive.tar                 # Extraire

tar -czf archive.tar.gz dossier/    # Avec gzip
tar -xzf archive.tar.gz             # Extraire gzip

tar -cjf archive.tar.bz2 dossier/   # Avec bzip2
tar -xjf archive.tar.bz2            # Extraire bzip2

tar -tf archive.tar                 # Lister sans extraire
tar -xf archive.tar -C /chemin/     # Extraire vers chemin
```

**Mémo flags** :
* `c` = create
* `x` = extract
* `f` = file (spécifier nom)
* `z` = gzip
* `j` = bzip2
* `t` = test/list

### `gzip` — Compression Gzip

Compresse des fichiers.

```bash
gzip fichier.txt                # Crée fichier.txt.gz
gzip -d fichier.txt.gz          # Décompresser
gzip -c fichier.txt > copie.gz  # Compresser sans supprimer original
```

### `zip` — Archive ZIP

Archive et compresse (format Windows).

```bash
zip archive.zip fichier.txt     # Créer ZIP
zip -r archive.zip dossier/     # Récursif
unzip archive.zip               # Extraire
unzip -l archive.zip            # Lister sans extraire
```

---

## Variables d'Environnement

### Concept : Variables Shell

Les variables stockent des données accessibles partout dans le shell.

```bash
VARIABLE="valeur"               # Définir une variable
echo $VARIABLE                  # Utiliser la variable
```

### Variables Importantes

| Variable | Contenu |
|----------|---------|
| `$HOME` | Chemin du home (`/home/pierre`) |
| `$USER` | Nom d'utilisateur courant |
| `$PWD` | Répertoire courant |
| `$PATH` | Chemins où chercher les commandes |
| `$SHELL` | Shell courant (`/bin/bash`) |
| `$LANG` | Langue du système |
| `$TERM` | Type de terminal |

### Afficher les Variables

```bash
echo $HOME                  # Afficher une variable
env                         # Toutes les variables
printenv                    # Alternative
```

### Définir des Variables Persistantes

Fichiers à éditer pour persistance entre sessions :

```bash
~/.bashrc               # Pour bash (interactive)
~/.bash_profile         # Pour bash (login)
~/.zshrc                # Pour zsh
/etc/environment        # Système-wide
```

Ajouter :
```bash
export VARIABLE="valeur"
```

---

## Aide et Documentation

### `man` — Manual Pages

Affiche la documentation d'une commande.

```bash
man ls                      # Manual page de ls
man -k keyword              # Chercher par mot-clé
man 1 ls                    # Section 1 (commandes utilisateurs)
man 5 passwd                # Section 5 (fichiers)
man 8 sudo                  # Section 8 (commandes système)
```

Sections :
1. Commandes utilisateurs
2. Appels système
3. Bibliothèques C
4. Fichiers spéciaux
5. Formats de fichiers
6. Jeux
7. Conventions et divers
8. Commandes d'administration

### `info` — Documentation Info

Alternative à man, plus détaillée.

```bash
info commande               # Documentation info
```

### `--help` — Aide Rapide

Affiche l'aide rapide.

```bash
ls --help                   # Aide courte
python3 --help              # Affiche les options
```

### `whatis` — Description Courte

Description courte d'une commande.

```bash
whatis ls                   # "list directory contents"
```

### Chercher dans la Documentation

```bash
man -k partition            # Commandes liées aux partitions
man -k network              # Commandes réseau
```

---

## Résumé des Commandes Essentielles

### Navigation (Must-Know)

| Commande | Rôle |
|----------|------|
| `pwd` | Où suis-je |
| `ls` | Lister |
| `cd` | Naviguer |
| `tree` | Arborescence |

### Fichiers (Must-Know)

| Commande | Rôle |
|----------|------|
| `cat` | Afficher |
| `less` | Paginateur |
| `head` / `tail` | Début/fin |
| `touch` | Créer |
| `cp` | Copier |
| `mv` | Déplacer/renommer |
| `rm` | Supprimer |

### Dossiers

| Commande | Rôle |
|----------|------|
| `mkdir` | Créer |
| `rmdir` | Supprimer (vide) |
| `du` | Taille |
| `df` | Espace disque |

### Recherche

| Commande | Rôle |
|----------|------|
| `grep` | Chercher dans texte |
| `find` | Chercher les fichiers |
| `locate` | Rapide |
| `which` | Localiser commande |

### Permissions

| Commande | Rôle |
|----------|------|
| `chmod` | Permissions |
| `chown` | Propriétaire |
| `chgrp` | Groupe |

### Utilisateurs

| Commande | Rôle |
|----------|------|
| `whoami` | Qui suis-je |
| `id` | Identité complète |
| `groups` | Mes groupes |
| `sudo` | Droits root |
| `su` | Changer d'utilisateur |

### Processus

| Commande | Rôle |
|----------|------|
| `ps` | Lister |
| `top` | Moniteur |
| `kill` | Tuer |
| `pkill` | Tuer par nom |

### Avancé

| Commande | Rôle |
|----------|------|
| `grep` | Filtrer |
| `sed` | Éditer flux |
| `awk` | Traiter colonnes |
| `tar` | Archiver |

### Documentation

| Commande | Rôle |
|----------|------|
| `man` | Manual pages |
| `--help` | Aide rapide |
| `whatis` | Description |

---

## Ressources pour Approfondir

### Commandes à Maîtriser Prioritairement

1. **Navigation** : `pwd`, `ls`, `cd`
2. **Fichiers** : `cat`, `less`, `head`, `tail`, `touch`, `cp`, `mv`, `rm`
3. **Recherche** : `grep`, `find`
4. **Permissions** : `chmod`, `chown`, `ls -l`
5. **Processus** : `ps`, `top`, `kill`
6. **Pipes** : `|`, `>`, `>>`
7. **Aide** : `man`, `--help`

### Pièges Courants

* `rm -rf /` = catastrophe (supprime tout)
* `chmod 777` = danger sécurité (accessible à tous)
* `sudo` sans réfléchir = risqué
* `/tmp` vidé au reboot (ne compte pas dessus)
* Les chemins absolus vs relatifs (source d'erreur)

### Pour Progresser

* Lire les man pages (`man ls`, `man find`)
* Pratiquer chaque jour sur des vrais projets
* Créer des scripts bash pour automatiser
* Comprendre l'arborescence (`tree /etc`, `tree /usr`)
* Étudier `/etc` et `/var/log` pour la sécu