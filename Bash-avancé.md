# Bash : du débutant à la scripting production

> Notes personnelles — Jedha Essentials + Fullstack Scripting
> De "je tape des commandes" à "j'automatise toute mon infra"

---

## Pourquoi Bash ? Une mise en contexte historique

Bash existe depuis 1989. C'est pas hier, mais c'est pas non plus du legacy mort. C'est l'outil standard de tous les serveurs Linux/macOS de la planète.

**Pourquoi ça m'importe en cybersécurité :**

Quand je déploie une infrastructure (Docker, Kubernetes, cloud...), j'utilise Bash pour automatiser. Quand je dois analyser des logs ou détecter des patterns suspects, Bash et ses outils (grep, sed, awk) sont mes meilleurs amis. Quand je dois orchestrer une réponse aux incidents, Bash est là.

Bash c'est le langage de glue de l'infrastructure. Je ne vais pas écrire une application entière en Bash (Python ou Go pour ça), mais je vais écrire 90% des scripts d'opération en Bash.

---

## Foundation : les bases vraiment basiques

### Qu'est-ce qu'un système d'exploitation

Un OS, c'est le logiciel qui gère le dialogue entre moi (l'utilisateur) et la machine. Il gère :

* **Les processus** : quels programmes tournent, qui a le CPU
* **La mémoire** : RAM partagée entre les apps
* **Les fichiers** : où ça s'écrit sur le disque
* **L'I/O** : comment communiquer avec le clavier, la souris, l'écran
* **La sécurité** : qui peut faire quoi (accès, permissions)

**Unix, Linux, macOS, Windows :** tous des OS. Unix (créé par AT&T dans les années 60) a inspiré Linux (créé en 1991 par Linus Torvalds) et macOS (qui est basé sur Unix). Windows c'est la branche alternative de Microsoft.

**Pourquoi Bash sur Linux/macOS et pas Windows :** Bash vient du monde Unix. Windows avait PowerShell (qui est devenu meilleur récemment, mais Bash reste la norme).

### Bash : le shell

Un **shell** est le programme qui interprète ce que je tape. Bash = Bourne Again Shell. Ça remplace le vieux shell `sh` (Bourne shell, créé en 1979) avec plus de features.

Quand j'ouvre un terminal, je vois quelque chose comme :
```
pierre@mamers:~$
```

* `pierre` : mon nom d'utilisateur
* `mamers` : le nom de la machine
* `~` : je suis dans mon home directory
* `$` : le shell attend que je tape une commande

---

## Naviguer et manipuler des fichiers

### Les commandes fondamentales

```bash
pwd                  # Print Working Directory : où je suis
ls                   # Lister les fichiers du répertoire courant
cd /path/to/folder   # Change Directory : aller ailleurs
mkdir dossier        # Make Directory : créer un dossier
touch fichier.txt    # Créer un fichier vide (ou modifier la date d'accès)
cp source dest       # Copy : copier un fichier
mv source dest       # Move : déplacer ou renommer
rm fichier           # Remove : supprimer (ATTENTION pas de corbeille !)
cat fichier.txt      # Afficher le contenu d'un fichier
```

**Important :** il n'y a pas de "corbeille" en Bash. `rm` c'est définitif. Je dois être prudent.

### Les chemins absolus et relatifs

**Chemin absolu :** commence par `/`. Exemple : `/home/pierre/projects/cyber`

**Chemin relatif :** commence par le dossier courant. Exemple : `./config` ou `../sibling`

* `.` = dossier courant
* `..` = dossier parent
* `~` = mon home directory (`/home/pierre`)

```bash
cd /absolute/path      # Je vais exactement ici
cd relative/path       # Relative to where I am now
cd ~                   # Je rentre chez moi
cd ../                 # Je monte d'un niveau
```

---

## Travailler avec des fichiers et du texte

### I/O basique : echo et read

```bash
echo "Hello"              # Affiche du texte
read variable             # Attend que l'utilisateur tape quelque chose
read -p "Ton nom : " nom  # Prompt + lecture
```

### Redirections et pipes (la magie de Bash)

**Redirection `>` :** envoyer le résultat dans un fichier

```bash
echo "Message" > fichier.txt   # Remplace le contenu (écrase)
echo "Ajout" >> fichier.txt    # Ajoute à la fin
```

