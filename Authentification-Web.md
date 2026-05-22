# Authentification web 


---

## Pourquoi j'étudie l'authentification

L'authentification est le mécanisme qui répond à une question fondamentale: "Qui es-tu vraiment?" Avant de comprendre comment l'attaquer, il fallait comprendre comment elle fonctionne. Ce module m'a montré que presque toutes les couches de l'authentification web ont été construites historiquement de façon ad hoc, souvent sans sécurité en tête, et que les vulnérabilités actuelles sont souvent la conséquence directe de ces choix passés.

---

## Table des matières

1. [HTTPS et TLS — Sécuriser le canal](#1-https-et-tls--sécuriser-le-canal)
2. [Cookies et Sessions](#2-cookies-et-sessions)
3. [JWT — JSON Web Tokens](#3-jwt--json-web-tokens)
4. [OAuth 2.0 et OpenID Connect](#4-oauth-20-et-openid-connect)
5. [CSRF — Cross-Site Request Forgery](#5-csrf--cross-site-request-forgery)
6. [Exploiter avec Burp Suite](#6-exploiter-avec-burp-suite)
7. [Récapitulatif défensif](#7-récapitulatif-défensif)

---

# 1. HTTPS et TLS — Sécuriser le canal

## Ce que j'ai compris

HTTPS n'est pas un protocole distinct: c'est HTTP qui tourne **à l'intérieur d'un tunnel TLS**. TLS (Transport Layer Security) est le protocole qui chiffre les données entre le navigateur et le serveur.

Les données existent dans deux états:
- **En transit**: se déplacent sur le réseau → protégées par TLS/SSL
- **Au repos**: stockées sur disque → protégées par le chiffrement de stockage

Sans HTTPS, tout ce que j'envoie (mots de passe, cookies, données) est lisible par n'importe qui qui écoute sur le réseau (attaque Man-in-the-Middle).

## La Poignée de Main TLS (TLS Handshake)

Quand je tape `https://www.jedha.co`, ce n'est pas juste "récupérer une page". C'est une négociation de sécurité en 4 actes.

### Acte 1: ClientHello

Mon navigateur initie la connexion en envoyant:

```
ClientHello:
  - Les versions TLS qu'il supporte (1.2, 1.3)
  - Les suites de chiffrement disponibles (AES, ChaCha20...)
  - Une valeur aléatoire (pour garantir l'unicité de la session)
```

### Acte 2: ServerHello + Certificat

Le serveur répond avec:

```
ServerHello:
  - La version TLS retenue (ex: TLS 1.3)
  - La suite de chiffrement choisie
  - Sa propre valeur aléatoire
  - Son certificat SSL/TLS
```

Le certificat contient:
- L'identité du serveur (qui a émis le certificat, à qui il appartient)
- La **clé publique** du serveur
- Les dates de validité

### Acte 3: Vérification du certificat

Mon navigateur vérifie le certificat avant de faire quoi que ce soit:

**Qui a émis ce certificat?** → Doit être une Autorité de Certification (CA) de confiance

**À qui est-il destiné?** → Le CN (Common Name) doit correspondre au domaine (`www.jedha.co`)

**Est-il encore valide?** → Les dates `notBefore` et `notAfter`

**La signature est-elle authentique?** → Vérifiée via la clé publique de la CA

Si l'un de ces checks échoue → le navigateur affiche un avertissement de sécurité.

Je peux inspecter un certificat en Python:

```python
import ssl
import socket
import urllib.parse
from OpenSSL import crypto  # pip install pyopenssl

url = 'https://www.jedha.co'
addr = urllib.parse.urlsplit(url).hostname
port = 443

# Récupérer le certificat
context = ssl.create_default_context()
context.check_hostname = False
context.verify_mode = ssl.CERT_NONE

with context.wrap_socket(ssl.socket(), server_hostname=addr) as conn:
    conn.connect((addr, port))
    cert_pem = ssl.DER_cert_to_PEM_cert(conn.getpeercert(True))

# Parser le certificat
cert = crypto.load_certificate(crypto.FILETYPE_PEM, cert_pem)
subject = cert.get_subject()
issuer = cert.get_issuer()

print(f"Émis pour: {subject.CN}")
print(f"Émis par: {issuer.O}")
print(f"Valide du: {cert.get_notBefore().decode()}")
print(f"Valide jusqu'au: {cert.get_notAfter().decode()}")
```

### Acte 4: Échange de clés et chiffrement symétrique

**Le problème**: Le chiffrement asymétrique (clé publique/privée) est sûr mais lent. On ne peut pas l'utiliser pour tout le trafic web.

**La solution**: On l'utilise seulement pour se mettre d'accord sur une clé secrète temporaire (clé de session), puis on bascule sur du chiffrement symétrique (beaucoup plus rapide) pour tout le trafic réel.

```
Navigateur génère un pré-master secret
    ↓
Chiffre avec la clé publique du serveur
    ↓
Envoie au serveur

Serveur déchiffre avec sa clé privée
    ↓
Navigateur + Serveur dérivent les mêmes clés de session
    ↓
Tout le trafic HTTP est maintenant chiffré avec ces clés
```

## Coder la poignée de main TLS en Python

```python
import socket
import ssl
import certifi  # pip install certifi

website = 'www.jedha.co'

def handshake(sock, server_hostname, ca_file):
    # Configurer le contexte TLS
    context = ssl.SSLContext(ssl.PROTOCOL_TLS_CLIENT)
    context.load_verify_locations(ca_file)  # Charger les CAs de confiance
    context.verify_mode = ssl.CERT_REQUIRED  # Exiger un certificat valide
    context.check_hostname = True            # Vérifier que le domaine correspond

    # Envelopper le socket dans TLS → déclenche la poignée de main
    secure_sock = context.wrap_socket(sock, server_hostname=server_hostname)
    print(f"Chiffrement utilisé: {secure_sock.cipher()}")
    return secure_sock

if __name__ == "__main__":
    # Connexion TCP
    sock = socket.create_connection((website, 443))

    # Poignée de main TLS
    secure_sock = handshake(sock, website, certifi.where())

    # Requête HTTP au-dessus de TLS = HTTPS
    requete = f"GET / HTTP/1.1\r\nHost: {website}\r\n\r\n"
    secure_sock.sendall(requete.encode())
    reponse = secure_sock.recv(4096)
    print(reponse.decode())
```

## La bibliothèque requests fait tout ça automatiquement

```python
import requests

# Cette ligne fait:
# 1. Résolution DNS
# 2. Connexion TCP
# 3. Poignée de main TLS complète
# 4. Vérification du certificat
# 5. Chiffrement et envoi de la requête HTTP
# 6. Déchiffrement de la réponse

response = requests.get('https://www.jedha.co')
print(response.status_code)
```

C'est pour ça que `requests` est si populaire: il abstrait toute cette complexité.

---

# 2. Cookies et Sessions

## Ce que j'ai compris

HTTP est **sans état** (stateless). Chaque requête est indépendante. Le serveur n'a aucun moyen natif de savoir que la requête de la page B vient du même utilisateur que la requête de la page A.

Les **cookies** ont été inventés en 1994 par Lou Montulli pour résoudre ce problème. Un cookie est une petite donnée que le serveur envoie au navigateur, et que le navigateur renvoie automatiquement à chaque requête ultérieure vers ce domaine.

## Le mécanisme de base (vulnérable)

```python
from flask import Flask, request, make_response, redirect, render_template_string

app = Flask(__name__)

USERS = {'alice': '123456', 'bob': 'password123'}
BALANCES = {'alice': 1000, 'bob': 500}

@app.route('/login', methods=['POST'])
def login():
    username = request.form.get('username')
    password = request.form.get('password')

    if password == USERS.get(username):
        response = make_response(redirect('/'))
        # VULNÉRABLE: on stocke le username directement dans le cookie
        response.set_cookie('username', username)
        return response
    return 'Échec de connexion!'

@app.route('/')
def home():
    username = request.cookies.get('username')
    if username:
        return f'Bienvenue {username}, solde: {BALANCES.get(username, 0)}€'
    return render_template_string('<form method="post" action="/login">...</form>')
```

**La faille critique**: les cookies sont côté client. N'importe qui peut ouvrir les DevTools du navigateur et changer `username=alice` en `username=bob`. Accès immédiat au compte de Bob.

## La solution: les IDs de session côté serveur

Au lieu de stocker l'identité dans le cookie, on stocke un **identifiant aléatoire** qui pointe vers les données stockées côté serveur.

```python
import secrets
from flask import Flask, request, make_response, redirect, session

app = Flask(__name__)
app.secret_key = secrets.token_hex(32)

USERS = {'alice': '123456', 'bob': 'password123'}

# Stockage côté SERVEUR (en prod: Redis, BDD...)
SESSIONS = {}

@app.route('/login', methods=['POST'])
def login():
    username = request.form.get('username')
    password = request.form.get('password')

    if password == USERS.get(username):
        # Générer un ID aléatoire et imprévisible
        session_id = secrets.token_hex(16)  # 16 octets = 2^128 valeurs possibles
        SESSIONS[session_id] = username     # Stocker côté serveur

        response = make_response(redirect('/'))
        response.set_cookie('sessionId', session_id)  # Envoyer seulement l'ID
        return response
    return 'Échec!'

@app.route('/')
def home():
    session_id = request.cookies.get('sessionId')
    username = SESSIONS.get(session_id)  # Lookup côté serveur

    if username:
        return f'Bienvenue {username}!'
    return 'Non connecté'
```

**Pourquoi c'est sécurisé**: même si quelqu'un modifie son cookie, il devrait deviner un ID valide parmi 2^128 possibilités. Impossible en pratique.

## Les attributs de sécurité des cookies

Quand je crée un cookie, je peux lui ajouter des attributs qui limitent sa surface d'attaque:

```python
response.set_cookie(
    'sessionId',
    session_id,
    httponly=True,    # Interdit à JavaScript de lire ce cookie → protection XSS
    secure=True,      # Cookie envoyé seulement en HTTPS → protection MITM
    samesite='Strict' # Cookie non envoyé dans les requêtes cross-site → protection CSRF
)
```

| Attribut | Protection | Sans cet attribut |
|----------|------------|-------------------|
| `HttpOnly` | XSS ne peut pas voler le cookie | `document.cookie` le lit |
| `Secure` | Seulement en HTTPS | Envoyé en HTTP non chiffré |
| `SameSite=Strict` | CSRF impossible | Cookie envoyé depuis d'autres sites |

## Session-based vs Token-based

| Aspect | Session (côté serveur) | Token JWT (côté client) |
|--------|----------------------|------------------------|
| Stockage état | Serveur (BDD, Redis) | Client (token signé) |
| Scalabilité | Difficile (partager l'état entre serveurs) | Facile (stateless) |
| Révocation | Immédiate (supprimer la session) | Complexe (listes noires) |
| Taille | Petite (juste un ID) | Plus grande (payload encodé) |
| Usage | Apps web traditionnelles | APIs, microservices, mobile |

---

# 3. JWT — JSON Web Tokens

## Ce que j'ai compris

Un JWT est un "passeport numérique" signé. Il contient des informations sur l'utilisateur, et le serveur peut vérifier que ces informations n'ont pas été modifiées sans avoir besoin de consulter une base de données.

**La métaphore que j'ai retenue**: un JWT c'est comme un document notarié. N'importe qui peut le lire, mais personne ne peut le modifier sans que ça se voie (la signature cassée révèle la falsification).

## Structure d'un JWT

Un JWT est composé de trois parties séparées par des points:

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9
.
eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiYWRtaW4iOnRydWV9
.
TJVA95OrM7E2cBab30RMHrHDcEfxjoYZgeFONFh7HgQ
```

### Partie 1: Header (en-tête)

```bash
echo "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9" | base64 --decode
```
→ `{"alg":"HS256","typ":"JWT"}`

Contient l'algorithme de signature utilisé (HS256, RS256...).

### Partie 2: Payload (charge utile)

```bash
echo "eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiYWRtaW4iOnRydWV9" | base64 --decode
```
→ `{"sub":"1234567890","name":"John Doe","admin":true}`

Contient les **claims** (revendications): identité, rôle, expiration, etc.

**Important**: le payload est juste encodé en Base64URL, pas chiffré. N'importe qui peut le lire. JWT ≠ confidentialité. JWT = intégrité.

### Partie 3: Signature

```
HMAC-SHA256(
    base64UrlEncode(header) + "." + base64UrlEncode(payload),
    SECRET_KEY
)
```

C'est ce qui garantit que personne n'a modifié le header ou le payload. Si je change `"admin":false` en `"admin":true`, la signature ne correspond plus.

## Les 4 vulnérabilités JWT que j'ai apprises

### Vulnérabilité 1: L'algorithme "none"

La spécification JWT autorise un algorithme `none` (prévu pour les tests), ce qui signifie "pas besoin de vérifier la signature". Des implémentations négligentes l'acceptent en production.

**Exploitation**:
1. Je prends un JWT valide
2. Je modifie le header: `{"alg":"none","typ":"JWT"}`
3. Je modifie le payload: `{"role":"admin"}`
4. Je supprime la signature (la troisième partie)
5. Le serveur vulnérable accepte ce token sans vérification

```bash
# Avec jwt_tool
python jwt_tool.py <TOKEN> -X a

# Génère plusieurs variantes: "none", "None", "NONE", "nOnE"
```

**Correction**: ne jamais accepter `alg:none` en production. Toujours spécifier explicitement les algorithmes autorisés.

---

### Vulnérabilité 2: Clé de signature faible (brute force)

Si la clé secrète est faible (`secret`, `password123`, `admin`...), je peux la retrouver par force brute hors ligne si je possède un token valide.

```bash
# Craquer la clé avec jwt_tool + rockyou.txt
python jwt_tool.py <TOKEN> -C -d /opt/SecLists/Passwords/Leaked-Databases/rockyou-75.txt

# Output si trouvé:
# [+] iloveyouall is the CORRECT key!
```

Une fois la clé trouvée, je peux forger n'importe quel token avec les permissions que je veux:

```bash
# Modifier le payload et signer avec la clé trouvée
python jwt_tool.py <TOKEN> -S hs256 -p "iloveyouall" -T
# Puis changer role: "user" → "admin"
```

**Correction**: utiliser une clé aléatoire d'au moins 64 caractères générée par un CSPRNG (Cryptographically Secure Pseudo-Random Number Generator). Mieux: utiliser RS256 (asymétrique) au lieu de HS256 (symétrique).

---

### Vulnérabilité 3: Vol de token (Token Sidejacking)

Si un attaquant vole le JWT (via XSS ou interception réseau), il peut l'utiliser directement sans connaître la clé.

**Défense par empreinte digitale (fingerprinting)**:

```python
import hashlib
import secrets

@app.route('/login', methods=['POST'])
def login():
    # ...authentification...

    # Générer une empreinte aléatoire
    empreinte = secrets.token_hex(16)
    empreinte_hash = hashlib.sha256(empreinte.encode()).hexdigest()

    # Mettre le HASH dans le JWT
    payload = {
        'username': username,
        'role': 'user',
        'fingerprint': empreinte_hash,  # Hash de l'empreinte
        'exp': datetime.utcnow() + timedelta(hours=1)
    }
    token = jwt.encode(payload, SECRET_KEY, algorithm='HS256')

    response = make_response(jsonify({'token': token}))
    # Mettre l'empreinte BRUTE dans un cookie HttpOnly
    response.set_cookie('fingerprint', empreinte, httponly=True, secure=True)
    return response

@app.route('/protected')
def protected():
    token = request.headers.get('Authorization', '').replace('Bearer ', '')
    empreinte = request.cookies.get('fingerprint', '')

    payload = jwt.decode(token, SECRET_KEY, algorithms=['HS256'])

    # Vérifier que l'empreinte correspond
    empreinte_hash = hashlib.sha256(empreinte.encode()).hexdigest()
    if empreinte_hash != payload.get('fingerprint'):
        return 'Token volé détecté!', 401
```

**Pourquoi ça fonctionne**: même si l'attaquant vole le JWT, il n'a pas le cookie HttpOnly contenant l'empreinte. Il ne peut pas reconstruire la vérification.

---

### Vulnérabilité 4: Stockage non sécurisé côté client

| Stockage | Accessible par JS | Risque |
|----------|-------------------|--------|
| `localStorage` | Oui | XSS vole le token |
| Cookie sans `HttpOnly` | Oui | XSS vole le token |
| Cookie `HttpOnly` + `Secure` | Non | Protégé de XSS |
| `sessionStorage` | Oui | Vidé à la fermeture |

**Ma règle**: stocker les tokens d'authentification dans des cookies `HttpOnly; Secure; SameSite=Strict`. Jamais dans `localStorage`.

## Workflow JWT complet et sécurisé

```
1. Utilisateur envoie credentials (via HTTPS)
2. Serveur vérifie credentials
3. Serveur génère empreinte aléatoire
4. Serveur crée JWT avec hash(empreinte) + claims
5. Serveur envoie:
   - JWT dans le body (stocké en sessionStorage)
   - Empreinte dans cookie HttpOnly Secure SameSite

Pour chaque requête:
6. Client envoie:
   - JWT dans le header Authorization
   - Le navigateur envoie automatiquement le cookie

7. Serveur vérifie:
   - Signature JWT valide?
   - Token expiré?
   - Hash(empreinte_cookie) == fingerprint du JWT?
   - Token révoqué?
```

---

# 4. OAuth 2.0 et OpenID Connect

## Ce que j'ai compris

OAuth 2.0 est un protocole d'**autorisation**: il permet à une application d'accéder aux ressources d'un utilisateur chez un autre service, sans que l'application ne voie le mot de passe.

OpenID Connect (OIDC) est une couche d'**authentification** construite sur OAuth 2.0. Elle ajoute un ID Token (JWT) qui prouve l'identité de l'utilisateur.

**La métaphore que j'ai retenue**: au lieu de donner ma clé de maison (mot de passe) à un plombier (application tierce), je lui donne un badge d'accès temporaire (token) qui lui permet seulement d'entrer dans la pièce de la plomberie (scope limité).

## Le flux OAuth 2.0 Authorization Code

C'est le flux que j'utilise quand je clique sur "Se connecter avec Google".

```
1. Je clique "Connexion avec Google" sur Spotify

2. Spotify me redirige vers Google:
   GET https://accounts.google.com/o/oauth2/v2/auth?
       response_type=code
       &client_id=spotify-client-id
       &redirect_uri=https://spotify.com/callback
       &scope=openid email profile
       &state=RANDOM_CSRF_TOKEN    ← Protection anti-CSRF
       &nonce=RANDOM_NONCE         ← Protection anti-replay

3. Google me montre l'écran de consentement:
   "Spotify souhaite accéder à votre email et profil. Autoriser?"

4. J'accepte → Google redirige vers Spotify:
   GET https://spotify.com/callback?
       code=AUTH_CODE_4/P7q7W91...  ← Code à usage unique, 10 min
       &state=RANDOM_CSRF_TOKEN     ← Spotify vérifie que ça correspond

5. Spotify échange le code contre des tokens (côté serveur, jamais le navigateur):
   POST https://oauth2.googleapis.com/token
       code=AUTH_CODE
       &client_id=spotify-client-id
       &client_secret=SPOTIFY_SECRET  ← Jamais exposé au navigateur
       &redirect_uri=https://spotify.com/callback
       &grant_type=authorization_code

6. Google répond avec les tokens:
   {
     "access_token": "ya29.a0ARrd...",
     "id_token": "eyJhbGci...",      ← JWT avec l'identité de l'utilisateur
     "expires_in": 3600,
     "refresh_token": "1//0gLu..."
   }

7. Spotify utilise l'access_token pour accéder à mes infos:
   GET /userinfo
   Authorization: Bearer ya29.a0ARrd...
```

**Pourquoi le code d'autorisation et pas directement le token?**

Si on envoyait le token directement dans l'URL de redirection, il apparaîtrait dans:
- L'historique du navigateur
- Les logs du serveur Spotify
- Le header `Referer` envoyé aux sites tiers

Le code intermédiaire résout ça: il est court, à usage unique, et l'échange contre le vrai token se fait serveur-à-serveur (jamais exposé au navigateur).

## PKCE: Pour les apps sans secret

Les apps mobiles et les Single Page Apps (SPA) ne peuvent pas stocker un `client_secret` de façon sécurisée (le code est décompilable, le JavaScript est lisible dans le navigateur).

Sans secret, une app malveillante pourrait intercepter le code d'autorisation et l'échanger contre un token.

**PKCE** (Proof Key for Code Exchange) résout ça:

```python
import hashlib
import base64
import os

# Étape 1: Générer un "code_verifier" aléatoire (43-128 chars)
code_verifier = base64.urlsafe_b64encode(os.urandom(32)).rstrip(b'=').decode()

# Étape 2: Dériver un "code_challenge" (hash SHA256 du verifier)
sha256_hash = hashlib.sha256(code_verifier.encode()).digest()
code_challenge = base64.urlsafe_b64encode(sha256_hash).rstrip(b'=').decode()

# Étape 3: Envoyer le challenge dans la requête d'autorisation
# (pas le verifier! seulement le hash)
print(f"code_verifier: {code_verifier}")    # Gardé secret côté client
print(f"code_challenge: {code_challenge}")  # Envoyé au serveur
```

Le flow devient:
```
1. App génère code_verifier (secret) + code_challenge = SHA256(verifier)
2. App envoie code_challenge au serveur d'autorisation
3. Serveur stocke code_challenge associé au code d'autorisation

4. App reçoit le code d'autorisation
5. App échange: code + code_verifier (le vrai secret)
6. Serveur vérifie: SHA256(code_verifier) == code_challenge stocké
   → Si oui: légitime. Si non: vol de code détecté
```

Une app malveillante qui intercepte le code n'a pas le `code_verifier` → elle ne peut pas l'échanger.

## state et nonce: pourquoi ils existent

**`state`**: protège contre les attaques CSRF dans le flux OAuth lui-même.

```python
import secrets

# Générer un state aléatoire avant la redirection
state = secrets.token_hex(16)
session['oauth_state'] = state

# Inclure dans la requête d'autorisation
auth_url = f"https://accounts.google.com/o/oauth2/v2/auth?...&state={state}"

# Quand la callback arrive:
if request.args.get('state') != session.get('oauth_state'):
    return "CSRF détecté!", 403
```

**`nonce`**: inclus dans le JWT (ID Token) pour prévenir les attaques par replay. Si quelqu'un capture un ID Token et essaie de le réutiliser, le nonce différent trahit la réutilisation.

---

# 5. CSRF — Cross-Site Request Forgery

## Ce que j'ai compris

CSRF exploite le fait que **les navigateurs envoient automatiquement les cookies à chaque requête vers un domaine**, même si cette requête vient d'un autre site.

**Le scénario que j'ai retenu**:
1. Alice est connectée à sa banque dans l'onglet A (elle a un cookie de session valide)
2. Alice visite un site de photos de chats dans l'onglet B
3. Ce site contient du code qui force le navigateur d'Alice à envoyer une requête `POST /transfer` à sa banque
4. La banque reçoit la requête **avec le cookie valide d'Alice** et exécute le transfert
5. Alice n'a rien demandé, mais son argent est parti

**L'élément clé**: les cookies sont attachés au domaine, pas à l'onglet. Peu importe d'où vient la requête, si elle est destinée à bank.com, le navigateur inclut le cookie bank.com.

## L'attaque en pratique

```javascript
// Code caché dans le site malveillant (photos de chats)
function csrf_attack() {
    const attackWindow = window.open("", "_blank", "width=1,height=1,left=-100,top=-100");

    const html = `
        <html><body>
        <form id="csrf" action="http://bank.com/transfer" method="POST">
            <input type="hidden" name="recipient" value="attacker">
            <input type="hidden" name="amount" value="1000">
        </form>
        <script>document.getElementById("csrf").submit();</script>
        </body></html>
    `;

    attackWindow.document.write(html);
    // Le formulaire se soumet automatiquement dès que la fenêtre s'ouvre
    // Le navigateur inclut automatiquement le cookie de session de la banque
}
```

**Application Flask vulnérable** (pas de vérification de l'origine):

```python
@app.route('/transfer', methods=['POST'])
def transfer():
    if 'username' not in session:
        return redirect(url_for('login'))

    amount = int(request.form.get('amount', 0))
    recipient = request.form.get('recipient', '')

    # Aucune vérification que la requête vient du vrai formulaire!
    # On vérifie juste si l'utilisateur est connecté → insuffisant!
    users[session['username']]['balance'] -= amount
    users[recipient]['balance'] += amount
    return redirect(url_for('index'))
```

## La politique Same-Origin et Same-Site

Les navigateurs implémentent des politiques pour limiter les interactions cross-site.

**Same-Origin**: protocole + domaine + port doivent tous correspondre.

| URL A | URL B | Même origine? | Raison |
|-------|-------|--------------|--------|
| https://bank.com:443 | https://bank.com:443 | Oui | Identique |
| https://bank.com | https://sub.bank.com | Non | Sous-domaine différent |
| https://bank.com | http://bank.com | Non | Protocole différent |
| https://bank.com | https://bank.com:8080 | Non | Port différent |

**Same-Site**: utilisé pour les cookies. Le domaine enregistrable doit correspondre.

| URL A | URL B | Même site? |
|-------|-------|-----------|
| https://blog.bank.com | https://shop.bank.com | Oui (même domaine `bank.com`) |
| https://alice.github.io | https://bob.github.io | Non |

## Les solutions contre CSRF

### Solution 1: Token CSRF (Synchronizer Token Pattern)

C'est la défense principale. On génère un token aléatoire côté serveur, on l'inclut dans le formulaire, et on vérifie qu'il est présent à la soumission. Le site malveillant ne peut pas le lire (Same-Origin Policy) ni le deviner.

```python
import secrets
from flask import Flask, session, request, render_template_string

app = Flask(__name__)
app.secret_key = 'ma_cle_secrete_forte'

@app.route('/transfer', methods=['GET'])
def transfer_form():
    # Générer un token CSRF et le stocker en session
    csrf_token = secrets.token_hex(16)
    session['csrf_token'] = csrf_token

    return render_template_string('''
        <form method="post" action="/transfer">
            <!-- Token CSRF caché dans le formulaire -->
            <input type="hidden" name="csrf_token" value="{{ csrf_token }}">
            <input type="number" name="amount" placeholder="Montant">
            <input type="text" name="recipient" placeholder="Destinataire">
            <button>Transférer</button>
        </form>
    ''', csrf_token=csrf_token)

@app.route('/transfer', methods=['POST'])
def transfer_secure():
    # Vérifier le token CSRF
    token_recu = request.form.get('csrf_token', '')
    token_attendu = session.get('csrf_token', '')

    if not token_recu or token_recu != token_attendu:
        return "Requête rejetée: token CSRF manquant ou invalide", 403

    # Continuer le traitement seulement si le token est valide
    # ...
```

**Flask-WTF** gère ça automatiquement:

```python
from flask_wtf.csrf import CSRFProtect

app = Flask(__name__)
app.secret_key = 'cle_forte'
csrf = CSRFProtect(app)  # Protection automatique sur tous les formulaires
```

### Solution 2: Attribut SameSite sur les cookies

```python
response.set_cookie(
    'session',
    session_id,
    samesite='Strict'   # Cookie JAMAIS envoyé depuis un autre site
    # ou 'Lax'          # Cookie envoyé seulement pour GET depuis un autre site
    # ou 'None'         # Toujours envoyé (vulnérable CSRF, à éviter)
)
```

### Solution 3: Vérification du header Origin/Referer

```python
@app.route('/transfer', methods=['POST'])
def transfer():
    origin = request.headers.get('Origin', '')
    referer = request.headers.get('Referer', '')

    domaines_autorises = ['https://ma-banque.com']

    if not any(origin.startswith(d) for d in domaines_autorises):
        return "Origine non autorisée", 403
```

**Attention**: cette défense seule est insuffisante (les headers peuvent être absents ou manipulés dans certains scénarios). Elle complète le token CSRF mais ne le remplace pas.

### Les APIs ont-elles besoin de protection CSRF?

**Non, si** elles utilisent des tokens Bearer dans le header `Authorization`. Les headers ne sont pas envoyés automatiquement par le navigateur contrairement aux cookies → pas de vecteur CSRF.

**Oui, si** elles utilisent des cookies pour l'authentification → même risque que les apps web classiques.

---

# 6. Exploiter avec Burp Suite

## Session IDs faibles (DVWA)

**Lab**: `jedha-cli start dvwa`, page `/vulnerabilities/weak_id/`

**Ce que j'observe**:
1. Je visite la page et je clique "Generate"
2. Burp Suite capture la requête `POST /vulnerabilities/weak_id`
3. Dans la réponse, je vois le cookie `dvwaSession=1`
4. Je reclique → `dvwaSession=2`
5. Encore → `dvwaSession=3`

**La faille**: l'ID de session s'incrémente de 1 à chaque génération. C'est totalement prévisible. Si l'admin est connecté et a l'ID `dvwaSession=5`, je peux usurper sa session en mettant ce cookie dans mon navigateur.

**Dans Burp Repeater**:
1. J'intercepte la requête
2. Je la modifie: `dvwaSession=1`, envoie → `dvwaSession=2`, envoie...
3. Je cherche une réponse qui correspond à une session valide (longueur différente, contenu différent)

## Exploitation JWT: algorithme "none" (Lab jwt-integrity)

**Lab**: `jedha-cli start jwt-integrity`, URL `http://10.10.3.26`

**Étape 1: Trouver les credentials**

Je lis le code source HTML de la page de login (clic droit → Afficher le code source):

```html
<!-- TO REMOVE ON PRODUCTION ##
The demo credentials are:
* login : paul
* password : booba4ever
-->
```

**Étape 2: Se connecter et observer le cookie**

Je me connecte avec `paul/booba4ever`. Dans les DevTools (onglet Application → Cookies), je vois un cookie nommé `token` avec une longue valeur JWT.

**Étape 3: Exploiter la vulnérabilité "none"**

```bash
# Installer jwt_tool
git clone https://github.com/ticarpi/jwt_tool
cd jwt_tool
python -m venv virt
source virt/bin/activate
pip install -r requirements.txt

# Exploiter: générer un token avec alg:none
python jwt_tool.py <TOKEN_COPIÉ> -X a
```

Output:
```
[+] eyJ0eXAiOiJKV1QiLCJhbGciOiJub25lIn0.eyJyb2xlIjoidXNlciIsImlhdCI6...
```

**Étape 4: Modifier le rôle**

Sur jwt.io, je décode le payload et je change `"role":"user"` en `"role":"admin"`. Je re-génère avec `alg:none`:

```bash
python jwt_tool.py <TOKEN_MODIFIÉ> -X a
```

**Étape 5: Remplacer le cookie**

Dans les DevTools → Application → Cookies, je modifie la valeur du cookie `token` avec le nouveau JWT forgé, et j'actualise la page. J'ai maintenant les privilèges admin.

## Cracker la clé de signature JWT

Si le serveur vérifie les signatures (pas vulnérable à "none"), je peux essayer de retrouver la clé secrète par force brute:

```bash
python jwt_tool.py <TOKEN> -C -d /opt/SecLists/Passwords/Leaked-Databases/rockyou-75.txt
```

Output:
```
[+] iloveyouall is the CORRECT key!
```

Je peux alors forger un token signé avec la vraie clé:

```bash
# Modifier la charge utile ET re-signer avec la clé trouvée
python jwt_tool.py <TOKEN> -S hs256 -p "iloveyouall" -T
# Interactif: modifier role → "admin"
```

Je remplace le cookie et j'obtiens les droits admin.

---

# 7. Récapitulatif défensif

## Tableau des vulnérabilités d'authentification

| Vulnérabilité | Cause | Impact | Correction |
|---------------|-------|--------|------------|
| **Session ID faible** | IDs prévisibles (incrémentaux) | Détournement de session | `secrets.token_hex(32)` |
| **Cookie non sécurisé** | Manque de HttpOnly/Secure/SameSite | XSS vole les cookies, MITM | Attributs HttpOnly + Secure + SameSite |
| **JWT alg:none** | Serveur accepte token non signé | Forge de token, privilege escalation | Whitelist des algorithmes acceptés |
| **JWT clé faible** | Clé prévisible ou trop courte | Forge de token | Clé 64+ chars aléatoire |
| **JWT stocké en localStorage** | Accessible à tout JS | XSS vole le token | Cookies HttpOnly |
| **CSRF** | Cookies envoyés automatiquement cross-site | Actions non autorisées | Tokens CSRF + SameSite=Strict |
| **Credentials dans le code** | Commentaires non supprimés | Accès non autorisé | Review de code avant déploiement |

## Mes règles de sécurité pour l'authentification

**Sessions**:
- IDs générés avec `secrets.token_hex(32)` (jamais incrémentaux, UUID, ou timestamp)
- Cookies avec `HttpOnly`, `Secure`, `SameSite=Strict`
- Invalider la session côté serveur à la déconnexion

**JWT**:
- Whitelist explicite des algorithmes: `algorithms=['HS256']`, jamais `algorithms=None`
- Clé secrète: 64+ caractères aléatoires, stockée en variable d'environnement
- Expiration courte + refresh tokens
- Stocker en cookie HttpOnly, jamais en localStorage
- Implémenter une liste de révocation si nécessaire

**OAuth/OIDC**:
- Toujours valider le paramètre `state` pour prévenir le CSRF
- Utiliser PKCE pour les clients publics (apps mobiles, SPA)
- Vérifier la signature de l'ID Token
- Valider le `nonce` pour prévenir les attaques par replay

**CSRF**:
- Tokens CSRF sur tous les formulaires qui modifient des données
- `SameSite=Strict` sur les cookies de session
- Vérifier le header `Origin` en complément
- Les APIs qui utilisent des tokens Bearer sont naturellement protégées

**TLS/HTTPS**:
- HTTPS partout, même en développement (certificats auto-signés)
- TLS 1.2 minimum, TLS 1.3 recommandé
- HSTS (Strict-Transport-Security) pour forcer HTTPS
- Ne jamais désactiver la vérification des certificats (`verify=False` dans requests)

## Les outils que j'utilise pour l'authentification

| Outil | Usage |
|-------|-------|
| **Burp Suite** | Intercepter, modifier les cookies et tokens |
| **jwt.io** | Décoder et modifier les payloads JWT |
| **jwt_tool** | Exploiter les vulnérabilités JWT (alg:none, brute force) |
| **DevTools (Application tab)** | Voir et modifier les cookies du navigateur |
| **Python ssl** | Inspecter les certificats TLS |
| **requests** | Faire des requêtes HTTPS simplifiées |

---

**Progression suivante**: Pratiquer les exercices DVWA sur les Weak Session IDs et approfondir avec les labs JWT de TryHackMe (JWT Security module).
