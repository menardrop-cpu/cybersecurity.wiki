# Python Scripting for Security 

## Avant de commencer: Pourquoi apprendre Python?

Python est le langage numéro un en cybersécurité. Quand tu vois un outil comme Nmap, Metasploit, ou un scanner de vulnérabilités, il y a de bonnes chances qu'une partie de la logique soit écrite en Python. Pourquoi?

Parce que Python est:
- **Lisible**: Le code ressemble presque à de l'anglais
- **Polyvalent**: On peut faire du web, du réseau, de l'analyse, de l'automatisation
- **Rapide à écrire**: En 50 lignes, tu peux construire un scanner de ports
- **Massif écosystème**: Des milliers de bibliothèques prêtes à l'emploi

Ce wiki couvre tout ce dont tu as besoin pour passer de "je ne comprends rien" à "je peux écrire mes propres outils de sécurité".

---

## Table des matières

1. [Les variables: stocker des données](#1-les-variables-stocker-des-données)
2. [Les types de données](#2-les-types-de-données)
3. [Les conditions: prendre des décisions](#3-les-conditions-prendre-des-décisions)
4. [Les boucles: répéter des actions](#4-les-boucles-répéter-des-actions)
5. [Les fonctions: organiser son code](#5-les-fonctions-organiser-son-code)
6. [Les bibliothèques: réutiliser le travail des autres](#6-les-bibliothèques-réutiliser-le-travail-des-autres)
7. [Écrire un script professionnel](#7-écrire-un-script-professionnel)
8. [Bibliothèques utiles en détail](#8-bibliothèques-utiles-en-détail)
9. [Flask: créer une app web](#9-flask-créer-une-app-web)
10. [Projet pratique: Port Scanner complet](#10-projet-pratique-port-scanner-complet)

---

# 1. Les variables: stocker des données

## C'est quoi une variable?

Imagine que tu as une boîte. Tu écris un label dessus ("prénom"), tu mets quelque chose dedans ("Alice"), et plus tard dans ton code tu utilises juste le label pour récupérer le contenu.

C'est exactement ça une variable: **un nom qui pointe vers une valeur stockée en mémoire**.

```python
prenom = "Alice"       # Une boîte labellée "prenom" contient "Alice"
age = 25               # Une boîte "age" contient le nombre 25
salaire = 3500.50      # Une boîte "salaire" contient 3500.50
est_admin = True       # Une boîte "est_admin" contient Vrai (True)
```

## Comment créer une variable?

En Python, il n'y a pas de mot-clé spécial. Tu écris juste:

```python
nom_de_la_variable = valeur
```

Le signe `=` s'appelle **l'opérateur d'assignation**. Il ne veut pas dire "égal à" comme en maths. Il veut dire "met cette valeur dans cette boîte".

```python
# Créer une variable
compteur = 0

# La modifier
compteur = 5             # Maintenant la boîte contient 5

# L'incrémenter
compteur += 3            # Équivalent à: compteur = compteur + 3 → maintenant 8

# L'utiliser
print(compteur)          # Affiche: 8
```

## Afficher une variable

La fonction `print()` affiche quelque chose dans le terminal. Les **f-strings** (f devant les guillemets) te permettent d'insérer des variables dans un texte:

```python
username = "DataWizard42"
age = 28
score = 4.9

# Méthode simple
print(username)          # Affiche: DataWizard42

# Avec f-string (recommandé)
print(f"Utilisateur: {username}, Age: {age}, Score: {score}")
# Affiche: Utilisateur: DataWizard42, Age: 28, Score: 4.9
```

Le `{username}` est remplacé par la valeur de la variable au moment de l'exécution. C'est puissant et très lisible.

## Règles de nommage: comment bien nommer ses variables?

Un mauvais nom de variable rend le code incompréhensible. Voilà les règles:

```python
# ✓ BON: Noms descriptifs en snake_case (mots séparés par des underscores)
total_connexions = 42
ip_cible = "192.168.1.1"
temps_de_scan = 3.5
mot_de_passe_hash = "abc123..."

# ✗ MAUVAIS: Noms cryptiques
t = 42           # Qu'est-ce que "t"?
x = "192.168.1.1"
tc = 3.5

# ✓ BON: Constantes en MAJUSCULES
TIMEOUT_MAXIMUM = 30
PORT_SSH = 22
VERSION_SCRIPT = "1.0"

# ✗ MAUVAIS: Mots réservés Python
class = "Hacking101"   # ERREUR! "class" est un mot réservé Python
```

**Snake_case** signifie: tout en minuscules, mots séparés par `_`. C'est la convention Python (différent de Java qui utilise camelCase).

---

# 2. Les types de données

## C'est quoi un type?

Chaque valeur en Python a un **type** qui détermine:
1. Ce que la valeur représente (texte, nombre, vrai/faux...)
2. Ce qu'on peut faire avec (additionner des nombres, concaténer du texte...)

Python détecte automatiquement le type. Tu n'as pas besoin de le déclarer.

```python
print(type("Alice"))     # <class 'str'>
print(type(42))          # <class 'int'>
print(type(3.14))        # <class 'float'>
print(type(True))        # <class 'bool'>
```

## Les types essentiels

### String (str): Le texte

Une **string** est une suite de caractères entre guillemets simples ou doubles.

```python
message = "Connexion établie"
ip = '192.168.1.1'
multiline = """
Ce texte
s'étale sur
plusieurs lignes
"""
```

**Méthodes utiles sur les strings**:

```python
texte = "  Python Rocks!  "

# Nettoyer les espaces
print(texte.strip())           # "Python Rocks!"

# Changer la casse
print(texte.upper())           # "  PYTHON ROCKS!  "
print(texte.lower())           # "  python rocks!  "

# Chercher dans la string
print("Python" in texte)       # True
print(texte.find("Rocks"))     # 9 (position du début)

# Découper
print(texte.split(" "))        # ['', '', 'Python', 'Rocks!', '', '']

# Remplacer
print(texte.replace("Rocks", "Rules"))  # "  Python Rules!  "

# Longueur
print(len(texte))              # 17

# Vérifier le contenu
email = "alice@example.com"
print(email.endswith(".com"))  # True
print(email.startswith("alice"))  # True
```

**Slicing (découper une string)**:

```python
texte = "Hello World"
# texte[start:end:step]

print(texte[0])        # "H" (premier caractère, index 0)
print(texte[-1])       # "d" (dernier caractère)
print(texte[0:5])      # "Hello"
print(texte[6:])       # "World"
print(texte[::-1])     # "dlroW olleH" (inversé!)
```

---

### Integer (int): Les entiers

Les nombres sans virgule.

```python
port = 8080
tentatives = 3
annee = 2025

# Opérations
print(10 + 3)    # 13  (addition)
print(10 - 3)    # 7   (soustraction)
print(10 * 3)    # 30  (multiplication)
print(10 / 3)    # 3.333... (division → donne un float!)
print(10 // 3)   # 3   (division entière → résultat int)
print(10 % 3)    # 1   (modulo → le reste de la division)
print(10 ** 3)   # 1000 (puissance)
```

Le **modulo** `%` est très utile. Si `x % 2 == 0`, alors x est pair. Si `x % 2 == 1`, il est impair.

---

### Float (float): Les nombres décimaux

```python
pi = 3.14159
taux = 0.95

# Arrondir
print(round(pi, 2))    # 3.14

# Attention aux imprécisions!
print(0.1 + 0.2)       # 0.30000000000000004 (!)
print(round(0.1 + 0.2, 2))  # 0.3 (solution)
```

---

### Boolean (bool): Vrai ou Faux

Seulement deux valeurs possibles: `True` ou `False`.

```python
est_connecte = True
est_admin = False

# Opérations logiques
print(True and True)    # True
print(True and False)   # False
print(True or False)    # True
print(not True)         # False

# Comparaisons → retournent des booleans
print(5 > 3)            # True
print(5 == 5)           # True
print(5 != 3)           # True
```

---

### List: La liste ordonnée

Une liste est une **collection ordonnée** d'éléments. Elle peut contenir des éléments de types différents. On la crée avec des crochets `[]`.

```python
ports_ouverts = [22, 80, 443, 8080]
noms = ["Alice", "Bob", "Charlie"]
mixte = [1, "hello", True, 3.14]  # Types différents: OK!
```

**Accéder aux éléments**:

```python
ports = [22, 80, 443, 8080]

print(ports[0])     # 22  (premier élément, index 0)
print(ports[1])     # 80
print(ports[-1])    # 8080 (dernier élément)
print(ports[1:3])   # [80, 443] (slicing)
```

**Modifier une liste**:

```python
ports = [22, 80, 443]

ports.append(8080)           # Ajouter à la fin → [22, 80, 443, 8080]
ports.insert(1, 21)          # Insérer à l'index 1 → [22, 21, 80, 443, 8080]
ports.remove(21)             # Supprimer la valeur → [22, 80, 443, 8080]
ports.pop()                  # Supprimer le dernier → [22, 80, 443]
ports.pop(0)                 # Supprimer à l'index 0 → [80, 443]

print(len(ports))            # 2 (taille de la liste)
print(443 in ports)          # True (est-ce que 443 est dans la liste?)
print(ports.index(443))      # 1 (position de 443)

ports.sort()                 # Trier → [80, 443]
ports.sort(reverse=True)     # Trier décroissant → [443, 80]
```

---

### Dictionary (dict): Les paires clé-valeur

Un dictionnaire associe des **clés** à des **valeurs**. C'est comme un annuaire: tu cherches un nom (clé) et tu trouves un numéro (valeur). On le crée avec des accolades `{}`.

```python
utilisateur = {
    "nom": "Alice",
    "age": 25,
    "email": "alice@example.com",
    "est_admin": True
}
```

**Accéder aux valeurs**:

```python
# Méthode directe (erreur si clé n'existe pas)
print(utilisateur["nom"])        # Alice

# Méthode safe (retourne None ou défaut si clé absente)
print(utilisateur.get("email"))                    # alice@example.com
print(utilisateur.get("telephone", "Non renseigné"))  # Non renseigné
```

**Modifier un dictionnaire**:

```python
# Ajouter ou modifier
utilisateur["telephone"] = "0612345678"
utilisateur["age"] = 26

# Supprimer
del utilisateur["telephone"]

# Vérifier si clé existe
print("email" in utilisateur)    # True

# Itérer
for cle in utilisateur:
    print(f"{cle}: {utilisateur[cle]}")

# Ou plus proprement
for cle, valeur in utilisateur.items():
    print(f"{cle}: {valeur}")
```

**Dictionnaires imbriqués** (très courant en cybersécurité):

```python
scan_result = {
    "target": "192.168.1.1",
    "ports": {
        22: {"service": "SSH", "state": "open"},
        80: {"service": "HTTP", "state": "open"},
        443: {"service": "HTTPS", "state": "closed"}
    },
    "os": "Linux",
    "scan_time": 3.5
}

# Accéder à des données imbriquées
print(scan_result["ports"][22]["service"])  # SSH
print(scan_result["target"])                # 192.168.1.1
```

---

### Tuple: La liste immuable

Un tuple est comme une liste mais **on ne peut pas le modifier** après création. On le crée avec des parenthèses `()`.

```python
# Utile pour des valeurs qui ne changent pas
CREDENTIALS = ("admin", "password123")
RESOLUTION = (1920, 1080)

# Accès identique à une liste
print(CREDENTIALS[0])    # admin
print(RESOLUTION[1])     # 1080

# Tuple unpacking: assigner plusieurs variables en une ligne
username, password = CREDENTIALS
width, height = RESOLUTION

print(username)    # admin
print(width)       # 1920
```

---

### Set: L'ensemble (valeurs uniques)

Un set ne contient **pas de doublons**. Pratique pour déduplication. On le crée avec des accolades `{}` (comme dict, mais sans clés).

```python
ips_visitees = {"192.168.1.1", "192.168.1.2", "192.168.1.1"}
print(ips_visitees)    # {'192.168.1.1', '192.168.1.2'} (doublon supprimé!)

# Ajouter
ips_visitees.add("10.0.0.1")

# Opérations sur ensembles
set_a = {1, 2, 3, 4}
set_b = {3, 4, 5, 6}

print(set_a & set_b)   # {3, 4}     Intersection (éléments communs)
print(set_a | set_b)   # {1,2,3,4,5,6} Union (tous les éléments)
print(set_a - set_b)   # {1, 2}     Différence (dans A mais pas B)
```

---

### None: L'absence de valeur

`None` représente "rien", "pas de valeur", "vide". Ce n'est pas `0`, ni `""`, ni `False`.

```python
resultat = None

if resultat is None:     # Toujours utiliser "is None" et pas "== None"
    print("Pas encore de résultat")
```

---

### Convertir entre types

```python
# String → Integer
age_str = "25"
age_int = int(age_str)       # 25 (integer)

# Integer → String
port = 8080
port_str = str(port)         # "8080" (string)

# String → Float
score_str = "4.9"
score_float = float(score_str)  # 4.9

# Integer → Boolean
print(bool(0))     # False (0 = False)
print(bool(1))     # True (tout nombre non-nul = True)
print(bool(""))    # False (string vide = False)
print(bool("hi"))  # True (string non-vide = True)
```

---

# 3. Les conditions: prendre des décisions

## C'est quoi une condition?

Une condition permet à ton programme de **prendre des décisions** selon la situation. "Si l'utilisateur est admin, affiche le panneau admin. Sinon, redirige vers la page d'accueil."

```
Si [condition] → Vrai:
    Exécute ce bloc
Sinon Si [autre condition] → Vrai:
    Exécute ce bloc
Sinon:
    Exécute ce bloc
```

## Structure if/elif/else

**Important**: Python utilise **l'indentation** (espaces au début de ligne) pour délimiter les blocs. Pas de `{` ou `}` comme en Java/C. Si tu oublies l'indentation, tu auras une erreur.

```python
niveau_acces = 3

if niveau_acces == 1:
    print("Accès lecture seule")
elif niveau_acces == 2:
    print("Accès lecture/écriture")
elif niveau_acces == 3:
    print("Accès administrateur")
else:
    print("Niveau d'accès inconnu")

# Affiche: Accès administrateur
```

**Règle**: Un seul bloc s'exécute. Python vérifie les conditions de haut en bas et s'arrête dès qu'une est vraie.

## Les opérateurs de comparaison

```python
x = 10
y = 5

print(x > y)     # True   (x supérieur à y)
print(x >= 10)   # True   (supérieur ou égal)
print(x < y)     # False  (inférieur)
print(x <= 9)    # False  (inférieur ou égal)
print(x == 10)   # True   (égal, attention: deux signes ==)
print(x != y)    # True   (différent)
print(x is y)    # False  (identité: même objet en mémoire)
print(5 in [1, 5, 10])  # True  (appartenance)
```

**Attention**: `=` c'est l'assignation. `==` c'est la comparaison. Confusion fréquente!

## Les opérateurs logiques

```python
age = 25
est_admin = True

# AND: les deux conditions doivent être vraies
if age >= 18 and est_admin:
    print("Accès autorisé")

# OR: au moins une condition doit être vraie
if age < 18 or age > 65:
    print("Tarif spécial")

# NOT: inverse la condition
if not est_admin:
    print("Accès refusé")

# Combinaisons complexes
tentatives = 3
ip_bloquee = False

if tentatives >= 3 and not ip_bloquee:
    print("Bloquer l'IP")
```

## Valeurs Truthy et Falsy

En Python, certaines valeurs sont considérées comme `False` même si elles ne sont pas littéralement `False`:

```python
# FALSY (considérés comme False)
print(bool(0))          # False
print(bool(0.0))        # False
print(bool(""))         # False (string vide)
print(bool([])))        # False (liste vide)
print(bool({}))         # False (dict vide)
print(bool(None))       # False

# TRUTHY (considérés comme True)
print(bool(1))          # True
print(bool(-1))         # True (tout nombre non-nul)
print(bool("hello"))    # True
print(bool([1, 2]))     # True (liste non-vide)
```

**Utilisation pratique**:

```python
ports_ouverts = []

if ports_ouverts:       # True si la liste n'est pas vide
    print("Ports ouverts trouvés!")
else:
    print("Aucun port ouvert")  # S'exécute car liste vide = False
```

## Conditions imbriquées

```python
ip = "192.168.1.1"
port = 22
authentifie = False

if ip.startswith("192.168"):
    if port == 22:
        if authentifie:
            print("Connexion SSH autorisée")
        else:
            print("Authentification requise")
    else:
        print("Port non autorisé sur ce réseau")
else:
    print("IP externe, connexion refusée")
```

---

# 4. Les boucles: répéter des actions

## C'est quoi une boucle?

Au lieu d'écrire 1000 fois la même instruction, une boucle te permet de **répéter un bloc de code** automatiquement.

## Boucle for: itérer sur une séquence

`for` parcourt chaque élément d'une liste, string, ou tout itérable:

```python
# Itérer sur une liste
ports = [22, 80, 443, 8080]

for port in ports:
    print(f"Scan du port {port}...")

# Itérer sur une string
for lettre in "Hello":
    print(lettre)    # H, e, l, l, o (un par ligne)

# Itérer sur un dictionnaire
utilisateur = {"nom": "Alice", "age": 25, "role": "admin"}

for cle in utilisateur:
    print(cle)                  # nom, age, role

for cle, valeur in utilisateur.items():
    print(f"{cle}: {valeur}")   # nom: Alice, age: 25, role: admin
```

## La fonction range()

`range()` génère une séquence de nombres. Parfait pour répéter X fois:

```python
# range(stop): de 0 à stop-1
for i in range(5):
    print(i)    # 0, 1, 2, 3, 4

# range(start, stop): de start à stop-1
for i in range(1, 6):
    print(i)    # 1, 2, 3, 4, 5

# range(start, stop, step): avec un pas
for i in range(0, 100, 10):
    print(i)    # 0, 10, 20, 30, ..., 90

# Compter à rebours
for i in range(10, 0, -1):
    print(i)    # 10, 9, 8, ..., 1

# Scanner les ports de 1 à 1024
for port in range(1, 1025):
    # scan_port(port)
    pass
```

## Boucle while: répéter tant qu'une condition est vraie

`while` répète tant que la condition est `True`. Plus flexible que `for`, mais plus risqué (risque de boucle infinie!):

```python
# Exemple simple
compteur = 0

while compteur < 5:
    print(f"Tentative {compteur + 1}")
    compteur += 1    # IMPORTANT: ne pas oublier ceci!

# Affiche: Tentative 1, Tentative 2, Tentative 3, Tentative 4, Tentative 5

# Simulation de tentatives de connexion
tentatives = 0
MAX_TENTATIVES = 3

while tentatives < MAX_TENTATIVES:
    mot_de_passe = input("Entrez votre mot de passe: ")
    
    if mot_de_passe == "secret123":
        print("Connexion réussie!")
        break    # Sortir de la boucle immédiatement
    else:
        tentatives += 1
        print(f"Mauvais mot de passe. {MAX_TENTATIVES - tentatives} essais restants.")

if tentatives == MAX_TENTATIVES:
    print("Compte bloqué!")
```

## break et continue: contrôler le flux

```python
# break: sortir immédiatement de la boucle
for port in range(1, 100):
    if port == 50:
        print("Port 50 trouvé, arrêt du scan!")
        break    # On sort de la boucle dès que port == 50
    print(f"Scanning port {port}")

# continue: passer à l'itération suivante sans exécuter le reste
for port in range(1, 20):
    if port % 2 == 0:    # Si port est pair
        continue         # Sauter les ports pairs
    print(f"Port impair: {port}")
# Affiche: 1, 3, 5, 7, 9, 11, 13, 15, 17, 19
```

## Les comprehensions: listes en une ligne

C'est une syntaxe Python très puissante et élégante pour créer des listes, dicts ou sets.

**Syntaxe**: `[expression for element in iterable if condition]`

```python
# Liste classique (longue)
carres = []
for x in range(10):
    carres.append(x ** 2)
# [0, 1, 4, 9, 16, 25, 36, 49, 64, 81]

# Même chose en une ligne avec comprehension
carres = [x ** 2 for x in range(10)]

# Avec condition: seulement les carrés des nombres pairs
carres_pairs = [x ** 2 for x in range(10) if x % 2 == 0]
# [0, 4, 16, 36, 64]

# Dict comprehension
codes_ascii = {char: ord(char) for char in "abcde"}
# {'a': 97, 'b': 98, 'c': 99, 'd': 100, 'e': 101}

# Set comprehension: longueurs uniques des mots
mots = ["chat", "chien", "oiseau", "rat"]
longueurs_uniques = {len(mot) for mot in mots}
# {3, 4, 6} (len("chat")=4, len("chien")=5, etc., sans doublons)

# Application cybersécurité
ports = range(1, 100)
ports_pairs = [p for p in ports if p % 2 == 0]
# Tous les ports pairs de 1 à 99
```

---

# 5. Les fonctions: organiser son code

## C'est quoi une fonction?

Une fonction est un **bloc de code réutilisable** qui effectue une tâche spécifique. Au lieu de réécrire le même code 10 fois, tu l'écris une fois dans une fonction et tu l'appelles quand tu en as besoin.

```
Définir une fonction = créer la recette
Appeler une fonction = cuisiner avec la recette
```

## Définir et appeler une fonction

```python
# Définition (la "recette")
def dire_bonjour():
    print("Bonjour!")

# Appel (on "cuisine")
dire_bonjour()    # Affiche: Bonjour!
dire_bonjour()    # On peut appeler autant de fois qu'on veut
```

Le mot-clé `def` lance la définition. Tout le code indenté en dessous fait partie de la fonction.

## Paramètres et arguments

Les **paramètres** sont les "ingrédients" que la fonction attend. Les **arguments** sont les valeurs concrètes qu'on lui donne:

```python
# 'nom' est un paramètre
def dire_bonjour(nom):
    print(f"Bonjour {nom}!")

# "Alice" est un argument
dire_bonjour("Alice")      # Bonjour Alice!
dire_bonjour("Bob")        # Bonjour Bob!

# Plusieurs paramètres
def afficher_info(ip, port, service):
    print(f"Port ouvert: {ip}:{port} ({service})")

afficher_info("192.168.1.1", 22, "SSH")
# Port ouvert: 192.168.1.1:22 (SSH)
```

## Valeurs par défaut

Tu peux donner une valeur par défaut à un paramètre. Si l'appelant ne fournit pas de valeur, le défaut est utilisé:

```python
def se_connecter(hote, port=22, timeout=5):
    print(f"Connexion à {hote}:{port} (timeout: {timeout}s)")

# Utiliser les défauts
se_connecter("192.168.1.1")
# Connexion à 192.168.1.1:22 (timeout: 5s)

# Override d'un paramètre
se_connecter("192.168.1.1", port=80)
# Connexion à 192.168.1.1:80 (timeout: 5s)

# Override de tout
se_connecter("192.168.1.1", port=443, timeout=10)
# Connexion à 192.168.1.1:443 (timeout: 10s)
```

## Valeur de retour

Une fonction peut **retourner** un résultat avec `return`:

```python
def calculer_aire(largeur, hauteur):
    aire = largeur * hauteur
    return aire    # Renvoyer le résultat

# Capturer le résultat
resultat = calculer_aire(10, 5)
print(resultat)    # 50

# Retourner plusieurs valeurs (via tuple)
def analyser_texte(texte):
    nb_mots = len(texte.split())
    nb_chars = len(texte)
    nb_phrases = texte.count('.')
    return nb_mots, nb_chars, nb_phrases

mots, chars, phrases = analyser_texte("Hello world. Goodbye world.")
print(f"Mots: {mots}, Chars: {chars}, Phrases: {phrases}")
# Mots: 4, Chars: 27, Phrases: 2
```

Si une fonction n'a pas de `return`, elle retourne `None` implicitement.

## Docstrings: documenter ses fonctions

Un **docstring** est une description de la fonction entre triples guillemets `"""`. C'est une excellente pratique:

```python
def scanner_port(hote, port, timeout=1):
    """
    Vérifie si un port est ouvert sur un hôte donné.
    
    Args:
        hote (str): L'adresse IP ou hostname cible
        port (int): Le numéro de port à tester
        timeout (float): Délai d'attente en secondes (défaut: 1)
    
    Returns:
        bool: True si le port est ouvert, False sinon
    
    Example:
        >>> scanner_port("192.168.1.1", 22)
        True
    """
    # Code ici...
    pass
```

## Fonctions imbriquées et portée des variables

```python
compteur_global = 0    # Variable globale

def incrementer():
    global compteur_global    # Déclarer qu'on utilise la variable globale
    compteur_global += 1

incrementer()
incrementer()
print(compteur_global)    # 2

# Variables locales: existent seulement dans la fonction
def calculer():
    resultat_local = 42    # Variable locale
    return resultat_local

print(resultat_local)    # ERREUR! 'resultat_local' n'existe pas en dehors
```

## Exemple complet: fonction de validation de mot de passe

```python
def valider_mot_de_passe(mot_de_passe):
    """
    Valide la robustesse d'un mot de passe.
    
    Returns:
        tuple: (bool, list) - (est_valide, liste des erreurs)
    """
    erreurs = []
    
    if len(mot_de_passe) < 12:
        erreurs.append("Minimum 12 caractères requis")
    
    if not any(c.isupper() for c in mot_de_passe):
        erreurs.append("Au moins une majuscule requise")
    
    if not any(c.islower() for c in mot_de_passe):
        erreurs.append("Au moins une minuscule requise")
    
    if not any(c.isdigit() for c in mot_de_passe):
        erreurs.append("Au moins un chiffre requis")
    
    caracteres_speciaux = "!@#$%^&*()_+-=[]{}|;:,.<>?"
    if not any(c in caracteres_speciaux for c in mot_de_passe):
        erreurs.append("Au moins un caractère spécial requis")
    
    est_valide = len(erreurs) == 0
    return est_valide, erreurs


# Utilisation
valide, erreurs = valider_mot_de_passe("hello")
if not valide:
    print("Mot de passe trop faible:")
    for erreur in erreurs:
        print(f"  - {erreur}")

valide, erreurs = valider_mot_de_passe("MonMotDePasse123!")
print(f"Mot de passe valide: {valide}")    # True
```

---

# 6. Les bibliothèques: réutiliser le travail des autres

## C'est quoi une bibliothèque?

Imagine que tu dois construire une maison. Tu ne vas pas forger tes propres clous et créer ton propre béton. Tu achètes les matériaux déjà fabriqués.

Une **bibliothèque** (ou module/package) c'est pareil: du code déjà écrit par d'autres développeurs que tu peux importer et utiliser dans tes scripts. Il en existe des milliers sur PyPI (Python Package Index).

## Bibliothèques Standard vs Externes

**Standard Library**: Incluse avec Python, pas besoin d'installer. Plus de 200 modules:
- `os`: Interactions avec le système d'exploitation
- `sys`: Variables et fonctions de l'interpréteur Python
- `socket`: Programmation réseau bas niveau
- `argparse`: Gestion des arguments en ligne de commande
- `logging`: Journalisation des événements
- `json`: Lecture/écriture JSON
- `re`: Expressions régulières
- `datetime`: Dates et heures
- `hashlib`: Hachage (MD5, SHA256...)

**Bibliothèques externes**: À installer avec `pip`:
- `requests`: Requêtes HTTP simplifiées
- `rich`: Output terminal coloré et formaté
- `flask`: Framework web
- `scapy`: Manipulation de paquets réseau
- `paramiko`: SSH en Python

## Installer une bibliothèque (pip)

```bash
# Installer une bibliothèque
pip install requests

# Installer une version spécifique
pip install requests==2.28.1

# Installer plusieurs bibliothèques d'un coup
pip install requests rich flask

# Lister les bibliothèques installées
pip list

# Désinstaller
pip uninstall requests

# Exporter la liste des dépendances (pour partager ton projet)
pip freeze > requirements.txt

# Installer depuis un requirements.txt
pip install -r requirements.txt
```

## Les environnements virtuels: isoler ses projets

**Problème**: Tu travailles sur deux projets Python:
- Projet A a besoin de `requests` version 2.28
- Projet B a besoin de `requests` version 2.31

Si tu installes les deux globalement, ça crée des conflits.

**Solution**: Un **environnement virtuel** crée un Python isolé par projet:

```bash
# Créer un environnement virtuel
python -m venv mon_env

# L'activer (macOS/Linux)
source mon_env/bin/activate

# L'activer (Windows)
mon_env\Scripts\activate

# Ton terminal change:
# (mon_env) $

# Maintenant pip installe DANS cet environnement
pip install requests    # Installé seulement dans mon_env

# Désactiver l'environnement
deactivate

# Supprimer l'environnement (juste supprimer le dossier)
rm -rf mon_env
```

**Règle d'or**: Crée un environnement virtuel pour CHAQUE projet Python. Ça évite tous les conflits.

## Importer des bibliothèques

Il y a trois façons d'importer:

```python
# 1. Import complet du module
import math
print(math.sqrt(25))    # 5.0
print(math.pi)          # 3.141592...

# 2. Import d'une fonction spécifique
from datetime import datetime
print(datetime.now())   # 2025-05-22 14:30:00

# 3. Import avec alias (raccourci)
import pandas as pd     # Convention: pandas s'importe toujours comme pd
import numpy as np

# Tu peux combiner
from os import path, listdir
```

## Créer ses propres modules

Un module c'est juste un fichier `.py` que tu importes dans un autre:

```python
# --- Fichier: outils_reseau.py ---
PI = 3.14159

def scanner_port(hote, port):
    """Vérifie si un port est ouvert"""
    # code...
    pass

def convertir_ip(ip_str):
    """Convertit une IP string en tuple"""
    return tuple(int(x) for x in ip_str.split('.'))
```

```python
# --- Fichier: main.py ---
import outils_reseau                # Importer le module entier

outils_reseau.scanner_port("192.168.1.1", 22)

# Ou importer seulement ce dont on a besoin
from outils_reseau import scanner_port, convertir_ip

scanner_port("192.168.1.1", 22)
ip = convertir_ip("192.168.1.1")
print(ip)    # (192, 168, 1, 1)
```

## Le bloc `if __name__ == "__main__":`

Ce bloc est fondamental dans les scripts Python:

```python
# Mon module: utils.py

def addition(a, b):
    return a + b

def multiplication(a, b):
    return a * b

# Ce bloc s'exécute SEULEMENT si on lance ce fichier directement
# Il ne s'exécute PAS si on importe ce fichier depuis un autre script
if __name__ == "__main__":
    print("Tests du module utils:")
    print(addition(2, 3))         # 5
    print(multiplication(4, 5))   # 20
```

**Pourquoi c'est important?**
- Quand Python importe un module, il exécute TOUT le code dedans
- Sans `if __name__ == "__main__":`, le code de test s'exécuterait à chaque import
- Avec ce bloc, le code de test ne s'exécute que quand tu lances directement le fichier

---

# 7. Écrire un script professionnel

## Structure d'un script Python

```
mon_script.py
├── Shebang line (optionnel)
├── Docstring du script
├── Imports (standard library, puis externe)
├── Constantes
├── Fonctions
└── Point d'entrée (if __name__ == "__main__")
```

```python
#!/usr/bin/env python3
"""
Script de scan réseau basique.
Usage: python scanner.py --target 192.168.1.1 --ports 1-100
"""

# 1. Imports standard library
import socket
import sys
import logging
import argparse

# 2. Imports bibliothèques externes
try:
    from rich.console import Console
except ImportError:
    print("Erreur: 'rich' n'est pas installé. Lancez: pip install rich")
    sys.exit(1)

# 3. Constantes
VERSION = "1.0.0"
TIMEOUT_DEFAUT = 1.0
PORTS_COMMUNS = {22: "SSH", 80: "HTTP", 443: "HTTPS", 3306: "MySQL"}

# 4. Fonctions
def setup_logging(niveau=logging.INFO):
    """Configure le système de logging."""
    logging.basicConfig(
        level=niveau,
        format='%(asctime)s - %(levelname)s - %(message)s'
    )

def scanner_port(hote, port, timeout=TIMEOUT_DEFAUT):
    """
    Vérifie si un port TCP est ouvert.
    
    Returns:
        bool: True si ouvert, False sinon
    """
    sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    sock.settimeout(timeout)
    
    try:
        result = sock.connect_ex((hote, port))
        return result == 0
    finally:
        sock.close()

# 5. Point d'entrée
if __name__ == "__main__":
    setup_logging()
    # Logique principale ici
```

## Gérer les arguments avec argparse

`argparse` est la bibliothèque standard pour gérer les arguments en ligne de commande. Elle génère automatiquement l'aide (`--help`):

```python
import argparse

def parser_arguments():
    """Configure et parse les arguments du script."""
    parser = argparse.ArgumentParser(
        description="Scanner de ports Python",
        epilog="Exemple: python scanner.py --target 192.168.1.1 --ports 22,80,443"
    )
    
    # Argument obligatoire
    parser.add_argument(
        "--target", "-t",
        required=True,
        help="Adresse IP ou hostname cible"
    )
    
    # Argument optionnel avec valeur par défaut
    parser.add_argument(
        "--ports", "-p",
        default="1-1024",
        help="Ports à scanner: '1-100' ou '22,80,443' (défaut: 1-1024)"
    )
    
    # Argument numérique
    parser.add_argument(
        "--timeout",
        type=float,
        default=1.0,
        help="Timeout en secondes (défaut: 1.0)"
    )
    
    # Flag booléen (présent = True, absent = False)
    parser.add_argument(
        "--verbose", "-v",
        action="store_true",
        help="Mode verbeux"
    )
    
    return parser.parse_args()

if __name__ == "__main__":
    args = parser_arguments()
    
    print(f"Cible: {args.target}")
    print(f"Ports: {args.ports}")
    print(f"Timeout: {args.timeout}")
    print(f"Verbose: {args.verbose}")
```

Utilisation:
```bash
python scanner.py --target 192.168.1.1 --ports 22,80,443 --verbose
python scanner.py -t 192.168.1.1 -p 1-100 -v
python scanner.py --help   # Affiche l'aide automatiquement
```

## Logging: journaliser les événements

Au lieu de `print()`, utilise `logging` pour produire des logs structurés avec des niveaux de sévérité:

```python
import logging

# Configuration (à faire une seule fois au début)
logging.basicConfig(
    level=logging.DEBUG,                           # Niveau minimum à afficher
    format='%(asctime)s - %(levelname)s - %(message)s',  # Format des messages
    handlers=[
        logging.FileHandler('scan.log'),           # Écrire dans un fichier
        logging.StreamHandler()                     # Afficher dans le terminal
    ]
)

# Utilisation
logging.debug("Message de débogage détaillé")     # Niveau le plus bas
logging.info("Scan démarré sur 192.168.1.1")      # Information normale
logging.warning("Port 23 (Telnet) trouvé ouvert") # Attention
logging.error("Connexion échouée à 10.0.0.1")    # Erreur non-fatale
logging.critical("Impossible d'ouvrir le socket") # Erreur fatale

# Hiérarchie: DEBUG < INFO < WARNING < ERROR < CRITICAL
# Si level=INFO, DEBUG ne s'affiche pas
```

## Gestion des erreurs: try/except

```python
def lire_fichier(chemin):
    """Lit un fichier de façon sécurisée."""
    try:
        with open(chemin, 'r') as fichier:
            contenu = fichier.read()
            return contenu
    except FileNotFoundError:
        print(f"Erreur: Le fichier '{chemin}' n'existe pas")
        return None
    except PermissionError:
        print(f"Erreur: Permission refusée pour '{chemin}'")
        return None
    except Exception as e:        # Capturer n'importe quelle autre erreur
        print(f"Erreur inattendue: {e}")
        return None
    finally:
        print("Tentative de lecture terminée")    # S'exécute TOUJOURS

# Sans gestion d'erreur, le script planterait si le fichier n'existe pas
contenu = lire_fichier("config.txt")
if contenu:
    print(contenu)
```

## Lire et écrire des fichiers

```python
# Lire un fichier ligne par ligne
with open('ips.txt', 'r') as fichier:
    for ligne in fichier:
        ip = ligne.strip()    # strip() supprime \n et espaces
        print(f"Scan de: {ip}")

# Lire tout le contenu d'un coup
with open('config.txt', 'r') as fichier:
    contenu = fichier.read()

# Lire toutes les lignes dans une liste
with open('ips.txt', 'r') as fichier:
    ips = [ligne.strip() for ligne in fichier.readlines()]

# Écrire dans un fichier
with open('resultats.txt', 'w') as fichier:   # 'w' écrase le fichier
    fichier.write("Port 22: Ouvert\n")
    fichier.write("Port 80: Fermé\n")

# Ajouter à un fichier existant
with open('log.txt', 'a') as fichier:         # 'a' pour append
    fichier.write("Nouveau scan effectué\n")
```

## Déboguer son code

**Méthode 1: print statements**

```python
def calculer_discount(prix, taux):
    print(f"DEBUG: prix={prix}, taux={taux}")    # Vérifier les entrées
    discount = prix * taux
    print(f"DEBUG: discount calculé={discount}")
    return prix - discount
```

**Méthode 2: Lire les tracebacks**

Quand Python plante, il affiche un traceback. Lire de bas en haut:

```
Traceback (most recent call last):
  File "scanner.py", line 42, in <module>    ← Point d'entrée
    resultat = scanner("192.168.1.1")
  File "scanner.py", line 18, in scanner     ← Appel de fonction
    sock.connect((hote, port))
TypeError: 'str' object cannot be interpreted as integer  ← L'ERREUR
```

L'erreur dit: `port` est une string, mais `connect()` attend un integer. Solution: `int(port)`.

**Méthode 3: breakpoint() (Python 3.7+)**

```python
def ma_fonction(x):
    breakpoint()    # Le programme s'arrête ici, tu peux inspecter
    return x * 2

# Dans le debugger interactif:
# n  → next (ligne suivante)
# p x → print x (afficher la valeur de x)
# c  → continue (reprendre l'exécution)
# q  → quit
```

---

# 8. Bibliothèques utiles en détail

## Le module os: Interagir avec le système

```python
import os

# Lister les fichiers d'un dossier
fichiers = os.listdir("/etc")
for f in fichiers:
    print(f)

# Construire des chemins (compatible Windows et Linux)
chemin = os.path.join("/home", "user", "documents", "scan.txt")
# Linux: /home/user/documents/scan.txt

# Vérifier l'existence
print(os.path.exists("/etc/passwd"))     # True
print(os.path.isfile("/etc/passwd"))     # True
print(os.path.isdir("/etc"))             # True

# Infos sur un fichier
taille = os.path.getsize("/etc/passwd")
print(f"Taille: {taille} bytes")

# Créer un dossier
os.makedirs("/tmp/mon_scan", exist_ok=True)   # exist_ok=True: pas d'erreur si existe déjà

# Variables d'environnement
home = os.environ.get("HOME", "/tmp")
cle_api = os.environ.get("API_KEY")

# Exécuter une commande système
os.system("ls -la")
```

## Le module sys: L'interpréteur Python

```python
import sys

# Arguments de la ligne de commande
# Si tu lances: python script.py arg1 arg2
print(sys.argv)       # ['script.py', 'arg1', 'arg2']
print(sys.argv[0])    # 'script.py' (le script lui-même)
print(sys.argv[1])    # 'arg1' (premier argument)

# Version Python
print(sys.version)    # '3.11.0 ...'

# Quitter le programme
sys.exit(0)    # 0 = succès
sys.exit(1)    # 1 = erreur

# Écrire sur stdout et stderr
sys.stdout.write("Message normal\n")
sys.stderr.write("Message d'erreur\n")
```

## Le module socket: Programmation réseau

`socket` est le module fondamental pour toute communication réseau en Python. Il fonctionne au niveau TCP/IP directement.

```python
import socket

# --- Port Scanner basique ---

def scanner_port(hote, port, timeout=1):
    """Retourne True si le port est ouvert."""
    sock = socket.socket(
        socket.AF_INET,      # IPv4
        socket.SOCK_STREAM   # TCP (utilise SOCK_DGRAM pour UDP)
    )
    sock.settimeout(timeout)
    
    try:
        result = sock.connect_ex((hote, port))
        return result == 0   # 0 = succès = port ouvert
    except socket.gaierror:
        print(f"Impossible de résoudre {hote}")
        return False
    except socket.error:
        return False
    finally:
        sock.close()    # Toujours fermer le socket!

# Utilisation
hote = "127.0.0.1"
for port in [22, 80, 443, 3306, 8080]:
    if scanner_port(hote, port):
        print(f"Port {port}: OUVERT")
    else:
        print(f"Port {port}: fermé")

# --- Résolution DNS ---

# Trouver l'IP d'un domaine
try:
    ip = socket.gethostbyname("google.com")
    print(f"IP de google.com: {ip}")
except socket.gaierror:
    print("Impossible de résoudre le nom")

# Trouver le hostname d'une IP (reverse DNS)
try:
    hostname = socket.gethostbyaddr("8.8.8.8")
    print(f"Hostname: {hostname[0]}")
except socket.herror:
    print("Pas de reverse DNS")
```

## La bibliothèque requests: HTTP simplifié

`requests` est LA bibliothèque pour faire des requêtes HTTP/HTTPS. Bien plus simple que d'utiliser `socket` ou `urllib` directement.

```python
import requests

# --- GET Request basique ---
response = requests.get("https://example.com")

print(response.status_code)         # 200
print(response.headers["Server"])   # Apache/2.4...
print(response.text[:500])          # Le HTML de la page

# --- Analyser les headers de sécurité ---
def analyser_securite(url):
    """Vérifie les headers de sécurité d'un site web."""
    try:
        response = requests.get(url, timeout=5)
    except requests.exceptions.ConnectionError:
        print(f"Impossible de se connecter à {url}")
        return
    except requests.exceptions.Timeout:
        print(f"Timeout sur {url}")
        return
    
    headers_securite = {
        "Strict-Transport-Security": "Protection HTTPS forcée",
        "Content-Security-Policy": "Protection XSS",
        "X-Frame-Options": "Protection clickjacking",
        "X-Content-Type-Options": "Protection MIME sniffing",
        "Referrer-Policy": "Contrôle referrer",
        "Permissions-Policy": "Contrôle permissions browser"
    }
    
    print(f"\nAnalyse de {url} (Status: {response.status_code})")
    print(f"Serveur: {response.headers.get('Server', 'Non divulgué')}")
    print("\nHeaders de sécurité:")
    
    for header, description in headers_securite.items():
        if header in response.headers:
            print(f"  ✓ {header}: {response.headers[header][:60]}...")
        else:
            print(f"  ✗ {header} ABSENT ({description})")

analyser_securite("https://google.com")

# --- POST Request ---
data = {"username": "admin", "password": "test"}
response = requests.post("http://example.com/login", data=data)

# --- Headers personnalisés ---
headers = {
    "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64)",
    "Authorization": "Bearer mon_token_api"
}
response = requests.get("https://api.example.com/data", headers=headers)

# --- Gérer les redirections et SSL ---
response = requests.get(
    "https://example.com",
    allow_redirects=False,    # Ne pas suivre les redirections
    verify=False,             # Ignorer les erreurs SSL (tests uniquement!)
    timeout=10
)
```

## La bibliothèque rich: Terminal coloré

`rich` transforme la sortie de tes scripts en quelque chose de professionnel et lisible.

```python
from rich.console import Console
from rich.table import Table
from rich.panel import Panel
from rich.progress import track
from rich import print as rprint

console = Console()

# --- Texte coloré et formaté ---
console.print("[bold green]Scan démarré![/bold green]")
console.print("[red]ERREUR: Connexion refusée[/red]")
console.print("[yellow]ATTENTION: Port Telnet ouvert[/yellow]")
console.print("[bold blue]Info: 3 ports ouverts trouvés[/bold blue]")

# --- Tableau professionnel ---
table = Table(title="Résultats du scan")
table.add_column("Port", style="cyan", width=8)
table.add_column("Service", style="green", width=15)
table.add_column("État", width=10)
table.add_column("Version", style="yellow")

ports_trouves = [
    (22, "SSH", "Ouvert", "OpenSSH 8.2"),
    (80, "HTTP", "Ouvert", "Nginx 1.20"),
    (443, "HTTPS", "Ouvert", "Nginx 1.20"),
    (3306, "MySQL", "Fermé", "N/A"),
]

for port, service, etat, version in ports_trouves:
    style = "green" if etat == "Ouvert" else "red"
    table.add_row(str(port), service, f"[{style}]{etat}[/{style}]", version)

console.print(table)

# --- Barre de progression ---
ports_a_scanner = range(1, 101)
resultats = []

for port in track(ports_a_scanner, description="Scanning ports..."):
    # scanner_port(port) ...
    pass

# --- Panel (encadré) ---
console.print(Panel.fit(
    "[bold green]Scan terminé![/bold green]\n3 ports ouverts sur 100 testés",
    title="Résumé",
    border_style="blue"
))
```

---

# 9. Flask: créer une app web

## C'est quoi Flask?

Flask est un **framework web minimaliste** pour Python. Il te permet de créer des sites web et APIs en quelques lignes. Contrairement à Django (qui est "batteries included"), Flask est léger et ne te force pas à utiliser une structure particulière.

En cybersécurité, Flask sert à:
- Créer des panels d'administration pour tes outils
- Simuler des serveurs web vulnérables (pour des labs)
- Créer des C2 (Command & Control) minimalistes
- Exposer des APIs pour tes scanners

## Installation et premier démarrage

```bash
# Créer l'environnement
mkdir mon_app_flask
cd mon_app_flask
python -m venv venv
source venv/bin/activate

# Installer Flask
pip install flask
```

```python
# --- app.py: Le fichier minimum Flask ---

from flask import Flask

# Créer l'application
app = Flask(__name__)

# Définir une route (URL → fonction)
@app.route('/')
def accueil():
    return '<h1>Bonjour depuis Flask!</h1>'

# Lancer l'application
if __name__ == '__main__':
    app.run(debug=True)    # debug=True: rechargement auto + messages d'erreur
```

```bash
python app.py
# Ouvre http://127.0.0.1:5000 dans le browser
```

## Les routes: mapper des URLs à des fonctions

Une **route** associe une URL à une fonction Python. Quand l'utilisateur visite cette URL, la fonction s'exécute et retourne une réponse:

```python
from flask import Flask, request

app = Flask(__name__)

@app.route('/')
def accueil():
    return '<h1>Bienvenue!</h1>'

@app.route('/about')
def a_propos():
    return '<h1>À propos de ce scanner</h1>'

# Route dynamique: la valeur dans <> devient un paramètre
@app.route('/scan/<ip_cible>')
def scanner(ip_cible):
    return f'<h1>Scan de {ip_cible}</h1>'

# Route avec type spécifié
@app.route('/port/<int:numero_port>')
def infos_port(numero_port):
    services = {22: "SSH", 80: "HTTP", 443: "HTTPS"}
    service = services.get(numero_port, "Inconnu")
    return f'<p>Port {numero_port}: {service}</p>'

# Accéder aux paramètres URL (?cle=valeur)
@app.route('/recherche')
def recherche():
    # URL: /recherche?terme=admin&limite=10
    terme = request.args.get('terme', '')
    limite = request.args.get('limite', 10, type=int)
    return f'<p>Recherche: {terme} (limite: {limite})</p>'
```

## Méthodes HTTP: GET et POST

Par défaut, les routes acceptent seulement **GET**. Pour accepter **POST** (formulaires, API), il faut le spécifier:

```python
from flask import Flask, request, redirect, url_for

app = Flask(__name__)

@app.route('/login', methods=['GET', 'POST'])
def login():
    if request.method == 'POST':
        # Récupérer les données du formulaire
        username = request.form.get('username')
        password = request.form.get('password')
        
        # Vérification (exemple simple)
        if username == "admin" and password == "secret123":
            return f'<h1>Bienvenue {username}!</h1>'
        else:
            return '<h1>Identifiants incorrects</h1>', 401
    
    # GET: Afficher le formulaire
    return '''
        <form method="post">
            <label>Nom d'utilisateur: <input type="text" name="username"></label><br>
            <label>Mot de passe: <input type="password" name="password"></label><br>
            <input type="submit" value="Connexion">
        </form>
    '''
```

## Templates Jinja2: HTML dynamique

Écrire du HTML directement dans Python est illisible. Flask utilise **Jinja2** pour séparer le Python du HTML:

**Structure du projet**:
```
mon_app/
├── app.py
└── templates/
    ├── base.html
    ├── index.html
    └── resultats.html
```

```html
<!-- templates/base.html (template parent) -->
<!DOCTYPE html>
<html>
<head>
    <title>{% block titre %}Mon Scanner{% endblock %}</title>
</head>
<body>
    <nav>
        <a href="/">Accueil</a> | <a href="/scan">Scanner</a>
    </nav>
    
    {% block contenu %}{% endblock %}
</body>
</html>
```

```html
<!-- templates/index.html (hérite de base.html) -->
{% extends "base.html" %}

{% block titre %}Accueil{% endblock %}

{% block contenu %}
<h1>Bienvenue, {{ nom_utilisateur }}!</h1>

{% if ports_ouverts %}
    <h2>Ports ouverts:</h2>
    <ul>
    {% for port in ports_ouverts %}
        <li>Port {{ port.numero }}: {{ port.service }}</li>
    {% endfor %}
    </ul>
{% else %}
    <p>Aucun port ouvert trouvé.</p>
{% endif %}
{% endblock %}
```

```python
# app.py
from flask import Flask, render_template

app = Flask(__name__)

@app.route('/')
def accueil():
    ports = [
        {"numero": 22, "service": "SSH"},
        {"numero": 80, "service": "HTTP"},
        {"numero": 443, "service": "HTTPS"}
    ]
    return render_template(
        'index.html',
        nom_utilisateur="Pierre",
        ports_ouverts=ports
    )
```

## API JSON avec Flask

Flask est aussi excellent pour créer des APIs qui retournent du JSON:

```python
from flask import Flask, jsonify, request

app = Flask(__name__)

# Base de données fictive
machines = {
    "192.168.1.1": {"os": "Linux", "ports": [22, 80]},
    "192.168.1.2": {"os": "Windows", "ports": [80, 443, 3389]},
}

@app.route('/api/machines', methods=['GET'])
def liste_machines():
    """Retourner toutes les machines."""
    return jsonify(machines)

@app.route('/api/machines/<ip>', methods=['GET'])
def infos_machine(ip):
    """Retourner les infos d'une machine spécifique."""
    if ip in machines:
        return jsonify(machines[ip])
    else:
        return jsonify({"erreur": "Machine non trouvée"}), 404

@app.route('/api/scan', methods=['POST'])
def ajouter_scan():
    """Ajouter un résultat de scan."""
    data = request.get_json()
    
    if not data or "ip" not in data:
        return jsonify({"erreur": "IP requise"}), 400
    
    ip = data["ip"]
    machines[ip] = {
        "os": data.get("os", "Inconnu"),
        "ports": data.get("ports", [])
    }
    
    return jsonify({"message": f"Machine {ip} ajoutée"}), 201

if __name__ == '__main__':
    app.run(debug=True)
```

---

# 10. Projet pratique: Port Scanner complet

## Objectif

Construire un scanner de ports complet avec:
- Arguments en ligne de commande (argparse)
- Scan de ports par range ou liste
- Output formaté avec rich
- Logging dans un fichier
- Gestion des erreurs

## Structure du projet

```
port_scanner/
├── venv/
├── scanner.py         ← Script principal
├── requirements.txt   ← pip freeze
└── README.md
```

## Le script complet

```python
#!/usr/bin/env python3
"""
Port Scanner Python - Outil pédagogique
Usage: python scanner.py --target 127.0.0.1 --start 1 --end 100
"""

import socket
import argparse
import logging
import sys
import time

from rich.console import Console
from rich.table import Table
from rich.progress import track
from rich.panel import Panel


# ── CONSTANTES ────────────────────────────────────────────────────────────────

VERSION = "1.0.0"
TIMEOUT_DEFAUT = 1.0

SERVICES_CONNUS = {
    21: "FTP",
    22: "SSH",
    23: "Telnet",
    25: "SMTP",
    53: "DNS",
    80: "HTTP",
    110: "POP3",
    143: "IMAP",
    443: "HTTPS",
    445: "SMB",
    3306: "MySQL",
    3389: "RDP",
    5432: "PostgreSQL",
    6379: "Redis",
    8080: "HTTP-Alt",
    8443: "HTTPS-Alt",
    27017: "MongoDB"
}


# ── CONFIGURATION ─────────────────────────────────────────────────────────────

def configurer_logging():
    """Configure le logging dans un fichier et dans le terminal."""
    logging.basicConfig(
        level=logging.INFO,
        format='%(asctime)s - %(levelname)s - %(message)s',
        handlers=[
            logging.FileHandler('scanner.log'),
            logging.StreamHandler()
        ]
    )


def parser_arguments():
    """Configure et parse les arguments de la ligne de commande."""
    parser = argparse.ArgumentParser(
        description=f"Port Scanner v{VERSION}",
        epilog="Exemple: python scanner.py --target 127.0.0.1 --start 1 --end 1024"
    )
    
    parser.add_argument(
        "--target", "-t",
        required=True,
        help="IP ou hostname cible"
    )
    
    parser.add_argument(
        "--start", "-s",
        type=int,
        default=1,
        help="Port de début (défaut: 1)"
    )
    
    parser.add_argument(
        "--end", "-e",
        type=int,
        default=1024,
        help="Port de fin (défaut: 1024)"
    )
    
    parser.add_argument(
        "--timeout",
        type=float,
        default=TIMEOUT_DEFAUT,
        help=f"Timeout en secondes (défaut: {TIMEOUT_DEFAUT})"
    )
    
    parser.add_argument(
        "--verbose", "-v",
        action="store_true",
        help="Mode verbeux"
    )
    
    return parser.parse_args()


# ── LOGIQUE DE SCAN ────────────────────────────────────────────────────────────

def resoudre_hote(hote):
    """
    Résout un hostname en IP.
    
    Returns:
        str: L'adresse IP, ou None si résolution échoue
    """
    try:
        ip = socket.gethostbyname(hote)
        return ip
    except socket.gaierror:
        return None


def scanner_port(hote, port, timeout):
    """
    Vérifie si un port TCP est ouvert.
    
    Returns:
        bool: True si ouvert
    """
    sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    sock.settimeout(timeout)
    
    try:
        result = sock.connect_ex((hote, port))
        return result == 0
    except socket.error:
        return False
    finally:
        sock.close()


def scanner_plage(hote, port_debut, port_fin, timeout, console):
    """
    Scanne une plage de ports et retourne les ports ouverts.
    
    Returns:
        list: Liste de dicts {port, service}
    """
    ports_ouverts = []
    plage = range(port_debut, port_fin + 1)
    
    for port in track(plage, description="[cyan]Scanning...[/cyan]"):
        if scanner_port(hote, port, timeout):
            service = SERVICES_CONNUS.get(port, "?")
            ports_ouverts.append({"port": port, "service": service})
            logging.info(f"Port ouvert: {hote}:{port} ({service})")
    
    return ports_ouverts


# ── AFFICHAGE ──────────────────────────────────────────────────────────────────

def afficher_resultats(hote, ip, ports_ouverts, duree, console):
    """Affiche les résultats dans un tableau formaté."""
    
    if not ports_ouverts:
        console.print("[yellow]Aucun port ouvert trouvé.[/yellow]")
        return
    
    table = Table(
        title=f"Résultats du scan - {hote} ({ip})",
        show_header=True,
        header_style="bold magenta"
    )
    
    table.add_column("Port", style="cyan", width=8, justify="right")
    table.add_column("Service", style="green", width=15)
    table.add_column("Risque", width=12)
    
    PORTS_RISQUES = {
        21: ("Élevé", "red"),
        23: ("Critique", "bold red"),
        445: ("Élevé", "red"),
        3389: ("Élevé", "red"),
        3306: ("Moyen", "yellow"),
        27017: ("Moyen", "yellow"),
    }
    
    for info in ports_ouverts:
        port = info["port"]
        service = info["service"]
        risque_label, risque_style = PORTS_RISQUES.get(port, ("Faible", "green"))
        
        table.add_row(
            str(port),
            service,
            f"[{risque_style}]{risque_label}[/{risque_style}]"
        )
    
    console.print(table)
    console.print(Panel.fit(
        f"[bold green]{len(ports_ouverts)} port(s) ouvert(s)[/bold green] "
        f"trouvé(s) en [cyan]{duree:.2f}s[/cyan]",
        title="Résumé"
    ))


# ── POINT D'ENTRÉE ─────────────────────────────────────────────────────────────

if __name__ == "__main__":
    configurer_logging()
    console = Console()
    args = parser_arguments()
    
    # Résolution du hostname
    ip = resoudre_hote(args.target)
    if not ip:
        console.print(f"[red]Erreur: Impossible de résoudre '{args.target}'[/red]")
        sys.exit(1)
    
    # Afficher le panneau de démarrage
    console.print(Panel.fit(
        f"[bold blue]Port Scanner v{VERSION}[/bold blue]\n"
        f"Cible: [cyan]{args.target}[/cyan] ({ip})\n"
        f"Ports: [cyan]{args.start}[/cyan] → [cyan]{args.end}[/cyan]\n"
        f"Timeout: [cyan]{args.timeout}s[/cyan]",
        title="Configuration"
    ))
    
    # Lancer le scan
    logging.info(f"Scan démarré: {args.target} ({ip}), ports {args.start}-{args.end}")
    debut = time.time()
    
    ports_ouverts = scanner_plage(ip, args.start, args.end, args.timeout, console)
    
    duree = time.time() - debut
    logging.info(f"Scan terminé: {len(ports_ouverts)} ports ouverts, durée {duree:.2f}s")
    
    # Afficher les résultats
    afficher_resultats(args.target, ip, ports_ouverts, duree, console)
```

## Utilisation

```bash
# Installer les dépendances
pip install rich

# Scanner localhost
python scanner.py --target 127.0.0.1

# Scanner une plage spécifique
python scanner.py --target 192.168.1.1 --start 1 --end 100

# Avec timeout plus court
python scanner.py --target 192.168.1.1 --end 100 --timeout 0.5

# Voir l'aide
python scanner.py --help
```

---