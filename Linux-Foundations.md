# Wiki Linux Foundations - Cybersécurité Fullstack (Jedha)

> Module : **Linux System Security**
> Auteur : mes notes de formation, réécrites pour aller vite à l'essentiel.
> Objectif : maîtriser les fondations de Linux et comprendre, pour chaque brique, comment elle peut être attaquée et défendue.

Je rassemble ici les quatre premiers cours du module dans une seule page de référence : le système Linux, Bash et le scripting, les utilisateurs et permissions, puis l'exploitation et la reconnaissance. J'écris à la première personne parce que c'est ma fiche de révision : je veux pouvoir relire vite, retrouver une commande, et surtout comprendre le mécanisme sous-jacent plutôt que de réciter par cœur.

Le fil rouge du module tient en quatre concepts qui reviennent en permanence : les **permissions** (qui a le droit de faire quoi), les **processus** (qui exécute quoi), le **stockage et les fichiers** (où vit la donnée), et le **kernel** (le chef d'orchestre). Si je garde ces quatre piliers en tête, tout le reste s'articule autour.

---

## Sommaire

1. [Le Système Linux](#1-le-système-linux)
   - [Unix, GNU et Linux : qui est qui](#unix-gnu-et-linux--qui-est-qui)
   - [De quoi Linux est composé](#de-quoi-linux-est-composé)
   - [Userspace contre Kernel space](#userspace-contre-kernel-space)
   - [Ce qui se passe vraiment avec `touch file.txt`](#ce-qui-se-passe-vraiment-avec-touch-filetxt)
   - [Tout est un fichier](#tout-est-un-fichier)
2. [Bash et Scripting](#2-bash-et-scripting)
   - [Redirections entrée/sortie](#redirections-entréesortie)
   - [Expressions régulières pour `grep` et `sed`](#expressions-régulières-pour-grep-et-sed)
   - [Archiver et compresser](#archiver-et-compresser)
   - [Liens durs et liens symboliques](#liens-durs-et-liens-symboliques)
   - [Documentation système et lecture de fichiers](#documentation-système-et-lecture-de-fichiers)
   - [Variables d'environnement](#variables-denvironnement)
   - [Scripting Bash](#scripting-bash)
3. [Utilisateurs et Permissions](#3-utilisateurs-et-permissions)
   - [Utilisateurs et groupes](#utilisateurs-et-groupes)
   - [Le groupe sudo et le fichier sudoers](#le-groupe-sudo-et-le-fichier-sudoers)
   - [Authentification et PAM](#authentification-et-pam)
   - [Propriétaires et permissions de fichiers](#propriétaires-et-permissions-de-fichiers)
   - [SUID, SGID et sticky bit](#suid-sgid-et-sticky-bit)
   - [ACLs : permissions fines](#acls--permissions-fines)
   - [Ce que les permissions de fichiers ne couvrent pas](#ce-que-les-permissions-de-fichiers-ne-couvrent-pas)
4. [Exploitation et Reconnaissance](#4-exploitation-et-reconnaissance)
   - [Logique de l'exploitation Linux](#logique-de-lexploitation-linux)
   - [Énumération et reconnaissance](#énumération-et-reconnaissance)
   - [Abuser des groupes sudo et admin](#abuser-des-groupes-sudo-et-admin)
   - [Abuser des binaires SUID](#abuser-des-binaires-suid)
   - [Les fichiers intéressants](#les-fichiers-intéressants)
   - [Les scanners de privilege escalation](#les-scanners-de-privilege-escalation)
5. [Ressources](#5-ressources)

---

## 1. Le Système Linux

Linux est un système d'exploitation open source créé en 1991 par Linus Torvalds. Au sens strict, "Linux" désigne uniquement le **kernel** (le noyau), c'est-à-dire le composant central qui gère le matériel : CPU, mémoire, périphériques. Tout seul, ce noyau offre un environnement minimal et peu utilisable au quotidien.

Dans la pratique, je n'utilise jamais le kernel nu : j'utilise une **distribution** (souvent abrégée "distro"). Une distribution est une version packagée de Linux qui regroupe le kernel, un gestionnaire de paquets, et des logiciels additionnels (environnement de bureau, navigateur, etc.). Quelques distros que je dois connaître :

| Distribution | Base | Usage typique |
|---|---|---|
| **Debian** | Une des plus anciennes | Stabilité, attachement fort au logiciel libre |
| **Ubuntu** | Dérivée de Debian | Grand public, interface accessible, grosse communauté |
| **Kali Linux** | Dérivée de Debian | Pentest, hacking éthique, forensic |
| **Alpine Linux** | Proche du Linux brut | Conteneurs (image très légère et efficace) |

La force de Linux, c'est sa polyvalence : je le retrouve aussi bien sur un PC que sur un serveur web, un routeur, une smart TV, un téléphone (Android repose sur le kernel Linux), ou un supercalculateur. C'est exactement pour ça qu'un bon niveau Linux est non négociable en cyber : la majorité des machines que je vais devoir sécuriser tournent dessus.

### Unix, GNU et Linux : qui est qui

On dit que Linux est "Unix-like", et on le voit parfois écrit GNU/Linux. Petit point d'histoire pour clarifier :

- **Unix** (1969) est le système d'exploitation fondateur, écrit en C, ce qui le rendait facilement portable. C'est un système propriétaire, aujourd'hui largement remplacé par Linux, mais encore présent par héritage (par exemple Oracle Solaris).
- **Le projet GNU** (1983, Richard Stallman) visait à créer un système libre de type Unix. Il a produit des outils critiques comme le compilateur GCC et le shell Bash, mais il lui manquait le composant bas niveau : le noyau.
- **Le kernel Linux** est venu combler ce trou. Ce que j'appelle "Linux" est donc en réalité la combinaison des outils GNU et du noyau Linux, d'où l'appellation **GNU/Linux**.

### De quoi Linux est composé

Du plus bas niveau jusqu'à l'interface graphique, voici les couches d'un système Linux :

- **Bootloader** : le premier logiciel qui s'exécute au démarrage. Son rôle est de charger et lancer le kernel. Le plus connu est GRUB.
- **Kernel** : le cœur du système. Il gère les ressources matérielles et assure la gestion des processus, de la mémoire, les pilotes de périphériques, les opérations sur le système de fichiers et le réseau.
- **Init system** : le premier processus lancé par le kernel et le dernier à s'arrêter. Il gère tous les autres processus. Les systèmes modernes utilisent **systemd**.
- **Daemons** : des processus d'arrière-plan qui rendent un service précis (gérer le réseau, journaliser les évènements système, etc.).
- **Serveur graphique** : il gère et affiche les éléments graphiques à l'écran. Exemple classique : le X Window System (ou simplement "X").
- **Environnement de bureau** : il s'appuie sur le serveur graphique pour fournir une interface complète (bureau, barre des tâches, icônes, gestionnaire de fenêtres). Exemples : GNOME, KDE, XFCE.
- **Applications** : les logiciels finaux (éditeurs de texte, navigateurs, lecteurs vidéo).

### Userspace contre Kernel space

C'est une distinction capitale. Tout ce qui se trouve "au-dessus" du kernel (environnement de bureau, applications) constitue le **userspace** (ou userland). Une application en userspace **ne peut pas** toucher directement au matériel ni faire d'opération privilégiée. Pour ça, elle doit demander au kernel via des **appels système** (syscalls).

Cette séparation a trois bénéfices que je dois savoir réexpliquer :

1. **Stabilité** : si une appli en userspace plante, elle n'entraîne pas tout le système avec elle.
2. **Sécurité** : les processus userspace ont des permissions restreintes, ce qui empêche un logiciel malveillant d'accéder directement au matériel ou aux ressources critiques.
3. **Flexibilité** : je peux lancer des applications variées sans qu'elles interfèrent entre elles ou avec le système.

Pour administrer et sécuriser une machine, je n'ai pas besoin de connaître les entrailles du kernel (allocation mémoire fine, ordonnancement des threads). Ce qui compte, c'est de comprendre **comment le userland dialogue avec le kernel**. Beaucoup d'outils que j'utilise en userland (comme `ps`) ne font que lire des infos peuplées par le kernel.

### Ce qui se passe vraiment avec `touch file.txt`

Cet exemple est le meilleur résumé du fonctionnement de Linux. Je tape `touch file.txt` dans un shell, et voici la chaîne (simplifiée) :

1. Le shell cherche le binaire `touch` en parcourant la variable d'environnement `$PATH`. Il trouve par exemple `/usr/bin/touch`.
2. Le shell utilise le syscall `fork()` pour demander au kernel de créer un processus enfant.
3. Le kernel vérifie que l'utilisateur courant a bien les permissions de **lecture** et **d'exécution** sur ce binaire.
4. Si c'est bon, le kernel crée le processus (avec toute la gestion mémoire que ça implique).
5. Le processus `touch` tourne maintenant en userspace. Il vérifie si `file.txt` existe et, sinon, utilise le syscall `open()` pour le créer.
6. Le kernel résout le chemin de `file.txt` à partir du répertoire courant, puis utilise le **Virtual Filesystem Switch (VFS)** pour choisir le bon pilote de système de fichiers.
7. Si tout se passe bien, le kernel renvoie un **descripteur de fichier** pointant vers `file.txt`.
8. Le processus `touch` se termine et je reviens dans le shell.

> **Précision technique :** `fork()` ne crée en fait qu'un enfant "vide", c'est le syscall `execve()` qui charge réellement le binaire `touch` dans ce processus. Le combo `fork()` + `execve()` est le mécanisme universel de lancement de programme sous Linux.

Ce que cet exemple m'apprend, et qui guide tout le module :

- **Les permissions** reviennent plusieurs fois. Décider qui a le droit de faire quoi, idéalement selon le principe du moindre privilège, est l'étape la plus importante pour sécuriser une infra.
- **Les processus** sont partout : ils portent les tâches du système. Je dois comprendre leur comportement, leurs types (les daemons par exemple), et comment un attaquant peut cacher un processus malveillant ou abuser d'un service pour la persistance.
- **Le stockage et les systèmes de fichiers** sont centraux : ils déterminent comment la donnée est stockée, consultée et sécurisée. C'est une pierre angulaire de l'investigation lors d'un incident.
- **Le kernel** est au centre de tout. Le module se concentre sur la façon dont le userland interagit avec lui, et sur les politiques qui renforcent sa sécurité.

### Tout est un fichier

C'est un principe fondateur hérité d'Unix : **tout est un fichier**. Les fichiers réguliers et les répertoires bien sûr, mais aussi les périphériques, les processus et les sockets sont représentés comme des fichiers dans le système. Cette abstraction unifie l'accès : j'ouvre, je lis, j'écris, je ferme, quel que soit l'objet derrière.

Quelques exemples concrets :

- Le dossier `/proc` contient un répertoire par processus en cours, avec des fichiers comme `status` (métadonnées du processus) ou `exe` (lien vers le binaire du processus).
- `/dev/` contient les fichiers de périphériques matériels, comme `/dev/sda` pour un disque de stockage.
- Les sockets réseau sont aussi traités comme des fichiers, généralement dans `/run`.

Conséquence pratique : lire un périphérique ressemble à lire un fichier texte, et des outils comme `cat` ou `grep` fonctionnent sur des périphériques ou des processus.

**Démo que je peux refaire en lab** (Ubuntu, identifiants `jedha` / `jedha`). J'ouvre un terminal et je tape :

```bash
$ tty
/dev/pts/0
```

Ça m'indique le pseudo-terminal que j'utilise (un terminal virtuel qui émule un terminal physique). Si j'ouvre une seconde fenêtre et que je tape `tty`, j'obtiens un numéro différent, par exemple `/dev/pts/1`. Depuis cette seconde fenêtre, je tape :

```bash
$ echo "hello" > /dev/pts/0
```

Et "hello" apparaît dans le premier terminal. J'écris dans un terminal comme dans un fichier : c'est ça, "tout est un fichier".

> **Côté sécu :** ce principe est une arme à double tranchant. Si tout est fichier, alors les permissions de fichiers deviennent un levier de contrôle d'accès énorme, mais aussi une surface d'attaque. Un `/dev/`, un `/proc/<pid>/mem` ou un socket mal protégé peut laisser fuiter ou injecter de la donnée. Lors d'une investigation, c'est aussi `/proc` que je vais fouiller pour retrouver le binaire d'un processus suspect même si l'attaquant a supprimé le fichier sur le disque.

---

## 2. Bash et Scripting

Bash est mon interface principale avec Linux. Cette partie n'est pas un cours de zéro : c'est un cran au-dessus des bases, avec les redirections avancées, les regex, la compression, les liens, et le scripting propre.

### Redirections entrée/sortie

Je connais déjà `>` (rediriger la sortie standard vers un fichier, en écrasant) et `|` (envoyer la sortie d'une commande dans l'entrée d'une autre). Voici les redirections que je dois ajouter à ma boîte à outils.

**`2>` rediriger la sortie d'erreur (stderr).** En Linux, un processus a trois flux : l'entrée standard (stdin, descripteur 0), la sortie standard (stdout, 1) et la sortie d'erreur (stderr, 2). `2>` et `2>>` redirigent ou ajoutent les messages d'erreur dans un fichier :

```bash
$ ls nonexistentfile 2> error.log
```

> **Côté sécu :** cette redirection est très utilisée par les attaquants pour rester discrets :
> ```bash
> $ ./exploit.sh 2>/dev/null
> ```
> En envoyant stderr vers `/dev/null` (le "trou noir" du système), on fait taire tous les warnings et erreurs qui pourraient alerter un défenseur ou un système de log. Quand j'analyse un script suspect, un `2>/dev/null` est un signal : quelqu'un cherche à étouffer le bruit.

**`&>` rediriger stdout ET stderr ensemble :**

```bash
$ ./script.sh &> output.log
```

C'est l'équivalent de :

```bash
$ ./script.sh > output.log 2>&1
```

Ici stdout part dans `output.log`, et `2>&1` dit "envoie stderr là où va déjà stdout". L'ordre compte : la redirection de stdout doit venir avant le `2>&1`.

**Rediriger l'entrée.** Trois variantes selon ce que je veux injecter :

```bash
# Un fichier en entrée
$ sort < names.txt

# Un bloc de lignes (here-document), délimité par un mot au choix (ici EOF)
$ sort <<EOF
Nimona
Alice
John
Bob
EOF

# Une seule chaîne (here-string)
$ grep waldo <<< "Where is waldo in this sentence?"
```

Le here-document est pratique pour générer un fichier à la volée :

```bash
$ cat > haiku.txt <<EOF
I write, erase, rewrite
Erase again, and then
A poppy blooms.
EOF
```

La sortie de `cat` part dans `haiku.txt`, et le texte entre les deux `EOF` sert d'entrée à `cat`. En résumé : `<` pour un fichier, `<<` pour un bloc de lignes, `<<<` pour une chaîne unique.

### Expressions régulières pour `grep` et `sed`

Les regex sont des motifs qui décrivent des combinaisons de caractères. Je n'ai pas besoin de tout connaître, mais ces bases sont indispensables :

| Symbole | Signification |
|---|---|
| `.` | n'importe quel caractère unique |
| `*` | zéro ou plus du caractère précédent |
| `^` | début de ligne |
| `$` | fin de ligne |
| `[abc]` | un seul caractère parmi a, b ou c |
| `[^abc]` | tout caractère sauf a, b ou c |

En combinant, je construis des motifs complexes. Par exemple `^[A-Z][a-z]*$` cible toute ligne contenant uniquement une majuscule suivie de minuscules (typiquement un prénom ou un nom).

> **Piège classique à ne jamais confondre : `*` en Bash contre `*` en regex.**
> ```bash
> $ grep 'http' *
> $ grep 'http.*pdf' log.txt
> ```
> Dans la première commande, `*` est un **wildcard Bash** : le shell le remplace par tous les noms de fichiers du dossier courant. La commande cherche donc "http" dans tous les fichiers.
> Dans la seconde, `*` est dans une **regex** (protégée par les quotes) et signifie "zéro ou plus du caractère précédent". La commande cible toute URL commençant par "http" et finissant par "pdf". Même symbole, deux mondes sans rapport.

Exemple avec `sed` pour supprimer toutes les lignes commençant par un dièse (par exemple les commentaires d'un script Python) :

```bash
$ sed '/^#/d' script.py
```

### Archiver et compresser

Deux opérations distinctes que je confonds souvent au début : **archiver** (regrouper plusieurs fichiers en un seul) et **compresser** (réduire la taille). `tar` archive sans compresser, `gzip`/`bzip2` compressent.

```bash
# Créer une archive (sans compression)
$ tar -cvf archive.tar file1.txt file2.txt

# Extraire une archive
$ tar -xvf archive.tar

# Compresser avec gzip (algorithme Deflate) : remplace archive.tar par archive.tar.gz
$ gzip archive.tar
$ gzip -d archive.tar.gz   # décompresser

# bzip2 : compression plus efficace mais plus lente
$ bzip2 archive.tar
$ bunzip2 archive.tar.bz2  # décompresser
```

En pratique, je décompresse et j'extrais en une seule commande grâce aux options combinées de `tar` :

```bash
$ tar -xvzf archive.tar.gz
```

Mémo des flags `tar` : `c` = create, `x` = extract, `v` = verbose, `f` = file (nom de l'archive), `z` = gzip.

### Liens durs et liens symboliques

Les liens me permettent de référencer un fichier à plusieurs endroits sans dupliquer son contenu. La distinction est importante et tombe souvent :

- **Lien dur (hard link)** : un autre nom pour le **même contenu de données** sur le disque. Supprimer le fichier original ne supprime pas la donnée tant qu'un lien dur existe.
- **Lien symbolique (symlink)** : un pointeur vers un **chemin**. Si la cible est supprimée, le symlink est cassé.

```bash
# Lien dur
$ ln report.txt report_copy.txt

# Lien symbolique
$ ln -s /var/log/syslog latest-log
```

Les liens durs sont utiles pour accéder à un même fichier via plusieurs organisations (par exemple trier des photos par date et par lieu sans savoir laquelle est "l'originale"). Les symlinks servent typiquement aux bibliothèques partagées :

```text
lrwxrwxrwx. 1 root root 16 Dec 2 15:24 /usr/lib64/libcurl.so -> libcurl.so.4.2.0
```

Comme le symlink pointe vers un chemin, un programme demande `libcurl.so` sans se soucier de la version exacte installée. Le `l` en tête des permissions (`lrwxrwxrwx`) identifie un lien symbolique.

> **Côté sécu :** les symlinks sont au cœur d'attaques classiques. Une **symlink race** ou un script root qui suit aveuglément un symlink peut être détourné pour écrire dans un fichier sensible (`/etc/passwd`, une config). C'est exactement pour contrer ce risque que `/tmp` utilise le sticky bit (vu plus loin).

### Documentation système et lecture de fichiers

Je dois savoir me débrouiller sans Internet, par exemple sur une machine isolée. `man` ouvre la page de manuel de n'importe quelle commande :

```bash
$ man ls
```

Pour les gros fichiers, surtout les logs qui grossissent vite, `head` et `tail` affichent par défaut les 10 premières ou dernières lignes. Je change le nombre avec `-n`, et l'option `-f` (follow) garde l'œil sur les nouvelles lignes en temps réel :

```bash
$ tail -n 5 -f /var/log/syslog
```

`tail -f` sur `/var/log/auth.log` est un de mes réflexes pour surveiller en direct les tentatives d'authentification pendant une analyse.

### Variables d'environnement

Les variables d'environnement sont des valeurs dynamiques qui influencent le comportement de mon shell et de mes programmes. Je liste toutes les variables courantes avec `printenv`. Les essentielles :

- `PATH` : la liste des répertoires où le shell cherche les exécutables.
- `HOME` : mon répertoire personnel.
- `USER` : mon nom d'utilisateur courant.

```bash
# Afficher une variable
$ echo $PATH

# Définir une variable temporaire (visible dans le shell courant seulement)
$ MY_VAR="Hello"
$ echo $MY_VAR
Hello

# La rendre disponible aux processus enfants (scripts, etc.)
$ export MY_VAR
```

> **Côté sécu : les variables d'environnement sont une surface d'attaque sérieuse.** Un `PATH` mal configuré peut laisser un attaquant exécuter un binaire malveillant simplement en le plaçant plus tôt dans l'ordre de recherche (PATH hijacking). Des variables comme `LD_PRELOAD` permettent de forcer le chargement d'une bibliothèque arbitraire avant les autres. Et des secrets exposés en clair (clés API, mots de passe) dans l'environnement sont une fuite directe. Savoir inspecter et contrôler l'environnement est une étape clé du durcissement. Je reverrai `LD_PRELOAD` et `PYTHONPATH` dans la partie exploitation.

### Scripting Bash

Voici un script type qui résume ce que je dois maîtriser : gestion d'arguments, `case`, conditions, boucle :

```bash
#!/usr/bin/env bash

function usage() {
  echo "Usage:"
  echo "  script hello              # Says hello"
  echo "  script check <path>       # Checks <path>"
  echo
  echo "Examples:"
  echo "  script hello"
  echo "  script check ~/test"
  exit 1
}

case "$1" in
  hello)
    echo "Hello! We're $USER in $(pwd)"
    ;;
  check)
    REPO_PATH=$2
    if [ -z "$REPO_PATH" ]; then
      echo "ERROR: Missing argument"
      usage
    fi
    if [ ! -d "$REPO_PATH" ]; then
        echo "ERROR: Invalid argument"
        usage
    fi
    found_valid_file=false
    for file in "$REPO_PATH"/*.txt; do
        if [ -f "$file" ] && [ "$(wc -l < "$file")" -eq 5 ] && grep -q "flag" "$file"; then
            echo "Valid file found: $(basename "$file")"
            found_valid_file=true
        fi
    done
    if [ "$found_valid_file" = false ]; then
        echo "No valid file found"
    fi
    ;;
  *)
    usage ;;
esac
```

**Ce que fait ce script :** selon le premier argument, soit il dit bonjour (`hello`), soit (`check <path>`) il vérifie qu'un dossier est valide puis parcourt ses fichiers `.txt` pour trouver ceux qui font exactement 5 lignes ET contiennent le mot "flag". Tout autre argument affiche l'aide. C'est un mini-exercice de type CTF.

Les notions à retenir pour écrire des scripts propres :

**Le shebang.** La première ligne `#!/usr/bin/env bash` indique au système quel interpréteur utiliser. Pourquoi `env bash` plutôt que `/bin/bash` en dur ? Parce que `env` cherche `bash` dans le `PATH` de l'utilisateur au lieu de supposer son emplacement, ce qui rend le script plus portable. Même logique pour Python : `#!/usr/bin/env python3`.

**La commande `set`** change le comportement du shell pour rendre mes scripts robustes. Je la place juste après le shebang :

| Option | Effet |
|---|---|
| `set -e` | quitte immédiatement si une commande renvoie un code non nul (échec) |
| `set -x` | affiche chaque commande exécutée (debug) |
| `set -u` | traite toute variable non définie comme une erreur |
| `set -o pipefail` | dans un pipeline `a \| b \| c`, fait échouer l'ensemble si **n'importe quelle** commande échoue (par défaut, seul le code de la dernière compte) |

```bash
#!/usr/bin/env bash
set -e
```

**L'exit status.** Chaque commande renvoie un code de sortie : `0` = succès, toute autre valeur = échec. Je consulte le code de la dernière commande avec `$?` :

```bash
$ ls /not/a/real/path
ls: cannot access '/not/a/real/path': No such file or directory
$ echo $?
2
```

Un script qui se termine sur un `exit` sans paramètre renvoie le code de sa dernière commande (équivalent à `exit $?`). Pour sortir manuellement avec un code précis :

```bash
exit 1
```

Je peux ensuite exploiter ce code dans d'autres scripts ou outils pour savoir ce qui s'est passé. C'est la base de l'enchaînement de commandes conditionnel (`commande1 && commande2`).

---

## 3. Utilisateurs et Permissions

Les utilisateurs, les groupes et les permissions sont **le socle du modèle de sécurité de Linux**. Ils décident qui accède à quel fichier, qui exécute quelle commande, qui utilise quelle ressource. Si je maîtrise cette partie, je maîtrise l'essentiel du contrôle d'accès local.

### Utilisateurs et groupes

Il existe trois types d'utilisateurs :

- **Utilisateurs réguliers** : accès limité, ils ont besoin de privilèges élevés (via `sudo`) pour les tâches d'administration.
- **Utilisateurs système** : créés pour faire tourner des services (par exemple `postgres` pour PostgreSQL). Ils n'ont en général pas de capacité de connexion.
- **Root (superutilisateur)** : accès illimité. Il peut tout modifier, installer, et gérer tous les utilisateurs et permissions.

Les utilisateurs sont organisés en **groupes** : des collections d'utilisateurs qui permettent de gérer les droits collectivement plutôt qu'un par un.

Trois fichiers entrent en jeu :

| Fichier | Contenu |
|---|---|
| `/etc/passwd` | Infos utilisateur : nom, UID, GID, répertoire personnel, shell. Lisible par tous. |
| `/etc/shadow` | Mots de passe **hashés** et infos de login/expiration. Lisible par root seulement. |
| `/etc/group` | Liste des groupes, leurs membres et un éventuel mot de passe. |

Chaque utilisateur a un **UID** unique : 1 à 500 (souvent jusqu'à 999) sont réservés aux utilisateurs système, et sous Ubuntu les nouveaux utilisateurs commencent à 1000. Quand je crée un utilisateur, un groupe du même nom est créé et l'utilisateur en devient l'unique membre : c'est son **groupe primaire**. Les autres groupes auxquels il appartient sont ses **groupes supplémentaires**.

Les commandes clés à connaître par cœur :

```bash
useradd / adduser      # créer un compte
usermod                # modifier un compte (ex : appartenance aux groupes)
userdel                # supprimer un compte
groupadd / groupmod / groupdel   # gérer les groupes
groups <user>          # lister les groupes d'un utilisateur
id <user>              # UID, GID et groupes d'un utilisateur
su                     # changer d'utilisateur
```

### Le groupe sudo et le fichier sudoers

Le groupe **sudo** est particulièrement important : ses membres peuvent exécuter des commandes avec des privilèges élevés via la commande `sudo`. L'intérêt par rapport à se connecter directement en root, c'est de réaliser des tâches admin avec des privilèges **temporairement** élevés, sans partager le mot de passe root.

Le fichier `/etc/sudoers` définit qui peut exécuter quoi et en tant que qui. Quand je tape `sudo cat /etc/shadow`, `sudo` consulte ce fichier pour vérifier que j'ai le droit, puis élève temporairement mes privilèges. Ce fichier doit **toujours** être édité avec la commande `visudo` (qui valide la syntaxe avant d'enregistrer, pour éviter de casser sudo).

Une configuration typique :

```bash
# User privilege specification
root ALL=(ALL:ALL) ALL
# Allow members of group sudo to execute any command
%sudo ALL=(ALL:ALL) ALL
# Allow members of group admin
%admin ALL=(ALL) ALL
#includedir /etc/sudoers.d
```

Points importants : l'utilisateur s'authentifie avec **son propre** mot de passe, pas celui de root. La session expire après 5 minutes d'inactivité par défaut. Toutes les commandes sont journalisées, ce que je consulte avec :

```bash
$ journalctl -e | grep sudo
```

### Authentification et PAM

La gestion des utilisateurs délimite qui est qui ; l'**authentification** vérifie leur identité avant d'accorder l'accès. En login local, Linux utilise principalement le couple identifiant/mot de passe.

La commande `passwd` change le mot de passe d'un utilisateur : lancée par un utilisateur, elle change le sien ; lancée par root, elle peut changer celui de n'importe qui.

Les identifiants sont validés par la bibliothèque **PAM (Pluggable Authentication Modules)**, qui s'appuie sur le stockage sécurisé des mots de passe (`/etc/shadow`). Le déroulé d'un login :

1. L'application de login (par exemple `/bin/login`, `su`) démarre et déclenche la "stack" PAM configurée pour ce service (`/etc/pam.d/login`, `/etc/pam.d/su`, etc.).
2. Le framework PAM lit le fichier de config correspondant dans `/etc/pam.d`.
3. PAM exécute les modules par catégorie :
   - **account** : vérifie que le compte est en règle (expirations, limites).
   - **auth** : vérifie l'identité (demande le mot de passe, contrôle les identifiants).
   - **password** : gère les changements de mot de passe (peut imposer des politiques).
   - **session** : tâches de début et fin de session (logs, caches).
4. Si le login réussit, l'application utilise le syscall `setuid()` pour basculer vers l'UID de l'utilisateur.

L'intérêt énorme de PAM : je change **comment** les programmes authentifient sans toucher à leur code, juste en modifiant des fichiers de config. Quelques exemples :

```bash
# Politique de mot de passe : minimum 12 caractères, 3 essais max
password requisite pam_pwquality.so retry=3 minlen=12

# Limiter les tentatives de login à 3 (no_magic_root évite de bloquer root)
auth required pam_tally.so onerr=fail deny=3 no_magic_root
```

Je peux aussi brancher des modules comme `pam_google_authenticator.so` ou `pam_oath.so` pour de la **2FA par OTP**. PAM est donc le point d'entrée pour durcir l'authentification d'une machine.

### Propriétaires et permissions de fichiers

Puisque "tout est un fichier", les permissions de fichiers sont centrales pour contrôler qui fait quoi. Je les affiche avec `ls -l` :

```bash
$ touch file.txt
$ ls -l
-rw-rw-r-- 1 jedha jedha 0 Apr 13 12:29 file.txt
```

Deux composants m'intéressent : les **permissions** et les **propriétaires**.

**Les permissions RWX.** Le bloc `rw-rw-r--` se lit en trois groupes de trois, pour trois catégories : **u**ser (le propriétaire), **g**roup (le groupe propriétaire), **o**thers (tous les autres). Ce trio s'appelle "UGO". Chaque catégorie peut avoir lecture (`r`), écriture (`w`) et/ou exécution (`x`).

Dans l'exemple, le propriétaire et le groupe peuvent lire et écrire ; les autres peuvent seulement lire.

**Le propriétaire et le groupe propriétaire.** Ici `jedha jedha` (l'utilisateur `jedha` et son groupe primaire `jedha`). Par défaut, quand je crée un fichier, mon groupe primaire devient le groupe propriétaire. En environnement partagé, je voudrai parfois donner l'accès à un groupe secondaire comme `developers`.

**Les commandes clés.** `chmod` change les permissions (mode), `chown` change le propriétaire :

```bash
# Changer le propriétaire
$ sudo chown john file.txt

# Changer le groupe propriétaire
$ sudo chown :developers file.txt
```

`chmod` s'utilise de deux façons. **Mode symbolique** : la cible (`u`, `g`, `o`, ou `a` pour tous), l'action (`+` ajouter, `-` retirer, `=` fixer) et la permission (`r`, `w`, `x`) :

```bash
# Ajouter x au propriétaire, retirer w au groupe, fixer r seul pour les autres
$ chmod u+x,g-w,o=r file
```

**Mode numérique** : trois chiffres (USER GROUP OTHER), chaque chiffre étant la somme des bits :

| Permission | Valeur |
|---|---|
| `r` (lecture) | 4 |
| `w` (écriture) | 2 |
| `x` (exécution) | 1 |

| Combinaison | Valeur |
|---|---|
| `---` | 0 |
| `--x` | 1 |
| `-w-` | 2 |
| `-wx` | 3 |
| `r--` | 4 |
| `r-x` | 5 |
| `rw-` | 6 |
| `rwx` | 7 |

```bash
# rwx pour le propriétaire, r-x pour le groupe, r-- pour les autres
$ chmod 754 file.txt
```

**Comment le kernel vérifie les permissions** (suite logique de `touch file.txt`) :

1. Chaque processus tourne sous un UID et un GID, hérités de l'utilisateur qui le lance.
2. Quand un processus accède à un fichier (`open()` pour lire, `execve()` pour exécuter), le kernel compare l'UID/GID du processus aux métadonnées du fichier.
3. La logique appliquée :
   - Si UID du processus == UID du fichier, on utilise les bits **user**.
   - Sinon si GID du processus == GID du fichier (ou groupe supplémentaire), on utilise les bits **group**.
   - Sinon, on utilise les bits **others**.
4. Si aucun bit ne correspond à l'action demandée, le kernel renvoie une erreur de type `EACCES`.

Détail crucial : la vérification s'arrête à la **première catégorie qui matche**. Si je suis le propriétaire d'un fichier en `r--rw-rw-`, je ne peux **que** lire, même si le groupe et les autres ont l'écriture. Linux ne "cumule" pas les permissions.

### SUID, SGID et sticky bit

En plus du RWX, des bits spéciaux s'appliquent aux fichiers et répertoires. **SetUID (SUID)** et **SetGID (SGID)** accordent temporairement des privilèges élevés lors de l'exécution.

Quand le bit SUID est posé sur un exécutable, le processus tourne avec les privilèges du **propriétaire du fichier**, pas de l'utilisateur qui le lance. L'exemple parfait est `sudo`, un binaire SUID root, reconnaissable au `s` à la place du `x` :

```bash
$ ls -l /usr/bin/sudo
-rwsr-xr-x 1 root root 335120 Apr 8 2024 /usr/bin/sudo
```

Grâce à ce bit, `sudo` s'exécute avec l'UID effectif 0 (root) quel que soit l'utilisateur appelant. C'est le mécanisme même de l'élévation temporaire de privilèges.

Le **SGID** est l'équivalent pour le groupe : sur un exécutable, le processus tourne avec le groupe du fichier ; sur un répertoire, il force les nouveaux fichiers à hériter du groupe du répertoire.

> **Côté sécu :** un bit SUID/SGID mal configuré, surtout sur un binaire appartenant à root, est une des portes d'entrée les plus exploitées pour l'élévation de privilèges. J'y reviens en détail dans la partie 4.

**Le sticky bit** est une permission spéciale surtout utilisée sur les répertoires partagés. Quand il est posé, seul le propriétaire d'un fichier (ou root) peut le supprimer ou le renommer, même si d'autres ont l'écriture sur le répertoire. L'exemple type est `/tmp` : tout le monde y crée des fichiers, mais personne ne doit pouvoir effacer ceux des autres. Je le repère au `t` en fin de permissions :

```text
drwxrwxrwt
```

### ACLs : permissions fines

Les **Access Control Lists (ACLs)** étendent le modèle RWX en permettant à plusieurs utilisateurs et groupes d'avoir des droits personnalisés sur un même fichier. Avec une ACL, je donne l'accès en lecture à un second utilisateur sans changer le propriétaire ni le groupe. C'est très utile en environnement collaboratif quand le modèle user/group/others est trop rigide.

```bash
# Voir les ACLs
$ getfacl file.txt

# Donner à john un accès en lecture
$ sudo setfacl -m u:john:r somefile.txt
```

> **À retenir :** les ACLs ne sont ni propres aux fichiers, ni propres à Linux. Les Network ACLs contrôlent le trafic dans les firewalls et routeurs, et les ACLs Windows sont intégrées à NTFS avec des permissions très fines et des règles d'héritage complexes. Comme pour les permissions standard, une ACL mal gérée ouvre des accès inattendus.

### Ce que les permissions de fichiers ne couvrent pas

Les permissions de fichiers sont essentielles mais ne couvrent pas toutes les actions possibles. Beaucoup d'opérations système reposent sur d'autres mécanismes :

- **Processus** : envoyer un signal (`kill`), changer une priorité, utiliser `ptrace` dépend de permissions au niveau processus, pas de l'accès fichier.
- **Réseau** : se lier à un port privilégié (sous 1024) ou ouvrir une socket brute n'est pas régi par les permissions de fichiers, mais par des **capabilities** accordées par le kernel.
- **Capabilities** : Linux découpe les privilèges de root en unités discrètes (par exemple `CAP_NET_ADMIN`). Des modules de sécurité comme **SELinux** et **AppArmor** imposent des politiques obligatoires, indépendamment du propriétaire ou des permissions.
- **Opérations système** : monter un système de fichiers, charger un module kernel, ou appeler un syscall sensible exigent des privilèges élevés, contrôlés finement par le kernel, hors du périmètre du simple RWX.

Autrement dit, RWX est la première ligne de contrôle d'accès, mais le durcissement complet d'une machine passe aussi par les capabilities et les modules de sécurité obligatoire.

---

## 4. Exploitation et Reconnaissance

Maintenant que je connais le système, je l'attaque. L'**exploitation Linux**, c'est tirer parti de faiblesses ou de mauvaises configurations pour obtenir un accès non autorisé ou des privilèges plus élevés.

### Logique de l'exploitation Linux

Deux scénarios reviennent :

- **Gagner un accès depuis l'extérieur** : un attaquant se place sur le même réseau que ma machine et cherche à entrer en exploitant la façon dont elle interagit avec le monde.
- **Élever ses privilèges (privilege escalation)** : l'attaquant a déjà un accès, mais avec un compte peu privilégié (typiquement l'utilisateur du serveur web après une faille applicative), et il cherche à devenir `root` ou un autre compte privilégié.

Ces failles viennent souvent de permissions mal posées, de services exposés, de logiciels obsolètes ou d'erreurs humaines. Point essentiel : **la plupart des exploits ne sont pas des zero-days sophistiqués**. Les attaquants détournent surtout des fonctionnalités légitimes : mauvaises configs sudo, scripts de backup oubliés, vieux binaires `setuid`. C'est pour ça qu'apprendre à penser comme un attaquant est si utile : ça me permet de repérer ces maillons faibles avant qu'un autre ne le fasse.

> **Post-exploitation :** une fois l'accès obtenu, l'attaquant vise deux autres objectifs. La **persistance** (garder l'accès après un reboot ou une déconnexion) via des cron jobs, des binaires backdoorés ou des clés SSH. Et l'**exfiltration** (sortir la donnée discrètement) avec `scp`, `curl` ou des canaux cachés pour éviter la détection.

Dans cette partie je me concentre surtout sur le scénario "j'ai déjà un accès non privilégié et je veux monter en privilège".

> **GTFOBins :** ma ressource de référence. [GTFOBins](https://gtfobins.github.io/) est une liste curée de binaires Unix qui peuvent contourner les restrictions de sécurité dans un système mal configuré. Quand un attaquant sait à quels binaires il a accès et avec quels privilèges, il consulte ce site pour trouver une commande qui lui donne `root`.

### Énumération et reconnaissance

Quand un attaquant arrive sur un système, sa première question est : qui suis-je et où suis-je ? Le réflexe de départ est `whoami`, `groups` et `id`, puis l'énumération va plus loin pour cartographier la surface d'attaque.

**Énumérer les comptes utilisateurs :**

```bash
# Afficher uniquement les noms d'utilisateurs
$ cat /etc/passwd | cut -d: -f1

# Lister tous les utilisateurs et leurs groupes
$ for i in $(cut -d":" -f1 /etc/passwd 2>/dev/null);do id $i;done 2>/dev/null | sort
```

**Lister les utilisateurs ayant un accès console** (donc qui peuvent se connecter) :

```bash
$ cat /etc/passwd | grep "sh$"
```

**Découvrir les superutilisateurs** (UID égal à 0). Le `awk` filtre les utilisateurs dont le troisième champ vaut 0 :

```bash
$ awk -F: '($3 == "0") {print}' /etc/passwd
```

**Voir qui est connecté et l'historique des connexions :**

```bash
$ who          # qui est connecté maintenant
$ w            # idem, avec plus de détails
$ last -n 5    # les 5 dernières connexions
```

Que je sois en blue team ou en red team, connaître la façon dont l'attaquant fait sa reconnaissance m'aide à identifier les points faibles de mon système.

### Abuser des groupes sudo et admin

C'est là que la privilege escalation commence vraiment. Les groupes `sudo` (anciennement `admin`) déterminent qui peut élever ses privilèges. Un membre peut modifier les configs système, gérer les comptes, démarrer ou arrêter des services, bref tout ce qu'un admin peut faire. Sur les dérivés CentOS / RedHat, ce groupe s'appelle `wheel`.

La config par défaut inclut souvent :

```bash
# Allow members of group sudo to execute any command
%sudo  ALL=(ALL:ALL) ALL
# Allow members of group admin to execute any command
%admin ALL=(ALL:ALL) ALL
```

Conséquence : tout membre du groupe `sudo` peut tout exécuter en root. Si je connais le mot de passe d'un utilisateur de ce groupe, je deviens root simplement avec :

```bash
$ sudo su
```

**La commande `sudo -l`** liste ce que l'utilisateur courant a le droit d'exécuter avec sudo. C'est un réflexe d'énumération :

```bash
$ sudo -l
User jedha may run the following commands on jedha:
    (ALL : ALL) ALL
```

Les mauvaises configs mènent à des escalades faciles. Exemples :

**`NOPASSWD`** autorise à lancer des commandes sudo sans mot de passe :

```bash
User user may run the following commands on this host:
   (root) NOPASSWD: /usr/bin/vim
```

Ici l'utilisateur peut lancer `vim` en root sans mot de passe. En consultant la page GTFOBins de `vim`, un attaquant trouve qu'il peut obtenir un shell ou exécuter une commande :

```bash
$ sudo /usr/bin/vim -c ':!ls'
```

Le mécanisme : `vim` permet de lancer des commandes shell depuis son interface (`:!commande`). Comme `vim` tourne ici en root, la commande lancée tourne aussi en root. N'importe quel binaire interactif autorisé via NOPASSWD devient un tremplin.

**`SETENV`** autorise l'utilisateur à définir une variable d'environnement en lançant le script. Exemple où `waldo` peut lancer `backup.py` en root tout en modifiant l'environnement :

```bash
$ sudo -l
User waldo may run the following commands on this host:
    (ALL) SETENV: backup.py
```

L'attaquant détourne `PYTHONPATH` pour charger une bibliothèque Python arbitraire. Imaginons que `backup.py` contienne :

```python
#!/usr/bin/python3
from shutil import make_archive
src = '/var/www/html/'
dst = '/var/backups/html'
make_archive(dst, 'gztar', src)
```

L'attaquant crée son propre module `shutil.py` dans `/tmp/exploit`, y redéfinit la fonction `make_archive` avec son code malveillant (par exemple une connexion vers un serveur distant pour exfiltrer), puis lance :

```bash
$ sudo PYTHONPATH=/tmp/exploit backup.py
```

Le mécanisme : Python cherche ses modules dans les chemins de `PYTHONPATH` **avant** les chemins système. En plaçant `/tmp/exploit` en tête, le faux `shutil` est chargé à la place du vrai, et son code s'exécute en root. Mêmes principes exploitables avec `LD_PRELOAD` et `LD_LIBRARY_PATH` pour charger des bibliothèques C arbitraires.

### Abuser des binaires SUID

Un binaire SUID qui exécute des commandes shell sans restriction peut être détourné pour ouvrir un shell avec des privilèges élevés, jusqu'à la compromission totale. La première étape est de les identifier :

```bash
$ find / -type f -perm -4000 2>/dev/null
```

Cette commande cherche dans tout le système de fichiers les fichiers ayant le bit SUID (le `4000`), en supprimant les messages d'erreur (`2>/dev/null`). La sortie ressemble à :

```text
/bin/ping
/usr/bin/newgrp
/usr/bin/passwd
/bin/umount
/bin/su
```

Chaque binaire mérite un examen pour savoir s'il est exploitable. Les binaires standard sont généralement sûrs, mais les **binaires SUID custom** ajoutés par un admin n'ont souvent pas subi de revue de sécurité rigoureuse : ils peuvent réaliser des actions privilégiées sans valider correctement leurs entrées, ce qui est une faille critique.

### Les fichiers intéressants

Un fichier peut intéresser un attaquant pour plusieurs raisons :

- **Données sensibles** : magasins de mots de passe, bases avec des infos utilisateurs, fichiers contenant des clés API ou des tokens.
- **Informations de configuration** : fichiers de config avec des identifiants en clair, des chemins vers d'autres fichiers critiques, ou des réglages manipulables pour affaiblir la sécurité.
- **Données historiques** : logs, vieux backups, bases obsolètes, qui peuvent révéler des patterns ou des infos encore valides.
- **Exécutables et scripts** : tâches planifiées, scripts de service, scripts custom. Un exécutable peut être modifié pour insérer une charge malveillante.

L'outil de prédilection est `find`, parfait pour chercher par propriété (taille, type, dates) :

```bash
# Tous les fichiers .conf
$ find / -name '*.conf' 2>/dev/null

# Fichiers appartenant à un utilisateur précis
$ find / -user target_user 2>/dev/null

# Combiner avec -exec pour agir sur les fichiers trouvés
$ find / -name '*.conf' -exec grep -i 'password' {} + 2>/dev/null
```

`grep` est tout aussi utile. La commande suivante cherche récursivement (`-R`) dans `/etc/` les fichiers contenant "password", en ignorant la casse (`-i`) et en listant juste les noms (`-l`) :

```bash
$ grep -Ril "password" /etc/ 2>/dev/null
```

Pour extraire les chaînes lisibles d'un binaire, j'utilise `strings` :

```bash
$ strings binaryfile | grep 'password'
```

Quelques fichiers typiquement intéressants :

- Les logs système dans `/var/log`, par exemple `auth.log` qui trace les tentatives d'authentification.
- Les historiques de commandes comme `~/.bash_history`, qui peuvent contenir des identifiants ou des infos sensibles.
- Les scripts **world-writable** (modifiables par n'importe qui), détournables à des fins malveillantes.
- Les fichiers de backup (`.bak`, `.old`, `.tmp`) qui peuvent contenir des données sensibles non chiffrées.

> **Le cas des fichiers modifiables :** un fichier lisible donne de l'information, mais un fichier **modifiable** donne la possibilité de changer le système et de gagner root. Les configs, binaires et scripts sont les cibles prioritaires. Pour localiser les fichiers modifiables :
> ```bash
> $ find / -type f -writable 2>/dev/null
> ```
> Un `/etc/passwd` modifiable, par exemple, permet d'ajouter un utilisateur root maison.

### Les scanners de privilege escalation

Connaître les commandes manuelles est indispensable, mais les attaquants utilisent aussi des outils automatiques. Un scanner de privesc fonctionne en quatre temps :

1. **Énumération système** : il collecte les infos sur l'OS, les logiciels installés, les processus, les permissions, les variables d'environnement.
2. **Identification de vulnérabilités** : il croise ces infos avec des failles connues (versions obsolètes, permissions incorrectes, identifiants par défaut).
3. **Vérification des mauvaises configs** : il repère les configs exploitables (un `/etc/passwd` modifiable, un `sudoers` mal réglé).
4. **Génération de rapport** : il produit un rapport détaillé des faiblesses avec leur sévérité et souvent des pistes d'exploitation.

Les outils les plus utilisés :

| Outil | Force | Limite |
|---|---|---|
| **LinEnum** | Léger, discret, vue d'ensemble rapide | Un peu daté |
| **Linux Exploit Suggester** | Cible les exploits du kernel selon sa version | Très focalisé kernel uniquement |
| **LinPEAS** | Énumération exhaustive, à jour, le premier réflexe en pentest | Lent et très verbeux |

> **Côté défense :** ces mêmes outils me servent en blue team pour auditer mes propres machines avant l'attaquant. Et puisqu'ils génèrent un bruit caractéristique (lecture massive de `/etc`, balayage des SUID), leur exécution est un signal détectable côté monitoring.

---

## 5. Ressources

**Le Système Linux**
- Linux Explained : https://www.zenarmor.com/docs/linux-tutorials/what-is-linux
- Syscalls (BD) : https://wizardzines.com/comics/syscalls/
- Behind the Scenes: what happens when you execute a command : https://medium.com/@SergioPietri/behind-the-scenes-what-happens-when-you-execute-a-command-in-the-shell-9fef53832f6a
- UNIX and Linux System Administration Handbook (Evi Nemeth et al.)

**Bash et Scripting**
- GameShell, un jeu pour apprendre le shell : https://github.com/phyver/GameShell
- BashGuide : https://mywiki.wooledge.org/BashGuide
- The Shell, Missing Semester (MIT) : https://www.youtube.com/watch?v=Z56Jmr9Z34Q
- regex101 (constructeur de regex) : https://regex101.com/

**Utilisateurs et Permissions**
- Working With Users and Groups, Engineer Man (YouTube)
- Linux PAM Tutorial : Linux Code
- Check Linux file permissions with ls : rackspace.com

**Exploitation et Reconnaissance**
- GTFOBins : https://gtfobins.github.io/
- HackTricks, Linux Privilege Escalation : https://book.hacktricks.wiki/en/linux-hardening/privilege-escalation/index.html
- Exploiting User Groups, Stefano Lanaro : https://steflan-security.com/linux-privilege-escalation-exploiting-user-groups/
- LinEnum : https://github.com/rebootuser/LinEnum
- Linux Exploit Suggester : https://github.com/The-Z-Labs/linux-exploit-suggester
- LinPEAS (PEASS-ng) : https://github.com/peass-ng/PEASS-ng

---

> Fiche de révision personnelle, module Linux System Security (Cybersécurité Fullstack, Jedha). Les sections "Côté sécu" sont mes ajouts pour relier chaque notion système à son enjeu offensif et défensif.