**Redirection `<` :** envoyer un fichier comme input

```bash
wc -w < fichier.txt   # Compte les mots du fichier
```

**Pipe `|` :** le résultat d'une commande devient l'input de la suivante

```bash
cat fichier.txt | grep "pattern"     # Afficher le fichier, puis filtrer les lignes contenant "pattern"
ls | grep "\.sh$"                    # Lister les fichiers, puis garder seulement les .sh
echo "apple,banana,cherry" | tr ',' '\n' | sort
# Résultat :
# apple
# banana
# cherry (triés alphabétiquement)
```

C'est ça la puissance de Bash : des petits outils spécialisés qu'on chaîne ensemble.

### grep : chercher un pattern

```bash
grep "pattern" fichier.txt          # Chercher les lignes contenant "pattern"
grep -i "pattern" fichier.txt       # Insensible à la casse
grep "^start" fichier.txt           # Les lignes qui commencent par "start"
grep -v "pattern" fichier.txt       # Inverse : chercher les lignes qui NE contiennent PAS le pattern
grep -c "pattern" fichier.txt       # Compter les occurrences
```

**Avec regex :** grep supporte les expressions régulières basiques

```bash
grep "^[0-9]" fichier.txt    # Les lignes qui commencent par un chiffre
grep "\.log$" fichier.txt    # Les lignes qui se terminent par .log
```

### sed : transformer le texte

```bash
sed 's/old/new/' fichier.txt       # Remplacer la première occurrence de old par new dans chaque ligne
sed 's/old/new/g' fichier.txt      # Remplacer TOUTES les occurrences (/g = global)
sed 's/old/new/2' fichier.txt      # Remplacer la 2ème occurrence
sed -i 's/old/new/g' fichier.txt   # Modifier le fichier en place (-i = inplace)
sed '5d' fichier.txt               # Supprimer la ligne 5
sed 's/^/PREFIX: /' fichier.txt    # Ajouter PREFIX au début de chaque ligne
```

**sed avec regex :**

```bash
sed 's/[0-9]\+/NUMBER/g' fichier.txt   # Remplacer tous les nombres par "NUMBER"
sed 's/^[ \t]*//' fichier.txt          # Supprimer les espaces au début
```

---

## Éditer des fichiers : Vim vs Nano

### Nano (facile)

```bash
nano fichier.txt     # Ouvrir en édition
# Je tape, je modifie
# Ctrl+X pour quitter
# Y ou N pour sauver
```

Nano est intuitif. C'est l'éditeur pour les quick edits.

### Vim (puissant, mais compliqué)

```bash
vim fichier.txt      # Ouvrir
```

Vim a deux modes principaux :

**Normal mode** (par défaut) : navigation et commandes
* `i` : passer en Insert mode
* `h/j/k/l` : gauche/bas/haut/droite
* `dd` : supprimer la ligne courant
* `u` : undo
* `y` : copy
* `p` : paste
* `:%s/old/new/g` : remplacer globalement

**Insert mode** : je peux taper du texte
* `Esc` : revenir en Normal mode

Pour sauver et quitter :
```bash
:wq    # Write and Quit
:q!    # Quit without saving
```

**Mon conseil :** utilise Nano pour 95% des cas. Vim seulement si tu peux vraiment pas faire autrement ou si t'as du temps pour apprendre.

---

## Les variables : stocker et réutiliser

### Déclaration et utilisation

```bash
nom="Pierre"
age=26
echo $nom            # Affiche : Pierre
echo "J'ai $age ans" # Affiche : J'ai 26 ans
```

Important : pas d'espaces autour du `=`.

```bash
mauvais = "valeur"   # ERREUR
correct="valeur"     # OK
```

### Variables locales vs environment

**Locales :** juste dans mon shell actuel

```bash
my_var="hello"
echo $my_var   # Ça marche ici
bash           # Ouvrir un sous-shell
echo $my_var   # Ça marche plus (le sous-shell ne la connaît pas)
```

**Environment :** disponibles partout

```bash
export MY_VAR="hello"  # Rendre la variable disponible aux sous-processus
```

Exemples de variables d'environnement existantes :

