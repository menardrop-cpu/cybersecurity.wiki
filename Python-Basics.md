# PYTHON BASIC: Cours Complet

## 1. Les Bases: Commentaires et Print

Quand j'écris du code, je vais vouloir expliquer ce que je fais. Les commentaires servent à ça.

```python
# Ceci est un commentaire. Le code l'ignore complètement.
# N'importe quel texte après le # n'est pas exécuté.

print("Hello World")
```

Le `print()` est ma fonction principale pour afficher du texte à l'écran. Tout ce qui est à l'intérieur des parenthèses s'affiche. Si c'est du texte (une "string"), je dois le mettre entre guillemets.

```python
print("Mon premier programme Python")
print(42)  # Les nombres n'ont pas besoin de guillemets
```

---

## 2. Les Variables: Stocker des Données

Les variables sont des conteneurs. Je les crée en donnant un nom et en stockant une valeur dedans avec le signe `=`.

```python
age = 26
nom = "Pierre"
argent = 2500.50
bootcamp = True
```

Je peux modifier une variable autant que je veux:

```python
age = 26
age = age + 1  # age devient 27
print(age)  # Affiche 27

argent = 2500
argent = argent + 500  # J'ajoute 500
print(argent)  # Affiche 3000
```

Les raccourcis pratiques:

```python
age += 1  # Pareil que age = age + 1
argent -= 100  # Pareil que argent = argent - 100
score *= 2  # Pareil que score = score * 2
```

---

## 3. Les Types de Données

Quand je stocke quelque chose, Python doit savoir de quel type c'est. Il y a 5 types principaux à connaître:

* **String** (texte): `nom = "Pierre"` ou `message = "Hello"`
* **Integer** (nombre entier): `age = 26` ou `score = 100`
* **Float** (nombre décimal): `prix = 19.99` ou `taille = 1.80`
* **Boolean** (vrai/faux): `est_connecte = True` ou `a_paye = False`
* **List** (liste): `couleurs = ["rouge", "bleu", "vert"]` ou `nombres = [1, 2, 3, 4, 5]`

Je peux vérifier le type d'une variable avec `type()`:

```python
print(type(26))  # Affiche <class 'int'>
print(type("Pierre"))  # Affiche <class 'str'>
print(type(19.99))  # Affiche <class 'float'>
print(type(True))  # Affiche <class 'bool'>
```

---

## 4. Les Opérateurs Logiques: Comparer et Tester

Souvent je vais vouloir comparer des valeurs ou tester des conditions. Voici les opérateurs:

* `==` égal à: `if age == 26:`
* `!=` pas égal à: `if nom != "Alice":`
* `<` inférieur à: `if score < 50:`
* `>` supérieur à: `if score > 100:`
* `<=` inférieur ou égal à: `if age <= 18:`
* `>=` supérieur ou égal à: `if age >= 18:`

Les opérateurs booléens me permettent de combiner plusieurs conditions:

* `AND` (et): Les deux conditions doivent être vraies
* `OR` (ou): Au moins une condition doit être vraie
* `NOT` (non): Inverse la condition

```python
age = 26
argent = 2500

# AND: les deux doivent être vraies
if age >= 18 and argent >= 2000:
    print("Je peux partir en vacances!")

# OR: au moins une doit être vraie
if nom == "Pierre" or nom == "Alice":
    print("Je connais ce nom")

# NOT: inverse la condition
if not est_fatigué:
    print("Allons coder!")
```

---

## 5. Les Conditions: If, Elif, Else

Les conditions me permettent à mon programme de prendre des décisions. Voici la structure:

```python
age = 16

if age < 17:
    print("Je ne suis pas assez vieux pour conduire")
else:
    print("Je peux conduire!")
```

Je peux aussi tester plusieurs conditions avec `elif` (else if):

```python
score = 75

if score >= 90:
    print("Excellent!")
elif score >= 80:
    print("Très bien")
elif score >= 70:
    print("Bien")
else:
    print("Peut mieux faire")
```

Points importants:

* Le `:` (deux-points) marque la fin de la condition
* L'indentation (espaces) est obligatoire en Python. Tout code indenté après le `:` fait partie de la condition
* Les conditions s'évaluent de haut en bas. Dès qu'une est vraie, le code s'exécute et le reste est ignoré

---

## 6. Les Listes: Stocker Plusieurs Éléments

Une list est une collection d'éléments. Je les crée avec des crochets `[]`:

```python
langages = ["Python", "Java", "C++", "JavaScript"]
nombres = [10, 20, 30, 40, 50]
mixte = ["Pierre", 26, True, 2500.50]
```

Je peux accéder aux éléments par leur position (en commençant par 0):

