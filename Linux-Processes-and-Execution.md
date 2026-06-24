# Wiki Processes and Execution

> Module : **Linux System Security** (jour 2)
> Suite de : *Wiki Linux Foundations*
> Objectif : comprendre ce qui s'exécute réellement sur une machine. Hier j'ai vu qui a le droit de faire quoi (permissions) ; aujourd'hui je vois qui fait le travail (les processus), à partir de quoi (les exécutables), et comment le système les garde en vie (les services).

Hier, les permissions définissaient qui peut accéder aux fichiers et lancer des commandes. Mais ce ne sont pas les utilisateurs qui travaillent directement : ce sont les **processus** qui agissent en leur nom. Cette page couvre les trois cours du module : les processus Linux (les surveiller, les contrôler, les inspecter, les contraindre), les exécutables (binaires et scripts, et comment le système les trouve), et les services (les daemons gérés par systemd, leur durcissement et la planification de tâches).

J'écris à la première personne parce que c'est ma fiche de révision. Le fil rouge du jour : un processus est vivant et dangereux quand il est mal surveillé, un exécutable est une boîte qu'il faut savoir ouvrir, et un service est une porte qui reste ouverte en permanence, donc un point d'entrée privilégié pour la persistance d'un attaquant.

---

## Sommaire

1. [Les Processus Linux](#1-les-processus-linux)
   - [Qu'est-ce qu'un processus](#quest-ce-quun-processus)
   - [Surveiller les processus](#surveiller-les-processus)
   - [Que chercher quand je surveille](#que-chercher-quand-je-surveille)
   - [Contrôler les processus](#contrôler-les-processus)
   - [Les internes via /proc](#les-internes-via-proc)
   - [Daemons, zombies et orphelins](#daemons-zombies-et-orphelins)
   - [Capabilities et limites](#capabilities-et-limites)
2. [Les Exécutables](#2-les-exécutables)
   - [Qu'est-ce qu'un exécutable](#quest-ce-quun-exécutable)
   - [Découverte de l'exécutable et environnement](#découverte-de-lexécutable-et-environnement)
   - [Analyse de binaires](#analyse-de-binaires)
   - [Gestion de paquets avec apt](#gestion-de-paquets-avec-apt)
3. [Services et Planification](#3-services-et-planification)
   - [Qu'est-ce qu'un service](#quest-ce-quun-service)
   - [Gérer les services avec systemctl](#gérer-les-services-avec-systemctl)
   - [Logs des services](#logs-des-services)
   - [Services activés par socket](#services-activés-par-socket)
   - [Durcir et sécuriser les services](#durcir-et-sécuriser-les-services)
   - [Planifier des tâches : cron et timers](#planifier-des-tâches--cron-et-timers)
4. [Ressources](#4-ressources)

---

## 1. Les Processus Linux

### Qu'est-ce qu'un processus

Un processus est une **instance d'un programme en cours d'exécution**. Quand je lance une commande, une application ou un script, Linux crée un processus pour gérer cette tâche et lui attribue un identifiant unique, le **PID** (Process ID).

La distinction clé : un **programme** est un ensemble passif d'instructions et de données stocké sur le disque, tandis qu'un **processus** est l'exécution active de ces instructions. En plus du code et des données, le processus a des composants d'exécution : registres CPU, et des régions mémoire comme le **tas (heap)** et la **pile (stack)**.

Chaque processus a son propre espace d'adressage, ses fichiers ouverts, ses variables d'environnement et ses ressources. C'est ce qu'on appelle l'**environnement du processus**, et cette isolation garantit qu'un processus n'interfère pas avec la mémoire d'un autre.

**Comment naît un processus** (rappel du `touch file.txt` d'hier, vu côté processus cette fois) :

1. `bash` utilise le syscall `fork()` pour créer un processus enfant, quasi identique au parent à cet instant.
2. La famille de syscalls `exec()` remplace le programme `bash` par le programme `touch`, trouvé via la variable `PATH`.
3. `touch` s'exécute : il consomme mémoire et temps CPU, et dialogue avec le kernel via des syscalls.
4. Une fois terminé, `touch` appelle `exit()`, ce qui signale au parent qu'il a fini. Le parent nettoie alors le processus avec le syscall `wait()`.

> **Et les threads ?** Un thread est une unité d'exécution plus petite à l'intérieur d'un processus. Les threads partagent la mémoire et les ressources de leur processus parent, ce qui les rend légers et efficaces pour le parallélisme. La plupart des applications modernes sont multi-threadées. Quand je vois "thread", je sais que c'est juste un sous-ensemble d'un processus.

### Surveiller les processus

**`ps` (process status)** donne un instantané des processus, puis rend la main (non interactif). Seul, `ps` montre les processus du shell courant. La commande classique est `ps aux` pour tout lister en détail :

- `a` : processus de tous les utilisateurs,
- `u` : format orienté utilisateur (avec les noms),
- `x` : inclut les processus non rattachés à un terminal.

```bash
# Cibler un processus précis
$ ps aux | grep ssh

# Lister trié par CPU décroissant
$ ps aux --sort=-%cpu | head
```

> **L'état du processus (colonne STAT).** À connaître pour le diagnostic :
> | État | Signification |
> |---|---|
> | **R** (Running) | en cours ou prêt à s'exécuter |
> | **S** (Sleeping) | en attente d'un évènement (entrée, réseau, I/O, timer). La majorité des programmes sont là |
> | **D** (Disk Sleep) | sommeil **ininterruptible** : ne peut être ni tué ni interrompu, attend une I/O |
> | **T** (Stopped) | arrêté, souvent par un signal (ex : debug) |
> | **Z** (Zombie) | a fini son exécution, mais le parent n'a pas récupéré son code de sortie |
> | **X** (Dead) | rare, plus en cours mais pas totalement nettoyé |
>
> Flags additionnels : `<` haute priorité, `N` basse priorité, `L` pages verrouillées en mémoire, `s` chef de session, `+` au premier plan.

**`top` et `htop` pour le temps réel.** Là où `ps` fige un instant, `top` rafraîchit en continu : infos machine (uptime, charge, CPU, mémoire) puis processus triés par CPU. Une fois lancé : `P` trie par CPU, `M` par mémoire, `k` envoie un signal à un PID, `q` quitte. `htop` est une alternative interactive plus lisible (barres colorées, souris, `F5` arbre des processus, `F3` recherche, `F9` tuer un processus).

**`pgrep` et `pidof` pour trouver des PID.** `pgrep` cherche les processus correspondant à un motif (supporte les regex et le filtrage) :

```bash
$ pgrep ssh            # PIDs correspondants
$ pgrep -lf systemd    # -l montre le nom, -f matche toute la ligne de commande
```

`pidof` est plus simple et renvoie les PID d'un programme par son nom exact, idéal en script :

```bash
$ pidof sshd
268911 268846 268844
```

### Que chercher quand je surveille

Surveiller pour quoi faire ? Trois angles d'analyse de la santé et de la sécurité du système.

**Forte consommation de ressources.** Un CPU élevé peut trahir une application emballée, du code inefficace, ou une attaque par déni de service. Une RAM qui grimpe par processus signale une fuite mémoire. `top`/`htop` ou `ps aux --sort=-%cpu | head` montrent vite les coupables.

**Processus bloqués ou non répondants.** Les processus en état `D` (sommeil ininterruptible) ou `Z` (zombie) peuvent s'accumuler et épuiser les ressources. `ps aux | awk '$8=="Z"'` repère les zombies. Un `kill` ou `kill -9` peut aider, mais un processus en `D` ne répond pas aux signaux.

> **Côté sécu : la chasse aux processus malveillants.** Je cherche les processus inconnus, les relations parent-enfant suspectes (un serveur web qui lance un shell, c'est un drapeau rouge), et les programmes exécutés depuis des répertoires temporaires ou non standard (`/tmp`).
> ```bash
> # Exécutables mal placés
> $ ps aux | grep '/tmp\|/dev\|/home'
> # Processus bash
> $ ps aux | grep '[b]ash'
> # Création rapide et répétée de processus
> $ watch 'ps -eo pid,ppid,cmd --sort=start_time | tail'
> ```
> **Processus déguisés :** les attaquants nomment souvent leur malware comme un processus légitime (`kworker`, `sshd`, `cron`) ou avec une faute subtile (`httpd` contre `httdp`). `pstree`, l'inspection de la ligne de commande complète via `ps aux`, ou l'examen des descripteurs ouverts avec `lsof` aident à repérer l'anomalie (par exemple un processus "bénin" avec des sockets réseau inattendues).

### Contrôler les processus

**Envoyer des signaux avec `kill` et `killall`.** Les signaux sont une forme de communication inter-processus (IPC). Ils sont envoyés par le kernel (ex : `SIGSEGV` sur un accès mémoire invalide), par l'utilisateur (`Ctrl+C` envoie `SIGINT`), ou par d'autres processus. À la réception, le programme applique l'action par défaut ou un gestionnaire custom (ex : nettoyer des fichiers avant de quitter).

```bash
# Par défaut, kill envoie SIGTERM (15) : demande de terminaison propre
$ kill 279494

# Cibler par nom : envoie le signal à toutes les instances
$ killall firefox

# Envoyer un signal précis
$ kill -s SIGKILL 279530
```

Les signaux à connaître :

| Signal | Numéro | Rôle |
|---|---|---|
| `SIGTERM` | 15 | demande de terminaison propre (par défaut) |
| `SIGKILL` | 9 | terminaison immédiate forcée, **non ignorable** |
| `SIGINT` | 2 | envoyé par `Ctrl+C` |
| `SIGHUP` | 1 | déconnexion du terminal, souvent réutilisé pour recharger une config |

`kill -l` liste tous les signaux. La nuance importante : `SIGTERM` laisse le processus se nettoyer, `SIGKILL` le coupe net sans lui laisser la main (mais un processus en `D` n'y répond même pas).

**Jobs en arrière-plan et premier plan.** Le `&` lance une commande comme **job** en arrière-plan (non connecté à l'entrée du terminal), ce qui me libère le terminal. `Ctrl+Z` met en pause, `bg` reprend en arrière-plan, `fg %[id]` ramène au premier plan, `jobs` liste les jobs de la session.

**Changer les priorités avec `nice` et `renice`.** L'**ordonnanceur (scheduler)** du kernel décide quel processus tourne sur le CPU et quand. La valeur de **niceness** (`NI`) influence cette décision, de `-20` (priorité maximale) à `19` (minimale), défaut `0`. Plus la valeur est basse, moins le processus est "gentil" (il veut plus de CPU).

```bash
# Baisser la priorité au lancement
$ nice -n 10 sleep 1000 &

# Modifier la priorité d'un processus existant
$ renice -n 5 -p 279887
```

Seul le superutilisateur peut fixer une niceness négative (augmenter la priorité). Utile pour rendre un backup moins agressif aux heures de bureau, ou booster une tâche sensible à la latence.

> **Niceness contre priorité (PR) :** la niceness est un réglage userspace qui *influence* la priorité. Le `PR` vu dans `top` est la priorité réelle utilisée par le scheduler ; il prend en compte la niceness mais aussi d'autres facteurs (politiques temps réel). Les processus temps réel vont de `PR` 0 à 99, les normaux de 100 (la plus haute) à 139.

### Les internes via /proc

"Tout est un fichier" : chaque processus a un répertoire sous `/proc` nommé par son PID, contenant des fichiers d'infos en temps réel. Les essentiels :

| Fichier | Contenu |
|---|---|
| `/proc/[pid]/status` | résumé lisible : nom, état, PID, PPID (parent) |
| `/proc/[pid]/cmdline` | ligne de commande complète, arguments inclus (séparés par des `\0`) |
| `/proc/[pid]/environ` | variables d'environnement au lancement (séparées par des `\0`) |
| `/proc/[pid]/cwd` | lien symbolique vers le répertoire de travail courant |
| `/proc/[pid]/exe` | lien symbolique vers le binaire exécuté |
| `/proc/[pid]/fd/` | descripteurs de fichiers ouverts (chacun est un symlink vers un fichier, socket ou pipe) |

> **Côté sécu, qui exploite quoi :**
> - L'**admin** détecte un processus qui déraille via `/proc/[pid]/stat`, ou voit ce qu'il attend via `/proc/[pid]/fd`.
> - Le **blue team** repère un malware qui se fait passer pour un processus légitime en vérifiant un `/proc/[pid]/exe` suspect, ou enquête sur la persistance via `cmdline`.
> - Le **red team** découvre les processus d'autres utilisateurs et peut **scraper des secrets** dans `/proc/[pid]/environ` (d'où le danger de mettre des mots de passe en variables d'environnement).

> **`/proc` est un pseudo-système de fichiers :** il n'est pas stocké sur le disque, il est généré à la volée par le kernel. Quand je lis un fichier sous `/proc`, je lis en fait une structure de données du kernel présentée sous forme de fichier. Chaque sous-répertoire PID est créé et détruit dynamiquement. `ps`, `top` et `htop` reposent tous sur `/proc` en interne.

### Daemons, zombies et orphelins

La plupart des processus s'inscrivent dans une hiérarchie parent-enfant qui démarre au premier processus userspace : **systemd** (ou `init` sur les anciens systèmes), de **PID 1**, lancé par le kernel au boot. Tous les autres processus en sont des descendants directs ou indirects. Je visualise la hiérarchie avec `ps --forest` ou `pstree`.

Un **daemon** est un processus d'arrière-plan longue durée, non rattaché à une session ou un terminal. Il démarre au boot (ou à la demande via systemd), tourne discrètement, et répond aux évènements système ou réseau. Sa "daemonisation" propre suit un schéma précis :

1. Il se **détache de tout terminal**.
2. Il **crée une nouvelle session et en devient le chef**.
3. Il **ferme stdin/stdout/stderr** (ou les redirige vers `/dev/null`).
4. Il **fork puis le parent quitte** : le daemon est adopté par systemd.

L'exemple type est **sshd**, le daemon OpenSSH qui écoute et gère les connexions SSH entrantes. Les daemons sont le fondement technique de ce qu'on appelle les services (voir partie 3).

Deux cas particuliers :

- **Processus zombie** : un processus terminé qui garde une entrée dans la table des processus parce que son parent n'a pas lu son code de sortie avec `wait()`. Il ne consomme pas de ressources, mais en nombre il encombre. Repérable à l'état `Z`.
- **Processus orphelin** : un processus dont le parent est mort. Il est automatiquement ré-adopté par systemd, qui le gère proprement. Inoffensif, souvent le résultat normal d'une daemonisation.

### Capabilities et limites

Après surveiller, contrôler et inspecter, l'étape suivante est de **contraindre** les processus. Tous ne devraient pas avoir un accès total aux ressources ou aux opérations privilégiées.

**Les capabilities** découpent le modèle "tout ou rien" de root en privilèges discrets. Au lieu de donner root entier, j'assigne une permission précise à un processus. Les capabilities sont stockées dans les métadonnées du fichier :

```bash
$ getcap /usr/bin/ping
/usr/bin/ping cap_net_raw=ep
```

Ici `ping` a `CAP_NET_RAW`, qui autorise les sockets brutes (nécessaire pour envoyer des paquets ICMP sans être root). Les valeurs d'une capability : `p` permitted (le processus peut l'utiliser), `e` effective (il l'utilise), `i` inheritable (transmise à un nouveau programme). On les pose avec `setcap` :

```bash
$ sudo setcap cap_net_bind_service=+ep /usr/local/bin/my_server
```

C'est le kernel qui applique les capabilities : à chaque opération privilégiée, il vérifie les ensembles de capabilities du processus, pas seulement son UID. Quelques classiques (`man 7 capabilities` pour la liste) :

| Capability | Rôle |
|---|---|
| `CAP_NET_BIND_SERVICE` | se lier à un port sous 1024 (serveur web sur le port 80 sans root) |
| `CAP_NET_RAW` | sockets brutes (ICMP pour `ping`) |
| `CAP_SYS_PTRACE` | tracer/inspecter d'autres processus (`gdb`, `strace`) |
| `CAP_DAC_OVERRIDE` | contourner les vérifications de permissions de fichiers |
| `CAP_SETUID` / `CAP_SETGID` | changer l'UID/GID du processus (ex : larguer ses privilèges après démarrage) |
| `CAP_SYS_ADMIN` | la "superpuissance" : monter des FS, modifier des namespaces réseau, etc. |

> **Pourquoi les capabilities plutôt que SUID ?** Pour le **moindre privilège** (juste ce qu'il faut, pas root entier), une meilleure **auditabilité** (moins de binaires full root, donc moins de risque), et un **contrôle granulaire** (écouter sur un port sans pouvoir changer l'horloge système). SUID reste valide dans certains cas, mais les capabilities sont plus sûres et plus transparentes, surtout en environnement multi-utilisateurs.

**Les limites de ressources** empêchent un processus d'écraser le système. `ulimit` est un builtin du shell pour voir/régler ces limites : `-n` descripteurs ouverts, `-u` processus par utilisateur, `-v` mémoire virtuelle, `-t` temps CPU. Les limites sont stockées dans les métadonnées kernel du processus (`task_struct`) et héritées par les enfants via `fork()`.

```bash
$ ulimit -n
1024

# Régler les limites d'un processus en cours (soft 1024, hard 4096)
$ sudo prlimit --pid 278697 --nofile=1024:4096

# Voir les limites d'un processus
$ cat /proc/278697/limits
```

La **soft limit** est modifiable par l'utilisateur, la **hard limit** est imposée par le système. Pour des limites permanentes par utilisateur, j'édite `/etc/security/limits.conf` (nécessite PAM configuré avec `pam_limits.so`) :

```text
julia   hard   nproc   100
julia   soft   nofile  1024
```

---

## 2. Les Exécutables

Tout processus commence par un exécutable. Un **exécutable** est un fichier contenant une série d'instructions que le système peut lancer directement. Deux grandes familles : les binaires compilés en code machine, et les scripts interprétés.

### Qu'est-ce qu'un exécutable

**Les programmes binaires** contiennent du code machine que le processeur interprète directement. Ce sont le produit de la **compilation** d'un code source (C, C++, etc.) vers un format propre à l'OS et à l'architecture matérielle cible. Un binaire compilé pour Linux ne s'exécute pas tel quel sur Windows.

Sous Linux, les binaires utilisent l'en-tête **ELF (Executable and Linkable Format)**, qui identifie le type de fichier et fournit les métadonnées de chargement. La commande `file` lit cet en-tête :

```bash
$ file /usr/bin/ls
/usr/bin/ls: ELF 64-bit LSB pie executable, ARM aarch64, version 1 (SYSV), dynamically linked, interpreter /lib/ld-linux-aarch64.so.1, ..., stripped
```

La chaîne de création : un **compilateur** traduit le source en code machine, puis un **linker (éditeur de liens)** combine mon code et celui des bibliothèques en un binaire unique.

> **Les bibliothèques (libraries).** Une bibliothèque est du code précompilé réutilisable (afficher un message, racine carrée, etc.). Sous Linux ce sont aussi des fichiers ELF, mais non exécutables directement : elles servent à d'autres programmes. Nommées `libnom.so`, elles sont soit :
> - **statiques** : leur code est inclus dans le binaire, qui tourne alors sans dépendre des bibliothèques du système (mais il est plus gros) ;
> - **dynamiques (partagées)** : le linker n'ajoute qu'une métadonnée disant quelles bibliothèques charger au runtime. Au lancement, le binaire les cherche sur le système.
>
> Emplacements usuels : `/lib` et `/lib64` (bibliothèques système essentielles), `/usr/lib` (logiciels installés), `/usr/local/lib` (compilations locales). Je liste les dépendances d'un binaire avec `ldd`.

**Les scripts interprétés** sont des fichiers texte écrits en Bash, Python, Perl, etc. Ils ne sont pas exécutés par le CPU directement mais lus par un **interpréteur**, spécifié soit par le shebang `#!` en tête du script, soit en ligne de commande. Un script doit avoir la permission d'exécution pour que l'OS le traite comme un programme :

```bash
# Nécessite un shebang #! en tête
$ ./my_backup.sh
# Pas besoin de shebang : l'interpréteur est explicite
$ python3 myscript.py
```

L'interpréteur traduit et exécute ligne par ligne au runtime, ce qui rend les scripts généralement plus lents que les binaires compilés.

### Découverte de l'exécutable et environnement

Quand je tape `touch file.txt`, comment le système trouve-t-il le bon exécutable ? Le shell parcourt la variable **`PATH`**, une liste de répertoires séparés par `:`, dans l'ordre, jusqu'à trouver `/bin/touch` :

```bash
$ echo $PATH
/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin

# Savoir quel exécutable est utilisé pour une commande
$ which touch

# Prioriser un répertoire custom
$ export PATH="/tmp:$PATH"
```

> **Côté sécu : le PATH hijacking.** Si un attaquant réécrit mon `PATH` et place un faux `ls` malveillant dans `/tmp`, c'est sa version qui s'exécute quand je tape `ls`. Mais `PATH` n'est pas la seule variable détournable au lancement :
> - **`LD_LIBRARY_PATH`** : répertoires de recherche des bibliothèques partagées (le `PATH` des `.so`). Détournable pour charger des bibliothèques custom.
> - **`LD_PRELOAD`** : précise une ou plusieurs bibliothèques à charger **avant toutes les autres**. Les fonctions préchargées écrasent celles des autres bibliothèques (je peux redéfinir `printf` par exemple). Outil puissant pour le debug, le test, ou l'injection de code malveillant.
> - **`PYTHONPATH`** : répertoires de modules Python, détournable comme `PATH` pour remplacer un module standard par un module custom (vu dans le wiki précédent avec l'exploit `SETENV`).
>
> Ces trois variables sont le cœur d'une famille entière de techniques d'élévation de privilèges et de persistance. Les surveiller fait partie du durcissement.

### Analyse de binaires

Savoir quel exécutable tourne est un début ; comprendre son comportement, vérifier sa légitimité ou enquêter sur une compromission demande d'inspecter ses internes. Pas de reverse engineering complet ici (discipline à part entière), mais des commandes qui extraient des indices sans lire le code machine.

**`file` : identifier.** Il identifie le type d'un fichier par son **contenu**, pas son extension (qui compte peu sous Linux). Premier réflexe de triage :

```bash
$ file /usr/bin/gettext.sh
/usr/bin/gettext.sh: POSIX shell script, ASCII text executable
```

**`ldd` : lister les dépendances partagées.** Il montre les `.so` requis et d'où ils sont chargés :

```bash
$ ldd /usr/bin/ping
	libcap.so.2 => /lib/aarch64-linux-gnu/libcap.so.2
	libc.so.6 => /lib/aarch64-linux-gnu/libc.so.6
	...
```

Si un binaire système comme `/bin/ls` est soudain lié à un chemin non standard (ex : `/tmp/libc.so.6`), c'est un drapeau rouge majeur : binaire trafiqué ou forcé à utiliser des bibliothèques malveillantes via `LD_LIBRARY_PATH`.

> **Attention, ne jamais lancer `ldd` sur un binaire non fiable.** `man ldd` le dit explicitement. `ldd` fonctionne en lançant le binaire dans un environnement spécial (`LD_TRACE_LOADED_OBJECTS=1`) qui demande au linker d'afficher les dépendances au lieu d'exécuter. Mais ça invoque quand même le loader, qui peut exécuter des **fonctions constructeur malveillantes** embarquées dans un binaire compromis. Alternative sûre : `objdump -p <bin> | grep NEEDED` ou `readelf -d <bin>`, qui lisent l'ELF sans rien exécuter.

**`strings` : chercher du texte.** Il extrait les chaînes lisibles (ASCII/UTF-8) d'un binaire. Très utile en triage : chemins en dur, messages d'erreur, numéros de version, URLs suspectes, voire identifiants embarqués.

```bash
$ strings /usr/bin/ls
# Par défaut, séquences de 4+ caractères imprimables ; ajustable avec -n
```

Limite : il ne voit que le texte en clair, donc rien de chiffré ou obfusqué.

**`strace` et `ltrace` : tracer l'exécution.** `strace` surveille les **syscalls** d'un processus (ouvrir des fichiers, lire des sockets, lancer d'autres processus). `strace ls` montre chaque interaction avec le kernel, à commencer par le `execve` qui charge le binaire. `ltrace` est l'équivalent pour les **appels de fonctions de bibliothèque** (ex : `printf()`, `strcpy()` avec leurs arguments). Sur un processus existant : `strace -p [PID]` (root, ou son propre enfant). Ce qu'ils révèlent :

- le processus accède-t-il à des fichiers sensibles comme `/etc/passwd` ?
- ouvre-t-il des connexions externes inattendues (`socket`, `send`, `recv`) ?
- lance-t-il des enfants suspects via `fork`/`execve` ?
- appelle-t-il `setuid` ou `chmod` ?

### Gestion de paquets avec apt

La plupart des logiciels s'installent via des **paquets**. Selon la distro le gestionnaire diffère (`dnf` sur RHEL, `pacman` sur Arch), mais les dérivés Debian comme Ubuntu utilisent **APT (Advanced Package Tool)**, qui télécharge, installe, met à jour et supprime en gérant les dépendances.

```bash
$ sudo apt install binutils      # installer
$ sudo apt update                # rafraîchir les métadonnées des dépôts
$ sudo apt upgrade               # mettre à jour les paquets installés
$ apt list --installed           # lister l'installé
$ apt search wireshark           # chercher
$ apt show wireshark             # infos sur un paquet
$ apt-cache policy binutils      # origine d'un paquet
```

APT tire ses paquets des dépôts définis dans `/etc/apt/sources.list` (déprécié sur Ubuntu récent) et dans `/etc/apt/sources.list.d/`. Un fichier source précise le type (`deb`), l'URL, la version de distribution (`noble`), les catégories (`main`, `restricted`, etc.) et surtout le champ **`Signed-By`** qui pointe vers la clé GPG de vérification.

> **Côté sécu : assurer l'authenticité des paquets.** Si une source est compromise, installer un logiciel peut injecter silencieusement une backdoor. APT a plusieurs garde-fous :
> - **Vérification de signature GPG** : chaque dépôt fournit un fichier `Release` (hashes des listes de paquets) et un `Release.gpg` (signature numérique). APT vérifie ces signatures contre les clés publiques de confiance du système. Ça protège contre l'altération des métadonnées et les miroirs malveillants. **Je n'ignore jamais un avertissement de paquet non authentifié.**
> - **Validation par checksum** : les fichiers `Release` et `Packages` incluent des SHA256 pour chaque paquet. APT vérifie ces hashes contre l'altération en transit. `debsums` compare les checksums des fichiers installés aux originaux.
> - **Confiance des dépôts** : seuls les dépôts listés dans `sources.list` et `sources.list.d/` sont utilisés. J'évite les dépôts non officiels et j'audite régulièrement ces fichiers.
>
> Ces mesures ne protègent pas contre la compromission du dépôt amont d'un paquet (cas de la backdoor XZ Utils), mais elles bloquent une large gamme d'attaques MITM et de distribution compromise.

---

## 3. Services et Planification

Une catégorie spéciale de processus : les **services**. Tous les services sont des processus, mais l'inverse est faux. Ils contrôlent des fonctions clés du démarrage à l'extinction, offrent aux attaquants un chemin discret vers la **persistance**, et deviennent souvent des points de défaillance ou d'escalade quand ils sont mal configurés. La phrase à retenir : un service nommé `update-checker.service` qui démarre depuis `/tmp/clean.sh` doit me faire bondir.

### Qu'est-ce qu'un service

Contrairement à un programme classique que j'ouvre et ferme, un service est un processus longue durée géré par le système, qui démarre au boot et tourne en arrière-plan (accès réseau, hébergement web, monitoring). Un service est **plus qu'un daemon** : c'est un daemon **officiellement géré par l'init system** (systemd), ce qui ajoute la définition de comment et quand il démarre, la surveillance et le redémarrage en cas de crash, des contrôles de sécurité (permissions limitées), et l'intégration aux logs.

**L'init system : systemd.** Premier processus userspace (PID 1), il bootstrappe le système et gère tous les autres processus. D'autres init systems existent (SysVinit avec ses scripts dans `/etc/init.d/`, OpenRC sur Alpine et Gentoo), mais systemd domine. Chaque ressource gérée par systemd est une **unité (unit)**, définie par un fichier de config (`.service` pour un service) dans `/lib/systemd/system`. Exemple `cups.service` :

```ini
[Unit]
Description=CUPS Scheduler
After=network.target nss-user-lookup.target nslcd.service
Requires=cups.socket

[Service]
ExecStart=/usr/sbin/cupsd -l
Type=notify
Restart=on-failure

[Install]
WantedBy=printer.target multi-user.target
```

Les trois sections : **`[Unit]`** porte les infos de base (`Description`, ordre de démarrage avec `Before`/`After`, dépendances avec `Requires`). **`[Service]`** définit le service (`ExecStart` la commande lancée, `Type` le mode de démarrage, `Restart` le comportement après arrêt). **`[Install]`** sert à `enable`/`disable` (`WantedBy` indique le service qui déclenchera celui-ci au démarrage).

### Gérer les services avec systemctl

**`systemctl`** est la commande pour piloter systemd :

```bash
# Services en cours
$ systemctl --type=service --state=running

$ systemctl stop cups            # arrêter
$ sudo systemctl start cups      # démarrer
$ systemctl status cups          # état détaillé
$ systemctl restart <service>    # redémarrer
$ systemctl reload <service>     # recharger la config sans redémarrer (si ExecReload défini)
$ systemctl daemon-reload        # relire tous les fichiers d'unité
$ systemctl enable / disable     # démarrer au boot ou non
$ systemctl list-unit-files --type=service   # voir activés/désactivés
```

> **sudo contre polkit.** Si je lance `systemctl stop cups` sans `sudo`, j'obtiens un prompt d'authentification **polkit** (ex-PolicyKit), un service qui contrôle les permissions des actions privilégiées. systemd voit que l'action requiert des privilèges et appelle polkit, qui vérifie que `jedha` a le droit. Avec `sudo`, polkit n'intervient pas.

> **Côté sécu : services et persistance.** Si un attaquant dépose un fichier d'unité malveillant dans `/etc/systemd/system/` ou `~/.config/systemd/user/`, il peut le configurer pour lancer son malware au boot ou sur timer. Une config sudo laxiste (autoriser `systemctl edit`) permet aussi de remplacer `ExecStart` par une commande malveillante. Une fois `systemctl enable` passé, le service redémarre tout seul : persistance sans dépendre des crontabs ou scripts de démarrage. Désactiver les services inutiles réduit la surface d'attaque (sur un serveur web, pas besoin de `cups`).

L'ancienne commande `service` (`sudo service cups restart`) existe encore, souvent comme simple wrapper de `systemctl`.

### Logs des services

`systemctl status` donne un résumé (actif/inactif/failed, dernières lignes de log, code d'erreur). Mais systemd fournit un système de log dédié, **journald**, qui stocke les logs dans un format binaire structuré (kernel, services, applications, messages de boot précoce), consulté avec **`journalctl`** :

```bash
$ journalctl -u cups                          # logs d'un service
$ journalctl -u cups --since "10 minutes ago" # logs récents
$ systemctl --failed                          # tous les services en échec
$ systemctl cat cups                          # inspecter le fichier d'unité
```

Si rien n'aide, `sudo dmesg | tail` affiche le **ring buffer du kernel** (détection matérielle, erreurs bas niveau, segfaults, problèmes de permissions), souvent invisibles dans les logs de service classiques.

> **Le service rsyslog.** Il collecte et stocke les messages de log de tout le système, et écrit par défaut dans `/var/log/` : `syslog`, `auth.log` (authentification, un de mes fichiers de chasse), `messages`. Souvent, journald gère les logs récents pendant que rsyslog assure le stockage long terme en fichiers.

### Services activés par socket

Certains services ne démarrent que **quand on en a besoin**. systemd écoute sur un socket (réseau ou IPC local) et lance automatiquement le service à la première connexion. Une unité `.socket` définit le socket d'écoute, une unité `.service` le service à lancer.

> **Rappel : c'est quoi un socket ?** Un point de terminaison de communication entre deux programmes, sur la même machine (sockets locaux) ou à travers un réseau. Deux types courants : les **sockets réseau** (définis par un protocole comme TCP/UDP, une IP et un port) et les **sockets de domaine UNIX** (communication locale sans réseau, ex : `/var/run/docker.sock`).

```bash
$ systemctl list-sockets        # sockets actifs
$ systemctl status cups.socket  # état du socket d'un service
```

### Durcir et sécuriser les services

Les services sont souvent la première porte d'entrée : toujours en cours et souvent accessibles par le réseau. Quelques leviers de durcissement dans les fichiers d'unité.

**Tourner en utilisateur non-root.** Beaucoup de services tournent en root par défaut. Pour limiter l'impact d'une compromission, je leur dédie un utilisateur non privilégié :

```ini
[Service]
User=serviced
Group=serviced
```

Bonne pratique : un utilisateur et un groupe spécifiques par service, avec le minimum de permissions.

**Restreindre les capabilities.** `CapabilityBoundingSet=` limite les capabilities que le processus peut obtenir, `AmbientCapabilities=` en accorde au démarrage. Je préfère partir d'un service non privilégié et n'accorder que le nécessaire, plutôt que de limiter un processus privilégié :

```ini
CapabilityBoundingSet=CAP_SETGID CAP_SETUID
```

`NoNewPrivileges=yes` empêche le service et ses enfants de gagner de nouveaux privilèges.

**Isoler le système de fichiers.** `ProtectSystem=full` (ou `strict`) remonte `/usr` ou `/etc` en lecture seule pour le service. `ProtectHome=read-only` (ou `yes`) restreint l'accès aux répertoires personnels. `ReadOnlyDirectories=`, `InaccessibleDirectories=`, `TemporaryFileSystem=` affinent les accès.

**Analyser avec `systemd-analyze security`.** Il calcule un "niveau d'exposition" de 0.0 à 10.0 par service. Attention : le score se base sur les fonctionnalités de sécurité **utilisées par systemd**. `UNSAFE` veut juste dire "peu de ces options activées", pas que le service est dangereux en soi. À moi de juger si le contexte justifie un durcissement, ce qui est surtout pertinent sur les services custom (plus susceptibles de contenir des erreurs). `systemd-analyze blame` et `critical-chain` aident côté performance de boot.

### Planifier des tâches : cron et timers

**Cron** est l'outil historique d'automatisation. Le daemon `crond` tourne en continu, se réveille chaque minute et vérifie si une tâche planifiée doit s'exécuter, en lisant les **crontab** (fichiers texte listant tâches et horaires). Chaque utilisateur a sa crontab ; les tâches système vont dans `/etc/cron.d/`, `/etc/cron.daily/`, etc. Une entrée suit la structure :

```text
minute heure jour mois jour_semaine commande
```

Chaque champ accepte une valeur numérique ou un symbole : `*` toute valeur, `-` une plage, `/` un pas. Exemple : `0 * * * *` tourne chaque heure pile ; `*/5 3-6 * * 0,6` tourne tous les samedis et dimanches, entre 3h et 6h, toutes les 5 minutes.

```bash
$ crontab -l        # voir ma crontab
$ crontab -e        # éditer / créer un cron job
$ cat /etc/crontab  # crontab système
```

> **Côté sécu :** cron est un classique de la persistance. Un attaquant qui peut écrire dans une crontab (la sienne, ou `/etc/cron.d/` s'il est privilégié) se garantit un réexécution régulière de sa charge. J'audite les crontabs utilisateur et système lors d'une investigation.

**Les timers systemd** sont l'alternative moderne. Au lieu de mettre la commande dans la planification, je crée une unité `.timer` qui déclenche une unité `.service`. Cette séparation améliore la flexibilité, le logging et la gestion d'erreurs. Exemple de backup, `backup.service` :

```ini
[Unit]
Description=Run daily backup

[Service]
ExecStart=/usr/local/bin/backup.sh
```

Puis `backup.timer` :

```ini
[Unit]
Description=Daily backup timer

[Timer]
OnCalendar=daily
Persistent=true

[Install]
WantedBy=timers.target
```

`OnCalendar` fixe le déclenchement (`daily` = chaque jour à minuit, ou un format précis comme `OnCalendar=Mon *-*-* 06:00:00` pour chaque lundi à 6h). `Persistent=true` lance la tâche immédiatement si la machine était éteinte à l'heure prévue. Je liste tous les timers avec `systemctl list-timers --all`, et je sécurise les services associés avec les directives vues plus haut (`NoNewPrivileges=yes`, etc.).

---

## 4. Ressources

**Les Processus Linux**
- The Essential Guide to Understanding Linux Process Status (Rahul)
- Understanding Priority Levels in Linux (Jose Agustin Barrachina)
- Chapter 4: Processes (David A. Rusling)

**Les Exécutables**
- The 101 of ELF files on Linux (Michael Boelen) : https://linux-audit.com/elf-binaries-on-linux-understanding-and-analysis/
- What is the LD_PRELOAD Trick? (Baeldung) : https://www.baeldung.com/linux/ld_preload-trick-what-is
- Manage Shared Libraries (borosan) : https://borosan.gitbook.io/lpic1-exam-guide/1023-manage-shared-libraries
- Attacks against GPG signed APT repositories (packagecloud) : https://blog.packagecloud.io/attacks-against-gpg-signed-apt-repositories/
- Poster ELF101 : https://github.com/corkami/pics/blob/master/binary/elf101/elf101-64.pdf

**Services et Planification**
- Optimizing a systemd service for security (Bernhard Cygan) : https://www.opensourcerers.org/2022/04/25/optimizing-a-systemd-service-for-security/
- systemd service sandboxing and security hardening 101 (Daniel Aleksandersen) : https://www.ctrl.blog/entry/systemd-service-hardening.html
- Systemd Hardening (Peter Gerber) : https://docs.arbitrary.ch/security/systemd.html
- Using systemd features to secure services (Red Hat) : https://www.redhat.com/en/blog/systemd-secure-services

---

> Fiche de révision personnelle, module Linux System Security, jour 2 (Cybersécurité Fullstack, Jedha). Les sections "Côté sécu" relient chaque notion à son enjeu offensif et défensif. À lire après le *Wiki Linux Foundations*.
