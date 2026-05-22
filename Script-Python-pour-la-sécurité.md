# Python Scripting for Security — Mon wiki personnel

**Module**: Web Security — Python Scripting for Security
**Formation**: Jedha Cybersecurity Fullstack

---

## Pourquoi j'apprends Python en cybersécurité

Python est le langage de référence en sécurité offensive et défensive. Les outils que j'utilise au quotidien (scanners, exploits, parseurs de logs, automatisation) sont très souvent écrits en Python. Apprendre à scripter me permet de comprendre ces outils de l'intérieur, de les modifier, et d'en créer de nouveaux adaptés à mes besoins.

Ce wiki rassemble tout ce que j'ai appris dans ce module: les bases du langage, la gestion des bibliothèques, l'écriture de scripts professionnels et la création d'applications web avec Flask.

---

## Table des matières

1. [Les variables](#1-les-variables)
2. [Les types de données](#2-les-types-de-données)
3. [Les conditions](#3-les-conditions)
4. [Les boucles](#4-les-boucles)
5. [Les fonctions](#5-les-fonctions)
6. [Les bibliothèques et modules](#6-les-bibliothèques-et-modules)
7. [Écrire un script professionnel](#7-écrire-un-script-professionnel)
8. [Bibliothèques utiles en détail](#8-bibliothèques-utiles-en-détail)
9. [Flask: créer une application web](#9-flask-créer-une-application-web)
10. [Projet pratique: Port Scanner complet](#10-projet-pratique-port-scanner-complet)

---

# 1. Les variables

## Ce que j'ai compris

Une variable est une boîte en mémoire avec un label. Je lui donne un nom, je lui assigne une valeur, et je peux réutiliser cette valeur partout dans mon code en citant simplement son nom. En Python, je n'ai pas besoin de déclarer le type à l'avance: Python le détecte tout seul.

```python
# Je crée des variables simplement en assignant
prenom = "Alice"
age = 25
salaire = 3500.50
est_admin = True
```

## Comment je les crée et les modifie

Le signe `=` est l'opérateur d'assignation. Il ne veut pas dire "égal" comme en maths: il veut dire "mets cette valeur dans cette boîte".

```python
# Création
compteur = 0

# Modification
compteur = 5

# Incrément (raccourci pratique)
compteur += 3   # Équivalent à: compteur = compteur + 3
# compteur vaut maintenant 8
```

## Comment j'affiche les variables

J'utilise `print()` avec les **f-strings** (le `f` devant les guillemets). C'est la méthode que je préfère: elle est lisible et puissante.

```python
username = "pierrem"
port = 8080
ip = "192.168.1.1"

print(f"Connexion de {username} vers {ip}:{port}")
# Affiche: Connexion de pierrem vers 192.168.1.1:8080
```

## Mes conventions de nommage

J'utilise le **snake_case** (tout en minuscules, mots séparés par `_`). Pour les constantes, j'utilise les MAJUSCULES.

```python
# Bon: descriptif et snake_case
ip_cible = "192.168.1.1"
nb_tentatives = 3
temps_de_scan = 3.5

# Constantes: MAJUSCULES
TIMEOUT_MAX = 30
PORT_SSH = 22

# À éviter: noms cryptiques
t = 3.5      # Qu'est-ce que t?
x = "192.168.1.1"
```

---

# 2. Les types de données

## Ce que j'ai compris

Chaque valeur a un **type** qui détermine ce qu'elle représente et ce que je peux faire avec. Python gère les types automatiquement. Je peux vérifier le type avec `type()`.

```python
print(type("Alice"))   # <class 'str'>
print(type(42))        # <class 'int'>
print(type(3.14))      # <class 'float'>
print(type(True))      # <class 'bool'>
```

---

## String (str): le texte

Une string est une séquence de caractères. C'est le type que j'utilise pour les IPs, les noms d'utilisateurs, les commandes, les résultats de scan.

```python
ip = "192.168.1.1"
message = 'Connexion établie'
multiline = """
Ce texte
s'étale sur
plusieurs lignes
"""
```

### Les méthodes que j'utilise le plus

```python
texte = "  Bonjour Monde!  "

# Nettoyer les espaces et sauts de ligne (très utile pour lire des fichiers)
print(texte.strip())              # "Bonjour Monde!"

# Changer la casse
print(texte.upper())              # "  BONJOUR MONDE!  "
print(texte.lower())              # "  bonjour monde!  "

# Chercher une sous-chaîne
print("Monde" in texte)           # True
print(texte.find("Monde"))        # 10 (position)

# Découper (utile pour parser des logs)
ligne = "alice:x:1000:1000:/home/alice:/bin/bash"
champs = ligne.split(":")
print(champs[0])                  # alice
print(champs[5])                  # /home/alice

# Remplacer
print(texte.replace("Monde", "Pierre"))  # "  Bonjour Pierre!  "

# Vérifier
email = "alice@example.com"
print(email.endswith(".com"))     # True
print(email.startswith("alice"))  # True

# Longueur
print(len(texte))                 # 18
```

### Le slicing: couper une string

```python
texte = "Hello World"

print(texte[0])       # "H"    (premier caractère, index 0)
print(texte[-1])      # "d"    (dernier caractère)
print(texte[0:5])     # "Hello"
print(texte[6:])      # "World"
print(texte[:5])      # "Hello"
print(texte[::-1])    # "dlroW olleH" (renversé, utile pour des tricks)
```

---

## Integer (int): les entiers

Les nombres entiers, sans virgule. Je les utilise pour les ports, les IDs, les compteurs.

```python
port = 8080
nb_tentatives = 3

# Opérations
print(10 + 3)    # 13   addition
print(10 - 3)    # 7    soustraction
print(10 * 3)    # 30   multiplication
print(10 / 3)    # 3.333... (donne un float!)
print(10 // 3)   # 3    division entière (résultat arrondi)
print(10 % 3)    # 1    modulo (reste de la division)
print(10 ** 3)   # 1000 puissance
```

Le **modulo** `%` est très pratique. `x % 2 == 0` veut dire que x est pair.

---

## Float (float): les décimaux

Les nombres avec virgule. Je les utilise pour les timeouts, les scores, les métriques.

```python
timeout = 0.5
score = 4.9

# Arrondir
print(round(3.14159, 2))    # 3.14

# Piège à connaître
print(0.1 + 0.2)            # 0.30000000000000004 (!)
print(round(0.1 + 0.2, 2))  # 0.3 (la solution)
```

---

## Boolean (bool): vrai ou faux

Seulement deux valeurs possibles: `True` ou `False`. Le résultat de toute comparaison est un boolean.

```python
est_connecte = True
est_admin = False

# Opérateurs logiques
print(True and True)    # True
print(True and False)   # False
print(True or False)    # True
print(not True)         # False

# Toute comparaison donne un boolean
print(5 > 3)    # True
print(5 == 3)   # False
print(5 != 3)   # True
```

---

## List: la liste ordonnée

Une liste est une collection ordonnée d'éléments, modifiable. Je l'utilise pour stocker des listes de ports, d'IPs, de résultats de scan.

```python
ports_ouverts = [22, 80, 443, 8080]
ips = ["192.168.1.1", "192.168.1.2", "10.0.0.1"]
```

### Accéder aux éléments

```python
ports = [22, 80, 443, 8080]

print(ports[0])     # 22    (index commence à 0)
print(ports[-1])    # 8080  (dernier élément)
print(ports[1:3])   # [80, 443] (slicing)
```

### Modifier une liste

```python
ports = [22, 80, 443]

ports.append(8080)        # Ajouter à la fin → [22, 80, 443, 8080]
ports.insert(1, 21)       # Insérer à l'index 1 → [22, 21, 80, 443, 8080]
ports.remove(21)          # Supprimer par valeur → [22, 80, 443, 8080]
ports.pop()               # Supprimer le dernier → [22, 80, 443]
ports.pop(0)              # Supprimer à l'index 0 → [80, 443]

print(len(ports))         # 2
print(443 in ports)       # True
ports.sort()              # Trier → [80, 443]
ports.sort(reverse=True)  # Décroissant → [443, 80]
```

---

## Dictionary (dict): les paires clé-valeur

Un dictionnaire associe des clés à des valeurs. C'est le type que j'utilise le plus pour structurer des données (résultats de scan, infos sur un hôte, configuration).

```python
hote = {
    "ip": "192.168.1.1",
    "os": "Linux",
    "ports_ouverts": [22, 80, 443],
    "est_vulnérable": True
}
```

### Accéder aux valeurs

```python
# Accès direct (plante si la clé n'existe pas)
print(hote["ip"])                          # 192.168.1.1

# Accès sécurisé avec get() (retourne None ou un défaut)
print(hote.get("version_os"))              # None
print(hote.get("version_os", "Inconnu"))   # Inconnu
```

### Modifier un dictionnaire

```python
# Ajouter ou modifier
hote["hostname"] = "webserver01"
hote["os"] = "Ubuntu 22.04"

# Supprimer
del hote["hostname"]

# Vérifier si une clé existe
print("ip" in hote)    # True

# Itérer
for cle, valeur in hote.items():
    print(f"{cle}: {valeur}")
```

### Dictionnaires imbriqués

C'est la structure que j'utilise pour modéliser des résultats de scan complets:

```python
scan_result = {
    "target": "192.168.1.1",
    "scan_time": 3.5,
    "ports": {
        22:  {"service": "SSH",   "state": "open",   "version": "OpenSSH 8.2"},
        80:  {"service": "HTTP",  "state": "open",   "version": "Nginx 1.20"},
        443: {"service": "HTTPS", "state": "closed", "version": ""}
    }
}

# Accéder aux données imbriquées
print(scan_result["ports"][22]["service"])   # SSH
print(scan_result["target"])                 # 192.168.1.1
```

---

## Tuple: la liste immuable

Un tuple est comme une liste, mais on ne peut pas le modifier après création. J'utilise les tuples pour les valeurs qui ne doivent pas changer.

```python
CREDENTIALS = ("admin", "password123")
RESOLUTION = (1920, 1080)

# Tuple unpacking: assigner plusieurs variables en une ligne
username, password = CREDENTIALS
width, height = RESOLUTION

print(username)   # admin
print(width)      # 1920
```

---

## Set: l'ensemble sans doublons

Un set stocke des valeurs **uniques**. Parfait pour dédupliquer des IPs ou des résultats.

```python
ips_vues = {"192.168.1.1", "192.168.1.2", "192.168.1.1"}
print(ips_vues)    # {'192.168.1.1', '192.168.1.2'} (doublon supprimé)

ips_vues.add("10.0.0.1")

# Opérations ensemblistes
reseau_a = {"192.168.1.1", "192.168.1.2", "10.0.0.1"}
reseau_b = {"192.168.1.2", "10.0.0.1", "172.16.0.1"}

print(reseau_a & reseau_b)    # Intersection: {'192.168.1.2', '10.0.0.1'}
print(reseau_a | reseau_b)    # Union: tous les hôtes
print(reseau_a - reseau_b)    # Différence: {'192.168.1.1'}
```

---

## None: l'absence de valeur

`None` représente "rien". Ce n'est pas `0`, ni `""`, ni `False`.

```python
resultat = None

# Toujours comparer avec "is", pas "=="
if resultat is None:
    print("Pas encore de résultat")
```

---

## Conversion entre types

```python
# String → Integer (utile pour parser des arguments CLI)
port_str = "8080"
port_int = int(port_str)       # 8080

# Integer → String
port = 443
port_str = str(port)           # "443"

# String → Float
score_str = "4.9"
score_float = float(score_str) # 4.9

# Valeurs truthy/falsy: ce qui est considéré comme False
print(bool(0))      # False
print(bool(""))     # False (string vide)
print(bool([]))     # False (liste vide)
print(bool(None))   # False
# Tout le reste est True
```

---

# 3. Les conditions

## Ce que j'ai compris

Les conditions permettent à mon programme de prendre des décisions. Je teste une expression: si elle est vraie, j'exécute un bloc de code; sinon j'en exécute un autre. **L'indentation est obligatoire** en Python pour délimiter les blocs.

## Structure if/elif/else

```python
niveau_acces = 3

if niveau_acces == 1:
    print("Lecture seule")
elif niveau_acces == 2:
    print("Lecture et écriture")
elif niveau_acces == 3:
    print("Administrateur")
else:
    print("Niveau inconnu")

# Un seul bloc s'exécute: Python s'arrête dès qu'une condition est vraie
```

## Les opérateurs de comparaison

```python
x = 10

print(x > 5)      # True   supérieur
print(x >= 10)    # True   supérieur ou égal
print(x < 5)      # False  inférieur
print(x == 10)    # True   égal (deux signes ==, pas un seul!)
print(x != 5)     # True   différent
print(x is x)     # True   même objet en mémoire
print(5 in [1, 5, 10])   # True   appartenance
```

**Attention**: `=` c'est l'assignation. `==` c'est la comparaison. C'est une erreur que je fais encore parfois.

## Les opérateurs logiques

```python
age = 25
est_admin = True

# AND: les DEUX conditions doivent être vraies
if age >= 18 and est_admin:
    print("Accès autorisé")

# OR: AU MOINS UNE condition doit être vraie
if age < 18 or est_admin:
    print("Accès possible")

# NOT: inverse la condition
if not est_admin:
    print("Accès refusé")
```

## Les valeurs truthy et falsy

En Python, certaines valeurs sont considérées comme `False` sans être littéralement `False`:

```python
# Ces valeurs sont FALSY (considérées False dans un if)
if not 0:        print("0 est falsy")
if not "":       print("string vide est falsy")
if not []:       print("liste vide est falsy")
if not {}:       print("dict vide est falsy")
if not None:     print("None est falsy")

# Application pratique
ports_ouverts = []

if ports_ouverts:
    print("Des ports ouverts ont été trouvés")
else:
    print("Aucun port ouvert")   # S'exécute car liste vide = False
```

---

# 4. Les boucles

## Ce que j'ai compris

Les boucles me permettent de répéter un bloc de code sans le réécrire. En cybersécurité, c'est fondamental: scanner 65535 ports, parcourir une liste d'IPs, lire un fichier ligne par ligne.

## Boucle for: parcourir une séquence

`for` parcourt chaque élément d'un itérable (liste, string, dict, range...).

```python
# Parcourir une liste
ports = [22, 80, 443, 8080]
for port in ports:
    print(f"Scan du port {port}")

# Parcourir une string caractère par caractère
for char in "Hello":
    print(char)   # H, e, l, l, o

# Parcourir un dictionnaire
hote = {"ip": "192.168.1.1", "os": "Linux", "open_ports": 3}
for cle, valeur in hote.items():
    print(f"{cle}: {valeur}")
```

## La fonction range()

`range()` génère une séquence de nombres. Je l'utilise pour les boucles comptées.

```python
# range(stop): de 0 à stop-1
for i in range(5):
    print(i)    # 0, 1, 2, 3, 4

# range(start, stop): de start à stop-1
for i in range(1, 6):
    print(i)    # 1, 2, 3, 4, 5

# range(start, stop, step): avec un pas
for port in range(1, 1025):    # Scanner les 1024 premiers ports
    pass

# Compter à rebours
for i in range(10, 0, -1):
    print(i)    # 10, 9, 8, ..., 1
```

## Boucle while: répéter tant qu'une condition est vraie

`while` est plus flexible que `for`, mais plus risqué: si j'oublie de modifier la condition, j'ai une boucle infinie.

```python
tentatives = 0
MAX = 3

while tentatives < MAX:
    mot_de_passe = input("Mot de passe: ")
    
    if mot_de_passe == "secret":
        print("Connexion réussie!")
        break    # Sortir immédiatement de la boucle
    
    tentatives += 1    # IMPORTANT: ne pas oublier ceci!
    restants = MAX - tentatives
    print(f"Mauvais mot de passe. {restants} essai(s) restant(s).")

if tentatives == MAX:
    print("Compte bloqué!")
```

## break et continue

```python
# break: sortir immédiatement de la boucle
for port in range(1, 1025):
    if port == 443:
        print(f"Port {port} trouvé, arrêt.")
        break

# continue: passer à l'itération suivante
for port in range(1, 20):
    if port % 2 == 0:
        continue    # Ignorer les ports pairs
    print(f"Port impair: {port}")
```

## Les comprehensions: créer des listes en une ligne

C'est une syntaxe Python très pythonique. Au lieu d'une boucle + append, je crée la liste directement.

```python
# Syntaxe: [expression for element in iterable if condition]

# Liste classique (plusieurs lignes)
carres = []
for x in range(10):
    carres.append(x ** 2)

# Même chose en une ligne
carres = [x ** 2 for x in range(10)]
# [0, 1, 4, 9, 16, 25, 36, 49, 64, 81]

# Avec filtre: seulement les carrés des nombres pairs
carres_pairs = [x ** 2 for x in range(10) if x % 2 == 0]
# [0, 4, 16, 36, 64]

# Dict comprehension
codes_ascii = {char: ord(char) for char in "abcde"}
# {'a': 97, 'b': 98, 'c': 99, 'd': 100, 'e': 101}

# Set comprehension: longueurs uniques
mots = ["chat", "chien", "rat", "oiseau"]
longueurs = {len(mot) for mot in mots}
# {3, 4, 6}

# Application cybersécurité: filtrer les ports à risque
ports_scan = [21, 22, 23, 80, 443, 3389]
ports_risques = [p for p in ports_scan if p in [21, 23, 3389]]
# [21, 23, 3389]
```

---

# 5. Les fonctions

## Ce que j'ai compris

Une fonction est un bloc de code réutilisable qui effectue une tâche spécifique. Au lieu de réécrire la même logique plusieurs fois, je l'écris une seule fois dans une fonction et je l'appelle quand j'en ai besoin. C'est aussi ce qui me permet de rendre mon code lisible et maintenable.

## Définir et appeler une fonction

```python
# Définition (le mot-clé def, nom, parenthèses, deux-points)
def dire_bonjour():
    print("Bonjour!")

# Appel
dire_bonjour()    # Bonjour!
dire_bonjour()    # On peut appeler autant de fois qu'on veut
```

## Paramètres et arguments

```python
# 'nom' est un paramètre (variable de la définition)
def saluer(nom):
    print(f"Bonjour {nom}!")

# "Alice" est un argument (valeur concrète passée à l'appel)
saluer("Alice")   # Bonjour Alice!
saluer("Bob")     # Bonjour Bob!

# Plusieurs paramètres
def afficher_port_ouvert(ip, port, service):
    print(f"Port ouvert: {ip}:{port} ({service})")

afficher_port_ouvert("192.168.1.1", 22, "SSH")
# Port ouvert: 192.168.1.1:22 (SSH)
```

## Valeurs par défaut

```python
def se_connecter(hote, port=22, timeout=5):
    print(f"Connexion à {hote}:{port} (timeout: {timeout}s)")

# Sans override: utilise les défauts
se_connecter("192.168.1.1")
# Connexion à 192.168.1.1:22 (timeout: 5s)

# Avec override partiel
se_connecter("192.168.1.1", port=80)
# Connexion à 192.168.1.1:80 (timeout: 5s)

# Avec override total
se_connecter("192.168.1.1", port=443, timeout=10)
# Connexion à 192.168.1.1:443 (timeout: 10s)
```

## La valeur de retour (return)

```python
def scanner_port(hote, port, timeout=1):
    """Retourne True si le port est ouvert."""
    import socket
    sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    sock.settimeout(timeout)
    result = sock.connect_ex((hote, port))
    sock.close()
    return result == 0    # Retourne True ou False

# Capturer le résultat
est_ouvert = scanner_port("127.0.0.1", 22)
if est_ouvert:
    print("Port 22 ouvert!")

# Retourner plusieurs valeurs (via tuple)
def analyser_ip(ip):
    octets = ip.split(".")
    est_privee = ip.startswith(("10.", "192.168.", "172."))
    return len(octets) == 4, est_privee

est_valide, est_privee = analyser_ip("192.168.1.1")
print(f"Valide: {est_valide}, Privée: {est_privee}")
# Valide: True, Privée: True
```

## Les docstrings: documenter ses fonctions

```python
def valider_mot_de_passe(mot_de_passe):
    """
    Vérifie la robustesse d'un mot de passe.

    Args:
        mot_de_passe (str): Le mot de passe à valider.

    Returns:
        tuple: (bool, list) — (est_valide, liste des erreurs)

    Example:
        >>> valide, erreurs = valider_mot_de_passe("MonMdp123!")
        >>> print(valide)
        True
    """
    erreurs = []

    if len(mot_de_passe) < 12:
        erreurs.append("Minimum 12 caractères requis")

    if not any(c.isupper() for c in mot_de_passe):
        erreurs.append("Au moins une majuscule requise")

    if not any(c.isdigit() for c in mot_de_passe):
        erreurs.append("Au moins un chiffre requis")

    speciaux = "!@#$%^&*()_+-=[]{}|;:,.<>?"
    if not any(c in speciaux for c in mot_de_passe):
        erreurs.append("Au moins un caractère spécial requis")

    return len(erreurs) == 0, erreurs


valide, erreurs = valider_mot_de_passe("hello")
if not valide:
    for e in erreurs:
        print(f"  - {e}")
```

---

# 6. Les bibliothèques et modules

## Ce que j'ai compris

Une bibliothèque est du code déjà écrit par d'autres développeurs que je peux importer et utiliser dans mes scripts. Il y en a deux catégories:

- **Standard Library**: Incluse avec Python, rien à installer
- **Bibliothèques externes**: À installer avec `pip` depuis PyPI

## Installer avec pip

```bash
# Installer
pip install requests

# Version spécifique
pip install requests==2.28.1

# Lister ce qui est installé
pip list

# Désinstaller
pip uninstall requests

# Exporter la liste pour partager le projet
pip freeze > requirements.txt

# Installer depuis un requirements.txt
pip install -r requirements.txt
```

## Les environnements virtuels: isoler ses projets

**Le problème que j'ai compris**: Si deux projets nécessitent des versions différentes de la même bibliothèque et que j'installe tout globalement, il y a conflit.

**La solution**: Un environnement virtuel crée une installation Python isolée par projet.

```bash
# Créer l'environnement virtuel dans le dossier du projet
python -m venv venv

# Activer (macOS/Linux)
source venv/bin/activate
# Le prompt change: (venv) $

# Activer (Windows)
venv\Scripts\activate

# Maintenant pip installe DANS ce venv seulement
pip install flask

# Désactiver
deactivate

# Supprimer (juste effacer le dossier)
rm -rf venv
```

**Ma règle**: Je crée un venv pour chaque projet Python. Toujours.

## Importer des bibliothèques

```python
# 1. Import complet du module
import math
print(math.sqrt(25))    # 5.0
print(math.pi)          # 3.14159...

# 2. Import d'une fonction spécifique
from datetime import datetime
print(datetime.now())   # 2025-05-22 14:30:00

# 3. Import avec alias (raccourci)
import pandas as pd    # Convention: toujours "pd" pour pandas
```

## Créer mes propres modules

Un module c'est un fichier `.py` que j'importe dans un autre. Quand mes scripts grossissent, je les sépare en modules.

```python
# --- outils_reseau.py ---
PORTS_COURANTS = {22: "SSH", 80: "HTTP", 443: "HTTPS"}

def resoudre_hostname(hote):
    """Retourne l'IP d'un hostname."""
    import socket
    return socket.gethostbyname(hote)
```

```python
# --- main.py ---
import outils_reseau

ip = outils_reseau.resoudre_hostname("google.com")
print(ip)

# Ou importer seulement ce dont j'ai besoin
from outils_reseau import PORTS_COURANTS, resoudre_hostname
```

## Le bloc if __name__ == "__main__":

Ce bloc est fondamental. Je l'utilise systématiquement dans mes scripts:

```python
# utils.py

def addition(a, b):
    return a + b

# Ce bloc s'exécute SEULEMENT si je lance ce fichier directement:
# python utils.py
#
# Il ne s'exécute PAS si quelqu'un importe ce fichier:
# import utils
if __name__ == "__main__":
    print(addition(2, 3))    # Test local
```

Sans ce bloc, le code de test s'exécuterait automatiquement à chaque import du module.

---

# 7. Écrire un script professionnel

## La structure que j'utilise

```python
#!/usr/bin/env python3
"""
Description du script.
Usage: python mon_script.py --target 192.168.1.1
"""

# 1. Imports standard library
import socket
import sys
import logging
import argparse

# 2. Imports bibliothèques externes
from rich.console import Console

# 3. Constantes
VERSION = "1.0.0"
TIMEOUT = 1.0

# 4. Fonctions
def ma_fonction():
    pass

# 5. Point d'entrée
if __name__ == "__main__":
    # Logique principale
    pass
```

## argparse: gérer les arguments CLI

`argparse` me permet de créer des interfaces en ligne de commande professionnelles avec validation et aide automatique.

```python
import argparse

def parser_arguments():
    parser = argparse.ArgumentParser(
        description="Mon scanner de ports",
        epilog="Exemple: python scanner.py --target 192.168.1.1 --ports 1-100"
    )

    # Argument obligatoire
    parser.add_argument("--target", "-t", required=True,
                        help="IP ou hostname cible")

    # Argument optionnel avec défaut
    parser.add_argument("--ports", "-p", default="1-1024",
                        help="Plage de ports (défaut: 1-1024)")

    # Argument numérique
    parser.add_argument("--timeout", type=float, default=1.0,
                        help="Timeout en secondes (défaut: 1.0)")

    # Flag booléen
    parser.add_argument("--verbose", "-v", action="store_true",
                        help="Mode verbeux")

    return parser.parse_args()

if __name__ == "__main__":
    args = parser_arguments()
    print(f"Cible: {args.target}")
    print(f"Ports: {args.ports}")
    print(f"Verbose: {args.verbose}")
```

```bash
python scanner.py --target 192.168.1.1 --ports 22,80,443 --verbose
python scanner.py --help   # Affiche l'aide générée automatiquement
```

## logging: journaliser les événements

Au lieu de `print()` partout, j'utilise `logging` pour avoir des logs propres avec niveaux de sévérité.

```python
import logging

logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(levelname)s - %(message)s',
    handlers=[
        logging.FileHandler('scan.log'),    # Dans un fichier
        logging.StreamHandler()             # Dans le terminal
    ]
)

logging.debug("Message de debug (pas affiché si level=INFO)")
logging.info("Scan démarré sur 192.168.1.1")
logging.warning("Port Telnet ouvert (risque!)")
logging.error("Connexion échouée")
logging.critical("Erreur fatale")

# Hiérarchie: DEBUG < INFO < WARNING < ERROR < CRITICAL
# Si level=INFO, les DEBUG ne s'affichent pas
```

## Gestion des erreurs: try/except

```python
def lire_fichier_ips(chemin):
    try:
        with open(chemin, 'r') as f:
            return [ligne.strip() for ligne in f.readlines()]
    except FileNotFoundError:
        print(f"Erreur: {chemin} n'existe pas")
        return []
    except PermissionError:
        print(f"Erreur: Permission refusée pour {chemin}")
        return []
    except Exception as e:
        print(f"Erreur inattendue: {e}")
        return []
    finally:
        print("Tentative de lecture terminée")  # S'exécute TOUJOURS
```

## Lire et écrire des fichiers

```python
# Lire ligne par ligne (le plus courant pour les logs/listes d'IPs)
with open('ips.txt', 'r') as f:
    for ligne in f:
        ip = ligne.strip()
        print(f"Scan de: {ip}")

# Lire toutes les lignes dans une liste
with open('ips.txt', 'r') as f:
    ips = [ligne.strip() for ligne in f.readlines()]

# Écrire (écrase le fichier)
with open('resultats.txt', 'w') as f:
    f.write("Port 22: Ouvert\n")
    f.write("Port 80: Ouvert\n")

# Ajouter à un fichier existant
with open('log.txt', 'a') as f:
    f.write("Nouveau scan terminé\n")
```

## Déboguer son code

**Méthode 1: print temporaires**
```python
def calculer_discount(prix, taux):
    print(f"DEBUG: prix={prix}, taux={taux}")
    discount = prix * taux
    print(f"DEBUG: discount={discount}")
    return prix - discount
```

**Méthode 2: Lire le traceback de bas en haut**
```
Traceback (most recent call last):
  File "scanner.py", line 42, in <module>
    resultat = scanner("192.168.1.1")
  File "scanner.py", line 18, in scanner
    sock.connect((hote, port))
TypeError: 'str' object cannot be interpreted as integer
```
L'erreur est en bas: `port` est une string, `connect()` veut un int. Solution: `int(port)`.

**Méthode 3: breakpoint() (Python 3.7+)**
```python
def ma_fonction(data):
    breakpoint()    # Le programme s'arrête ici, je peux inspecter
    return data * 2
# Dans le debugger: n=next, p variable=print, c=continue, q=quit
```

---

# 8. Bibliothèques utiles en détail

## os: interagir avec le système

```python
import os

# Lister les fichiers d'un dossier
for item in os.listdir("/etc"):
    chemin = os.path.join("/etc", item)
    if os.path.isfile(chemin):
        taille = os.path.getsize(chemin)
        print(f"Fichier: {item} ({taille} bytes)")
    else:
        print(f"Dossier: {item}/")

# Vérifications
print(os.path.exists("/etc/passwd"))    # True
print(os.path.isfile("/etc/passwd"))    # True
print(os.path.isdir("/etc"))            # True

# Construire des chemins (compatible Windows/Linux)
chemin = os.path.join("/home", "pierre", "scan.txt")

# Variables d'environnement (pour les secrets)
cle_api = os.environ.get("API_KEY")

# Créer un dossier
os.makedirs("/tmp/mon_scan", exist_ok=True)
```

## sys: l'interpréteur Python

```python
import sys

# Arguments de la ligne de commande
# Lancement: python script.py 192.168.1.1 22
print(sys.argv)     # ['script.py', '192.168.1.1', '22']
print(sys.argv[0])  # 'script.py'
print(sys.argv[1])  # '192.168.1.1'

# Quitter le programme
sys.exit(0)    # 0 = succès
sys.exit(1)    # 1 = erreur
```

## argparse: arguments CLI (module dédié)

Déjà couvert dans la partie 7. C'est la bibliothèque que j'utilise pour toutes mes interfaces CLI.

## logging: journalisation (module dédié)

Déjà couvert dans la partie 7.

## socket: programmation réseau bas niveau

`socket` est le module fondamental pour toute communication réseau. Il me permet de créer des connexions TCP/UDP directement.

```python
import socket
import time

def scanner_port(hote, port, timeout=1):
    """Retourne True si le port TCP est ouvert."""
    sock = socket.socket(
        socket.AF_INET,      # IPv4
        socket.SOCK_STREAM   # TCP
    )
    sock.settimeout(timeout)

    try:
        result = sock.connect_ex((hote, port))
        return result == 0    # 0 = connexion réussie = port ouvert
    except socket.gaierror:
        return False
    except socket.error:
        return False
    finally:
        sock.close()    # Toujours fermer le socket

# Résolution DNS
try:
    ip = socket.gethostbyname("google.com")
    print(f"IP: {ip}")
except socket.gaierror:
    print("Résolution impossible")

# Scan des ports courants
PORTS_COURANTS = {21: "FTP", 22: "SSH", 23: "Telnet",
                  80: "HTTP", 443: "HTTPS", 3306: "MySQL", 3389: "RDP"}

hote = "127.0.0.1"
for port, service in PORTS_COURANTS.items():
    if scanner_port(hote, port):
        print(f"  OUVERT  {port}/{service}")
```

## requests: requêtes HTTP

`requests` simplifie énormément les requêtes HTTP par rapport à d'utiliser `socket` directement. C'est la bibliothèque que j'utilise pour interagir avec des APIs et tester des applications web.

```python
import requests

# GET basique
response = requests.get("https://example.com", timeout=5)
print(response.status_code)                # 200
print(response.headers.get("Server"))     # Apache/2.4...

# Analyser les headers de sécurité d'un site
def analyser_headers_securite(url):
    try:
        r = requests.get(url, timeout=5)
    except requests.exceptions.ConnectionError:
        print("Impossible de se connecter")
        return

    headers_a_verifier = {
        "Strict-Transport-Security": "HSTS",
        "Content-Security-Policy": "CSP",
        "X-Frame-Options": "Anti-clickjacking",
        "X-Content-Type-Options": "Anti-MIME sniffing"
    }

    print(f"Analyse de {url} (Status: {r.status_code})")
    for header, description in headers_a_verifier.items():
        if header in r.headers:
            print(f"  ✓ {header} présent")
        else:
            print(f"  ✗ {header} ABSENT ({description})")

analyser_headers_securite("https://google.com")

# POST (formulaire)
data = {"username": "admin", "password": "test"}
r = requests.post("http://example.com/login", data=data)
print(r.status_code)

# Avec headers personnalisés
headers = {"User-Agent": "Mozilla/5.0", "Authorization": "Bearer TOKEN"}
r = requests.get("https://api.example.com/data", headers=headers)
```

## rich: output terminal coloré

`rich` transforme mes scripts en outils visuellement propres et professionnels.

```python
from rich.console import Console
from rich.table import Table
from rich.panel import Panel
from rich.progress import track

console = Console()

# Texte coloré
console.print("[bold green]Scan démarré[/bold green]")
console.print("[red]ERREUR: Connexion refusée[/red]")
console.print("[yellow]ATTENTION: Port Telnet ouvert[/yellow]")

# Tableau
table = Table(title="Résultats du scan")
table.add_column("Port", style="cyan", width=8)
table.add_column("Service", style="green")
table.add_column("État", width=10)

resultats = [(22, "SSH", "Ouvert"), (80, "HTTP", "Ouvert"), (443, "HTTPS", "Fermé")]

for port, service, etat in resultats:
    style = "green" if etat == "Ouvert" else "red"
    table.add_row(str(port), service, f"[{style}]{etat}[/{style}]")

console.print(table)

# Barre de progression
for port in track(range(1, 101), description="Scanning..."):
    pass

# Panel
console.print(Panel.fit("Scan terminé: 2 ports ouverts", title="Résumé"))
```

---

# 9. Flask: créer une application web

## Ce que j'ai compris

Flask est un **micro-framework web** pour Python. Il me permet de créer des sites web et des APIs avec très peu de code. "Micro" signifie qu'il est léger et minimaliste: il fournit le strict nécessaire sans forcer une architecture particulière.

En cybersécurité, je l'utilise pour:
- Créer des dashboards pour mes outils
- Simuler des serveurs web vulnérables (labs)
- Créer des APIs pour exposer mes scanners

## Installation et démarrage

```bash
mkdir mon_projet
cd mon_projet
python -m venv venv
source venv/bin/activate
pip install flask
```

```python
# app.py: le minimum Flask
from flask import Flask

app = Flask(__name__)

@app.route('/')
def accueil():
    return '<h1>Bonjour depuis Flask!</h1>'

if __name__ == '__main__':
    app.run(debug=True)
```

```bash
python app.py
# → http://127.0.0.1:5000
```

`app = Flask(__name__)`: Crée l'instance Flask. `__name__` aide Flask à localiser les fichiers templates et static.

`debug=True`: Rechargement automatique + messages d'erreur détaillés. **À ne jamais activer en production.**

## Les routes: mapper des URLs à des fonctions

Une route associe une URL à une fonction Python.

```python
from flask import Flask, request

app = Flask(__name__)

@app.route('/')
def accueil():
    return '<h1>Bienvenue!</h1>'

# Route statique
@app.route('/about')
def a_propos():
    return '<h1>À propos</h1>'

# Route dynamique: Flask capture la valeur dans l'URL
@app.route('/scan/<ip_cible>')
def scanner(ip_cible):
    return f'<h1>Scan de {ip_cible}</h1>'

# Route avec type forcé (retourne 404 si pas un int)
@app.route('/port/<int:numero>')
def infos_port(numero):
    services = {22: "SSH", 80: "HTTP", 443: "HTTPS"}
    return f'{numero}: {services.get(numero, "Inconnu")}'

# Paramètres URL (?cle=valeur)
@app.route('/recherche')
def recherche():
    # URL: /recherche?terme=admin&limite=10
    terme = request.args.get('terme', '')
    limite = request.args.get('limite', 10, type=int)
    return f'Recherche: {terme} (limite: {limite})'
```

## Méthodes HTTP: GET et POST

Par défaut, les routes acceptent seulement GET. Pour les formulaires et les APIs, j'ajoute POST.

```python
from flask import Flask, request

app = Flask(__name__)

@app.route('/login', methods=['GET', 'POST'])
def login():
    if request.method == 'POST':
        username = request.form.get('username')
        password = request.form.get('password')

        if username == "admin" and password == "secret":
            return f'<h1>Bienvenue {username}!</h1>'
        else:
            return '<h1>Identifiants incorrects</h1>', 401

    # GET: afficher le formulaire
    return '''
        <form method="post">
            <input type="text" name="username" placeholder="Nom d'utilisateur"><br>
            <input type="password" name="password" placeholder="Mot de passe"><br>
            <button type="submit">Connexion</button>
        </form>
    '''
```

## Templates Jinja2: séparer Python et HTML

Écrire du HTML dans des strings Python est illisible. Flask utilise **Jinja2** pour mettre le HTML dans des fichiers séparés.

**Structure requise**:
```
mon_projet/
├── app.py
├── static/
│   └── css/
│       └── style.css
└── templates/        ← Flask cherche ce dossier par défaut
    ├── base.html
    └── index.html
```

```html
<!-- templates/base.html: template parent -->
<!DOCTYPE html>
<html>
<head>
    <title>{% block titre %}Mon App{% endblock %}</title>
    <link rel="stylesheet" href="{{ url_for('static', filename='css/style.css') }}">
</head>
<body>
    <nav><a href="{{ url_for('accueil') }}">Accueil</a></nav>
    {% block contenu %}{% endblock %}
</body>
</html>
```

```html
<!-- templates/index.html: hérite de base.html -->
{% extends "base.html" %}

{% block titre %}Résultats{% endblock %}

{% block contenu %}
<h1>Bienvenue, {{ nom }}!</h1>

{% if ports %}
    <ul>
    {% for port in ports %}
        <li>Port {{ port.numero }}: {{ port.service }}</li>
    {% endfor %}
    </ul>
{% else %}
    <p>Aucun port ouvert.</p>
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
        {"numero": 80, "service": "HTTP"}
    ]
    return render_template('index.html', nom="Pierre", ports=ports)
```

### Syntaxe Jinja2 que j'utilise

| Syntaxe | Rôle | Exemple |
|---------|------|---------|
| `{{ }}` | Afficher une valeur | `{{ post.title }}` |
| `{% %}` | Logique (boucle, condition) | `{% for p in posts %}` |
| `{# #}` | Commentaire (non rendu) | `{# TODO: pagination #}` |

## API JSON avec Flask

```python
from flask import Flask, jsonify, request, abort

app = Flask(__name__)

machines = {
    "192.168.1.1": {"os": "Linux", "ports": [22, 80]},
    "192.168.1.2": {"os": "Windows", "ports": [80, 443, 3389]}
}

@app.route('/api/machines', methods=['GET'])
def liste_machines():
    return jsonify(machines)

@app.route('/api/machines/<ip>', methods=['GET'])
def infos_machine(ip):
    if ip not in machines:
        abort(404)
    return jsonify(machines[ip])

@app.route('/api/machines', methods=['POST'])
def ajouter_machine():
    data = request.get_json()
    if not data or "ip" not in data:
        return jsonify({"erreur": "IP requise"}), 400
    machines[data["ip"]] = {"os": data.get("os", "?"), "ports": data.get("ports", [])}
    return jsonify({"message": "Machine ajoutée"}), 201
```

---

# 10. Projet pratique: Port Scanner complet

## Ce que j'ai construit

Un scanner de ports qui combine tout ce que j'ai appris dans ce module: argparse pour l'interface CLI, socket pour le scan réseau, rich pour le rendu visuel, et logging pour la journalisation.

## Structure du projet

```
port_scanner/
├── venv/
├── scanner.py
└── requirements.txt
```

## Le script

```python
#!/usr/bin/env python3
"""
Port Scanner — outil d'apprentissage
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

# ── Constantes ────────────────────────────────────────────────────────────────

VERSION = "1.0.0"
TIMEOUT_DEFAUT = 1.0

SERVICES_CONNUS = {
    21: "FTP",    22: "SSH",   23: "Telnet", 25: "SMTP",
    53: "DNS",    80: "HTTP",  110: "POP3",  143: "IMAP",
    443: "HTTPS", 445: "SMB",  3306: "MySQL", 3389: "RDP",
    5432: "PostgreSQL", 6379: "Redis", 8080: "HTTP-Alt"
}

PORTS_A_RISQUE = {
    21: ("Élevé", "red"),     23: ("Critique", "bold red"),
    445: ("Élevé", "red"),    3389: ("Élevé", "red"),
    3306: ("Moyen", "yellow")
}

# ── Configuration ─────────────────────────────────────────────────────────────

def configurer_logging():
    logging.basicConfig(
        level=logging.INFO,
        format='%(asctime)s - %(levelname)s - %(message)s',
        handlers=[
            logging.FileHandler('scanner.log'),
            logging.StreamHandler()
        ]
    )

def parser_arguments():
    parser = argparse.ArgumentParser(
        description=f"Port Scanner v{VERSION}",
        epilog="Exemple: python scanner.py --target 127.0.0.1 --start 1 --end 1024"
    )
    parser.add_argument("--target", "-t", required=True,
                        help="IP ou hostname cible")
    parser.add_argument("--start", "-s", type=int, default=1,
                        help="Port de début (défaut: 1)")
    parser.add_argument("--end", "-e", type=int, default=1024,
                        help="Port de fin (défaut: 1024)")
    parser.add_argument("--timeout", type=float, default=TIMEOUT_DEFAUT,
                        help=f"Timeout en secondes (défaut: {TIMEOUT_DEFAUT})")
    return parser.parse_args()

# ── Logique réseau ─────────────────────────────────────────────────────────────

def resoudre_hote(hote):
    try:
        return socket.gethostbyname(hote)
    except socket.gaierror:
        return None

def scanner_port(hote, port, timeout):
    sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    sock.settimeout(timeout)
    try:
        return sock.connect_ex((hote, port)) == 0
    except socket.error:
        return False
    finally:
        sock.close()

def scanner_plage(hote, debut, fin, timeout):
    ports_ouverts = []
    for port in track(range(debut, fin + 1), description="[cyan]Scanning...[/cyan]"):
        if scanner_port(hote, port, timeout):
            service = SERVICES_CONNUS.get(port, "?")
            ports_ouverts.append({"port": port, "service": service})
            logging.info(f"Port ouvert: {hote}:{port} ({service})")
    return ports_ouverts

# ── Affichage ──────────────────────────────────────────────────────────────────

def afficher_resultats(hote, ip, ports_ouverts, duree, console):
    if not ports_ouverts:
        console.print("[yellow]Aucun port ouvert trouvé.[/yellow]")
        return

    table = Table(title=f"Résultats — {hote} ({ip})", header_style="bold magenta")
    table.add_column("Port",    style="cyan",   width=8,  justify="right")
    table.add_column("Service", style="green",  width=15)
    table.add_column("Risque",                  width=12)

    for info in ports_ouverts:
        port, service = info["port"], info["service"]
        label, style = PORTS_A_RISQUE.get(port, ("Faible", "green"))
        table.add_row(str(port), service, f"[{style}]{label}[/{style}]")

    console.print(table)
    console.print(Panel.fit(
        f"[bold green]{len(ports_ouverts)} port(s) ouvert(s)[/bold green] "
        f"en [cyan]{duree:.2f}s[/cyan]",
        title="Résumé"
    ))

# ── Point d'entrée ─────────────────────────────────────────────────────────────

if __name__ == "__main__":
    configurer_logging()
    console = Console()
    args = parser_arguments()

    ip = resoudre_hote(args.target)
    if not ip:
        console.print(f"[red]Impossible de résoudre '{args.target}'[/red]")
        sys.exit(1)

    console.print(Panel.fit(
        f"[bold blue]Port Scanner v{VERSION}[/bold blue]\n"
        f"Cible:   [cyan]{args.target}[/cyan] ({ip})\n"
        f"Ports:   [cyan]{args.start}[/cyan] → [cyan]{args.end}[/cyan]\n"
        f"Timeout: [cyan]{args.timeout}s[/cyan]",
        title="Configuration"
    ))

    debut = time.time()
    logging.info(f"Scan démarré: {args.target} ({ip}), ports {args.start}-{args.end}")

    ports = scanner_plage(ip, args.start, args.end, args.timeout)
    duree = time.time() - debut

    logging.info(f"Scan terminé: {len(ports)} ports ouverts, durée {duree:.2f}s")
    afficher_resultats(args.target, ip, ports, duree, console)
```

## Utilisation

```bash
pip install rich

python scanner.py --target 127.0.0.1
python scanner.py --target 192.168.1.1 --start 1 --end 100
python scanner.py --target 192.168.1.1 --end 100 --timeout 0.5
python scanner.py --help
```

---

## Récapitulatif de ce module

| Concept | Ce que j'ai appris | Application concrète |
|---------|-------------------|---------------------|
| Variables | Nommer et stocker des données | Stocker IPs, ports, résultats |
| Types | str, int, float, bool, list, dict | Structures de scan, configs |
| Conditions | Décisions selon l'état | Décider si un port est risqué |
| Boucles | Répéter des actions | Scanner N ports automatiquement |
| Fonctions | Organiser en blocs réutilisables | Modulariser un outil |
| argparse | Interface CLI | Options et flags professionnels |
| logging | Journalisation | Audit trail des scans |
| socket | Réseau bas niveau | Scanner des ports TCP |
| requests | HTTP simplifié | Analyser des apps web |
| rich | Terminal coloré | Outils visuellement soignés |
| Flask | Framework web | Dashboard pour mes outils |

---

**Progression suivante**: Pratiquer avec les exercices SQL Injection et XSS, puis connecter Flask à une vraie base de données (Flask-SQLAlchemy).
