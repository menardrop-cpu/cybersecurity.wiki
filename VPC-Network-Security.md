# Wiki VPC & Sécurité Réseau AWS

> Mes notes de référence sur la sécurité réseau cloud AWS : VPC, subnets, Security Groups, NACLs, segmentation et architecture three-tier. 
---

## Table des matières

1. [VPC : les fondamentaux](#1-vpc--les-fondamentaux)
2. [Composants d'un VPC](#2-composants-dun-vpc)
3. [Subnets publics vs privés](#3-subnets-publics-vs-privés)
4. [Security Groups vs NACLs](#4-security-groups-vs-nacls)
5. [Segmentation réseau et architectures N-tiers](#5-segmentation-réseau-et-architectures-n-tiers)
6. [Construction d'un VPC three-tier : guide pas à pas](#6-construction-dun-vpc-three-tier--guide-pas-à-pas)
7. [Anti-patterns à éviter](#7-anti-patterns-à-éviter)
8. [Commandes CLI de nettoyage](#8-commandes-cli-de-nettoyage)
9. [Récapitulatif visuel et glossaire](#9-récapitulatif-visuel-et-glossaire)

---

## 1. VPC : les fondamentaux

### Définition

Un **VPC (Virtual Private Cloud)** est une section logiquement isolée de l'infrastructure AWS où je déploie mes ressources dans un réseau virtuel que je contrôle entièrement : plages d'IP, routage, règles de sécurité, accès internet.

Analogie utile : le VPC est une résidence privée dans une immense copropriété (AWS). Je décide de la disposition intérieure, des accès, des serrures. Les voisins ne voient rien de ce qui se passe chez moi.

### Caractéristiques clés

* Un VPC **s'étend sur toutes les AZs d'une région** (contrairement aux subnets qui sont liés à une seule AZ)
* Chaque VPC a un **CIDR block** : la plage d'adresses IP disponibles
* Par défaut, un VPC default existe dans chaque région AWS (à ne pas utiliser en production)

### CIDR : comprendre les plages d'adresses

```
10.0.0.0/16  : 65 536 adresses possibles (10.0.0.0 → 10.0.255.255)
10.0.0.0/24  : 256 adresses possibles   (10.0.0.0 → 10.0.0.255)
10.0.0.0/28  : 16 adresses possibles    (10.0.0.0 → 10.0.0.15)

Règle : plus le suffixe est grand, plus la plage est petite.
/16 = grand réseau VPC
/24 = subnet standard (256 adresses)
```

**Plages privées réservées (RFC 1918) :**

| Plage | CIDR | Taille |
|-------|------|--------|
| 10.0.0.0 | /8 | ~16 millions d'adresses |
| 172.16.0.0 | /12 | ~1 million d'adresses |
| 192.168.0.0 | /16 | ~65 000 adresses |

Je choisis toujours dans ces plages pour éviter les conflits avec des réseaux on-premises ou d'autres VPCs.

---

## 2. Composants d'un VPC

### Subnets

Un **subnet** est une subdivision du VPC, liée à **une seule AZ**. Il découpe l'espace d'adressage du VPC en zones fonctionnelles.

```
VPC : 10.0.0.0/16 (toutes les AZs de la région)
├── Public-Subnet-AZ1   : 10.0.0.0/24  (AZ1)
├── Public-Subnet-AZ2   : 10.0.1.0/24  (AZ2)
├── Private-App-AZ1     : 10.0.2.0/24  (AZ1)
├── Private-App-AZ2     : 10.0.3.0/24  (AZ2)
├── Private-DB-AZ1      : 10.0.4.0/24  (AZ1)
└── Private-DB-AZ2      : 10.0.5.0/24  (AZ2)
```

**Règles :** chaque subnet est associé à exactement une route table. Plusieurs subnets peuvent partager la même route table.

### Route Tables

La **route table** est le GPS du VPC. Elle indique où envoyer le trafic réseau selon sa destination.

```
Route table publique :
  Destination     Target
  10.0.0.0/16  →  local         (tout trafic intra-VPC reste local)
  0.0.0.0/0    →  igw-XXXXXX    (tout le reste va vers internet)

Route table privée (app tier) :
  Destination     Target
  10.0.0.0/16  →  local
  0.0.0.0/0    →  nat-XXXXXX    (sortie internet via NAT, pas d'entrée)

Route table DB :
  Destination     Target
  10.0.0.0/16  →  local         (aucune sortie internet, point.)
```

### Internet Gateway (IGW)

La **porte d'entrée** entre le VPC et internet. Sans IGW, le VPC est totalement isolé.

* Un seul IGW par VPC
* Doit être attaché au VPC ET référencé dans une route table pour être utile
* Gère les IP publiques des instances dans les subnets publics

### NAT Gateway

Le **proxy sortant** pour les subnets privés. Il permet aux ressources privées de faire des requêtes vers internet (télécharger des patches, appeler des APIs externes) sans jamais être joignables depuis internet.

```
Principe :
Instance privée → NAT Gateway (dans subnet public) → Internet
Internet → NAT Gateway → Refuse (pas de connexion initiée de l'extérieur)
```

**Contrainte critique :** le NAT Gateway doit être placé dans un **subnet public** (il a lui-même besoin d'internet).

**Modes NAT Gateway :**

| Mode | Description | Usage |
|------|-------------|-------|
| Zonal | Lié à une seule AZ, dans un subnet spécifique | Labs, apprentissage, envs existants |
| Regional | Répliqué sur toutes les AZs automatiquement | Production |

---

## 3. Subnets publics vs privés

### Public Subnet

Un subnet est **public** si sa route table contient une route vers un IGW.

```
Route table du subnet :
0.0.0.0/0 → igw-XXXXXX   ← c'est cette ligne qui le rend "public"
```

**Ressources typiques dans un subnet public :**
* Load Balancers (ALB, NLB)
* Bastion hosts (jump boxes SSH)
* NAT Gateway
* Serveurs web statiques
* WAF (Web Application Firewall)

**À activer :** auto-assign public IPv4 address sur les subnets publics pour que les instances reçoivent une IP publique automatiquement.

### Private Subnet

Un subnet est **privé** si sa route table **ne contient pas** de route vers un IGW.

```
Route table du subnet :
10.0.0.0/16 → local   ← uniquement le trafic intra-VPC
(optionnel) 0.0.0.0/0 → nat-XXXXXX   ← sortie internet via NAT uniquement
```

**Ressources typiques dans un subnet privé :**
* Serveurs applicatifs
* Bases de données (RDS)
* Microservices internes
* Workers de traitement

### Tableau comparatif

| Critère | Public Subnet | Private Subnet |
|---------|--------------|----------------|
| Route vers IGW | Oui | Non |
| IP publique possible | Oui | Non |
| Joignable depuis internet | Oui (si SG l'autorise) | Non |
| Peut sortir vers internet | Oui via IGW | Oui via NAT (sortant uniquement) |
| Niveau de protection | Moyen | Élevé |

---

## 4. Security Groups vs NACLs

### Security Groups : le garde du corps de l'instance

Les Security Groups opèrent **au niveau de l'instance** (EC2, RDS, Lambda, etc.). Chaque instance a son propre Security Group.

**Caractéristique clé : STATEFUL**

> Stateful = le SG se souvient des connexions. Si une connexion entrante est autorisée, la réponse sortante est automatiquement autorisée, sans règle explicite sortante.

**Règles SG :**
* Uniquement des règles **Allow** (pas de Deny explicite)
* Tout ce qui n'est pas Allow est implicitement refusé
* Je peux référencer un autre SG comme source (au lieu d'une IP)

```
Exemple de règle :
Type       Protocol  Port  Source
HTTP       TCP       80    0.0.0.0/0      ← Tout internet
HTTPS      TCP       443   0.0.0.0/0
SSH        TCP       22    Mon IP uniquement
Custom TCP TCP       8080  App-Tier-SG    ← Référence un autre SG
MySQL      TCP       3306  App-Tier-SG    ← Seulement depuis l'app tier
```

**Multiple SGs :** une instance peut avoir plusieurs SGs. Les règles sont évaluées en **OR** (si l'un autorise, c'est autorisé).

---

### NACLs : le checkpoint d'entrée du subnet

Les NACLs (Network Access Control Lists) opèrent **au niveau du subnet**. Toutes les instances d'un subnet héritent de son NACL.

**Caractéristique clé : STATELESS**

> Stateless = la NACL ne se souvient de rien. Si j'autorise le trafic entrant sur le port 443, je dois aussi explicitement autoriser le retour (ports éphémères 1024-65535) en sortant.

**Règles NACL :**
* Rules **Allow ET Deny**
* Évaluées dans **l'ordre numérique croissant** (la première qui matche gagne)
* La règle `*` en bas est un Deny all implicite
* La NACL default autorise tout (à restreindre en production)

```
Exemple NACL base de données :

Inbound :
Rule 100  TCP  3306  Source: 10.0.2.0/23  ALLOW   ← App subnets uniquement
Rule *    ALL  ALL   Source: 0.0.0.0/0    DENY    ← Tout le reste bloqué

Outbound :
Rule 100  TCP  1024-65535  Dest: 10.0.2.0/23  ALLOW  ← Ports éphémères retour
Rule *    ALL  ALL         Dest: 0.0.0.0/0    DENY
```

**Attention aux ports éphémères :** les réponses TCP utilisent des ports dynamiques entre 1024 et 65535. En NACL stateless, ces ports doivent être explicitement ouverts en sortant pour que les réponses passent.

---

### Tableau comparatif complet

| Caractéristique | Security Groups | NACLs |
|----------------|-----------------|-------|
| Niveau | Instance | Subnet |
| État | Stateful (mémoire des connexions) | Stateless (sans mémoire) |
| Types de règles | Allow uniquement | Allow ET Deny |
| Évaluation | Toutes les règles (OR) | Ordre numérique (première match) |
| Défaut | Tout refusé | Tout autorisé (NACL default) |
| Affectation | Directement à l'instance | Au subnet |
| Trafic retour | Automatique | Manuel (ports éphémères) |
| Deny explicite | Non | Oui |

### Quand utiliser lequel

```
NACLs → politiques larges au niveau subnet :
  * Bloquer des plages d'IP malveillantes
  * Restrictions organisationnelles
  * Segmentation réseau entre tiers
  * Compliance (ex: isoler complètement les DBs)

Security Groups → logique applicative fine :
  * Définir les flux entre tiers
  * Contrôler l'accès à des services spécifiques
  * Gérer les scénarios d'autoscaling
  * Relations complexes entre composants
```

---

## 5. Segmentation réseau et architectures N-tiers

### Pourquoi segmenter

La **segmentation réseau** divise l'infrastructure en zones distinctes selon la sensibilité des données et les besoins fonctionnels. Objectifs :

* **Sécurité :** limiter le blast radius en cas de compromission
* **Compliance :** isoler les données sensibles
* **Performance :** optimiser les flux réseau
* **Gestion :** simplifier la surveillance et l'audit

### Les 4 zones de sécurité

```
DMZ (Demilitarized Zone) :
→ Ressources face à internet (load balancers, WAF, APIs publiques)
→ Haute surveillance, trafic entrant filtré

Application Zone :
→ Logique métier, pas d'accès direct depuis internet
→ Communique uniquement avec la DMZ et la Data Zone

Data Zone :
→ Bases de données, fichiers, backups
→ Protection maximale, aucune connexion internet

Management Zone :
→ Bastion hosts, outils de monitoring, logging
→ Accès restreint, MFA obligatoire
```

### Architecture Three-Tier (standard)

```
Internet
    ↓
[Internet Gateway]
    ↓
┌─────────────────────────────────────────┐
│ PUBLIC SUBNET (DMZ)                     │
│  CloudFront → WAF → ALB                 │
└─────────────────────────────────────────┘
    ↓ (port 8080 uniquement depuis Web-Tier-SG)
┌─────────────────────────────────────────┐
│ PRIVATE SUBNET (Application Zone)       │
│  Auto Scaling Group → EC2 App Servers   │
│  [NAT Gateway pour sorties internet]    │
└─────────────────────────────────────────┘
    ↓ (port 3306 uniquement depuis App-Tier-SG)
┌─────────────────────────────────────────┐
│ PRIVATE SUBNET (Data Zone)              │
│  RDS Multi-AZ + ElastiCache + S3 VPC EP│
│  [Aucune route internet]                │
└─────────────────────────────────────────┘
```

**Règle de flux :** chaque tier ne communique qu'avec son voisin immédiat. Internet ne peut jamais atteindre directement la couche applicative ou les données.

### Principe du moindre privilège réseau

```
Web servers    → parlent uniquement aux App servers
App servers    → accèdent uniquement aux tables DB nécessaires
DB servers     → n'initient jamais de connexion sortante vers internet
Admin access   → uniquement depuis le Management subnet
```

---

## 6. Construction d'un VPC three-tier : guide pas à pas

### Architecture cible

```
VPC : 10.0.0.0/16

Subnets :
  Public-Subnet-AZ1     : 10.0.0.0/24  (AZ1)
  Public-Subnet-AZ2     : 10.0.1.0/24  (AZ2)
  Private-App-Subnet-AZ1: 10.0.2.0/24  (AZ1)
  Private-App-Subnet-AZ2: 10.0.3.0/24  (AZ2)
  Private-DB-Subnet-AZ1 : 10.0.4.0/24  (AZ1)
  Private-DB-Subnet-AZ2 : 10.0.5.0/24  (AZ2)

Route Tables :
  Public-Route-Table     → 0.0.0.0/0 via IGW
  Private-App-Route-Table→ 0.0.0.0/0 via NAT
  Private-DB-Route-Table → local uniquement

Security Groups :
  Web-Tier-SG   : HTTP/HTTPS depuis 0.0.0.0/0, SSH depuis Mon IP
  App-Tier-SG   : TCP 8080 depuis Web-Tier-SG, SSH depuis Web-Tier-SG
  DB-Tier-SG    : MySQL 3306 depuis App-Tier-SG uniquement

NACL :
  Database-NACL : Inbound 3306 depuis 10.0.2.0/23, Outbound 1024-65535 vers 10.0.2.0/23
```

---

### Phase 1 : Créer le VPC

```
Services → VPC → Create VPC → "VPC only"

Paramètres :
  Name          : MyCustomVPC-Manual
  CIDR block    : 10.0.0.0/16
  IPv6          : No IPv6
  Tenancy       : Default

→ Noter le VPC ID : vpc-XXXXXXXXXXXXXXXXX
```

---

### Phase 2 : Créer les subnets

**Subnets publics :**

```
VPC         : MyCustomVPC-Manual
Subnet 1 :
  Name      : Public-Subnet-AZ1
  AZ        : us-east-1a
  CIDR      : 10.0.0.0/24

Subnet 2 :
  Name      : Public-Subnet-AZ2
  AZ        : us-east-1b
  CIDR      : 10.0.1.0/24
```

**Activer l'auto-assign IP publique sur les deux subnets publics :**
```
Subnets → Sélectionner subnet → Actions → Edit subnet settings
→ Enable auto-assign public IPv4 address ✅
```

**Subnets privés (app tier + DB tier) :**

```
Private-App-Subnet-AZ1 : 10.0.2.0/24  (AZ1)
Private-App-Subnet-AZ2 : 10.0.3.0/24  (AZ2)
Private-DB-Subnet-AZ1  : 10.0.4.0/24  (AZ1)
Private-DB-Subnet-AZ2  : 10.0.5.0/24  (AZ2)
```

---

### Phase 3 : Connectivité internet

**Internet Gateway :**

```
Internet Gateways → Create IGW
  Name : MyCustomVPC-IGW
→ Attach to VPC → Sélectionner MyCustomVPC-Manual
```

**NAT Gateway :**

```
NAT Gateways → Create NAT Gateway
  Name              : MyCustomVPC-NAT
  Subnet            : Public-Subnet-AZ1  (obligatoirement dans un subnet public)
  Connectivity type : Public
  Elastic IP        : Allocate Elastic IP → Créer une nouvelle
```

---

### Phase 4 : Route Tables

**Public Route Table :**

```
Route Tables → Create route table
  Name : Public-Route-Table
  VPC  : MyCustomVPC-Manual

Routes → Edit routes → Add route :
  Destination : 0.0.0.0/0
  Target      : Internet Gateway → MyCustomVPC-IGW

Subnet associations → Edit → Sélectionner :
  Public-Subnet-AZ1
  Public-Subnet-AZ2
```

**Private App Route Table :**

```
Create route table
  Name : Private-App-Route-Table
  VPC  : MyCustomVPC-Manual

Routes → Edit routes → Add route :
  Destination : 0.0.0.0/0
  Target      : NAT Gateway → MyCustomVPC-NAT

Subnet associations :
  Private-App-Subnet-AZ1
  Private-App-Subnet-AZ2
```

**Private DB Route Table :**

```
Create route table
  Name : Private-DB-Route-Table
  VPC  : MyCustomVPC-Manual

Routes : NE PAS ajouter de route 0.0.0.0/0
  (la route local 10.0.0.0/16 → local est automatique)

Subnet associations :
  Private-DB-Subnet-AZ1
  Private-DB-Subnet-AZ2
```

---

### Phase 5 : Security Groups

**Web-Tier-SG :**

```
Name        : Web-Tier-SG
VPC         : MyCustomVPC-Manual
Description : Security group for web servers in public subnets

Inbound rules :
  HTTP   TCP  80   0.0.0.0/0   (traffic web entrant)
  HTTPS  TCP  443  0.0.0.0/0   (traffic HTTPS)
  SSH    TCP  22   Mon IP       (accès admin uniquement)

Outbound : All traffic (défaut)
```

**App-Tier-SG :**

```
Name        : App-Tier-SG
VPC         : MyCustomVPC-Manual

Inbound rules :
  Custom TCP  TCP  8080  Web-Tier-SG  (uniquement depuis le web tier)
  SSH         TCP  22    Web-Tier-SG  (SSH via bastion web)

Outbound : All traffic (défaut)
```

**Database-Tier-SG :**

```
Name        : Database-Tier-SG
VPC         : MyCustomVPC-Manual

Inbound rules :
  MySQL/Aurora  TCP  3306  App-Tier-SG  (uniquement depuis l'app tier)

Outbound : Aucune règle (les DBs n'initient rien)
```

**Chaîne de sécurité obtenue :**
```
Internet → Web-Tier-SG → App-Tier-SG → Database-Tier-SG
```

---

### Phase 6 : NACL pour la DB

```
Network ACLs → Create network ACL
  Name : Database-NACL
  VPC  : MyCustomVPC-Manual

Inbound rules :
  Rule 100 | MySQL/Aurora | 3306 | Source: 10.0.2.0/23 | ALLOW
  Rule *   | All traffic  | All  | Source: 0.0.0.0/0    | DENY

Outbound rules :
  Rule 100 | Custom TCP | 1024-65535 | Dest: 10.0.2.0/23 | ALLOW
  Rule *   | All traffic| All        | Dest: 0.0.0.0/0   | DENY

Subnet associations :
  Private-DB-Subnet-AZ1
  Private-DB-Subnet-AZ2
```

**Pourquoi 10.0.2.0/23 :**
```
10.0.2.0/23 couvre à la fois :
  10.0.2.0/24 (Private-App-Subnet-AZ1)
  10.0.3.0/24 (Private-App-Subnet-AZ2)

Une seule règle couvre les deux subnets app.
```

---

## 7. Anti-patterns à éviter

### Tout dans un seul subnet

```
❌ Problème :
  EC2 web + App servers + RDS dans le même subnet public
  → Un seul composant compromis = accès à tout

✅ Solution :
  Minimum deux tiers : public (web) + privé (tout le reste)
```

### Security Group trop permissif

```
❌ Problème :
  Inbound : All traffic | 0.0.0.0/0 | Allow
  → Annule tout l'effort de segmentation

✅ Solution :
  Commencer par tout bloquer, n'ouvrir que ce qui est nécessaire
  Documenter pourquoi chaque règle existe
```

### Confusion stateful/stateless

```
❌ Problème :
  NACL inbound ouvre le port 443
  Mais oublie les ports éphémères en outbound
  → La réponse est bloquée, l'app ne marche pas

✅ Solution :
  En NACL : toujours auvrir les deux sens
    Inbound : port du service (ex: 3306)
    Outbound : ports éphémères 1024-65535
```

### Pas de monitoring réseau

```
❌ Problème :
  Beau VPC segmenté mais aucun log activé
  → Impossible de détecter le lateral movement

✅ Solution :
  Activer VPC Flow Logs dès le départ
  Activer CloudTrail pour les API calls
  Configurer des alertes CloudWatch
```

### Sur-segmentation

```
❌ Problème :
  30 subnets, 50 Security Groups, 20 NACLs
  → Impossible à maintenir, erreurs humaines fréquentes
  → Chaque paire de zones nécessite une policy entre elles

✅ Solution :
  Commencer simple (3 tiers), ajouter la complexité si besoin réel
  Une architecture bien comprise vaut mieux qu'une architecture parfaite incomprise
```

---

## 8. Commandes CLI de nettoyage

**Ordre important : respecter les dépendances.**

```bash
# 1. Supprimer les NACLs custom
aws ec2 delete-network-acl --network-acl-id <network-acl-id>

# 2. Supprimer les Security Groups custom
aws ec2 delete-security-group --group-id <sg-id>

# 3. Supprimer les Route Tables custom
aws ec2 delete-route-table --route-table-id <rt-id>

# 4. Supprimer le NAT Gateway (prend ~1 minute)
aws ec2 delete-nat-gateway --nat-gateway-id <nat-id>

# 5. Attendre que le NAT soit supprimé
aws ec2 describe-nat-gateways --nat-gateway-ids <nat-id>
# Attendre State: deleted

# 6. Libérer l'Elastic IP
aws ec2 release-address --allocation-id <eip-alloc-id>

# 7. Détacher puis supprimer l'Internet Gateway
aws ec2 detach-internet-gateway \
  --internet-gateway-id <igw-id> \
  --vpc-id <vpc-id>
aws ec2 delete-internet-gateway --internet-gateway-id <igw-id>

# 8. Supprimer les subnets
aws ec2 delete-subnet --subnet-id <subnet-id>

# 9. Supprimer le VPC
aws ec2 delete-vpc --vpc-id <vpc-id>
```

**Récupérer les IDs rapidement :**

```bash
# Lister les VPCs
aws ec2 describe-vpcs --output table

# Lister les subnets du VPC
aws ec2 describe-subnets \
  --filters "Name=vpc-id,Values=<vpc-id>" \
  --output table

# Lister les Security Groups du VPC
aws ec2 describe-security-groups \
  --filters "Name=vpc-id,Values=<vpc-id>" \
  --output table

# Lister les NAT Gateways
aws ec2 describe-nat-gateways --output table

# Lister les IGWs
aws ec2 describe-internet-gateways --output table
```

---

## 9. Récapitulatif visuel et glossaire

### Architecture three-tier : flux de trafic complet

```
Utilisateur
    ↓ HTTPS
[Internet Gateway]
    ↓
[ALB public subnet] ← Web-Tier-SG autorise 80/443 depuis 0.0.0.0/0
    ↓ port 8080
[EC2 App Servers private subnet] ← App-Tier-SG autorise 8080 depuis Web-Tier-SG uniquement
    ↓ port 3306
[RDS private subnet] ← DB-Tier-SG autorise 3306 depuis App-Tier-SG uniquement
                     ← Database-NACL autorise 3306 depuis 10.0.2.0/23 uniquement

Sorties internet des instances privées :
[EC2 App] → [NAT Gateway dans public subnet] → Internet
                                           ← Réponse uniquement (pas d'entrée)
```

### Glossaire

| Terme | Définition |
|-------|-----------|
| **ALB** | Application Load Balancer : répartit le trafic HTTP/HTTPS entre instances |
| **Bastion Host** | Instance dans le subnet public servant de point d'entrée SSH sécurisé |
| **CIDR** | Classless Inter-Domain Routing : notation de plage d'adresses IP (ex: 10.0.0.0/16) |
| **Defense in Depth** | Défense en profondeur : plusieurs couches de sécurité superposées |
| **DMZ** | Demilitarized Zone : zone réseau tampon entre internet et le réseau interne |
| **Elastic IP** | Adresse IP publique statique attachable à une instance ou un NAT Gateway |
| **Ephemeral Ports** | Ports temporaires (1024-65535) utilisés par les réponses TCP |
| **IGW** | Internet Gateway : composant permettant la communication entre VPC et internet |
| **Lateral Movement** | Technique d'attaque : se déplacer d'un système compromis vers d'autres |
| **NAT Gateway** | Network Address Translation : proxy sortant pour les subnets privés |
| **NACL** | Network Access Control List : firewall stateless au niveau subnet |
| **Route Table** | Table de routage : règles indiquant où envoyer le trafic réseau |
| **Security Group** | Firewall stateful au niveau instance |
| **Stateful** | Mémorise les connexions (Security Groups) : le retour est automatique |
| **Stateless** | Ne mémorise rien (NACLs) : entrée ET sortie doivent être explicitement autorisées |
| **Subnet** | Subdivision d'un VPC liée à une seule AZ |
| **VPC** | Virtual Private Cloud : réseau virtuel isolé dans AWS |
| **VPC Flow Logs** | Logs des flux IP entrants et sortants d'un VPC (surveillance, forensics) |
| **WAF** | Web Application Firewall : filtre le trafic HTTP malveillant |

---
