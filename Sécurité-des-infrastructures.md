# Infrastructure sécurisée : Docker, Nginx et HTTPS

> Notes personnelles — Module Web Security (Jedha Fullstack)

---

## La logique globale avant tout

Quand je déploie une vraie application web, j'ai trois problèmes fondamentaux à résoudre :

* **Cohérence** : l'app tourne pareil sur mon PC, sur le serveur de prod, sur le PC d'un collègue
* **Sécurité** : le trafic est chiffré, les attaques sont filtrées avant d'atteindre mon code
* **Séparation des responsabilités** : chaque brique fait une chose et la fait bien

La stack que j'utilise pour répondre à ces trois problèmes :

```
Internet → Nginx (reverse proxy + HTTPS + headers sécu) → Gunicorn (serveur WSGI) → Flask (mon app Python)
```

Chaque composant est isolé dans un conteneur Docker. Docker Compose les fait tourner ensemble.

---

## Docker

### Ce que c'est

Docker me permet d'emballer une application avec tout ce dont elle a besoin (dépendances, config, environnement d'exécution) dans une boîte portable appelée **conteneur**.

L'analogie qui m'a aidé à comprendre : avant Docker, copier une app d'un serveur à l'autre c'était comme déménager une cuisine entière. Docker c'est la boîte standardisée qui contient exactement ce qu'il faut, rien de plus.

Docker a été créé en 2013 et son logo est une baleine qui porte des conteneurs de livraison. Comme les conteneurs maritimes ont standardisé le transport mondial, Docker standardise le déploiement logiciel.

### Pourquoi pas juste une VM ?

| VM | Conteneur Docker |
|---|---|
| Virtualise le matériel ET l'OS complet | Partage le noyau du système hôte |
| 700 Mo minimum même vide | Quelques Mo |
| Démarre en minutes | Démarre en secondes |
| Isolation totale (plus sécurisé) | Isolation applicative (plus léger) |

Les VMs virtualisent une cuisine entière. Les conteneurs emportent juste les ustensiles dont j'ai besoin pour ma recette.

### Images et conteneurs : la distinction clé

* **Image** = le plan de construction, la recette. Immuable, ne change jamais une fois créée.
* **Conteneur** = l'instance qui tourne à partir de ce plan. Éphémère, peut être créé et détruit.

Je peux créer dix conteneurs identiques depuis la même image. Modifier l'un ne touche pas aux autres ni à l'image source. L'image fonctionne comme une classe en POO, le conteneur comme un objet instancié.

**Important** : quand un conteneur tourne, il ajoute une couche d'écriture fine par-dessus les couches immuables de l'image. Toutes mes modifications restent dans cette couche. Si je supprime le conteneur, ces modifications disparaissent.

### Le système de couches (layers)

Chaque instruction du Dockerfile crée une couche. Ces couches sont mises en cache. Si une couche n'a pas changé depuis la dernière build, Docker la réutilise. C'est pour ça que l'ordre des instructions dans le Dockerfile est important.

```
Couche 5 : mon code (change souvent)
Couche 4 : dépendances Python (change rarement)
Couche 3 : installation de pip
Couche 2 : répertoire de travail
Couche 1 : image Python de base
```

Si je modifie mon code, Docker ne recalcule que les couches 5 et au-dessus. Il réutilise les couches 1 à 4 depuis le cache. Build ultra rapide.

### Commandes essentielles

```bash
# Vérifier la version installée
docker --version

# Lister les images locales
docker images

# Télécharger une image depuis Docker Hub
docker pull nginx

# Lancer un conteneur
# -d = détaché (en arrière-plan)
# -p 8080:80 = port 8080 de ma machine → port 80 du conteneur
# --name = donner un nom au lieu d'un ID aléatoire
docker run -d -p 8080:80 --name mon-nginx nginx

# Lister les conteneurs en cours d'exécution
docker ps

# Lister tous les conteneurs (y compris arrêtés)
docker ps -a

# Entrer dans un conteneur avec un shell interactif
docker exec -it mon-nginx bash

# Voir les logs d'un conteneur
docker logs mon-nginx

# Arrêter un conteneur (proprement)
docker stop mon-nginx

# Supprimer un conteneur arrêté
docker rm mon-nginx

# Arrêter et supprimer d'un coup
docker rm -f mon-nginx

# Supprimer une image
docker rmi nginx

# Nettoyer tout ce qui est inutilisé (images, conteneurs, volumes, réseaux)
docker system prune
```

