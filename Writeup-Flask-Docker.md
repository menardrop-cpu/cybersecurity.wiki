# 🐳 Décryptage du code Docker — Pour vrais débutants

------

## 📦 Le `docker-compose.yml` — La recette de cuisine

> **Image mentale :** Docker Compose, c'est comme une recette de cuisine. On liste tous les ingrédients (les services) et comment ils interagissent.

------

### 🔷 Service `flask_app` — Notre application web

```yaml
flask_app:
  build: .
```

👉 "Construis l'image Docker en lisant le `Dockerfile` qui est **ici** (le point = dossier actuel)"

```yaml
  ports:
    - "5000:5000"
```

👉 "Ouvre un tunnel entre le port 5000 de **ta machine** et le port 5000 du **container**" 🧠 *Comme un interphone d'immeuble :  j'appuies sur le bouton dehors (ton PC), ça sonne à l'intérieur (le container)*

```yaml
  volumes:
    - ./app:/app/app:ro
    - ./run.py:/app/run.py:ro
```

👉 "Partage ces fichiers de ta machine vers le container" Le `:ro` = **read only** = le container peut lire mais pas modifier 🧠 *Comme un livre en bibliothèque : on peux le lire, mais pas griffonner dedans*

```yaml
  environment:
    - FLASK_APP=run.py
    - FLASK_ENV=development
    - SECRET_KEY=dev_key_todo_app_2025
    - DATABASE_URL=postgresql://postgres:postgres@db:5432/todo_db
```

👉 "Injecte ces variables d'environnement dans le container" 🧠 *Comme des post-its collés sur l'écran de l'app : elle les lit au démarrage*

⚠️ `DATABASE_URL` dit à l'app : *"La base de données s'appelle `todo_db`, l'utilisateur est `postgres`, le mot de passe est `postgres`, et elle est accessible via le service nommé `db`"*

```yaml
  depends_on:
    - db
```

👉 "Ne démarre PAS l'app avant que la base de données `db` soit lancée" 🧠 *Comme attendre que la cuisine ouvre avant d'accueillir les clients*

```yaml
  networks:
    - web_network
```

👉 "Connecte ce service au réseau interne nommé `web_network`" 🧠 *Comme brancher un câble réseau entre les containers*

```yaml
  restart: unless-stopped
```

👉 "Si le container plante, redémarre-le automatiquement — sauf si je l'arrête moi-même"

------

### 🔷 Service `db` — La base de données PostgreSQL

```yaml
db:
  image: postgres:15-alpine
```

👉 "Utilise l'image officielle PostgreSQL version 15, basée sur Alpine Linux (très légère)" 🧠 *Alpine = la version "mini" d'un OS, comme une voiture sans options*

```yaml
  environment:
    - POSTGRES_USER=postgres
    - POSTGRES_PASSWORD=postgres
    - POSTGRES_DB=todo_db
```

👉 "Configure la base de données avec ces identifiants et ce nom de base au démarrage"

```yaml
  volumes:
    - postgres_data:/var/lib/postgresql/data/
```

👉 "Sauvegarde les données de la BDD dans un volume Docker nommé `postgres_data`" 🧠 *Sans ça, si le container s'arrête → toutes les données disparaissent. Avec ça → elles survivent*

------

### 🔷 Réseau et volumes (en bas du fichier)

```yaml
networks:
  web_network:
    driver: bridge
```

👉 "Crée un réseau privé entre les containers, de type `bridge`" 🧠 *Bridge = un switch réseau virtuel. Les containers se parlent entre eux, mais personne de l'extérieur ne peut entrer directement*

```yaml
volumes:
  postgres_data:
```

👉 "Déclare le volume nommé `postgres_data` pour que Docker le gère"

------

## 🐍 Le `Dockerfile` — La notice de montage de l'app

```dockerfile
FROM python:3.11-slim
```

👉 "Pars d'une image Python 3.11 allégée (`slim` = sans les outils inutiles)"

```dockerfile
WORKDIR /app
```

👉 "Tous les prochains commandes s'exécutent dans le dossier `/app` du container" 🧠 *Comme faire `cd /app` une bonne fois pour toutes*

```dockerfile
RUN apt-get update && apt-get install -y --no-install-recommends \
    gcc \
    libpq-dev \
```

👉 "Installe `gcc` (compilateur C) et `libpq-dev` (bibliothèque PostgreSQL)" 🧠 *Nécessaire pour que Python puisse "parler" avec PostgreSQL via `psycopg2`*

