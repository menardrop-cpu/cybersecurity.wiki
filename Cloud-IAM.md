# Wiki Cloud & IAM AWS

> Mes notes de référence sur le Cloud computing et la gestion des identités AWS.

---

## Table des matières

1. [Cloud Computing — Les bases](#1-cloud-computing--les-bases)
2. [AWS — Infrastructure globale](#2-aws--infrastructure-globale)
3. [Shared Responsibility Model](#3-shared-responsibility-model)
4. [Services AWS core](#4-services-aws-core)
5. [IAM — Identity and Access Management](#5-iam--identity-and-access-management)
6. [IAM en pratique — Mise en place d'une équipe dev](#6-iam-en-pratique--mise-en-place-dune-équipe-dev)
7. [Sécurité AWS — Bonnes pratiques](#7-sécurité-aws--bonnes-pratiques)
8. [Commandes & Astuces AWS CLI](#8-commandes--astuces-aws-cli)
9. [Glossaire](#9-glossaire)

---

## 1. Cloud Computing : Les bases

### Le problème historique

Avant le cloud, déployer une application signifiait acheter des serveurs physiques, attendre leur livraison, les installer, les câbler... pour ensuite espérer avoir bien estimé la charge à venir. Résultat :

* **Surestimation** : serveurs qui tournent à 10% de capacité, argent gaspillé
* **Sous-estimation** : application qui tombe sous la charge, clients perdus
* **Rigidité** : impossible de s'adapter en temps réel

Le cloud résout ces trois problèmes d'un coup.

### Définition

> Le cloud computing, c'est l'accès à la demande à des ressources informatiques partagées, provisionnables en quelques secondes, avec paiement à l'usage.

L'analogie la plus juste : l'électricité. Je ne construis pas une centrale pour alimenter mon ordinateur. Je me branche sur le réseau et je paie ce que je consomme.

### Les 5 caractéristiques essentielles (NIST)

| Caractéristique | Ce que ça veut dire concrètement |
|----------------|----------------------------------|
| **Self-service à la demande** | Je crée un serveur en 3 clics, sans appeler personne |
| **Accès réseau large** | Accessible depuis n'importe quel appareil avec internet |
| **Mutualisation des ressources** | Plusieurs clients partagent la même infrastructure physique (isolés logiquement) |
| **Élasticité rapide** | Les ressources s'adaptent automatiquement à la charge |
| **Service mesuré** | Je paie uniquement ce que je consomme, à la seconde |

### Les 3 modèles de service

```
IaaS (Infrastructure as a Service)
→ Je loue des serveurs virtuels bruts
→ Je gère : OS, middleware, appli, données
→ Ex : AWS EC2, Azure VMs

PaaS (Platform as a Service)
→ Je loue un environnement complet de dev/déploiement
→ Je gère : appli, données
→ Ex : AWS Elastic Beanstalk, Heroku

SaaS (Software as a Service)
→ J'utilise une application complète via internet
→ Je gère : mes données, mes accès
→ Ex : Gmail, Salesforce, Notion
```

**Règle à retenir :** plus on monte dans la pile (IaaS → PaaS → SaaS), moins j'ai de contrôle ET moins j'ai de responsabilité opérationnelle.

---

## 2. AWS : Infrastructure globale

### Regions

Une **Region** est une zone géographique indépendante contenant plusieurs data centers. Chaque Region fonctionne de façon autonome.

**Pourquoi c'est important :**
* **Résilience** : un incident en Californie n'affecte pas la Virginia
* **Compliance** : les données européennes peuvent rester en Europe (RGPD)
* **Latence** : choisir la région la plus proche de mes utilisateurs

**Régions principales :**

| Code | Localisation |
|------|-------------|
| `us-east-1` | Virginie du Nord (la plus utilisée, services sortent là en premier) |
| `eu-west-1` | Irlande |
| `eu-central-1` | Francfort |
| `ap-southeast-1` | Singapour |
| `us-west-2` | Oregon |

> **Piège classique :** je déploie un serveur en `us-east-1`, puis je regarde dans `eu-west-1`... il a "disparu". Non : je suis dans la mauvaise région. **Toujours vérifier le sélecteur de région en haut à droite de la console.**

### Availability Zones (AZ)

Au sein d'une Region, les **AZs** sont des data centers physiquement séparés mais reliés par des liens très rapides.

```
Region : eu-west-1 (Irlande)
├── eu-west-1a  ← AZ 1 (data center A)
├── eu-west-1b  ← AZ 2 (data center B)
└── eu-west-1c  ← AZ 3 (data center C)
```

**Principe de design :** je déploie mon application sur plusieurs AZs. Si l'une tombe (panne électrique, incendie), les autres continuent.

### Edge Locations

Points de présence géographiquement distribués pour la livraison de contenu (CDN via CloudFront). Réduisent la latence pour les utilisateurs finaux.

---

## 3. Shared Responsibility Model

### Le principe fondamental

```
AWS est responsable de la sécurité DU cloud.
Je suis responsable de la sécurité DANS le cloud.
```

### Répartition des responsabilités

| Responsabilité | AWS | Moi |
|---------------|-----|-----|
| Sécurité physique des data centers | ✅ | |
| Hardware (serveurs, réseau, stockage) | ✅ | |
| Hyperviseur | ✅ | |
| OS hôte (host) | ✅ | |
| Disponibilité des services | ✅ | |
| Mes données | | ✅ |
| Chiffrement de mes données | | ✅ |
| IAM (qui accède à quoi) | | ✅ |
| Sécurité de mes applications | | ✅ |
| Configuration réseau (Security Groups, VPC) | | ✅ |
| OS invité (sur EC2) | | ✅ |

### La frontière bouge selon le service

```
EC2 (IaaS) :
→ AWS : physique, hyperviseur
→ Moi : OS, appli, données, réseau, IAM

RDS (PaaS managé) :
→ AWS : physique, hyperviseur, OS, moteur DB
→ Moi : données, IAM, configs de sécurité DB

Lambda (Serverless) :
→ AWS : physique, hyperviseur, OS, runtime
→ Moi : code, données, IAM, variables d'env
```

**Règle clé :** plus le service est managé, plus AWS prend en charge. Mais mes données et mes droits d'accès restent TOUJOURS sous ma responsabilité.

> **Erreur fréquente :** croire que "cloud = sécurisé par défaut". AWS fournit les outils de sécurité, mais c'est moi qui dois les activer et les configurer correctement.

---

## 4. Services AWS core

### EC2 : Elastic Compute Cloud (machines virtuelles)

EC2 sont des serveurs virtuels dans le cloud. "Elastic" = je peux augmenter ou diminuer la capacité selon la demande.

**Concepts clés :**

| Concept | Description |
|---------|-------------|
| Instance | Une VM en cours d'exécution |
| AMI (Amazon Machine Image) | Template de l'OS et des logiciels installés |
| Instance type | Taille de la VM (CPU, RAM) — ex: `t2.micro`, `m5.large` |
| Security Group | Firewall virtuel pour contrôler le trafic entrant/sortant |
| Key Pair | Clé SSH pour se connecter à l'instance |
| IAM Instance Profile | Rôle IAM attaché à l'instance |

**Types d'instances courants (Free Tier) :**
* `t2.micro` / `t3.micro` : 1 vCPU, 1 Go RAM — suffisant pour les tests

### S3 : simple Storage Service (stockage objet)

Stockage de fichiers (objets) à échelle illimitée. Chaque fichier a une URL unique.

**Concepts :**
* **Bucket** : conteneur (comme un disque)
* **Object** : fichier stocké + métadonnées
* **Durabilité** : 99,999999999% (11 nines) — AWS réplique automatiquement
* **Classes de stockage** : Standard, Intelligent-Tiering, Glacier (archivage)

**Sécurité S3 : points critiques :**
* Par défaut, les buckets sont **privés** (depuis 2018)
* Un bucket public en écriture = faille critique
* Activer le chiffrement côté serveur (SSE-S3 ou SSE-KMS)
* Activer les logs d'accès (S3 Access Logs)

**ARN format S3 :**
```
arn:aws:s3:::nom-du-bucket        (le bucket)
arn:aws:s3:::nom-du-bucket/*      (tous les objets dans le bucket)
```

### RDS :  Relational Database Service

Base de données managée. AWS gère : OS, patches, backups, failover. Moi je gère : mes données, mes utilisateurs DB, mes requêtes.

**Moteurs supportés :** MySQL, PostgreSQL, MariaDB, Oracle, SQL Server, Aurora (natif AWS)

### Lambda — Serverless

Du code qui s'exécute à la demande, sans serveur à gérer. Je paie uniquement les millisecondes d'exécution.

**Déclencheurs (triggers) :** upload S3, requête API Gateway, événement DynamoDB, message SQS...

**Limites :** timeout max 15 minutes, mémoire max 10 Go.

### ECR : Elastic Container Registry

Registre privé pour stocker mes images Docker, intégré nativement avec ECS et EKS.

### ECS :  Elastic Container Service

Orchestration de conteneurs Docker. Je décris ce que je veux (3 replicas de ce container avec 512 Mo RAM) et ECS le maintient.

### Résumé visuel : Quelle service pour quel usage

```
Je veux...                          → J'utilise...
Un serveur Linux/Windows classique  → EC2
Stocker des fichiers                → S3
Une base de données managée         → RDS
Exécuter du code sans serveur       → Lambda
Stocker des images Docker           → ECR
Orchestrer des conteneurs           → ECS
```

---

## 5. IAM : Identity and Access Management

### Concept fondamental

IAM répond à deux questions :
* **Authentification** : qui es-tu ?
* **Autorisation** : qu'as-tu le droit de faire ?

### Les 4 composants IAM

```
Policies  →  définissent les permissions (JSON)
   ↓
Groups    →  regroupent des users par rôle métier
   ↑
Users     →  identités humaines ou applications
   
Roles     →  identités temporaires pour services/comptes croisés
```

---

### 5.1 Users (Utilisateurs)

Un user IAM = une identité avec des credentials persistants.

**Types :**
* **Human users** : développeurs, admins, auditeurs
* **Application users** : scripts, applications qui accèdent à AWS programmatiquement

**Types de credentials :**

| Credential | Usage | Risque |
|-----------|-------|--------|
| Username + Password | Console web | Faible si MFA activé |
| Access Key ID + Secret | CLI, API, SDK | Élevé si leaké dans du code |
| Temporary credentials | Via STS/Roles | Faible (expiration auto) |

**Règle absolue :** ne jamais hardcoder des Access Keys dans du code. Utiliser des Roles à la place.

---

### 5.2 Groups (Groupes)

Un groupe = collection d'users qui partagent les mêmes permissions.

**Caractéristiques :**
* Un user peut appartenir à plusieurs groupes
* Les groupes ne peuvent pas contenir d'autres groupes (pas de nesting)
* Pas de groupe par défaut : tout est explicite

**Exemple de structure de groupes :**

```
Admins          → AdministratorAccess
Developers      → DeveloperPolicy + IAMReadOnlyAccess
DatabaseAdmins  → DatabasePolicy + DeveloperPolicy + IAMReadOnlyAccess
DeploymentTeam  → DeploymentPolicy + DeveloperPolicy + IAMReadOnlyAccess
ReadOnly        → ReadOnlyAccess
```

---

### 5.3 Roles (Rôles)

Un rôle = identité temporaire assumée pour une durée limitée. Pas de password, pas d'access key permanente. AWS génère des credentials temporaires qui expirent automatiquement.

**Types de rôles :**

| Type | Usage |
|------|-------|
| **Service Role** | Permet à un service AWS (EC2, Lambda) d'agir à ma place |
| **Cross-account Role** | Accès depuis un autre compte AWS |
| **Identity Provider Role** | Utilisateurs fédérés (Google, Active Directory, SAML) |
| **Service-Linked Role** | Créé automatiquement par AWS pour certains services |

**Mécanisme : Trust Policy :**

Un rôle a deux composants :
* **Trust Policy** : qui peut assumer ce rôle (le "trust relationship")
* **Permission Policy** : ce que le rôle peut faire

```json
// Trust Policy d'un rôle EC2
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "ec2.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

**Pourquoi les rôles sont préférés aux users pour les applis :**
* Pas de credentials à gérer / stocker / rotation manuelle
* Credentials temporaires auto-renouvelés
* Fonctionne avec l'autoscaling (nouvelles instances = rôle automatique)

---

### 5.4 Policies (Politiques)

Une policy = document JSON qui définit les permissions.

**Structure d'une policy :**

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "NomOptionnelDuStatement",
      "Effect": "Allow",              // ou "Deny"
      "Action": [
        "s3:GetObject",
        "s3:PutObject"
      ],
      "Resource": "arn:aws:s3:::mon-bucket/*",
      "Condition": {
        "StringEquals": {
          "aws:RequestedRegion": "eu-west-1"
        }
      }
    }
  ]
}
```

**Éléments clés :**

| Élément | Description | Exemple |
|---------|-------------|---------|
| `Effect` | Allow ou Deny | `"Effect": "Allow"` |
| `Action` | L'action sur le service | `"s3:GetObject"` ou `"*"` pour tout |
| `Resource` | La ressource cible (ARN) | `"arn:aws:s3:::bucket/*"` ou `"*"` pour tout |
| `Condition` | Conditions optionnelles | IP source, région, MFA activé... |

**Wildcards dans les ARN :**
```
arn:aws:s3:::dev-*        → tous les buckets commençant par "dev-"
arn:aws:s3:::dev-*/*      → tous les objets dans ces buckets
arn:aws:ec2:*:*:instance/*→ toutes les instances EC2
*                          → tout
```

**Types de policies :**

| Type | Créé par | Avantage |
|------|---------|---------|
| AWS Managed | AWS | Maintenues par AWS, mises à jour auto |
| Customer Managed | Moi | Contrôle total, versioning possible |
| Inline | Moi | Attachée directement à un user/role (1:1) |

**Ordre d'évaluation des policies (CRITIQUE) :**

```
1. Deny explicite → bloque TOUJOURS, peu importe les Allow
2. Allow explicite → accordé si pas de Deny
3. Deny implicite → tout ce qui n'est pas explicitement Allow est refusé
```

> La règle de base : **tout est refusé par défaut**. Je dois explicitement autoriser chaque action nécessaire.

---

### 5.5 Comment les composants s'articulent

```
Alice (user)
  ├── appartient à → Developers (group)
  │     └── a → DeveloperPolicy (policy)
  │               └── Allow s3:GetObject sur arn:aws:s3:::dev-*
  │
  └── appartient à → DatabaseAdmins (group)
        └── a → DatabasePolicy (policy)
                  └── Allow rds:* sur les DBs taggées "dev"

Résultat pour Alice : union de toutes les permissions des deux groupes
```

```
EC2 Instance (service)
  └── a → Role: EC2-S3-Access
            └── Trust Policy: ec2.amazonaws.com peut assumer ce rôle
            └── Permission Policy: Allow s3:* sur arn:aws:s3:::dev-*
```

---

## 6. IAM en pratique : Mise en place d'une équipe dev

### Scénario

Équipe de 3 personnes :
* **Alice** : dev senior + DBA
* **Bob** : dev junior
* **Charlie** : DevOps

### Structure mise en place

```
Policies créées :
├── DeveloperPolicy    → EC2 (t2/t3 micro/small), S3 dev-*, CloudWatch dev-*, Lambda dev-*
├── DatabasePolicy     → RDS dev-tagged, DynamoDB dev-*, Backup
├── DeploymentPolicy   → CodeDeploy, ECR, ECS
└── EC2S3AccessPolicy  → S3 dev-* (pour les instances EC2)

Groups créés :
├── Developers      → DeveloperPolicy + IAMReadOnlyAccess
├── DatabaseAdmins  → DatabasePolicy + DeveloperPolicy + IAMReadOnlyAccess
└── DeploymentTeam  → DeploymentPolicy + DeveloperPolicy + IAMReadOnlyAccess

Users créés :
├── alice.developer → Developers + DatabaseAdmins
├── bob.developer   → Developers
└── charlie.devops  → Developers + DeploymentTeam

Role créé :
└── EC2-S3-Access   → Trust: EC2 | Permissions: EC2S3AccessPolicy
```

### DeveloperPolicy :  Décryptage

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "EC2DevelopmentAccess",
      "Effect": "Allow",
      "Action": ["ec2:DescribeInstances", "ec2:RunInstances", ...],
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "ec2:InstanceType": ["t2.micro", "t2.small", "t3.micro", "t3.small"]
        }
      }
    }
  ]
}
```

Points notables :
* La **Condition** `ec2:InstanceType` limite les types d'instances → contrôle des coûts
* Les buckets S3 sont restreints au préfixe `dev-*` → les devs ne touchent pas la prod
* CloudWatch limité aux log groups `dev-*` → isolation par environnement

### Test du rôle EC2 en pratique

```bash
# Sur l'instance EC2 avec le rôle attaché

# Vérifier l'identité assumée
aws sts get-caller-identity

# Créer un bucket (doit fonctionner : préfixe dev-)
aws s3 mb s3://dev-test-bucket-$(date +%s)

# Uploader un fichier
echo "test" > test.txt
aws s3 cp test.txt s3://dev-test-bucket-XXXXX/test.txt

# Tester un bucket sans préfixe dev- (doit échouer)
aws s3 ls s3://production-bucket/
# → AccessDenied : la policy fonctionne correctement

# Nettoyage (IMPORTANT)
aws s3 rb s3://dev-test-bucket-XXXXX --force
```

### Commandes IAM utiles

```bash
# Lister les users
aws iam list-users

# Lister les groupes d'un user
aws iam list-groups-for-user --user-name alice.developer

# Lister les policies attachées à un user
aws iam list-attached-user-policies --user-name alice.developer

# Lister les policies attachées à un groupe
aws iam list-attached-group-policies --group-name Developers

# Simuler une permission (avant de l'accorder)
aws iam simulate-principal-policy \
  --policy-source-arn arn:aws:iam::123456789:user/alice.developer \
  --action-names s3:GetObject \
  --resource-arns arn:aws:s3:::dev-mybucket/file.txt

# Détails d'un rôle
aws iam get-role --role-name EC2-S3-Access

# Lister les rôles
aws iam list-roles
```

---

## 7. Sécurité AWS :  Bonnes pratiques

### Root Account :  Traiter comme une urgence nucléaire

```
✅ À faire UNIQUEMENT avec le root account :
→ Créer le premier user IAM admin
→ Modifier les paramètres de facturation
→ Fermer le compte
→ Récupération en cas de compromission du compte admin

❌ Ne JAMAIS faire avec le root account :
→ Développement quotidien
→ Déploiement d'applications
→ Tâches administratives courantes
```

**Configuration minimale du root account :**
* Activer MFA (obligatoire)
* Ne créer aucune Access Key sur le root
* Utiliser un mot de passe long et unique

### MFA : Multi-Factor Authentication

Activer sur tous les comptes, en priorité sur les comptes admin.

**Types de MFA supportés par AWS :**
* **Virtual MFA** : Google Authenticator, Authy, 1Password (recommandé pour débuter)
* **Hardware MFA** : Yubikey, token physique (recommandé en entreprise)
* **SMS** : déconseillé (SIM swapping)

### Principe du moindre privilège

```
Règle : chaque identité doit avoir uniquement les permissions
        strictement nécessaires à sa fonction, rien de plus.

Processus :
1. Commencer avec aucune permission
2. Identifier les actions réellement nécessaires
3. Accorder uniquement ces actions, sur les ressources concernées
4. Auditer régulièrement (les besoins évoluent)
```

### Gestion des Access Keys

```
Règles :
✅ Rotation régulière (minimum tous les 90 jours)
✅ Une seule clé active par usage si possible
✅ Désactiver avant de supprimer (zero downtime)
✅ Stocker dans AWS Secrets Manager ou équivalent

❌ Jamais en clair dans :
→ Code source (même en privé)
→ Variables d'env non chiffrées
→ Fichiers de config versionnés
→ Logs d'application
→ Messages Slack / emails
```

**Rotation sans downtime :**
```
1. Créer nouvelle Access Key (max 2 simultanément)
2. Mettre à jour l'application avec la nouvelle clé
3. Tester
4. Désactiver l'ancienne clé
5. Attendre 24-48h (s'assurer rien ne l'utilise encore)
6. Supprimer l'ancienne clé
```

### AWS Budgets : Surveillance des coûts

```
Bonnes pratiques :
→ Créer un budget "Zero spend" dès la création du compte
→ Alertes à 50%, 80%, 100% du budget
→ Vérifier le Free Tier usage régulièrement
→ Définir des alertes de coût par service

Pièges Free Tier :
→ Les ressources ne se suppriment pas automatiquement
→ Billing est fait par région : vérifier TOUTES les régions
→ Certains services ne sont pas couverts par le Free Tier
→ Le Free Tier expire après 12 mois (ou 6 mois selon le plan)
```

### Checklist sécurité AWS minimale

```
Compte :
[ ] MFA sur le root account
[ ] Aucune Access Key sur le root
[ ] User IAM admin créé et utilisé pour les tâches courantes
[ ] Budget et alertes de coût configurés

IAM :
[ ] MFA sur tous les comptes admin
[ ] Principe du moindre privilège appliqué
[ ] Pas de policy avec Action: * et Resource: * (sauf admin nécessaire)
[ ] Rotation des Access Keys
[ ] Review des permissions inactives (AWS IAM Access Analyzer)

Réseau :
[ ] Security Groups avec règles minimales (pas de 0.0.0.0/0 sur port 22/3389)
[ ] VPC configuré (ne pas utiliser le VPC par défaut en prod)
[ ] Logs VPC Flow activés

Données :
[ ] S3 Block Public Access activé au niveau du compte
[ ] Chiffrement S3 activé (SSE)
[ ] CloudTrail activé (audit de toutes les API calls)
[ ] GuardDuty activé (détection de menaces)
```

---

## 8. Commandes & Astuces AWS CLI

### Configuration initiale

```bash
# Configurer les credentials
aws configure
# Saisir : Access Key ID, Secret Access Key, Region, Output format (json)

# Profils multiples (dev, prod, etc.)
aws configure --profile dev
aws configure --profile prod

# Utiliser un profil spécifique
aws s3 ls --profile prod

# Vérifier l'identité configurée
aws sts get-caller-identity
```

### EC2

```bash
# Lister les instances
aws ec2 describe-instances --query 'Reservations[*].Instances[*].[InstanceId,State.Name,PublicIpAddress]' --output table

# Démarrer / Arrêter une instance
aws ec2 start-instances --instance-ids i-XXXXXXXXXXXXXXXXX
aws ec2 stop-instances --instance-ids i-XXXXXXXXXXXXXXXXX
aws ec2 terminate-instances --instance-ids i-XXXXXXXXXXXXXXXXX

# Créer une instance (exemple minimal)
aws ec2 run-instances \
  --image-id ami-XXXXXXXXXXXXXXXXX \
  --instance-type t2.micro \
  --key-name ma-cle \
  --security-group-ids sg-XXXXXXXXXXXXXXXXX \
  --subnet-id subnet-XXXXXXXXXXXXXXXXX \
  --iam-instance-profile Name=EC2-S3-Access

# Connexion SSH
ssh -i "ma-cle.pem" ec2-user@IP_PUBLIQUE
chmod 400 ma-cle.pem                    # Avant de SSH (permission requise)
```

### S3

```bash
# Lister les buckets
aws s3 ls

# Lister le contenu d'un bucket
aws s3 ls s3://mon-bucket/

# Uploader un fichier
aws s3 cp fichier.txt s3://mon-bucket/

# Downloader un fichier
aws s3 cp s3://mon-bucket/fichier.txt .

# Sync un dossier entier
aws s3 sync ./dossier s3://mon-bucket/dossier/

# Créer un bucket
aws s3 mb s3://mon-nouveau-bucket

# Supprimer un bucket et son contenu
aws s3 rb s3://mon-bucket --force
```

### IAM

```bash
# Lister les users
aws iam list-users --output table

# Lister les rôles
aws iam list-roles --output table

# Créer un user
aws iam create-user --user-name nouveau-user

# Attacher une policy managed
aws iam attach-user-policy \
  --user-name nouveau-user \
  --policy-arn arn:aws:iam::aws:policy/ReadOnlyAccess

# Créer un groupe et y ajouter un user
aws iam create-group --group-name Developers
aws iam add-user-to-group --group-name Developers --user-name bob.developer

# Créer une Access Key
aws iam create-access-key --user-name nouveau-user

# Supprimer une Access Key
aws iam delete-access-key --user-name nouveau-user --access-key-id AKIAXXXXXXXXXXXXXXXX
```

### Astuces AWS CLI générales

```bash
# Output en tableau lisible
aws ec2 describe-instances --output table

# Filtrer avec JMESPath (--query)
aws ec2 describe-instances \
  --query 'Reservations[*].Instances[*].[InstanceId,State.Name]' \
  --output table

# Filtrer par tag
aws ec2 describe-instances \
  --filters "Name=tag:Environment,Values=dev"

# Aide sur une commande
aws ec2 describe-instances help

# Mode dry-run (simuler sans exécuter)
aws ec2 run-instances --dry-run ...

# Output JSON vers fichier
aws iam list-users > users.json

# Région spécifique
aws ec2 describe-instances --region eu-west-1
```

---

## 9. Glossaire

| Terme | Définition |
|-------|-----------|
| **AMI** | Amazon Machine Image :  template OS pour lancer une instance EC2 |
| **ARN** | Amazon Resource Name :  identifiant unique de chaque ressource AWS (ex: `arn:aws:s3:::mon-bucket`) |
| **AZ** | Availability Zone : data center isolé au sein d'une Region |
| **Bucket** | Conteneur S3 pour stocker des objets |
| **CloudTrail** | Service d'audit de toutes les API calls dans un compte AWS |
| **EC2** | Elastic Compute Cloud :  serveurs virtuels AWS |
| **ECS** | Elastic Container Service :  orchestration de conteneurs Docker |
| **ECR** | Elastic Container Registry : registre privé d'images Docker |
| **Free Tier** | Couche gratuite AWS pour tester les services (limites par service) |
| **GuardDuty** | Service de détection de menaces AWS (analyse logs, trafic réseau) |
| **IAM** | Identity and Access Management : gestion des identités et accès AWS |
| **Instance Profile** | Conteneur pour un rôle IAM, attachable à une instance EC2 |
| **KMS** | Key Management Service : gestion des clés de chiffrement |
| **Lambda** | Service serverless pour exécuter du code à la demande |
| **MFA** | Multi-Factor Authentication :  double authentification |
| **Policy** | Document JSON définissant les permissions IAM |
| **RDS** | Relational Database Service : bases de données managées |
| **Region** | Zone géographique AWS contenant plusieurs AZs |
| **Role** | Identité IAM temporaire assumable par services ou users |
| **S3** | Simple Storage Service : stockage objet massif et durable |
| **Security Group** | Firewall virtuel pour les ressources AWS (EC2, RDS...) |
| **STS** | Security Token Service :  émet des credentials temporaires |
| **Trust Policy** | Partie d'un rôle définissant qui peut l'assumer |
| **VPC** | Virtual Private Cloud : réseau virtuel isolé dans AWS |

---