### Le Dockerfile : ma recette personnalisée

Les images toutes faites (nginx, python...) c'est bien pour les composants standard. Mais mon application a son propre code et ses propres dépendances. Je dois créer ma propre image avec un Dockerfile.

```dockerfile
# Base : image Python 3.11 version allégée
FROM python:3.11-slim

# Répertoire de travail à l'intérieur du conteneur
WORKDIR /app

# Installation des dépendances système si besoin
# Je nettoie le cache apt après pour garder l'image légère
RUN apt-get update && apt-get install -y --no-install-recommends \
    gcc \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

# Je copie les dépendances EN PREMIER (optimisation du cache Docker)
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Ensuite seulement mon code (il change souvent, donc couche au-dessus)
COPY . .

# Documentation : ce port sera utilisé par l'app
EXPOSE 5000

# Commande exécutée au démarrage du conteneur (pas pendant le build)
CMD ["python", "app.py"]
```

**RUN vs CMD vs ENTRYPOINT :**

| Instruction | Quand | Usage |
|---|---|---|
| `RUN` | Build de l'image | Installer des dépendances, compiler |
| `CMD` | Démarrage du conteneur | Commande par défaut (overridable) |
| `ENTRYPOINT` | Démarrage du conteneur | Commande fixe (non overridable) |

Je construis mon image depuis le Dockerfile :

```bash
# -t = tag/nom de l'image, . = contexte (dossier courant)
docker build -t mon-app .

# Lancer un conteneur depuis mon image
docker run -p 5000:5000 mon-app

# Overrider le CMD pour entrer en mode debug
docker run -it mon-app bash
```

### Docker Compose : orchestrer plusieurs services

Une vraie app a plusieurs services. Docker Compose les définit tous dans `docker-compose.yml` et les lance avec une seule commande.

```yaml
services:
  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      # :ro = read-only, le conteneur ne peut pas modifier le fichier
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
      - ./nginx/certs:/etc/nginx/certs:ro
    depends_on:
      - flask_app
    networks:
      - web_network
    restart: unless-stopped

  flask_app:
    build:
      context: .
      dockerfile: Dockerfile
    volumes:
      - ./app:/app/app:ro
    environment:
      - FLASK_ENV=production
      - SECRET_KEY=ma_cle_secrete
    networks:
      - web_network
    restart: unless-stopped

  database:
    image: postgres:15
    volumes:
      - db_data:/var/lib/postgresql/data
    environment:
      - POSTGRES_PASSWORD=monpassword
      - POSTGRES_DB=monapp
    networks:
      - web_network

volumes:
  db_data:

networks:
  web_network:
    driver: bridge
```

```bash
docker compose up -d          # Démarrer tous les services en arrière-plan
docker compose ps             # État des services
docker compose logs -f        # Suivre les logs en temps réel
docker compose down           # Arrêter et supprimer les conteneurs
docker compose down -v        # Idem + supprimer les volumes
docker compose restart nginx  # Redémarrer un service spécifique
```

**Le réseau interne** : grâce au `networks`, tous mes services se voient par leur nom. Dans la config Nginx, j'écris `proxy_pass http://flask_app:5000` et Docker résout automatiquement `flask_app` en adresse IP interne. Pas besoin de connaître les IPs.

---

## Sécurité Docker (règles OWASP)

L'OWASP publie une cheat sheet complète sur la sécurité Docker. Voici ce que j'ai retenu.