```bash
$HOME      # Mon dossier home (/home/pierre)
$PATH      # Les dossiers où chercher les exécutables
$USER      # Mon nom d'utilisateur
$SHELL     # Le shell que j'utilise
```

### Opérations arithmétiques

```bash
x=10
y=5
result=$((x + y))      # Addition : 15
result=$((x - y))      # Soustraction : 5
result=$((x * y))      # Multiplication : 50
result=$((x / y))      # Division : 2
result=$((x % y))      # Modulo (reste) : 0
result=$((x ** 2))     # Exponentiation : 100
```

### Types de données (en vrac)

Bash n'a pas de types stricts. Tout est texto par défaut, mais Bash essaie d'être intelligent.

**Strings :**
```bash
message="Hello world"
echo ${#message}       # Longueur : 11
echo ${message:0:5}   # Substring (début:longueur) : "Hello"
```

**Arrays :**
```bash
fruits=("apple" "banana" "cherry")
echo ${fruits[0]}      # apple
echo ${fruits[@]}      # apple banana cherry (tous)
echo ${#fruits[@]}     # 3 (longueur)
fruits+=("date")       # Ajouter un élément
```

**Numbers (quasiment) :**
```bash
x=10
echo $((x + 5))        # Ça marche
echo "$x apples"       # "10 apples" (il sait que c'est du texte)
```

### Quotes : comment Bash traite les variables

**Double quotes `"`:** Bash remplace les variables

```bash
name="World"
echo "Hello $name"     # Affiche : Hello World
```

**Single quotes `'`:** Bash traite tout en littéral

```bash
name="World"
echo 'Hello $name'     # Affiche : Hello $name (pas de remplacement)
```

**Pas de quotes :** Bash remplace aussi

```bash
echo Hello $name       # Affiche : Hello World
```

C'est subtil mais important quand on fait du scripting.

---

## Conditions : if/else et case

### Opérateurs de comparaison

**Numériques :**
```bash
[ $x -eq $y ]    # equal
[ $x -ne $y ]    # not equal
[ $x -lt $y ]    # less than
[ $x -le $y ]    # less than or equal
[ $x -gt $y ]    # greater than
[ $x -ge $y ]    # greater than or equal
```

**Strings :**
```bash
[ "$str1" = "$str2" ]    # equal
[ "$str1" != "$str2" ]   # not equal
[ -z "$str" ]            # string is empty
[ -n "$str" ]            # string is not empty
```

**Fichiers :**
```bash
[ -e /path/to/file ]     # file exists
[ -f /path/to/file ]     # is a regular file
[ -d /path/to/dir ]      # is a directory
[ -r /path/to/file ]     # readable
[ -w /path/to/file ]     # writable
[ -x /path/to/file ]     # executable
```

### if / elif / else

```bash
age=25

if [ $age -lt 13 ]; then
    echo "Enfant"
elif [ $age -lt 18 ]; then
    echo "Ado"
else
    echo "Adulte"
fi
```

Important : les espaces autour des `[` et `]` sont obligatoires.

```bash
if [$age -lt 13]    # ERREUR
if [ $age -lt 13 ]  # OK
```

### Opérateurs logiques

```bash
# AND : les deux conditions doivent être vraies
if [ $age -gt 18 ] && [ $money -gt 1000 ]; then
    echo "Peux acheter une bière"
fi

# OR : au moins une condition doit être vraie
if [ $day = "Saturday" ] || [ $day = "Sunday" ]; then
    echo "Weekend !"
fi

# NOT : inverse la condition
if [ ! -f "$fichier" ]; then
    echo "Le fichier n'existe pas"
fi
```

### case : quand j'ai plusieurs branches

```bash
fruit=$1

case $fruit in
    "apple")
        echo "C'est une pomme"
        ;;
    "banana")
        echo "C'est une banane"
        ;;
    "cherry")
        echo "C'est une cerise"
        ;;
    *)
        echo "Je ne reconnais pas ce fruit"
        ;;
esac
```

Le `*` est le cas par défaut (comme `default` en Python).

---

## Boucles : automatiser la répétition

### for loop

```bash
# Boucler sur une liste
for fruit in apple banana cherry; do
    echo "J'aime les $fruit"
done

# Boucler sur des fichiers
for file in *.txt; do
    echo "Processing $file"
done

# Boucler avec des nombres
for i in {1..5}; do
    echo "Nombre : $i"
done

# Boucle classique (C-style)
for ((i=1; i<=5; i++)); do
    echo "i = $i"
done
```