```python
couleurs = ["rouge", "bleu", "vert", "jaune"]
print(couleurs[0])  # Affiche "rouge"
print(couleurs[2])  # Affiche "vert"
print(couleurs[-1])  # Affiche "jaune" (le dernier)
```

Je peux ajouter, modifier ou supprimer des éléments:

```python
fruits = ["pomme", "banane"]
fruits.append("orange")  # Ajoute à la fin
print(fruits)  # ["pomme", "banane", "orange"]

fruits[0] = "poire"  # Modifie le premier élément
print(fruits)  # ["poire", "banane", "orange"]

fruits.remove("banane")  # Supprime "banane"
print(fruits)  # ["poire", "orange"]
```

---

## 7. Les Boucles: Répéter du Code

Quand je dois faire la même chose plusieurs fois, j'utilise une boucle.

### While Loops (Tant que)

La boucle while s'exécute tant qu'une condition est vraie:

```python
i = 1
while i <= 5:
    print(i)
    i = i + 1
```

Ça affiche:
```
1
2
3
4
5
```

### For Loops (Pour)

La boucle for iterate sur une liste ou une séquence:

```python
langages = ["Python", "Java", "C++"]
for langage in langages:
    print(langage)
```

Ça affiche:
```
Python
Java
C++
```

#### Utiliser range()

`range()` génère une séquence de nombres. Par exemple, de 0 à 4:

```python
for i in range(5):
    print(i)  # Affiche 0, 1, 2, 3, 4
```

Ou avec un départ et une fin:

```python
for i in range(1, 6):
    print(i)  # Affiche 1, 2, 3, 4, 5
```

---

## 8. Les Fonctions: Réutiliser du Code

Une fonction est un bloc de code réutilisable. Au lieu de réécrire le même code partout, je le mets dans une fonction et l'appelle quand j'en ai besoin.

Créer une fonction:

```python
def dire_bonjour(nom):
    print("Bonjour " + nom + "! Content de te voir.")

dire_bonjour("Pierre")  # Affiche: "Bonjour Pierre! Content de te voir."
dire_bonjour("Alice")   # Affiche: "Bonjour Alice! Content de te voir."
```

Points importants:

* `def` marque le début d'une fonction
* Entre les parenthèses, je mets les paramètres (inputs)
* Le `:` marque la fin de l'en-tête
* Le code indenté fait partie de la fonction

Retourner une valeur avec `return`:

```python
def calculer_prix(article):
    if article == "sweets":
        return 3.99
    elif article == "oranges":
        return 1.99
    else:
        return 0.99

argent_depense = 10
argent_depense = argent_depense + calculer_prix("sweets")
print("J'ai dépensé: " + str(argent_depense))  # Affiche: J'ai dépensé: 13.99
```

Autre exemple plus utile:

```python
def additionner(a, b):
    resultat = a + b
    return resultat

total = additionner(5, 3)
print(total)  # Affiche 8
```

Ou plus court:

```python
def additionner(a, b):
    return a + b
```

---

## 9. Lire et Écrire des Fichiers

En cybersécurité, je vais souvent lire des listes de sites depuis un fichier ou sauvegarder les résultats d'un script.

### Lire un fichier

```python
f = open("mon_fichier.txt", "r")  # "r" = read
contenu = f.read()
print(contenu)
f.close()
```

Ou lire ligne par ligne:

```python
f = open("sites.txt", "r")
for ligne in f.readlines():
    print(ligne)
f.close()
```

### Écrire dans un fichier

Ajouter à un fichier existant:

```python
f = open("log.txt", "a")  # "a" = append
f.write("Ceci est une nouvelle ligne\n")
f.close()
```

Créer et écrire dans un nouveau fichier:

```python
f = open("nouveau_fichier.txt", "w")  # "w" = write
f.write("Premier contenu\n")
f.write("Deuxième ligne\n")
f.close()
```

Important: je dois toujours fermer un fichier avec `close()` une fois que j'ai fini.

---

## 10. Les Imports: Utiliser des Bibliothèques

Python a des milliers de bibliothèques (libraries) qui contiennent des fonctions déjà écrites. Je peux les importer pour les utiliser.

```python
import datetime

maintenant = datetime.datetime.now()
print(maintenant)  # Affiche la date et l'heure actuelles
```

Quelques bibliothèques utiles en cybersécurité:

* **requests**: Faire des requêtes HTTP
* **scapy**: Créer et envoyer des paquets réseau
* **pwntools**: Développement d'exploits et CTF

Installer une bibliothèque avec pip:

```bash
pip install requests
pip install scapy
```

Puis l'importer:

```python
import requests

response = requests.get("https://example.com")
print(response.status_code)
```

---