### Règle 0 — Garder l'hôte et Docker à jour

Les conteneurs partagent le noyau Linux de l'hôte. Si le noyau est vulnérable, tous mes conteneurs le sont aussi. Un kernel exploit exécuté depuis un conteneur peut donner accès root à la machine hôte (cf. Dirty COW, Leaky Vessels).

### Règle 1 — Ne jamais exposer le socket Docker

`/var/run/docker.sock` est la porte d'entrée de toute l'API Docker. Donner accès à ce fichier = donner un accès root complet à la machine.

```yaml
# À NE JAMAIS FAIRE
volumes:
  - /var/run/docker.sock:/var/run/docker.sock
```

### Règle 2 — Ne pas tourner en root dans le conteneur

Par défaut les processus dans un conteneur tournent en root. Si un attaquant compromet le conteneur, il a les droits root. Solution :

```dockerfile
FROM python:3.11-slim
# Je fais tout ce qui nécessite root ici (install, etc.)
RUN groupadd -r appuser && useradd -r -g appuser appuser
# Puis je passe à l'utilisateur limité
USER appuser
```

Ou à l'exécution :
```bash
docker run -u 4000 mon-image
```

### Règle 3 — Limiter les capabilities Linux

Linux donne des "capacités" aux processus (modifier le réseau, lire tous les fichiers...). Docker en accorde trop par défaut. Bonne pratique : tout retirer, puis rajouter seulement ce qui est nécessaire.

```bash
# Supprimer toutes les capabilities, rajouter seulement CHOWN
docker run --cap-drop all --cap-add CHOWN mon-image

# Ne JAMAIS utiliser --privileged (donne TOUTES les capabilities)
```

### Règle 4 — Bloquer l'élévation de privilèges

Empêche un processus d'obtenir de nouveaux droits via des binaires SUID (ce qu'on exploite en PrivEsc Linux).

```bash
docker run --security-opt=no-new-privileges mon-image
```

### Règle 5 — Segmenter les réseaux

Ne pas mettre tous les conteneurs sur le même réseau. La base de données ne doit être accessible que depuis l'app, pas depuis Nginx.

```yaml
networks:
  frontend:      # Nginx + Flask
  backend:       # Flask + DB uniquement
```

### Règle 7 — Limiter les ressources

Protection contre les attaques par déni de service. Un conteneur qui consomme toute la RAM fait tomber la machine.

```bash
docker run --memory=512m --cpus=0.5 mon-image
```

### Règle 8 — Filesystem en lecture seule

Un attaquant qui compromet le conteneur ne peut pas modifier les fichiers.

```bash
docker run --read-only --tmpfs /tmp mon-image
```

Dans Docker Compose :
```yaml
services:
  mon-app:
    read_only: true
```

### Règle 9 — Scanner les images avec Trivy

Trivy détecte les CVE connues dans les dépendances et l'image de base. À intégrer dans le CI/CD.

```bash
# Scanner une image locale
trivy image mon-app:latest

# Scanner dans le CI/CD (GitHub Actions)
trivy image --exit-code 1 --severity HIGH,CRITICAL mon-app:latest
```

### Règle 11 — Rootless mode

Faire tourner le daemon Docker lui-même en tant qu'utilisateur non-root. Même si un attaquant sort du conteneur, il n'a pas root sur l'hôte.

### Règle 12 — Docker Secrets pour les données sensibles

Ne jamais mettre un mot de passe ou clé API dans une variable d'environnement visible ou dans le Dockerfile.

```bash
# Créer un secret
echo "mon_mot_de_passe" | docker secret create db_password -

# L'utiliser dans un service
docker service create --secret db_password mon-image
```

---

## Nginx

### Ce que c'est

Nginx (prononcé "engine-x") est un serveur web créé en 2004 pour résoudre le problème C10K : comment gérer 10 000 connexions simultanées.

