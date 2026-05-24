# Fondamentaux Web pour le Pentest — HTTP, Sessions & Architecture

> Wiki de référence pour comprendre ce que Burp Suite intercepte et pourquoi ça compte.  
> Destiné à un usage pentest : chaque notion est cadrée par son impact offensif concret.

---

## Table des matières

1. [L'Anatomie du Protocole HTTP](#1-lanatomie-du-protocole-http)
   - [Méthodes HTTP](#11-les-méthodes-http-verbes)
   - [Headers (En-têtes)](#12-les-headers-en-têtes)
   - [Codes de statut](#13-les-codes-de-statut)
2. [Sessions et Authentification](#2-la-mécanique-des-sessions-et-de-lauthentification)
   - [HTTP Stateless](#21-http-est-stateless)
   - [Cookie de session](#22-le-cookie-de-session-session-id)
   - [JWT — JSON Web Tokens](#23-les-tokens-jwt--json-web-tokens)
3. [Architecture Client-Serveur](#3-larchitecture-client-serveur)
   - [Le Frontend](#31-le-frontend-le-navigateur)
   - [Le Backend](#32-le-backend-le-serveur)
4. [Récap visuel d'une requête interceptée dans Burp](#4-récap--anatomie-dune-requête-interceptée-dans-burp)

---

## 1. L'Anatomie du Protocole HTTP

HTTP (HyperText Transfer Protocol) est le protocole de la couche 7 du modèle OSI — la couche **Application**. C'est la langue que ton navigateur parle avec un serveur web. Burp Suite se positionne entre les deux comme un proxy, et **tout ce qui circule passe en clair devant lui**.

Savoir lire une requête HTTP brute, c'est la compétence de base absolue. Voici à quoi ça ressemble :

```http
POST /login HTTP/1.1
Host: target.com
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64)
Content-Type: application/x-www-form-urlencoded
Content-Length: 29
Cookie: session=abc123

username=admin&password=1234
```

Et la réponse du serveur :

```http
HTTP/1.1 200 OK
Content-Type: text/html; charset=utf-8
Set-Cookie: session=xyz789; HttpOnly; Secure

<html>Bienvenue admin</html>
```

Décortiquons chaque composant.

---

### 1.1 Les Méthodes HTTP (Verbes)

La méthode exprime **l'intention** de la requête. C'est le premier mot que tu vois sur la première ligne.

| Méthode | Intention | Exemple concret |
|---|---|---|
| `GET` | Demander une ressource | Charger une page, récupérer une image |
| `POST` | Envoyer de la donnée | Soumettre un formulaire de login |
| `PUT` | Remplacer/modifier une ressource | Mettre à jour un profil utilisateur |
| `DELETE` | Supprimer une ressource | Supprimer un compte |
| `PATCH` | Modifier partiellement | Changer juste le mot de passe |
| `OPTIONS` | Interroger les méthodes disponibles | Souvent utilisé dans les pré-requêtes CORS |

**Impact offensif :**  
Un serveur mal configuré peut autoriser des méthodes qu'il ne devrait pas. Tester `PUT /upload HTTP/1.1` avec un fichier `.php` sur un serveur qui ne devrait pas l'accepter est une technique classique d'upload non autorisé. Burp te permet de changer la méthode d'une requête en un clic.

---

### 1.2 Les Headers (En-têtes)

Les headers sont des **métadonnées** placées entre la première ligne et le corps de la requête. Ils configurent le contexte de l'échange. Les voici un par un.

#### `Host`

```http
Host: app.target.com
```

Indique **quelle application** tu cibles sur le serveur. Un même serveur peut héberger `app.target.com`, `admin.target.com`, `api.target.com`. Sans ce header, le serveur ne saurait pas où rediriger la requête.

**Impact offensif :**  
Technique du **Host Header Injection**. En modifiant le header `Host` dans Burp, tu peux parfois déclencher des réinitialisations de mot de passe vers un domaine que tu contrôles, ou accéder à des vhosts internes non exposés publiquement.

---

#### `User-Agent`

```http
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36
```

C'est la **carte d'identité de ton navigateur**. Le serveur s'en sert pour adapter le contenu (mobile vs desktop) ou pour détecter des bots.

**Impact offensif :**  
Certains WAF (Web Application Firewall) bloquent des User-Agents connus des scanners de sécurité (`sqlmap`, `Nikto`). En modifiant le User-Agent dans Burp pour imiter un vrai navigateur, tu contournes ce filtre. À l'inverse, certaines applications exposent des interfaces différentes selon le User-Agent — tester `Googlebot` ou un User-Agent mobile peut révéler des fonctionnalités cachées.

---

#### `Content-Type`

```http
Content-Type: application/json
Content-Type: application/x-www-form-urlencoded
Content-Type: multipart/form-data
```

Indique au serveur **dans quel format est emballée la donnée** que tu envoies dans le corps de la requête.

| Content-Type | Format des données envoyées | Exemple |
|---|---|---|
| `application/x-www-form-urlencoded` | Clé=valeur encodé URL | `username=admin&password=1234` |
| `application/json` | Objet JSON | `{"username": "admin", "password": "1234"}` |
| `multipart/form-data` | Fichiers et données mixtes | Upload d'image |
| `text/xml` | XML | Rare, mais vecteur de XXE injection |

**Règle d'or :**  
Si tu copies une payload d'injection SQL et que tu la colles dans Burp sans respecter le bon `Content-Type`, le serveur va souvent renvoyer une erreur 400 ou 415 avant même d'avoir regardé ta donnée. Le Content-Type, c'est l'enveloppe — si l'enveloppe est mauvaise, le facteur refuse le colis.

---

#### `Authorization`

```http
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...
Authorization: Basic YWRtaW46cGFzc3dvcmQ=
```

Transporte le jeton d'authentification. `Bearer` pour les JWT, `Basic` pour un login:password encodé en Base64 (facilement décodable).

---

#### `Cookie`

```http
Cookie: session=abc123xyz; theme=dark
```

Transporte les cookies du navigateur à chaque requête. Le plus critique : le **cookie de session** (voir partie 2).

---

### 1.3 Les Codes de Statut

Le serveur répond toujours avec un code à 3 chiffres sur la première ligne de sa réponse. En pentest, tu dois réagir instantanément à chaque code.

#### 2xx — Succès

```http
HTTP/1.1 200 OK          → Requête traitée, contenu retourné
HTTP/1.1 201 Created     → Ressource créée (souvent après un POST)
HTTP/1.1 204 No Content  → Succès mais pas de corps dans la réponse
```

**Lecture pentest :** Ton injection a été acceptée et traitée. Analyse le corps de la réponse pour voir ce que le serveur a retourné.

---

#### 3xx — Redirection

```http
HTTP/1.1 301 Moved Permanently  → L'URL a changé définitivement
HTTP/1.1 302 Found              → Redirection temporaire
HTTP/1.1 304 Not Modified       → Cache navigateur valide, rien de nouveau
```

**Lecture pentest :** Une tentative de login échouée redirige souvent vers `/login?error=1`. Si après une injection tu reçois un 302, ça peut vouloir dire que la logique côté serveur a détecté quelque chose d'anormal et te rejette. Mais un 302 vers le dashboard après une tentative de bypass d'auth, c'est une victoire.

---

#### 4xx — Erreur Client

```http
HTTP/1.1 400 Bad Request    → Requête malformée (souvent Content-Type wrong)
HTTP/1.1 401 Unauthorized   → Authentification requise
HTTP/1.1 403 Forbidden      → Authentifié, mais pas autorisé
HTTP/1.1 404 Not Found      → La ressource n'existe pas
HTTP/1.1 429 Too Many Requests → Rate limiting déclenché
```

**Lecture pentest :**  
- `403` sur un endpoint = le chemin existe mais tu n'as pas les droits. C'est un indice de surface d'attaque.  
- `401` vs `403` : la distinction est critique. `401` = tu n'es pas identifié. `403` = tu es identifié mais bloqué. En IDOR (Insecure Direct Object Reference), tu passes d'un `403` à un `200` en modifiant juste un ID dans la requête.  
- `429` = tu as déclenché un rate limit. Ralentis tes requêtes dans Burp Intruder ou pivote sur un autre endpoint.

---

#### 5xx — Erreur Serveur

```http
HTTP/1.1 500 Internal Server Error → Le serveur a crashé en traitant ta requête
HTTP/1.1 502 Bad Gateway           → Problème entre proxy et backend
HTTP/1.1 503 Service Unavailable   → Serveur surchargé ou en maintenance
```

**Lecture pentest :**  
Le **500 est le code le plus précieux** que tu puisses recevoir en pentest web. Il signifie que ta requête a cassé la logique interne du serveur. Le code backend n'a pas su gérer ce que tu lui as envoyé. C'est l'indice numéro un d'une injection potentielle :

- Tu injectes `'` dans un champ → 500 → fort signal d'injection SQL
- Tu envoies `{{7*7}}` dans un paramètre → 500 → fort signal de Server-Side Template Injection
- Tu modifies la structure d'un JWT → 500 → la logique de vérification de signature a planté

Un 500 ne confirme pas la faille, mais il confirme que **quelque chose d'inhabituel s'est passé côté serveur**. C'est ton signal pour creuser.

---

## 2. La Mécanique des Sessions et de l'Authentification

### 2.1 HTTP est Stateless

HTTP n'a aucune mémoire. Chaque requête est indépendante, le serveur ne sait pas que la requête n°47 vient de la même personne que la requête n°1. Pour contourner ça, les applications web utilisent un **jeton** : un identifiant unique échangé à chaque requête pour prouver "c'est toujours moi".

Il existe deux mécanismes principaux : les cookies de session et les tokens JWT.

---

### 2.2 Le Cookie de Session (Session ID)

**Fonctionnement :**

```
1. Tu te connectes avec login/password
2. Le serveur vérifie → OK
3. Le serveur génère une chaîne aléatoire : session=a3f9b2c1e8d7...
4. Il te l'envoie via Set-Cookie dans la réponse
5. Ton navigateur stocke ce cookie
6. À chaque requête suivante, il le renvoie automatiquement via Cookie:
7. Le serveur vérifie le cookie → reconnaît qui tu es → répond
```

**Exemple dans les headers :**

```http
# Réponse du serveur après login réussi
HTTP/1.1 200 OK
Set-Cookie: PHPSESSID=a3f9b2c1e8d7f4a2; Path=/; HttpOnly; Secure

# Toutes tes requêtes suivantes
GET /dashboard HTTP/1.1
Host: target.com
Cookie: PHPSESSID=a3f9b2c1e8d7f4a2
```

**Impact offensif — Session Hijacking :**  
Le cookie de session est la clé de la maison. Si tu l'interceptes, tu deviens la personne. Dans Burp, tu interceptes une requête et tu remplaces le cookie par celui d'une autre session — le serveur t'authentifie instantanément sous cette identité. C'est pour ça que les cookies doivent avoir les flags `HttpOnly` (non accessible via JavaScript) et `Secure` (uniquement sur HTTPS).

**Ce que tu testes dans Burp :**
- Le cookie est-il prévisible ? (entropie faible = brute-forceable)
- Est-il invalidé côté serveur après un logout ? (si non → token valide même après déconnexion)
- Est-il transmis sur HTTP non chiffré ? (si oui → interceptable en clair)

---

### 2.3 Les Tokens JWT — JSON Web Tokens

Plus modernes que les cookies classiques, les JWT sont de plus en plus répandus dans les APIs et les SPAs (Single Page Applications).

**Structure :**

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwicm9sZSI6InVzZXIiLCJpYXQiOjE1MTYyMzkwMjJ9.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c
```

Un JWT se compose de trois parties séparées par des points, chacune encodée en **Base64url** (pas chiffrée — juste encodée, donc facilement décodable) :

```
HEADER.PAYLOAD.SIGNATURE
```

**Header** — définit l'algorithme de signature :
```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```

**Payload** — contient les données (claims) :
```json
{
  "sub": "1234567890",
  "username": "pierre",
  "role": "user",
  "iat": 1516239022
}
```

**Signature** — garantit l'intégrité :
```
HMACSHA256(
  base64url(header) + "." + base64url(payload),
  secret_key
)
```

**Impact offensif — les attaques JWT classiques :**

**1. Algorithm None (`alg: none`)**  
Changer l'algorithme de signature pour `none` dans le header. Certaines bibliothèques mal configurées acceptent un token sans signature valide.

```json
// Header modifié
{"alg": "none", "typ": "JWT"}
// Signature supprimée → juste un point final
eyJhbGciOiJub25lIiwidHlwIjoiSldUIn0.eyJyb2xlIjoiYWRtaW4ifQ.
```

**2. Privilege Escalation via Payload**  
Modifier le payload pour changer son rôle :

```json
// Avant
{"username": "pierre", "role": "user"}

// Après modification dans Burp
{"username": "pierre", "role": "admin"}
```

Si la signature n'est pas vérifiée côté serveur (ou si la clé secrète est faible), le serveur accepte le token modifié.

**3. Weak Secret Brute Force**  
Si la clé secrète utilisée pour signer est faible ("secret", "password", "123456"), elle est crackable hors-ligne avec des outils comme `hashcat` ou `jwt-cracker`. Une fois la clé trouvée, tu peux forger des tokens valides arbitrairement.

**Comment ça s'intercepte dans Burp :**  
Le JWT voyage généralement dans le header `Authorization: Bearer <token>` ou dans un cookie. Burp a une extension dédiée (JWT Editor) qui permet de décoder, modifier et re-signer les tokens directement dans l'interface.

---

## 3. L'Architecture Client-Serveur

C'est la frontière conceptuelle la plus importante en sécurité web. Comprendre où s'exécute quel code, c'est comprendre où se trouvent les vraies protections — et où elles sont absentes.

---

### 3.1 Le Frontend (Le Navigateur)

Le frontend regroupe tout le code qui s'exécute **sur la machine de l'utilisateur** : HTML, CSS, JavaScript.

**Règle d'or : le frontend appartient entièrement à l'utilisateur.**

Tout ce qu'un développeur met en place côté frontend pour "sécuriser" une action peut être contourné trivialement, parce que l'utilisateur contrôle sa propre machine.

**Exemples de fausses sécurités frontend :**

```html
<!-- Validation JavaScript qui bloque les lettres dans un champ "âge" -->
<input type="number" id="age" onkeypress="return isNumber(event)">

<!-- Champ caché avec le rôle de l'utilisateur -->
<input type="hidden" name="role" value="user">

<!-- Bouton désactivé si l'utilisateur n'est pas admin -->
<button id="delete-all" disabled>Supprimer tout</button>
```

**Pourquoi ça ne protège rien :**  
Burp Suite intercepte la requête HTTP **après** que le JavaScript du navigateur a fini de tourner, mais **avant** qu'elle atteigne le serveur. À ce stade, tu peux modifier absolument n'importe quoi : changer `role=user` en `role=admin`, mettre des lettres dans le champ "âge", ou envoyer la requête que le bouton désactivé aurait dû déclencher.

Le JavaScript du navigateur n'a aucune autorité sur ce qui quitte ta machine.

**Flux avec Burp :**

```
Navigateur → [JavaScript valide] → Requête construite
     ↓
Burp Suite intercepte
     ↓
[Tu modifies ce que tu veux]
     ↓
Serveur reçoit ta version modifiée
```

---

### 3.2 Le Backend (Le Serveur)

Le backend regroupe le code qui s'exécute **sur la machine de la cible** : PHP, Python (Flask/Django), Node.js, Java Spring, Ruby on Rails, etc. Et la base de données qui l'accompagne : MySQL, PostgreSQL, MongoDB, etc.

**C'est ici que l'impact réel a lieu.**

Le backend fait confiance (à tort) aux données qu'il reçoit, ou tente de les valider. Ton objectif avec Burp est d'envoyer des requêtes que le backend ne saura pas traiter correctement.

**Les deux grandes familles de vulnérabilités backend qui concernent Burp :**

**SQL Injection (SQLi)**  
Si un développeur construit sa requête SQL en concaténant directement les paramètres utilisateur :

```python
# Code vulnérable (Python)
query = "SELECT * FROM users WHERE username = '" + username + "'"
```

Tu envoies `' OR '1'='1` comme username → la requête devient :

```sql
SELECT * FROM users WHERE username = '' OR '1'='1'
```

Ce qui retourne tous les utilisateurs. Avec Burp, tu interceptes le champ `username` du formulaire de login et tu injectes directement dans la requête.

**Server-Side Template Injection (SSTI)**  
Si l'application utilise un moteur de templates (Jinja2, Twig, Freemarker) et insère directement les données utilisateur dans un template :

```python
# Code vulnérable (Flask/Jinja2)
return render_template_string("Bonjour " + user_input + " !")
```

Tu envoies `{{7*7}}` → si la réponse contient `49`, le serveur a évalué ton expression. Tu peux escalader vers de l'exécution de code arbitraire.

**La distinction frontend/backend dans Burp :**

| Couche | Où ça s'exécute | Contournable avec Burp ? | Là où se trouvent les vraies protections |
|---|---|---|---|
| Frontend | Navigateur (ta machine) | Oui, toujours | Non |
| Backend | Serveur (machine cible) | Non — c'est ta cible | Oui |

---

## 4. Récap — Anatomie d'une Requête Interceptée dans Burp

Voici une requête de login complète annotée, telle que tu la verras dans l'onglet Proxy > Intercept de Burp :

```http
POST /api/auth/login HTTP/1.1          ← Méthode + Endpoint + Version HTTP
Host: target.com                        ← Quelle app sur le serveur
User-Agent: Mozilla/5.0 (...)          ← Identité du navigateur (modifiable)
Content-Type: application/json          ← Format des données du body
Content-Length: 42                      ← Taille du body en bytes
Authorization: Bearer eyJ...            ← Token JWT (si déjà connecté)
Cookie: session=abc123                  ← Cookie de session actif
                                        ← Ligne vide = séparation headers/body
{"username": "admin", "password": "test"}  ← Body (modifiable dans Burp)
```

**Ce que tu peux faire dans Burp sur cette requête :**

* Modifier `"password"` pour tester une injection SQL : `" OR "1"="1`
* Modifier le cookie `session` pour un cookie volé d'un autre user
* Changer `Content-Type` pour tester comment le serveur réagit à un format inattendu
* Décoder et modifier le JWT dans `Authorization`
* Changer la méthode de `POST` à `GET` pour voir si le endpoint répond différemment
* Envoyer la requête vers Repeater pour la rejouer autant de fois que nécessaire
* Envoyer vers Intruder pour automatiser des tests sur le champ password (brute force)

---

## Références

* [OWASP — HTTP Request Methods](https://owasp.org/www-community/attacks/)
* [RFC 7231 — HTTP/1.1 Semantics](https://tools.ietf.org/html/rfc7231)
* [JWT.io — Debugger et documentation JWT](https://jwt.io/)
* [PortSwigger Web Security Academy](https://portswigger.net/web-security) — Labs gratuits, les meilleurs pour pratiquer ces notions
* [OWASP Top 10](https://owasp.org/www-project-top-ten/)

---

*Wiki maintenu dans le cadre de la formation Jedha Cybersécurité (Fullstack, RNCP Niveau 6).*