```dockerfile
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*
```

👉 "Nettoie les fichiers temporaires après l'installation pour garder l'image légère"

```dockerfile
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
```

👉 "Copie la liste des dépendances Python, puis installe-les" Le `--no-cache-dir` = n'enregistre pas les fichiers temporaires de pip

```dockerfile
COPY app/ ./app/
COPY run.py .
```

👉 "Copie le code de l'application dans le container"

```dockerfile
EXPOSE 5000
```

👉 "Documente que l'app tourne sur le port 5000" *(c'est informatif, pas obligatoire)*

```dockerfile
CMD ["gunicorn", "--bind", "0.0.0.0:5000", "run:app"]
```

👉 "Lance l'app avec Gunicorn (serveur web de production) sur le port 5000, accessible de partout" 🧠 *`0.0.0.0` = "écoute sur toutes les interfaces réseau du container"*

------

## 🌐 Le `nginx.conf` — Le videur de boîte de nuit

> **Image mentale :** Nginx est le videur à l'entrée. Il reçoit tous les visiteurs (requêtes HTTP), vérifie leur accès, et les redirige vers la bonne salle (Flask).

------

### Version simple (HTTP seulement)

```nginx
events {
    worker_connections 1024;
}
```

👉 "Nginx peut gérer 1024 connexions simultanées par worker"

```nginx
http {
  server {
    listen 80;
    server_name localhost;
```

👉 "Écoute les requêtes qui arrivent sur le port 80 (HTTP standard)"

```nginx
    location / {
        proxy_pass http://flask_app:5000;
```

👉 "Redirige TOUTES les requêtes vers l'app Flask sur le port 5000" 🧠 *Le videur pointe vers la salle principale*

```nginx
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
```

👉 "Transmet à Flask l'adresse IP réelle du visiteur et d'autres infos utiles" 🧠 *Sans ça, Flask penserait que tout le monde vient de Nginx lui-même*

------

### Version HTTPS avec sécurité renforcée

```nginx
listen 80;
return 301 https://$host$request_uri;
```

👉 "Si quelqu'un arrive en HTTP (port 80) → redirige-le AUTOMATIQUEMENT vers HTTPS" 🧠 *Comme une porte qui dit : "Entrée interdite ici, allez à l'entrée sécurisée"*

```nginx
listen 443 ssl;
ssl_certificate /etc/nginx/certs/cert.pem;
ssl_certificate_key /etc/nginx/certs/key.pem;
```

👉 "Écoute en HTTPS (port 443) et utilise ces certificats pour chiffrer la connexion"

```nginx
ssl_protocols TLSv1.2 TLSv1.3;
```

👉 "Accepte uniquement les versions modernes et sécurisées de TLS (pas les vieilles vulnérables)"

```nginx
limit_req_zone $binary_remote_addr zone=app_limit:10m rate=10r/s;
```

👉 "Crée une règle anti-abus : max 10 requêtes par seconde par adresse IP" 🧠 *Comme un tourniquet qui ne laisse passer qu'une personne à la fois*

```nginx
limit_req zone=app_limit burst=20 nodelay;
```

👉 "Applique la règle, mais tolère un pic de 20 requêtes simultanées avant de bloquer"

------

### 🛡️ Les headers de sécurité

```nginx
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
```

👉 "Force le navigateur à toujours utiliser HTTPS pendant 1 an (31536000 secondes)"

```nginx
add_header X-Content-Type-Options "nosniff" always;
```

👉 "Empêche le navigateur de deviner le type de fichier (protection contre certaines attaques)"

```nginx
add_header X-Frame-Options "SAMEORIGIN" always;
```

👉 "Empêche le site d'être intégré dans une `<iframe>` sur un autre site (anti-clickjacking)"

```nginx
add_header Content-Security-Policy "default-src 'self'; ..." always;
```

👉 "Définit quelles ressources le navigateur est autorisé à charger" 🧠 *C'est une liste blanche : seul ce qui est listé est autorisé*

------

## Résumé visuel de l'architecture

```
[Navigateur]
     ↓ HTTP port 80
  [Nginx] → redirige vers HTTPS
     ↓ HTTPS port 443
  [Nginx] → proxy vers Flask
     ↓ port 5000
  [Flask App]
     ↓ 
  [PostgreSQL] (port 5432, réseau interne seulement)
```

------