Apache (son concurrent) ouvre un thread par connexion. Si j'ai 10 000 clients connectés, j'ai 10 000 threads. Nginx utilise une architecture événementielle asynchrone : un seul thread gère des milliers de connexions en même temps, comme un serveur qui prend plusieurs commandes sans attendre que chaque plat soit servi.

Résultat : Nginx consomme beaucoup moins de mémoire sous forte charge.

**Nginx peut faire deux choses principales :**

* **Serveur web** : servir des fichiers statiques (HTML, CSS, images, JS) directement depuis le disque
* **Reverse proxy** : recevoir les requêtes et les rediriger vers un autre serveur (mon app Flask par exemple)

**Pourquoi Nginx devant Flask ?**
Flask (via Gunicorn) sait faire tourner du Python. Nginx, lui, gère le SSL/TLS, compresse les fichiers, sert les statiques à très grande vitesse, applique des headers de sécurité, limite les débit. Je laisse chacun faire ce qu'il fait le mieux.

### Structure de la configuration

La config Nginx suit une logique de blocs imbriqués, comme des poupées russes :

```nginx
events {
    worker_connections 1024;
}

http {
    # Configuration globale HTTP

    server {
        # Configuration d'un site (domaine + port)
        listen 80;
        server_name example.com;

        location / {
            # Configuration d'une route (chemin URL)
            root /var/www/html;
        }

        location /api/ {
            # Une autre route
            proxy_pass http://backend:8000;
        }
    }
}
```

* **events** : configuration système (connexions simultanées par worker)
* **http** : tout ce qui concerne le protocole HTTP
* **server** : un serveur virtuel (comme un vhost Apache). Je peux en avoir plusieurs.
* **location** : une règle pour un chemin URL précis

### Serveur web (fichiers statiques)

```nginx
server {
    listen 80;
    server_name example.com;

    location / {
        root /var/www/html;
        index index.html;
        # Cherche le fichier, puis le dossier, sinon 404
        try_files $uri $uri/ =404;
    }

    # Types MIME pour que le navigateur interprète correctement les fichiers
    include /etc/nginx/mime.types;
    default_type application/octet-stream;
}
```

### Reverse proxy