### while loop

```bash
count=1

while [ $count -le 5 ]; do
    echo "Compte : $count"
    count=$((count + 1))
done
```

**Cas d'usage courant :** lire un fichier ligne par ligne

```bash
while read -r line; do
    echo "Ligne : $line"
done < mon_fichier.txt
```

### until loop

```bash
count=5

until [ $count -lt 1 ]; do
    echo "Compte à rebours : $count"
    count=$((count - 1))
done
echo "Décollage !"
```

`until` c'est l'inverse de `while` : la boucle continue **tant que la condition est fausse**.

### break et continue

```bash
for i in {1..10}; do
    if [ $i -eq 5 ]; then
        continue  # Sauter cette itération
    fi
    if [ $i -eq 8 ]; then
        break     # Sortir de la boucle
    fi
    echo "$i"
done
```

---

## Fonctions : réutilisable et organisé

### Déclaration

```bash
greet() {
    echo "Bonjour, $1 !"
}

greet "Pierre"      # Affiche : Bonjour, Pierre !
greet "Sarah"       # Affiche : Bonjour, Sarah !
```

`$1` c'est le premier argument, `$2` le second, etc. `$#` c'est le nombre total d'arguments.

### Variables locales

```bash
add() {
    local x=$1
    local y=$2
    local sum=$((x + y))
    echo $sum
}

result=$(add 5 3)
echo $result         # 8
echo $x              # Vide (x est local à la fonction)
```

`local` c'est important pour ne pas polluer l'espace global.

### Return codes

```bash
is_file_exists() {
    if [ -f "$1" ]; then
        return 0   # Succès
    else
        return 1   # Erreur
    fi
}

if is_file_exists "config.txt"; then
    echo "Le fichier existe"
else
    echo "Le fichier n'existe pas"
fi
```

`return` envoie un code numérique. 0 = succès, non-zéro = erreur.

### Récursion

```bash
factorial() {
    if [ $1 -eq 0 ] || [ $1 -eq 1 ]; then
        echo 1
    else
        local prev=$(factorial $(($1 - 1)))
        echo $(($1 * prev))
    fi
}

factorial 5          # 120
```

Attention : la récursion en Bash peut être lente. À utiliser avec modération.

### Sourcer des fichiers de fonction

Si j'ai des fonctions que je réutilise partout, je peux les mettre dans un fichier séparé :

```bash
# mon_lib.sh
add() {
    echo $(($1 + $2))
}

multiply() {
    echo $(($1 * $2))
}
```

Puis dans un autre script :

```bash
# mon_script.sh
source mon_lib.sh   # ou . mon_lib.sh

result=$(add 5 3)
echo $result
```

---

## La vraie puissance : écrire des scripts

### Structure de base

```bash
#!/bin/bash              # Shebang : dit au système d'utiliser Bash

# Commentaires
set -e                   # Arrêter si une commande échoue
set -u                   # Arrêter si je réfère une variable non-définie

# Fonctions
log() {
    echo "[$(date +'%Y-%m-%d %H:%M:%S')] $*"
}

# Variables globales
CONFIG_FILE="/etc/myapp/config.conf"
LOG_FILE="/var/log/myapp.log"

# Corps principal
log "Starting script..."

# ...mon code...

log "Script finished successfully"
exit 0
```

### Prendre des arguments

```bash
#!/bin/bash

if [ $# -lt 1 ]; then
    echo "Usage: $0 <username>"
    exit 1
fi

username=$1
echo "Hello, $username"
```

```bash
./mon_script.sh Pierre   # Works
./mon_script.sh          # Affiche l'erreur
```

### Redirection et logging

```bash
#!/bin/bash

# Envoyer tout dans un fichier log
exec > /var/log/myapp.log
exec 2>&1  # Rediriger aussi les erreurs

echo "Cet output ira dans le fichier"
```

### Erreurs et exit codes

```bash
#!/bin/bash

do_something() {
    if ! some_command; then
        echo "Erreur : some_command a échoué"
        return 1
    fi
    return 0
}

if ! do_something; then
    echo "La fonction a échoué"
    exit 1
fi

exit 0
```

