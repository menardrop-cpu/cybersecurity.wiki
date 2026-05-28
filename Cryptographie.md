# Wiki Cryptographie

> La cryptographie est le fondement invisible de toute la sécurité numérique. Ce wiki explique chaque concept depuis les bases, avec des analogies du monde réel avant les formules techniques.

---

## Table des matières

1. [Pourquoi la cryptographie existe](#1-pourquoi-la-cryptographie-existe)
2. [Le chiffrement symétrique](#2-le-chiffrement-symétrique)
3. [Le chiffrement asymétrique](#3-le-chiffrement-asymétrique)
4. [Les fonctions de hachage](#4-les-fonctions-de-hachage)
5. [Les signatures numériques](#5-les-signatures-numériques)
6. [Les certificats et la PKI](#6-les-certificats-et-la-pki)
7. [TLS : comment HTTPS fonctionne](#7-tls--comment-https-fonctionne)
8. [Authentification par mot de passe](#8-authentification-par-mot-de-passe)
9. [Attaques cryptographiques](#9-attaques-cryptographiques)
10. [Commandes pratiques (OpenSSL)](#10-commandes-pratiques-openssl)
11. [Algorithmes : ce qui est sûr vs cassé](#11-algorithmes--ce-qui-est-sûr-vs-cassé)
12. [Glossaire](#12-glossaire)

---

## 1. Pourquoi la cryptographie existe

### Le problème de base

Imaginons que j'envoie un message à Alice en passant par le facteur. Le facteur peut lire le message. Quelqu'un peut intercepter l'enveloppe. Quelqu'un peut remplacer la lettre par une autre.

**Sur internet, ce problème est encore plus sérieux :**
* Chaque paquet réseau passe par des dizaines de routeurs avant d'arriver à destination
* N'importe qui sur le même réseau Wi-Fi peut capturer mes données (Wireshark)
* Un serveur compromis peut modifier les données en transit

La cryptographie répond à trois questions fondamentales :

```
CONFIDENTIALITÉ : "Seul le destinataire peut lire le message"
                  → Chiffrement

INTÉGRITÉ       : "Le message n'a pas été modifié en transit"
                  → Hachage

AUTHENTICITÉ    : "Le message vient bien de qui on croit"
                  → Signature numérique
```

### Un vocabulaire minimal

| Terme | Définition simple |
|-------|------------------|
| **Plaintext** | Le message original, lisible |
| **Ciphertext** | Le message chiffré, illisible |
| **Clé (Key)** | Le secret qui permet de chiffrer/déchiffrer |
| **Algorithme** | La méthode mathématique de chiffrement |
| **Chiffrer** | Transformer un message lisible en illisible |
| **Déchiffrer** | Transformer un message illisible en lisible |

```
Plaintext + Clé + Algorithme → Ciphertext
Ciphertext + Clé + Algorithme → Plaintext
```

### Le principe de Kerckhoffs (fondamental)

> La sécurité d'un système ne doit reposer que sur le secret de la clé, jamais sur le secret de l'algorithme.

En clair : les algorithmes modernes (AES, RSA...) sont **publics, documentés, auditables**. Leur force vient des mathématiques, pas du secret. Ce qui est secret, c'est uniquement ma clé.

---

## 2. Le chiffrement symétrique

### L'analogie du coffre-fort

Imaginons un coffre-fort avec **une seule clé**. Alice et Bob ont chacun une copie de cette clé. Alice met un message dans le coffre, le ferme. Bob l'ouvre avec sa copie de la clé.

C'est exactement ça le **chiffrement symétrique** : **une seule clé** pour chiffrer ET déchiffrer. Alice et Bob doivent posséder la même clé secrète.

```
Alice                           Bob
  │                               │
  │    MÊME CLÉ PARTAGÉE          │
  │ ◄──────────────────────────►  │
  │                               │
  │  Message     →  Chiffrement   │
  │  "Bonjour"   →  "X7#mZ9@q"   │
  │                               │
  │  "X7#mZ9@q"  →  Déchiffrement │
  │                →  "Bonjour"   │
```

### Le problème du partage de clé

Si Alice et Bob ont la même clé, il faut **la partager au préalable** de manière sécurisée. Mais si quelqu'un intercepte la clé lors du partage, tout est compromis.

C'est le **problème de distribution des clés**. On verra plus loin comment l'asymétrique résout ce problème.

### AES : l'algorithme standard

**AES (Advanced Encryption Standard)** est l'algorithme symétrique le plus utilisé au monde. Il est dans mon téléphone, dans HTTPS, dans les VPNs, dans les disques durs chiffrés.

**Principe de fonctionnement (simplifié) :**

AES découpe le message en blocs de 128 bits (16 octets) et applique 10, 12 ou 14 rounds de transformations mathématiques sur chaque bloc.

```
Tailles de clé AES :
  AES-128 : clé de 128 bits (16 octets) → 10 rounds → Très sûr
  AES-192 : clé de 192 bits (24 octets) → 12 rounds → Très sûr
  AES-256 : clé de 256 bits (32 octets) → 14 rounds → Sûr même contre les ordinateurs quantiques
```

**Les modes de chiffrement AES :**

Un mode détermine comment AES traite plusieurs blocs en séquence. Certains sont sûrs, d'autres sont cassés.

| Mode | Fonctionnement | Sûr ? | Usage |
|------|---------------|-------|-------|
| **ECB** (Electronic Codebook) | Chaque bloc indépendant | ❌ CASSÉ | Jamais en production |
| **CBC** (Cipher Block Chaining) | Chaque bloc dépend du précédent | ⚠️ Conditionnel | Historique, avec précautions |
| **CTR** (Counter) | Transforme AES en flux de bits | ✅ Sûr | Bonne option |
| **GCM** (Galois/Counter Mode) | CTR + authentification intégrée | ✅ Recommandé | HTTPS, TLS 1.3 |

**Pourquoi ECB est cassé :**

ECB chiffre chaque bloc de 16 octets indépendamment. Conséquence : deux blocs identiques en plaintext donnent deux blocs identiques en ciphertext. Un attaquant peut voir les patterns.

```
Exemple célèbre : l'image du manchot Linux chiffrée en ECB
  → On voit encore la silhouette du manchot dans le ciphertext
  → ECB ne cache pas les structures répétitives
```

**GCM : pourquoi c'est le meilleur choix :**

GCM = CTR (confidentialité) + GHASH (intégrité). Il chiffre ET authentifie en une seule passe. Si quelqu'un modifie le ciphertext, le déchiffrement échoue.

### Chiffrement de flux (Stream Cipher)

Au lieu de traiter des blocs, un **chiffrement de flux** génère un keystream pseudo-aléatoire et l'XOR avec le plaintext.

```
Plaintext  : 01001000 01100101 (= "He")
Keystream  : 11010110 10011010
Ciphertext : 10011110 11111111 (XOR des deux)

Déchiffrement : Ciphertext XOR Keystream → Plaintext
```

**ChaCha20** est le chiffrement de flux moderne recommandé. Il est plus rapide qu'AES sur les systèmes sans accélération matérielle (smartphones modestes, IoT).

---

## 3. Le chiffrement asymétrique

### L'analogie du cadenas ouvert

Imaginons un cadenas sans clé. Tout le monde peut en avoir un exemplaire ouvert. Je mets mon message dans une boîte, je la ferme avec le cadenas de Bob (que Bob m'a envoyé ouvert, sans risque). Maintenant **seul Bob** peut l'ouvrir, car lui seul a la clé du cadenas.

C'est le **chiffrement asymétrique** : **deux clés mathématiquement liées**.

```
Clé publique  : partagée avec tout le monde, sert à CHIFFRER
Clé privée    : gardée secrète, sert à DÉCHIFFRER

Ce qui est chiffré avec la clé publique
ne peut être déchiffré qu'avec la clé privée correspondante.
```

### Comment les deux clés sont liées

Les clés asymétriques reposent sur des problèmes mathématiques "faciles dans un sens, quasi-impossibles dans l'autre".

**Exemple avec la multiplication :**
```
Facile    : 17 × 19 = 323
Difficile : 323 = ??? × ???  (factorisation de grands nombres)
```

RSA repose exactement sur ce principe. Il est trivial de multiplier deux grands nombres premiers ensemble. Mais factoriser leur produit est exponentiellement difficile.

**La taille de clé change tout :**
```
RSA 512 bits  : cassé en quelques heures (ne jamais utiliser)
RSA 1024 bits : cassé par certains acteurs étatiques (éviter)
RSA 2048 bits : sûr pour les usages courants jusqu'à ~2030
RSA 4096 bits : sûr à long terme, mais plus lent
```

### RSA : fonctionnement pédagogique

RSA utilise deux grands nombres premiers `p` et `q`.

```
Génération des clés (simplifié) :
  1. Je choisis deux grands premiers : p=61, q=53 (ex simplifiés)
  2. n = p × q = 3233  (la clé publique contient n)
  3. φ(n) = (p-1)(q-1) = 3120
  4. Je choisis e = 17 (exposant public)
  5. Je calcule d tel que e×d ≡ 1 mod φ(n) → d = 2753 (clé privée)

Clé publique  : (n=3233, e=17)
Clé privée    : (n=3233, d=2753)

Chiffrement   : C = M^e mod n
Déchiffrement : M = C^d mod n
```

En pratique, les nombres sont de 2048 bits ou plus.

### Cryptographie sur courbes elliptiques (ECC)

**ECC (Elliptic Curve Cryptography)** utilise les propriétés mathématiques des courbes elliptiques au lieu des grands nombres premiers.

```
Avantage majeur : même niveau de sécurité avec des clés BEAUCOUP plus courtes.

RSA 3072 bits ≈ ECC 256 bits en termes de sécurité

Courbes standards utilisées :
  P-256 (secp256r1) : standard NIST, utilisé dans HTTPS
  Curve25519        : conçue pour être résistante aux backdoors, très rapide
  secp256k1         : utilisée dans Bitcoin
```

ECC est préféré pour les systèmes limités (smartphones, IoT, cartes à puce) car les opérations sont plus rapides et les clés plus courtes.

### Diffie-Hellman : échanger une clé secrète sur un canal public

DH résout le problème fondamental : comment partager une clé secrète avec quelqu'un sans jamais l'envoyer sur le réseau ?

**Analogie des couleurs :**

```
1. Alice et Bob partent chacun avec la même couleur de base : JAUNE (public)

2. Alice choisit une couleur secrète : ROUGE (privé)
   Bob choisit une couleur secrète : BLEU (privé)

3. Alice mélange JAUNE + ROUGE = ORANGE → envoie ORANGE à Bob
   Bob mélange JAUNE + BLEU = VERT → envoie VERT à Alice

4. Alice mélange VERT (reçu) + ROUGE (secret) = MARRON
   Bob mélange ORANGE (reçu) + BLEU (secret) = MARRON

Les deux arrivent à MARRON (le secret partagé)
sans jamais avoir échangé leur couleur secrète !
```

En mathématiques, la "couleur" est remplacée par des exponentielles modulaires. Le résultat (MARRON) devient la clé symétrique partagée.

**ECDH (Elliptic Curve Diffie-Hellman)** est la version sur courbes elliptiques, plus efficace et recommandée.

### Limitation de l'asymétrique

Le chiffrement asymétrique est **10 à 1000 fois plus lent** que le symétrique.

**En pratique, on ne chiffre jamais un gros fichier avec RSA.** On utilise un protocole hybride :

```
1. Je génère une clé symétrique AES aléatoire (appelée "session key")
2. Je chiffre le gros fichier avec AES (rapide)
3. Je chiffre uniquement la session key avec RSA (asymétrique)
4. J'envoie : [session key chiffrée RSA] + [fichier chiffré AES]

Le destinataire :
1. Déchiffre la session key avec sa clé privée RSA
2. Déchiffre le fichier avec la session key AES
```

C'est exactement ce que fait TLS (HTTPS) à chaque connexion.

---

## 4. Les fonctions de hachage

### L'analogie de l'empreinte digitale

Chaque personne a une empreinte unique. Je peux prendre l'empreinte d'une personne et la comparer à une autre empreinte pour voir si elles correspondent. Mais je ne peux pas "reconstruire" la personne à partir de son empreinte.

Une **fonction de hachage** fait la même chose avec des données :

```
Données (n'importe quelle taille) → HASH → Empreinte de taille fixe

"Bonjour"  → SHA-256 → a665a45920422f9d417e4867efdc4fb8a04a1f3fff1fa07e998e86f7f7a27ae3
"Bonjour." → SHA-256 → f9e89d1e8e81a2c5b8f4e1c7e6d8b3f2a4c1d7e9b2f5a8c3e6d1b4f7a2c5e8d1
```

**Même un seul caractère différent donne un hash complètement différent.** C'est l'effet avalanche.

### 4 propriétés fondamentales

**1. Déterministe**
```
Le même input donne toujours le même hash.
SHA-256("Bonjour") = toujours le même résultat
```

**2. Résistance à la préimage (one-way)**
```
Connaissant H = hash(x), il est quasi-impossible de retrouver x.
Impossible de "déchiffrer" un hash.
```

**3. Résistance aux collisions**
```
Quasi-impossible de trouver deux inputs différents qui donnent le même hash.
x ≠ y mais hash(x) = hash(y) → ne doit pas arriver
```

**4. Effet avalanche**
```
Un petit changement dans l'input change complètement le hash.
hash("abc")  ≠ hash("abd")   [même si 1 seul caractère change]
```

### Les algorithmes de hachage

```
MD5    : 128 bits de hash → CASSÉ, collisions trouvées (ne pas utiliser pour la sécurité)
SHA-1  : 160 bits de hash → CASSÉ, collisions trouvées (ne pas utiliser pour la sécurité)

SHA-256 : 256 bits de hash → Sûr, très utilisé (Bitcoin, SSL, Git...)
SHA-384 : 384 bits de hash → Sûr
SHA-512 : 512 bits de hash → Sûr, plus solide que SHA-256

SHA-3 (Keccak) : Algorithme différent de SHA-2, conçu comme alternative
                  résistante aux failles structurelles de SHA-2

BLAKE2 : Plus rapide que SHA-2, sûr, utilisé dans WireGuard
BLAKE3 : Version encore plus rapide de BLAKE2
```

**Tailles de hash en caractères hexadécimaux :**

| Algorithme | Bits | Caractères hex |
|-----------|------|----------------|
| MD5 | 128 | 32 |
| SHA-1 | 160 | 40 |
| SHA-256 | 256 | 64 |
| SHA-512 | 512 | 128 |

### Usages courants du hachage

**Vérifier l'intégrité d'un fichier :**
```bash
# Vérifier qu'un fichier téléchargé n'est pas corrompu ou modifié
sha256sum kali-linux-2025.iso
# Compare avec le hash officiel publié par Kali Linux
```

**Stocker les mots de passe :**
```
❌ Jamais en clair dans la base de données
❌ Jamais chiffré de manière réversible
✅ Haché avec un algorithme adapté (bcrypt, Argon2)

Si la DB est volée, l'attaquant a les hashes mais pas les mots de passe.
```

**Identifier un commit Git :**
```
Chaque commit Git est identifié par son hash SHA-1
commit 7a1f3e8a9b2c4d5e6f7g8h9i0j1k2l3m
```

**Vérifier l'intégrité d'un message :**
Voir HMAC plus bas.

### HMAC : hachage avec authentification

Un hash seul ne suffit pas à garantir l'authenticité. Un attaquant peut recalculer un hash.

**HMAC (Hash-based Message Authentication Code)** combine un hash avec une clé secrète :

```
HMAC(message, clé secrète) → Code d'authentification

Seul quelqu'un connaissant la clé secrète peut produire ou vérifier ce code.
```

HMAC est utilisé dans les JWT (tokens d'authentification web) et dans les APIs (vérifier que les requêtes viennent bien du bon client).

---

## 5. Les signatures numériques

### L'analogie du cachet de cire

Au Moyen Âge, les nobles signaient leurs lettres avec un cachet de cire portant leur sceau unique. N'importe qui pouvait voir que la lettre venait bien d'eux (le sceau est public), mais personne ne pouvait imiter le sceau (seul le noble avait le moule).

Une **signature numérique** fonctionne pareil, avec clé privée et clé publique.

```
SIGNER    : Je signe avec ma CLÉ PRIVÉE (que moi seul possède)
VÉRIFIER  : Tout le monde vérifie avec ma CLÉ PUBLIQUE (publiée)

Si la vérification réussit → le message vient bien de moi ET n'a pas été modifié
```

### Comment ça fonctionne techniquement

```
Processus de signature :
  1. Je calcule le hash de mon document : H = hash(document)
  2. Je chiffre ce hash avec ma clé PRIVÉE : signature = encrypt(H, clé_privée)
  3. J'envoie : document + signature

Processus de vérification :
  1. Le destinataire calcule : H' = hash(document)
  2. Il déchiffre la signature avec ma clé PUBLIQUE : H = decrypt(signature, clé_publique)
  3. Il compare : H == H' ?
     → Oui : le document vient bien de moi et n'a pas été modifié
     → Non : le document a été altéré OU vient de quelqu'un d'autre
```

**Pourquoi on ne signe pas directement le document avec RSA ?**
Signer directement un gros document avec RSA serait trop lent. On signe uniquement son hash (empreinte courte), ce qui est rapide.

### Algorithmes de signature

| Algorithme | Basé sur | Longueur signature | Sûr ? |
|-----------|---------|-------------------|-------|
| **RSA-PKCS1** | Factorisation | 256+ octets | ⚠️ Obsolète |
| **RSA-PSS** | Factorisation | 256+ octets | ✅ Recommandé |
| **ECDSA** | Courbes elliptiques | 64-132 octets | ✅ Recommandé |
| **EdDSA (Ed25519)** | Courbes elliptiques | 64 octets | ✅ Recommandé |

**Ed25519** est le choix moderne : clé de 32 octets seulement, très rapide, résistant aux erreurs d'implémentation.

### Cas d'usage concrets

```
Emails (PGP/GPG)   : signer ses emails pour prouver leur authenticité
Git commits        : git commit -S (signe avec GPG)
Mises à jour logiciel : vérifier que le package vient bien de l'éditeur
Certificats TLS    : la CA signe le certificat pour l'authentifier
Tokens JWT         : le serveur signe le token pour que le client vérifie
```

---

## 6. Les certificats et la PKI

### Le problème de confiance

Je reçois une clé publique de "Google". Mais comment je sais que c'est vraiment Google et pas un attaquant qui se fait passer pour Google ?

**Le problème : la distribution des clés publiques.**

```
Moi → (je veux parler à Google)
Google m'envoie sa clé publique
Mais un attaquant au milieu pourrait envoyer SA clé publique à la place
```

La solution : **les certificats et la PKI**.

### Qu'est-ce qu'un certificat X.509 ?

Un **certificat** est un document qui lie une clé publique à une identité (un domaine, une organisation, une personne).

```
Certificat X.509 contient :
  → Identité du titulaire (Subject) : google.com
  → Clé publique du titulaire
  → Validité : du 01/01/2026 au 01/01/2027
  → Émetteur (Issuer) : DigiCert Inc
  → Signature numérique de l'émetteur
  → Usage autorisé : chiffrement web, signature...
```

La **signature** à la fin du certificat est l'élément clé. Elle dit :

> "DigiCert certifie que la clé publique ci-dessus appartient bien à google.com"

### La chaîne de confiance (PKI)

**PKI (Public Key Infrastructure)** est le système de confiance hiérarchique qui valide les certificats.

```
Root CA (Autorité de Certification Racine)
  │
  │ signe
  │
  └── Intermediate CA (CA intermédiaire)
          │
          │ signe
          │
          └── Certificat du site : google.com

Moi (navigateur)
  │
  │ Je fais confiance aux Root CAs (installées dans mon OS/navigateur)
  │
  └── Je vérifie la chaîne jusqu'à google.com
      Root CA → vérifie Intermediate CA → vérifie google.com
      Si la chaîne est valide : le site est authentique ✅
```

**Root CAs préinstallées dans mon navigateur :** DigiCert, Let's Encrypt, Sectigo, GlobalSign, Comodo, etc. Il y en a ~150 en standard.

### Let's Encrypt : les certificats gratuits

**Let's Encrypt** est une CA gratuite et automatisée qui a démocratisé HTTPS.

Elle utilise le protocole **ACME** qui vérifie automatiquement que je contrôle bien le domaine :
```
1. Let's Encrypt m'envoie un challenge : "mets ce fichier sur ton serveur web"
2. Je le fais
3. Let's Encrypt vérifie en chargeant le fichier
4. Si OK : il émet un certificat valide 90 jours
```

### Lire un certificat

```bash
# Voir le certificat d'un site en ligne
openssl s_client -connect google.com:443 | openssl x509 -text -noout

# Voir les infos essentielles
openssl x509 -in mon_certificat.pem -text -noout | grep -A 5 "Subject\|Issuer\|Validity"
```

### CRL et OCSP : révoquer un certificat

Si une clé privée est compromise, le certificat doit être révoqué avant son expiration.

```
CRL (Certificate Revocation List) :
  → Liste publiée par la CA de tous les certificats révoqués
  → Mon navigateur télécharge périodiquement cette liste
  → Inconvénient : peut être volumineuse et non à jour

OCSP (Online Certificate Status Protocol) :
  → Mon navigateur interroge la CA en temps réel
  → "Ce certificat est-il encore valide ?"
  → Réponse : Good, Revoked ou Unknown
  → Inconvénient : la CA sait quel site je consulte (privacy)
```

---

## 7. TLS : comment HTTPS fonctionne

### TLS vs SSL

**SSL (Secure Sockets Layer)** est l'ancien protocole. Il est **cassé** (SSLv2, SSLv3, TLS 1.0, TLS 1.1 sont tous compromis).

**TLS (Transport Layer Security)** est le successeur moderne.

```
À utiliser aujourd'hui :
  TLS 1.2 : acceptable, encore très répandu
  TLS 1.3 : recommandé, plus rapide, plus sûr, moins d'options dangereuses
```

### Le TLS Handshake : établir une connexion sécurisée

**TLS 1.3 en 5 étapes (simplifié) :**

```
Client (navigateur)            Serveur (google.com)
        │                              │
        │   1. Client Hello            │
        │  ─────────────────────────► │
        │  Versions TLS supportées     │
        │  Suites cryptographiques     │
        │  Paramètre DH aléatoire      │
        │                              │
        │   2. Server Hello            │
        │  ◄───────────────────────── │
        │  Version TLS choisie         │
        │  Suite cryptographique       │
        │  Paramètre DH du serveur     │
        │  Certificat + signature CA   │
        │                              │
        │   3. Client vérifie          │
        │  Signature valide ?          │
        │  Chaîne PKI valide ?         │
        │  CN = google.com ?           │
        │                              │
        │   DH Key Exchange            │
        │  Les deux calculent le       │
        │  même secret partagé         │
        │  (sans jamais l'envoyer)     │
        │                              │
        │   4. Finished                │
        │  ─────────────────────────► │
        │  MAC vérifiant l'intégrité   │
        │  du handshake                │
        │                              │
        │   5. Connexion chiffrée      │
        │  ◄────────────────────────► │
        │  AES-GCM ou ChaCha20         │
```

### Cipher Suite : la liste des algorithmes

Une **cipher suite** est la combinaison d'algorithmes utilisés dans une connexion TLS.

```
Exemple TLS 1.3 :
TLS_AES_256_GCM_SHA384

Décomposé :
  TLS         → Protocole
  AES_256_GCM → Algorithme de chiffrement symétrique
  SHA384      → Algorithme de hachage pour l'intégrité

Exemple TLS 1.2 (plus complexe) :
TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384

  ECDHE       → Échange de clé (DH sur courbes elliptiques, ephemeral)
  RSA         → Algorithme d'authentification du certificat
  AES_256_GCM → Chiffrement symétrique
  SHA384      → Hachage
```

**Ephemeral (E dans ECDHE) :** la clé DH est regénérée à chaque session. Même si la clé privée RSA du serveur est compromise plus tard, les sessions passées restent protégées. C'est le **Perfect Forward Secrecy (PFS)**.

---

## 8. Authentification par mot de passe

### Pourquoi on ne stocke jamais les mots de passe en clair

```
Cas réel : une base de données est volée.

Stockage en clair :
  Attaquant voit directement : admin:password123, alice:qwerty

Stockage chiffré :
  L'attaquant vole aussi la clé de chiffrement → pareil
  Ou force brute la clé → récupère tous les mots de passe

Stockage haché (correctement) :
  L'attaquant voit : alice:$2b$12$xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
  Il ne peut pas retrouver le mot de passe directement
  Il doit tester chaque possibilité, ce qui prend du temps
```

### Les problèmes avec un hash simple

**SHA-256(password)** est insuffisant pour les mots de passe. Pourquoi ?

**1. Tables arc-en-ciel (Rainbow Tables) :**
Des attaquants ont précalculé les hashs de millions de mots de passe courants.

```
Si je stocke SHA-256("password123")
l'attaquant cherche ce hash dans sa table et trouve immédiatement "password123"
```

**2. Calcul trop rapide :**
SHA-256 est conçu pour être ultra-rapide. Sur un GPU moderne, on peut tester **10 milliards de hashs par seconde**. Un mot de passe de 8 caractères se casse en quelques minutes.

### Le sel (Salt) : rendre chaque hash unique

Un **sel** est un string aléatoire ajouté au mot de passe avant de le hasher.

```
Sans sel :
  hash("password123") → toujours le même résultat

Avec sel (différent par utilisateur) :
  hash("password123" + "s3lAl3at01re!") → hash unique pour cet utilisateur
  hash("password123" + "autreSel#7829")  → hash totalement différent
```

Le sel est stocké en clair à côté du hash (ce n'est pas un secret). Son rôle est de rendre les rainbow tables inutilisables, car elles devraient être recalculées pour chaque sel.

### Algorithmes adaptés aux mots de passe

Ces algorithmes sont **intentionnellement lents** pour ralentir les attaques par force brute.

**bcrypt :**
```
$2b$12$SaLtSaLtSaLtSaLtSaLtHASHHASHHASHHASHHASHHASHHASH

Structure :
  $2b$    → Version bcrypt
  $12$    → Coût (work factor) : 2^12 = 4096 itérations
  SaLt... → 22 caractères de sel
  HASH... → Hash proprement dit

Plus le coût est élevé, plus c'est lent.
Régler le coût pour que le hachage prenne ~100ms sur mon serveur.
```

**Argon2 (recommandé aujourd'hui) :**
Gagnant du Password Hashing Competition (2015). Résistant aux attaques GPU et ASIC.

Trois variantes :
* `Argon2d` : résistant aux attaques par canal auxiliaire, usage serveur
* `Argon2i` : résistant aux timing attacks, usage hashage de mots de passe
* `Argon2id` : combinaison des deux (recommandé par défaut)

Paramètres : mémoire (en KB), itérations, parallélisme.

**PBKDF2 :**
Standard plus ancien, toujours acceptable. Utilisé dans les certificats PKCS#8, WPA2.

### Tableau comparatif

| Algorithme | Résistant GPU | Sel intégré | Recommandé |
|-----------|--------------|------------|----------|
| MD5 | ❌ | ❌ | ❌ Cassé |
| SHA-256 simple | ❌ | ❌ | ❌ Inadapté |
| bcrypt | ⚠️ Moyen | ✅ | ✅ Acceptable |
| PBKDF2 | ⚠️ Moyen | ✅ | ✅ Acceptable |
| scrypt | ✅ | ✅ | ✅ Bon |
| Argon2id | ✅ | ✅ | ✅ Recommandé |

---

## 9. Attaques cryptographiques

### Force brute

Tester toutes les possibilités jusqu'à trouver la bonne clé ou le bon mot de passe.

```
Alphabet de 62 caractères (a-z, A-Z, 0-9)

Mot de passe 6 chars  : 62^6  = 56 milliards de possibilités → quelques secondes GPU
Mot de passe 8 chars  : 62^8  = 218 trillions de possibilités → quelques heures GPU
Mot de passe 12 chars : 62^12 = absurdement grand → siècles même avec beaucoup de GPUs
```

**Contre-mesure :** mots de passe longs, algorithmes lents (bcrypt, Argon2).

### Attaque par dictionnaire

Au lieu de tester toutes les possibilités, on teste d'abord les mots de passe les plus courants.

```
Liste RockYou (14 millions de mots de passe courants)
  "123456"
  "password"
  "qwerty"
  "admin"
  ...
```

**Contre-mesure :** bannir les mots de passe trop courants, ajouter des règles de complexité.

### Collision (hachage)

Trouver deux messages différents avec le même hash.

```
MD5("messageA") = MD5("messageB") → cassé, fait en secondes
SHA-1 : collision démontrée en 2017 (SHAttered attack)
SHA-256 : aucune collision connue
```

**Impact pratique :** un attaquant pourrait créer un document malveillant avec le même hash qu'un document légitime, puis substituer l'un à l'autre.

### MITM (Man in the Middle)

L'attaquant se positionne entre les deux parties et intercepte les communications.

```
Alice ──► [Attaquant] ──► Bob
          Intercept
          Modifie si possible

Sans TLS : tout en clair, l'attaquant lit tout
Avec TLS mal configuré : SSL Stripping (downgrade vers HTTP)
Avec TLS correctement configuré : le certificat empêche l'usurpation
```

**HSTS (HTTP Strict Transport Security) :** mécanisme qui force le navigateur à toujours utiliser HTTPS et refuse les certificats invalides. Contre le SSL Stripping.

### Timing Attack

Certaines implémentations prennent plus ou moins de temps selon la valeur comparée, révélant des informations.

```
Comparaison naïve de mots de passe :
  "ab..." → compare a avec a → ok, compare b avec b → ok, compare c... → stop (différent)
  → Temps de réponse révèle combien de caractères sont corrects

Contre-mesure : comparaison en temps constant (hmac.compare_digest en Python)
```

### Attaques quantiques

Les ordinateurs quantiques menacent certains algorithmes asymétriques.

```
RSA, ECDSA, ECDH : cassés par un ordinateur quantique suffisamment puissant
                   (algorithme de Shor)

Hachage SHA-256  : sécurité réduite de moitié (algorithme de Grover)
                   mais toujours sûr avec des tailles suffisantes

AES-256          : résistant aux attaques quantiques connues
```

**Post-quantum cryptography :** le NIST a standardisé en 2024 les premiers algorithmes résistants aux ordinateurs quantiques : CRYSTALS-Kyber (échange de clé), CRYSTALS-Dilithium (signature).

---

## 10. Commandes pratiques (OpenSSL)

### Hash et vérification d'intégrité

```bash
# Calculer le hash SHA-256 d'un fichier
sha256sum fichier.txt
openssl dgst -sha256 fichier.txt

# Calculer le hash MD5
md5sum fichier.txt
openssl dgst -md5 fichier.txt

# Comparer deux fichiers par hash
sha256sum fichier1.txt fichier2.txt | sort | uniq -d

# Vérifier l'intégrité d'un fichier avec un hash fourni
echo "hash_expected  fichier.txt" | sha256sum --check
```

### Génération de clés et certificats

```bash
# Générer une clé privée RSA 4096 bits
openssl genrsa -out private.pem 4096

# Générer une clé privée RSA protégée par passphrase
openssl genrsa -aes256 -out private_protected.pem 4096

# Extraire la clé publique depuis la clé privée
openssl rsa -in private.pem -pubout -out public.pem

# Générer une clé privée ECC (Ed25519)
openssl genpkey -algorithm ED25519 -out private_ec.pem

# Créer un certificat auto-signé (pour tests)
openssl req -new -x509 -key private.pem -out certificate.pem -days 365

# Créer une CSR (Certificate Signing Request)
openssl req -new -key private.pem -out csr.pem

# Voir le contenu d'un certificat
openssl x509 -in certificate.pem -text -noout

# Voir la date d'expiration
openssl x509 -in certificate.pem -noout -dates
```

### Chiffrement symétrique

```bash
# Chiffrer un fichier avec AES-256-CBC
openssl enc -aes-256-cbc -in fichier.txt -out fichier_chiffre.enc -pbkdf2

# Déchiffrer
openssl enc -aes-256-cbc -d -in fichier_chiffre.enc -out fichier_dechiffre.txt -pbkdf2

# Chiffrement avec clé hexadécimale
openssl enc -aes-256-cbc -K hexkey -iv hexiv -in fichier.txt -out chiffre.enc
```

### Chiffrement asymétrique (RSA)

```bash
# Chiffrer un fichier avec la clé publique
openssl rsautl -encrypt -pubin -inkey public.pem -in secret.txt -out secret.enc

# Déchiffrer avec la clé privée
openssl rsautl -decrypt -inkey private.pem -in secret.enc -out secret_dechiffre.txt
```

### Signature numérique

```bash
# Signer un fichier
openssl dgst -sha256 -sign private.pem -out signature.sig fichier.txt

# Vérifier la signature
openssl dgst -sha256 -verify public.pem -signature signature.sig fichier.txt
# → "Verified OK" ou "Verification Failure"
```

### Connexions TLS et certificats

```bash
# Voir le certificat d'un site
openssl s_client -connect google.com:443

# Voir les détails du certificat
openssl s_client -connect google.com:443 | openssl x509 -text -noout

# Tester les versions TLS supportées
openssl s_client -tls1_3 -connect google.com:443
openssl s_client -tls1_2 -connect google.com:443

# Voir quelle cipher suite est utilisée
openssl s_client -connect google.com:443 | grep "Cipher is"

# Tester si SSLv3 est encore activé (vulnérabilité POODLE)
openssl s_client -ssl3 -connect target.com:443
# → "handshake failure" = bien, SSLv3 désactivé
```

### Encodages

```bash
# Encoder en base64
echo "MonMessage" | base64

# Décoder base64
echo "TW9uTWVzc2FnZQo=" | base64 -d

# Convertir un fichier binaire en hex
xxd fichier.bin | head
hexdump -C fichier.bin | head

# Générer des octets aléatoires (pour créer une clé)
openssl rand -hex 32                    # 32 octets en hex (256 bits)
openssl rand -base64 32                 # 32 octets en base64
```

---

## 11. Algorithmes : ce qui est sûr vs cassé

### Chiffrement symétrique

| Algorithme | Clé | Statut | Notes |
|-----------|-----|--------|-------|
| DES | 56 bits | ❌ Cassé | Cassé en 1997 |
| 3DES | 168 bits | ⚠️ Obsolète | Déprécié depuis 2023 |
| RC4 | variable | ❌ Cassé | Biais statistiques connus |
| Blowfish | variable | ⚠️ Vieux | Remplacé par AES |
| AES-128 | 128 bits | ✅ Sûr | Standard actuel |
| AES-256 | 256 bits | ✅ Sûr | Résistant au quantique |
| ChaCha20 | 256 bits | ✅ Sûr | Alternative à AES |

### Hachage

| Algorithme | Bits | Statut | Notes |
|-----------|------|--------|-------|
| MD5 | 128 | ❌ Cassé | Collisions triviales |
| SHA-1 | 160 | ❌ Cassé | Attaque SHAttered (2017) |
| SHA-256 | 256 | ✅ Sûr | Standard actuel |
| SHA-512 | 512 | ✅ Sûr | Plus solide |
| SHA-3 | variable | ✅ Sûr | Alternative à SHA-2 |
| bcrypt | — | ✅ Sûr | Mots de passe uniquement |
| Argon2id | — | ✅ Recommandé | Mots de passe, standard actuel |

### Asymétrique

| Algorithme | Clé minimale | Statut | Notes |
|-----------|-------------|--------|-------|
| RSA-1024 | 1024 bits | ❌ Insuffisant | Factorisation possible |
| RSA-2048 | 2048 bits | ✅ Acceptable | Standard actuel |
| RSA-4096 | 4096 bits | ✅ Sûr | Long terme |
| ECDSA P-256 | 256 bits | ✅ Sûr | NIST standard |
| Ed25519 | 256 bits | ✅ Recommandé | Rapide, sûr, simple |
| ECDH | 256 bits | ✅ Sûr | Échange de clé |

### Protocoles TLS

| Version | Statut | Notes |
|---------|--------|-------|
| SSL 2.0 | ❌ Cassé | Ne jamais utiliser |
| SSL 3.0 | ❌ Cassé | Vulnérabilité POODLE |
| TLS 1.0 | ❌ Cassé | Vulnérabilité BEAST |
| TLS 1.1 | ❌ Cassé | Déprécié RFC 8996 |
| TLS 1.2 | ⚠️ Acceptable | Encore très répandu |
| TLS 1.3 | ✅ Recommandé | Supprimer les vieilles cipher suites |

---

## 12. Glossaire

| Terme | Définition |
|-------|-----------|
| **AES** | Advanced Encryption Standard, algorithme symétrique standard |
| **Asymétrique** | Chiffrement avec deux clés : publique (chiffrer) et privée (déchiffrer) |
| **CA (Certificate Authority)** | Autorité de certification qui signe les certificats |
| **Certificat X.509** | Document liant une clé publique à une identité, signé par une CA |
| **Chiffrement** | Transformer un message lisible en illisible avec une clé |
| **Cipher Suite** | Combinaison d'algorithmes utilisés dans une session TLS |
| **Ciphertext** | Données chiffrées, illisibles sans la clé |
| **Collision** | Deux inputs différents produisant le même hash |
| **CRL** | Certificate Revocation List, liste des certificats révoqués |
| **DH/ECDH** | Échange de clé Diffie-Hellman, permet de partager un secret sur un canal public |
| **ECC** | Elliptic Curve Cryptography, cryptographie sur courbes elliptiques |
| **Ed25519** | Algorithme de signature sur courbes elliptiques, recommandé |
| **GCM** | Mode AES avec authentification intégrée, recommandé |
| **Hash** | Empreinte numérique de taille fixe d'une donnée de taille variable |
| **HMAC** | Hash avec clé secrète pour authentification |
| **HSTS** | HTTP Strict Transport Security, force HTTPS dans le navigateur |
| **IV/Nonce** | Valeur aléatoire utilisée avec une clé pour varier le chiffrement |
| **Kerckhoffs** | Principe : la sécurité repose sur la clé, pas sur le secret de l'algorithme |
| **Keystretching** | Rendre délibérément lent le hachage des mots de passe |
| **OCSP** | Protocole de vérification en temps réel de la validité d'un certificat |
| **PFS** | Perfect Forward Secrecy, protection des sessions passées en cas de compromission |
| **Plaintext** | Données en clair, lisibles |
| **PKI** | Infrastructure de gestion des clés publiques et certificats |
| **Rainbow Table** | Table précalculée de hashs pour casser les mots de passe |
| **RSA** | Algorithme asymétrique basé sur la factorisation de grands nombres |
| **Sel (Salt)** | Valeur aléatoire ajoutée au mot de passe avant hachage |
| **Signature numérique** | Hash d'un document chiffré avec la clé privée |
| **Symétrique** | Chiffrement avec une seule et même clé partagée |
| **TLS** | Transport Layer Security, protocole sécurisant HTTPS |

---

*Dernière mise à jour : mai 2026. Rédigé à partir des standards NIST et des bonnes pratiques en vigueur.*