```nginx
location /app/ {
    # Rediriger vers le conteneur Flask (résolution DNS interne Docker)
    proxy_pass http://flask_app:5000;

    # Ces headers transmettent les infos sur le client original
    # Sans eux, Flask pense que tout vient de 127.0.0.1 (Nginx lui-même)
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

### Headers HTTP de sécurité

Les headers de réponse HTTP sont des instructions que le serveur envoie au navigateur. Ils lui disent comment se comporter pour protéger l'utilisateur.

```nginx
server {
    # Force HTTPS pour toutes les visites futures (pendant 1 an)
    # Le navigateur refusera toute connexion HTTP après la première visite
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;

    # Empêche le navigateur de deviner le type MIME d'un fichier
    # Sans ça, un fichier .txt contenant du JS pourrait être exécuté → XSS
    add_header X-Content-Type-Options "nosniff" always;

    # Empêche mon site d'être intégré dans une iframe sur un autre site
    # Protection contre le clickjacking (fausse interface qui clique à la place de l'utilisateur)
    add_header X-Frame-Options "DENY" always;

    # Contrôle ce qui est envoyé dans le header Referer quand l'utilisateur quitte mon site
    # Évite de leaker des URL sensibles (tokens, données perso) vers des sites tiers
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;

    # Content Security Policy : définit les sources autorisées pour chaque type de ressource
    # 'self' = seulement mon domaine
    add_header Content-Security-Policy "default-src 'self'; script-src 'self' https://cdn-autorise.com; img-src 'self' data:" always;

    # Masquer la version de Nginx aux attaquants
    server_tokens off;
}
```

**Récap des headers de sécurité :**

| Header | Protège contre | Valeur recommandée |
|---|---|---|
| HSTS | Downgrade HTTP→HTTPS, cookie hijacking | `max-age=31536000; includeSubDomains` |
| X-Content-Type-Options | MIME sniffing, XSS via fichiers mal typés | `nosniff` |
| X-Frame-Options | Clickjacking | `DENY` |
| Referrer-Policy | Fuite d'URLs sensibles vers tiers | `strict-origin-when-cross-origin` |
| Content-Security-Policy | XSS, injection de ressources externes | `default-src 'self'` |
| X-XSS-Protection | (obsolète, laisser à 0) | `0` |

**Tester mes headers :**
* [securityheaders.com](https://securityheaders.com) : scanner en ligne
* [observatory.mozilla.org](https://observatory.mozilla.org) : analyse complète Mozilla

### CORS (Cross-Origin Resource Sharing)

**Le problème :** par défaut, un script sur `app.example.com` ne peut pas faire une requête vers `api.example.com`. C'est la **Same-Origin Policy** du navigateur. Un "origin" = protocole + domaine + port.

```
https://app.example.com  →  https://api.example.com  = BLOQUÉ (domaines différents)
https://app.example.com  →  http://app.example.com   = BLOQUÉ (protocoles différents)
https://app.example.com:443 → https://app.example.com:8080 = BLOQUÉ (ports différents)
```

**La solution :** CORS permet au serveur de dire "j'autorise les requêtes venant de telle origine".

**Comment ça marche — la preflight request :**
Pour les requêtes complexes (PUT, DELETE, headers custom...), le navigateur envoie d'abord une requête `OPTIONS` pour demander la permission, puis envoie la vraie requête si ok.

```nginx
location /api/ {
    # Gérer la preflight request (vérification des permissions)
    if ($request_method = 'OPTIONS') {
        add_header 'Access-Control-Allow-Origin' 'https://mon-frontend.com';
        add_header 'Access-Control-Allow-Methods' 'GET, POST, PUT, DELETE, OPTIONS';
        add_header 'Access-Control-Allow-Headers' 'Authorization, Content-Type';
        add_header 'Access-Control-Max-Age' '86400';  # Cache la réponse 24h
        return 204;
    }

    # Headers CORS pour toutes les vraies requêtes
    add_header 'Access-Control-Allow-Origin' 'https://mon-frontend.com' always;
    add_header 'Access-Control-Allow-Credentials' 'true' always;

    proxy_pass http://flask_app:5000;
}
```

**À ne jamais faire :** `Access-Control-Allow-Origin: *` sur une route qui retourne des données sensibles ou qui accepte des cookies d'authentification.

### Rate limiting

Protection contre les abus, le bruteforce, et les attaques DoS.

```nginx
http {
    # Définir une zone de rate limiting
    # $binary_remote_addr = par adresse IP cliente
    # zone=api:10m = zone nommée "api" avec 10 Mo de mémoire
    # rate=10r/s = 10 requêtes par seconde maximum
    limit_req_zone $binary_remote_addr zone=api:10m rate=10r/s;

    # Zone plus stricte pour les routes sensibles (login, etc.)
    limit_req_zone $binary_remote_addr zone=auth:10m rate=3r/m;

    server {
        location /api/ {
            # burst=20 : autoriser jusqu'à 20 requêtes en rafale
            # nodelay : ne pas mettre en file d'attente, rejeter directement si dépassé
            limit_req zone=api burst=20 nodelay;
            proxy_pass http://flask_app:5000;
        }

        location /login {
            # 3 tentatives par minute max pour le login
            limit_req zone=auth burst=5;
            proxy_pass http://flask_app:5000;
        }
    }
}
```

---

## HTTPS et certificats TLS

### Le double problème que HTTPS résout

1. **Chiffrement** : même si quelqu'un intercepte le trafic sur le réseau, il ne peut pas lire les données
2. **Authentification** : je parle bien au bon serveur, pas à un imposteur (protection MITM)

### Comment ça marche : les certificats et les CA

Un certificat TLS c'est une carte d'identité numérique pour un serveur. Il contient :
* le nom de domaine
* la clé publique du serveur
* la signature d'une **Certificate Authority (CA)**

Les CA sont des tiers de confiance dont la liste est pré-installée dans les navigateurs. Quand mon navigateur se connecte à un site HTTPS, il vérifie que le certificat a été signé par une CA de confiance.

**La chaîne de confiance :**
```
Root CA (intégré dans mon navigateur/OS)
    └── CA intermédiaire (ex : Let's Encrypt R10)
            └── Certificat de mon site (example.com)
```

Le navigateur fait confiance au Root CA, qui garantit l'intermédiaire, qui garantit mon site.

**Clé privée vs clé publique :**
* **Clé publique** : dans le certificat, partagée avec tout le monde
* **Clé privée** : sur mon serveur, ne quitte jamais mon serveur, ne se partage JAMAIS

Si ma clé privée est compromise, n'importe qui peut se faire passer pour mon serveur.

### En local : mkcert

Pour le développement, je crée ma propre CA locale avec `mkcert`. Elle sera reconnue uniquement sur ma machine.

```bash
# Installer mkcert (macOS)
brew install mkcert

# Créer et installer la CA locale dans le store de confiance du système
mkcert -install
# Le navigateur fait maintenant confiance aux certificats signés par cette CA locale

# Générer un certificat pour mon domaine local
mkcert -key-file ./nginx/certs/key.pem -cert-file ./nginx/certs/cert.pem mon-app.local

# Ajouter la résolution DNS locale
echo "127.0.0.1 mon-app.local" | sudo tee -a /etc/hosts
```

Deux fichiers générés :
* `cert.pem` : le certificat (peut être partagé, pas sensible)
* `key.pem` : la clé privée (NE JAMAIS la commit sur Git, NE JAMAIS la partager)

Je configure Nginx pour les utiliser :

```nginx
server {
    listen 443 ssl;
    server_name mon-app.local;

    ssl_certificate /etc/nginx/certs/cert.pem;
    ssl_certificate_key /etc/nginx/certs/key.pem;

    # Protocoles modernes uniquement
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;
}

# Redirection automatique HTTP → HTTPS
server {
    listen 80;
    server_name mon-app.local;
    return 301 https://$host$request_uri;
}
```

### En production : Let's Encrypt

Let's Encrypt est une CA publique, gratuite, reconnue par tous les navigateurs. Elle utilise le protocole ACME pour vérifier automatiquement que je contrôle bien le domaine.

**Comment la validation fonctionne :**
1. Je demande un certificat pour `mondomaine.com`
2. Let's Encrypt envoie un challenge à Certbot (un fichier unique à placer sur mon serveur)
3. Let's Encrypt vérifie que ce fichier est accessible sur `mondomaine.com`
4. Si OK → certificat émis et valable 90 jours (renouvelé automatiquement)

```bash
# Installation de Certbot
sudo apt install certbot python3-certbot-nginx

# Obtenir et installer le certificat automatiquement
sudo certbot --nginx -d mondomaine.com -d www.mondomaine.com

# Tester le renouvellement automatique
sudo certbot renew --dry-run
```

Avec Docker Compose, j'utilise le combo `nginx-proxy` + `acme-companion` :

```yaml
services:
  nginx-proxy:
    image: nginxproxy/nginx-proxy
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - /var/run/docker.sock:/tmp/docker.sock:ro
      - certs:/etc/nginx/certs

  letsencrypt:
    image: nginxproxy/acme-companion
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - certs:/etc/nginx/certs
    environment:
      - DEFAULT_EMAIL=mon@email.com

  mon-app:
    image: mon-image
    environment:
      - VIRTUAL_HOST=mondomaine.com
      - LETSENCRYPT_HOST=mondomaine.com

volumes:
  certs:
```

Chaque conteneur avec `VIRTUAL_HOST` et `LETSENCRYPT_HOST` reçoit automatiquement son certificat. Zero configuration manuelle.

---

## Stack complète : Flask + Gunicorn + Nginx + HTTPS

### Pourquoi Gunicorn entre Flask et Nginx

Flask a un serveur intégré parfait pour le développement, mais mono-thread et non sécurisé pour la production. Gunicorn est un **serveur WSGI** (Web Server Gateway Interface) : il instancie plusieurs workers Flask en parallèle pour gérer les requêtes concurrentes.

```
Navigateur
    ↓ HTTPS (port 443)
Nginx ← gère SSL, statiques, headers sécu, rate limiting
    ↓ HTTP interne (port 5000)
Gunicorn ← gère les workers Python, la concurrence
    ↓ appel Python
Flask ← mon code applicatif
```

### Structure du projet

```
projet/
├── app/
│   ├── __init__.py
│   ├── routes.py
│   ├── static/
│   └── templates/
├── nginx/
│   ├── nginx.conf
│   └── certs/
│       ├── cert.pem
│       └── key.pem      # ← dans .gitignore !
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
├── run.py
└── .gitignore
```

### Dockerfile de l'app Flask

```dockerfile
FROM python:3.11-slim

WORKDIR /app

# Dépendances système (gcc pour les packages avec extensions C)
RUN apt-get update && apt-get install -y --no-install-recommends \
    gcc \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

# Dépendances Python en premier (cache Docker)
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Code ensuite
COPY app/ ./app/
COPY run.py .

EXPOSE 5000

# Gunicorn en prod (pas le serveur Flask de dev)
CMD ["gunicorn", "--bind", "0.0.0.0:5000", "--workers", "4", "run:app"]
```

### docker-compose.yml complet

```yaml
services:
  nginx:
    image: nginx:1.25-alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
      - ./nginx/certs:/etc/nginx/certs:ro
      - ./app/static:/usr/share/nginx/html/static:ro
    depends_on:
      - flask_app
    networks:
      - web_network
    restart: unless-stopped

  flask_app:
    build:
      context: .
      dockerfile: Dockerfile
    volumes:
      - ./app:/app/app:ro
      - ./run.py:/app/run.py:ro
    environment:
      - FLASK_ENV=production
      - SECRET_KEY=${SECRET_KEY}
    networks:
      - web_network
    restart: unless-stopped

networks:
  web_network:
    driver: bridge
```

**Note** : `${SECRET_KEY}` est lu depuis un fichier `.env` local. Ce fichier ne va pas sur Git.

### nginx.conf complet

```nginx
events {
    worker_connections 1024;
}

http {
    include /etc/nginx/mime.types;
    default_type application/octet-stream;

    # Cacher la version de Nginx
    server_tokens off;

    # Rate limiting global
    limit_req_zone $binary_remote_addr zone=global:10m rate=30r/s;

    # Redirect HTTP → HTTPS
    server {
        listen 80;
        server_name mon-app.local;
        return 301 https://$host$request_uri;
    }

    server {
        listen 443 ssl;
        server_name mon-app.local;

        # Certificats TLS
        ssl_certificate /etc/nginx/certs/cert.pem;
        ssl_certificate_key /etc/nginx/certs/key.pem;
        ssl_protocols TLSv1.2 TLSv1.3;

        # Headers de sécurité
        add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
        add_header X-Content-Type-Options "nosniff" always;
        add_header X-Frame-Options "DENY" always;
        add_header Referrer-Policy "strict-origin-when-cross-origin" always;
        add_header Content-Security-Policy "default-src 'self'" always;

        # Fichiers statiques servis directement par Nginx (rapide)
        location /static/ {
            alias /usr/share/nginx/html/static/;
            expires 30d;
            add_header Cache-Control "public, immutable";
        }

        # Reverse proxy vers Flask avec rate limiting
        location /app/ {
            limit_req zone=global burst=50 nodelay;

            proxy_pass http://flask_app:5000;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }
    }
}
```

### Démarrage complet

```bash
# 1. Générer les certificats locaux (une seule fois)
mkcert -install
mkdir -p ./nginx/certs
mkcert -key-file ./nginx/certs/key.pem -cert-file ./nginx/certs/cert.pem mon-app.local

# 2. Ajouter la résolution DNS locale
echo "127.0.0.1 mon-app.local" | sudo tee -a /etc/hosts

# 3. Créer le fichier .env (jamais sur Git)
echo "SECRET_KEY=une_cle_secrete_longue_et_aleatoire" > .env

# 4. Lancer la stack
docker compose up -d

# 5. Vérifier que tout tourne
docker compose ps
docker compose logs -f

# 6. Accéder à l'app
# https://mon-app.local

# 7. Arrêter
docker compose down
```

---

## Ce qu'il faut retenir

**Docker** : j'empaquète chaque service dans une boîte isolée et portable. Une image = un plan immuable. Un conteneur = une instance qui tourne.

**Dockerfile** : je définis la recette pour construire mon image. Je mets les dépendances avant le code pour exploiter le cache de build.

**Docker Compose** : je gère toute ma stack avec un seul fichier. Les conteneurs se parlent par nom de service sur un réseau interne.

**Sécurité Docker** : pas de root dans les conteneurs, pas de socket exposé, pas de `--privileged`, images scannées avec Trivy.

**Nginx** : la porte d'entrée de mon infrastructure. Il gère le SSL, filtre le trafic, sert les statiques, applique les headers de sécurité et redirige vers mon app.

**Gunicorn** : le pont entre Nginx et Flask. Flask seul n'est pas fait pour la production.

**HTTPS** : un certificat = une preuve d'identité signée par une CA de confiance. En local → mkcert. En production → Let's Encrypt via Certbot. Ma clé privée ne quitte jamais mon serveur.

**Headers de sécurité** : des instructions au navigateur pour réduire la surface d'attaque. HSTS, CSP, X-Frame-Options sont les plus importants.

---

## Ressources

### Documentation officielle

* [Docker Documentation](https://docs.docker.com)
* [Docker Hub](https://hub.docker.com) — images officielles
* [Nginx Documentation](https://nginx.org/en/docs/)
* [Let's Encrypt Documentation](https://letsencrypt.org/docs/)
* [mkcert GitHub](https://github.com/FiloSottile/mkcert)

### Sécurité et bonnes pratiques

* [OWASP Docker Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html)
* [OWASP HTTP Headers Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/HTTP_Headers_Cheat_Sheet.html)
* [CIS Docker Benchmark](https://www.cisecurity.org/benchmark/docker) — référentiel de hardening
* [Trivy](https://trivy.dev) — scanner de vulnérabilités pour images Docker

### Outils de test

* [securityheaders.com](https://securityheaders.com) — tester mes headers HTTP
* [observatory.mozilla.org](https://observatory.mozilla.org) — audit complet de sécurité web
* [SSL Labs](https://www.ssllabs.com/ssltest/) — tester la config TLS
* [crt.sh](https://crt.sh) — Certificate Transparency logs (voir les certificats émis pour un domaine)

### Pratique

* [TryHackMe — Docker Room](https://tryhackme.com/room/docker) — pratique Docker en contexte sécu
* [TryHackMe — Nginx room](https://tryhackme.com/room/nginxhttps) — config Nginx sécurisée
* [Play with Docker](https://labs.play-with-docker.com) — environnement Docker gratuit dans le navigateur
* [Docker Security Playground](https://github.com/DockerSecurityPlayground/DSP) — lab de pratique

### Pour aller plus loin

* [Kubernetes Documentation](https://kubernetes.io/docs/home/) — orchestration avancée (après Docker Compose)
* [Podman](https://podman.io) — alternative à Docker sans daemon root
* [OWASP NodeJS Docker Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/NodeJS_Docker_Cheat_Sheet.html) — si je travaille en Node

---

*Notes personnelles — Jedha Fullstack Cybersécurité — Module Infrastructure Security*
*Sources : cours Jedha, OWASP Cheat Sheet Series, documentation officielle Docker et Nginx*
