# HTTP — Notes essentielles

> Mes notes sur le protocole HTTP. Couche 7 OSI. 

---

## Table des matières

1. [Avant de commencer](#avant-de-commencer)
2. [Les méthodes HTTP — l'intention de la requête](#les-méthodes-http--lintention-de-la-requête)
3. [Les headers — la configuration](#les-headers--la-configuration)
4. [Les codes de statut — la réaction du serveur](#les-codes-de-statut--la-réaction-du-serveur)
5. [Une requête HTTP complète](#une-requête-http-complète)
6. [Mémo rapide](#mémo-rapide)

---

## Avant de commencer

HTTP est le protocole qui tourne sur le port 80 (non chiffré) et HTTPS sur le port 443 (chiffré avec TLS).

Une requête HTTP se compose de trois parts :

```
[Ligne de requête — méthode + chemin + version HTTP]
[Headers — paramètres de configuration]
[Ligne vide — séparation]
[Body — données envoyées (parfois absent)]
```

---

## Les méthodes HTTP — l'intention de la requête

La première partie de toute requête HTTP est la méthode. C'est l'intention — ce que je veux faire.

### GET — Demander une ressource

```http
GET /produits/123 HTTP/1.1
Host: shop.example.com
```

* **Intention** : Je veux récupérer des données. Pas d'effet de bord.
* **Body** : Non, jamais. GET n'a pas de body.
* **Donnée passée** : Via l'URL uniquement. Les paramètres vont dans la query string.

```
Exemples :
GET /search?q=chaussures
GET /user/1042
GET /api/posts/123
```

**En pentest :**  
Je teste les paramètres pour SQLi, XSS, Path Traversal.

```http
GET /product?id=1' HTTP/1.1          # SQLi test
GET /search?q=<script>alert(1)</script> HTTP/1.1  # XSS test
GET /file?path=../../../../etc/passwd HTTP/1.1   # Path Traversal test
```

### POST — Envoyer des données

```http
POST /login HTTP/1.1
Host: target.com
Content-Type: application/x-www-form-urlencoded

username=admin&password=1234
```

* **Intention** : Je veux envoyer des données au serveur — formulaire, création de ressource, etc.
* **Body** : Obligatoire. Les données vont ici.
* **Donnée passée** : Dans le body. Le format varie (form-urlencoded, JSON, XML, multipart).

```
Exemples courants :
POST /login              # formulaire de login
POST /api/users          # créer un nouvel utilisateur
POST /comment            # poster un commentaire
POST /upload             # uploader un fichier
```

**Formats typiques du body :**

```http
# application/x-www-form-urlencoded (formulaires simples)
POST /login HTTP/1.1
Content-Type: application/x-www-form-urlencoded

username=admin&password=1234

---

# application/json (APIs modernes)
POST /api/users HTTP/1.1
Content-Type: application/json

{"username":"admin","email":"admin@example.com","role":"user"}

---

# multipart/form-data (upload de fichiers)
POST /upload HTTP/1.1
Content-Type: multipart/form-data; boundary=----WebKitFormBoundary

------WebKitFormBoundary
Content-Disposition: form-data; name="file"; filename="image.jpg"

[binaire du fichier ici]
------WebKitFormBoundary
```

**En pentest :**  
POST = attaques les plus intéressantes. Je teste les injections dans le body.

```http
POST /login HTTP/1.1
Content-Type: application/x-www-form-urlencoded

username=admin' OR '1'='1&password=anything   # SQLi
```

### PUT — Modifier une ressource existante

```http
PUT /product/123 HTTP/1.1
Host: shop.example.com
Content-Type: application/json

{"name":"Nouveau produit","price":99.99}
```

* **Intention** : Remplacer complètement une ressource existante.
* **Body** : Les nouvelles données complètes.
* **Idempotent** : Faire la même requête 10 fois = même résultat (contrairement à POST qui créerait 10 ressources).

```
Exemples :
PUT /user/1042               # modifier le profil de l'utilisateur 1042
PUT /api/posts/555           # modifier le post 555
PUT /settings/preferences    # mettre à jour les préférences
```

**Différence avec POST :**

```
POST /users              → créer un nouvel utilisateur (elle génère un ID)
PUT /users/123           → remplacer entièrement l'utilisateur 123 (l'ID est spécifié)

POST peut être appelé plusieurs fois = plusieurs créations
PUT peut être appelé plusieurs fois = même modification
```

**En pentest :**  
Je teste les IDOR (Insecure Direct Object Reference).

```http
PUT /user/123 HTTP/1.1
Content-Type: application/json
Authorization: Bearer mon_token

{"username":"pierre","role":"admin"}

# Je change l'ID : PUT /user/124 → si ça marche, c'est un IDOR
```

### DELETE — Supprimer une ressource

```http
DELETE /product/123 HTTP/1.1
Host: shop.example.com
```

* **Intention** : Supprimer la ressource.
* **Body** : Généralement absent (parfois présent pour donner des raisons).
* **Idempotent** : Supprimer deux fois la même ressource = pas d'erreur (elle n'existe plus après la première suppression).

```
Exemples :
DELETE /user/1042
DELETE /api/posts/555
DELETE /account
```

**En pentest :**  
Je teste si la suppression est vraiment irréversible, si elle nécessite une authentification, si je peux supprimer les ressources des autres.

```http
DELETE /user/123 HTTP/1.1
Authorization: Bearer mon_token

# Je peux supprimer un compte qui n'est pas le mien ? → IDOR + privilege escalation
```

### PATCH — Modifier partiellement une ressource

```http
PATCH /user/1042 HTTP/1.1
Content-Type: application/json

{"email":"nouveau@mail.com"}
```

* **Intention** : Modifier juste certains champs (pas toute la ressource).
* **Différence avec PUT** : PUT remplace tout, PATCH modifie partiellement.

```
PUT  /user/1042  avec {"email":"...","name":"...","role":"..."}  → toute la ressource
PATCH /user/1042 avec {"email":"..."}  → juste l'email change
```

### OPTIONS — Interroger les capacités

```http
OPTIONS /api/users HTTP/1.1
```

* **Intention** : "Quelles méthodes supportez-vous sur ce chemin ?"
* **Réponse** : Un header `Allow: GET, POST, PUT, DELETE`
* **Usage** : Rare en pentest, mais utile pour mapper les capacités d'un endpoint.

### HEAD — Comme GET mais sans le body

```http
HEAD /robots.txt HTTP/1.1
```

* **Intention** : Comme GET, mais le serveur envoie juste les headers sans le body.
* **Usage** : Vérifier si une ressource existe, récupérer sa taille, sa date de modification — sans télécharger tout le contenu.

**En pentest** : Peu utile, mais peut servir à confirmer l'existence d'un endpoint sans déclencher d'alertes sur les logs d'accès (selon la config du serveur).

---

## Les headers — la configuration

Les headers sont les paramètres de configuration envoyés avec la requête. Ils viennent après la première ligne et avant le body.

```http
GET /page HTTP/1.1
[En-tête 1]: [Valeur 1]
[En-tête 2]: [Valeur 2]

[Body — vient après une ligne vide]
```

### Les headers essentiels

#### Host

```http
Host: target.com
```

Obligatoire depuis HTTP/1.1. Indique **quel domaine** tu cibles. Un même serveur peut héberger plusieurs domaines/applications.

```
Host: app.target.com      → app spécifique
Host: admin.target.com    → panel admin spécifique
Host: api.target.com      → API spécifique
```

**En pentest :**  
* Énumération de vhosts (virtual hosts cachés)
* Host Header Injection — modifier le Host pour accéder à des sections différentes

```http
GET / HTTP/1.1
Host: internal-admin.target.com   # J'essaie un vhost qui n'est pas exposé publiquement
```

#### User-Agent

```http
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36
```

Identité du navigateur. Le serveur l'utilise pour adapter le contenu (mobile vs desktop) ou détecter des bots.

```
User-Agent: Mozilla/5.0           → navigateur légitime
User-Agent: sqlmap/1.5.2          → détectable comme scanner (mauvais)
User-Agent: curl/7.68.0           → détectable comme CLI (mauvais)
```

**En pentest :**  
* Les WAF (Web Application Firewall) bloquent souvent les User-Agents connus de scanners.
* Je les change pour imiter un vrai navigateur.

```http
# Mauvais — détectable
User-Agent: Nikto/2.1.5
GET /admin HTTP/1.1

# Bon — imite un vrai navigateur
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36
GET /admin HTTP/1.1
```

#### Content-Type

```http
Content-Type: application/json
```

Indique **le format des données** dans le body. Obligatoire quand il y a un body (POST, PUT, PATCH).

| Content-Type | Format | Exemple |
|---|---|---|
| `application/x-www-form-urlencoded` | Clé=valeur encodé URL | `username=admin&password=1234` |
| `application/json` | JSON | `{"username":"admin","password":"1234"}` |
| `multipart/form-data` | Fichiers + données | Upload de fichiers |
| `text/plain` | Texte brut | Du texte simple |
| `application/xml` | XML | `<user><name>admin</name></user>` |

**Piège fondamental :**  
Si je change Content-Type sans adapter le body, le serveur peut rejeter la requête (400 Bad Request) avant même de la traiter.

```http
# Mauvais — mismatch
POST /login HTTP/1.1
Content-Type: application/json
Content-Length: 30

username=admin&password=1234
# Le serveur attend du JSON, reçoit du form-urlencoded → erreur 400

# Bon
POST /login HTTP/1.1
Content-Type: application/x-www-form-urlencoded

username=admin&password=1234
```

**En pentest :**  
* Essayer des Content-Type non attendus pour contourner les filtres
* Chercher si le serveur accepte plusieurs formats pour le même endpoint

```http
# Test 1 — format original
POST /api/users HTTP/1.1
Content-Type: application/json

{"role":"user"}

# Test 2 — même endpoint en XML (certains parseurs XML sont vulnérables)
POST /api/users HTTP/1.1
Content-Type: application/xml

<user><role>admin</role></user>
```

#### Authorization

```http
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...
Authorization: Basic YWRtaW46cGFzc3dvcmQ=
```

Transporte le token d'authentification.

```
Bearer [JWT]           → Token JWT
Basic [Base64]         → Username:password en Base64 (très facile à décoder)
ApiKey [clé]           → Clé API
Digest [hash]          → Auth plus sécurisé (rare)
```

**En pentest :**
* Extraire le JWT, le décoder, le modifier
* Remplacer le token par celui d'un autre utilisateur (session hijacking)
* Supprimer le header → vérifier si l'accès n'autorisé est possible sans authentification

```http
GET /admin HTTP/1.1

# Pas d'Authorization → accès refusé ? Ou contenu vide ? Ou page login ?
```

#### Cookie

```http
Cookie: session=abc123xyz; theme=dark; _ga=GA1.2.123456
```

Les cookies du navigateur. Chacun est une paire clé=valeur.

```
session=...        → Identifiant de session (le plus critique)
_ga=...            → Google Analytics
theme=...          → Préférence utilisateur
csrf_token=...     → Token CSRF (généralement aussi dans le body)
```

**En pentest :**
* Voler le cookie de session → accès direct au compte (session hijacking)
* Modifier les valeurs des cookies → accès non autorisé
* Tester si le cookie est invalidé côté serveur après un logout

```http
GET /admin HTTP/1.1
Cookie: session=admin_session_id

# Je remplace par un autre cookie → ai-je accès au compte de quelqu'un d'autre ?
```

#### Content-Length

```http
Content-Length: 42
```

Taille en bytes du body. Obligatoire si body présent. Le serveur refuse les requêtes où Content-Length ne correspond pas à la taille réelle.

**En pentest :**  
* Modifier le Content-Length pour envoyer un body tronqué (peut contourner certains filtres)
* Attaque "request smuggling" — envoyer deux requêtes dans une seule avec un Content-Length trompeur

#### Host Header Injection

Modifier le header Host pour pointer vers un domaine que je contrôle.

```http
GET /reset-password?token=abc123 HTTP/1.1
Host: attacker.com

# Le serveur génère un lien de réinitialisation : http://attacker.com/reset?...
# Cet URL est envoyé par email à la victime
# La victime clique sur le lien → elle est redirigée vers mon serveur
# Je récolte le token de réinitialisation
```

### Headers de sécurité à vérifier

```http
# Ces headers devraient être présents dans la réponse, mais on les teste aussi dans la requête

Strict-Transport-Security: max-age=31536000
# Force HTTPS pendant 1 an

X-Frame-Options: DENY
# Empêche le site d'être mis en iframe (CSRF, clickjacking)

Content-Security-Policy: default-src 'self'
# Contrôle les sources de contenu (XSS protection)

X-Content-Type-Options: nosniff
# Force le navigateur à respecter le Content-Type (pas de "sniffing")
```

---

## Les codes de statut — la réaction du serveur

Quand je modifie une requête dans Burp et que je la renvoie, le serveur répond avec un code à 3 chiffres. Je dois savoir immédiatement ce qu'il signifie.

### 2xx — Succès

```
200 OK
```
La requête a réussi. Le body contient la réponse attendue.

```
201 Created
```
Créé avec succès (généralement après un POST). Le body contient souvent la nouvelle ressource créée avec son ID.

```
204 No Content
```
Succès, mais pas de body dans la réponse (souvent après un DELETE ou un POST sans retour).

**En pentest :**  
* `200` avec des données différentes = mon injection a changé quelque chose
* `201` après un POST = la ressource a été créée avec succès

### 3xx — Redirection

```
301 Moved Permanently
Location: /new-url
```
L'URL a changé définitivement. Le navigateur suit automatiquement la redirection.

```
302 Found
Location: /login
```
Redirection temporaire. Généralement vers une page de login après un accès refusé.

```
304 Not Modified
```
Cache navigateur valide. Rien de nouveau à envoyer.

**En pentest :**  
* `302` après mon injection = le serveur m'a rejeté/redirigé
* `302` vers `/login` = authentification requise
* `301` vers `/admin` = quelque chose d'intéressant là-bas

```http
# Je teste une injection
GET /product?id=1' HTTP/1.1

# Réponse : 302 vers /error?msg=Invalid
# → le serveur a détecté mon injection et m'a redirigé
```

### 4xx — Erreur client

```
400 Bad Request
```
Requête malformée. Souvent Content-Type incorrect, JSON mal formaté, ou paramètres manquants.

```
401 Unauthorized
```
Authentification requise. Je n'ai pas le bon token/cookie.

```
403 Forbidden
```
Authentifié mais pas autorisé. J'ai un compte valide, mais pas accès à cette ressource.

```
404 Not Found
```
La ressource n'existe pas.

```
429 Too Many Requests
```
Rate limiting déclenché. J'ai envoyé trop de requêtes trop vite.

**Distinction 401 vs 403 :**

```
401 = "Qui es-tu ?" → pas de token ou token invalide
403 = "Je sais qui tu es, mais non." → token valide, accès refusé
```

**En pentest :**  
* `400` = ma syntaxe est mauvaise (Content-Type, JSON mal formé, etc.)
* `401` = j'ai besoin d'authentification → chercher un token/cookie
* `403` = l'authentification existe, mais manque les permissions → potentiel privilege escalation
* `404` = le chemin n'existe pas → continuer à en chercher d'autres (fuzzing)
* `429` = je suis rate-limité → ralentir mes requêtes ou utiliser un proxy/VPN

```http
# Scenario avec 403
GET /admin HTTP/1.1
Cookie: session=mon_token

# Réponse : 403 Forbidden
# → Je suis authentifié (sinon ce serait 401), mais pas admin
# → Tester les IDOR, JWT manipulation, bypass d'authentification
```

### 5xx — Erreur serveur

```
500 Internal Server Error
```
Le serveur a planté en traitant ma requête. C'est le code **le plus précieux en pentest**.

```
502 Bad Gateway
```
Problème entre proxy et backend.

```
503 Service Unavailable
```
Serveur surcharge ou en maintenance.

**En pentest :**  
Un `500` signifie que ma requête a provoqué une erreur côté serveur. C'est très important parce que :

```
→ Mon injection a peut-être fonctionné et cassé la logique
→ Erreur SQL visible dans le message → SQLi confirmée
→ Erreur de template → SSTI confirmée
→ Erreur d'exécution de code → RCE confirmée

Exemples de 500 révélateurs :
GET /product?id=1' HTTP/1.1
→ Réponse 500 : "You have an error in your SQL syntax..."
→ SQLi confirmée

GET /hello?name={{7*7}} HTTP/1.1
→ Réponse 500 : "Jinja2 Template Syntax Error"
→ SSTI confirmée

POST /api/file HTTP/1.1
{"cmd":"cat /etc/passwd"}
→ Réponse 500 : "Command execution error..."
→ RCE possible
```

---

## Une requête HTTP complète

Voici une requête réelle avec tous les éléments, et comment je la lis.

```http
PUT /api/v2/users/profile HTTP/1.1
Host: app.target.com
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36
Accept: application/json
Content-Type: application/json
Content-Length: 95
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjoxMDQyfQ.abc123
Cookie: session_id=a3f9b2c1e8d7f4a2; csrf_token=xK9mP2lQ7r

{"username":"pierre","email":"pierre@mail.com","bio":"Test","avatar_url":"https://cdn.target.com/pic.jpg"}
```

**Ma lecture :**

```
PUT → modification de ressource existante
/api/v2/users/profile → API endpoint pour modifier mon profil
HTTP/1.1 → version HTTP

Host: app.target.com
→ Domaine cible. Chercher d'autres sous-domaines (admin.target.com, etc.)

Authorization: Bearer [JWT]
→ JWT présent. Décoder dans Burp Decoder :
   {"user_id":1042}
→ Tester si je peux modifier user_id dans le JWT pour accéder à d'autres comptes

Content-Type: application/json
→ Body est du JSON. Syntaxe stricte requise.

Body :
→ "avatar_url" pointe vers une URL externe → test SSRF
→ "email" → tester SQLi
→ "bio" → tester XSS stocké
→ Pas de "id" dans le body → l'ID vient du JWT ou du chemin
→ Si je change mon user_id dans le JWT, vais-je modifier le profil d'un autre ? → IDOR

Cookie: session_id=a3f9b2c1e8d7f4a2
→ Cookie de session. Tester si c'est prévisible ou brute-forceable.
→ Remplacer par le cookie d'un autre utilisateur → session hijacking ?
```

---

## Mémo rapide

```
Méthodes :
GET     → récupérer (pas de body)
POST    → créer/soumettre (body contient les données)
PUT     → remplacer entièrement (body avec toutes les données)
PATCH   → modifier partiellement (body avec juste ce qui change)
DELETE  → supprimer (généralement pas de body)

Headers critiques :
Host              → domaine cible
User-Agent        → identité du navigateur
Content-Type      → format du body
Authorization     → token d'authentification
Cookie            → session de l'utilisateur

Codes de statut :
2xx    → Succès
3xx    → Redirection
4xx    → Erreur client (400 malformé, 401 pas auth, 403 pas permission, 404 inexistant)
5xx    → Erreur serveur (500 = le plus intéressant en pentest)

Réflexe en pentest :
→ J'intercepte une requête
→ Je lis la première ligne (méthode, chemin, version)
→ Je cherche Authorization, Cookie → tokens, sessions
→ Je cherche les paramètres dans l'URL ou le body → points d'injection
→ Je teste avec une apostrophe, un script, une URL, un sleep(5)
→ Je regarde le code de statut et la longueur de la réponse
```

---

## Références

* [MDN HTTP Documentation](https://developer.mozilla.org/en-US/docs/Web/HTTP)
* [RFC 7231 — HTTP Semantics](https://tools.ietf.org/html/rfc7231)
* [HTTP Status Codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)
* [PortSwigger Web Security Academy](https://portswigger.net/web-security)

---

*Notes de formation — Jedha Cybersécurité, Fullstack RNCP Niveau 6.*