`$?` contient toujours le code de sortie de la dernière commande.

```bash
some_command
if [ $? -ne 0 ]; then
    echo "Erreur"
fi
```

---

## Exit codes : le langage des processus

Chaque commande retourne un code de sortie quand elle termine :

* `0` = succès
* `1-255` = erreur (le nombre peut donner un indice sur l'erreur)

```bash
ls /nonexistent
echo $?              # Affiche un nombre non-zéro (erreur)

ls /home
echo $?              # Affiche 0 (succès)
```

En scripting, je les utilise pour contrôler le flux :

```bash
if command; then
    echo "Succès"
else
    echo "Erreur"
fi
```

---

## Tips pour déboguer

### set -x : afficher chaque commande

```bash
#!/bin/bash
set -x

echo "Coucou"
# Affichera :
# + echo Coucou
# Coucou
```

Ça aide à voir exactement ce qui s'exécute.

### Vérifications préalables

```bash
#!/bin/bash
set -e      # Arrêter sur erreur
set -u      # Erreur sur variable non-définie
set -o pipefail   # Erreur si un pipe échoue

# Maintenant si quelque chose casse, le script s'arrête
```

### Utiliser des variables pour les chemins

```bash
# Mauvais
cp /home/pierre/data.txt /var/backup/

# Bon
BACKUP_DIR="/var/backup"
DATA_FILE="/home/pierre/data.txt"
cp "$DATA_FILE" "$BACKUP_DIR/"
```

Les quotes autour des variables évitent les word splitting surprises.

---

## Exemples pratiques de production

### Vérifier qu'un service tourne

```bash
#!/bin/bash

if systemctl is-active --quiet myservice; then
    echo "Service running"
    exit 0
else
    echo "Service not running"
    exit 1
fi
```

### Faire une sauvegarde quotidienne

```bash
#!/bin/bash

BACKUP_DIR="/backups"
TIMESTAMP=$(date +"%Y%m%d_%H%M%S")
SOURCE="/var/www/app"

mkdir -p "$BACKUP_DIR"
tar -czf "$BACKUP_DIR/backup_$TIMESTAMP.tar.gz" "$SOURCE"

# Supprimer les vieilles sauvegardes (plus de 7 jours)
find "$BACKUP_DIR" -name "backup_*.tar.gz" -mtime +7 -delete
```

### Monitorer des logs pour un pattern suspect

```bash
#!/bin/bash

LOG_FILE="/var/log/auth.log"
ALERT_EMAIL="admin@example.com"

# Chercher les failed login attempts
failed_logins=$(grep "Failed password" "$LOG_FILE" | wc -l)

if [ $failed_logins -gt 10 ]; then
    echo "WARNING: $failed_logins failed logins detected" | \
        mail -s "Security Alert" "$ALERT_EMAIL"
fi
```

### Boucle de santé de l'application

```bash
#!/bin/bash

until curl -s http://localhost:8000/health > /dev/null; do
    echo "Waiting for app to be ready..."
    sleep 5
done

echo "App is ready !"
```

---

## Ressources et références

### Documentation officielle

* [GNU Bash Manual](https://www.gnu.org/software/bash/manual/) — la référence complète
* [Bash Academy](https://www.bash.academy/) — apprentissage interactif

### Guides pratiques

* [ShellCheck](https://www.shellcheck.net) — scanner pour trouver les bugs dans mes scripts
* [The Linux Command Line](https://linuxcommand.org) — tutoriel complet
* [Bash Pitfalls](https://mywiki.wooledge.org/BashPitfalls) — les pièges courants à éviter

### Outils de manipulation de texte

* `grep` : chercher des patterns
* `sed` : transformer du texte
* `awk` : manipulation de colonnes (plus puissant que sed)
* `cut` : extraire des colonnes
* `tr` : transformer des caractères
* `sort` : trier
* `uniq` : dédupliquer

### Pour aller plus loin

* [Advanced Bash-Scripting Guide](https://tldp.org/LDP/abs/html/) — vraiment avancé
* [Regular Expressions](https://www.regular-expressions.info) — maîtriser les regex


---

*Notes personnelles — Jedha Cybersecurity Essentials + Fullstack*
*Sources : GNU Bash Manual, cours Jedha, TryHackMe Bash Room*

