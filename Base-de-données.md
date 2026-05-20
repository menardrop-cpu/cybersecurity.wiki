# Databases wiki stockage et gestion de données sécurisée

**Domaine**: Databases et database management systems  
**Objectif**: Comprendre, concevoir et optimiser les bases de données

---

## Introduction

Les bases de données sont au cœur de presque chaque application moderne. Elles stockent les données critiques : identifiants de connexion, informations clients, transactions financières, logs de sécurité. Comprendre comment les bases de données fonctionnent et comment les sécuriser est fondamental en cybersécurité.

En tant que futurs experts en sécurité, vous devez savoir:
- Comment structurer les données de manière sécurisée
- Comment interroger les bases efficacement
- Comment détecter et prévenir les attaques (injection SQL, etc.)
- Comment optimiser les performances

---

# Partie 1: Les bases de données

## Qu'est-ce qu'une base de données?

Une **base de données** est un système structuré pour stocker, organiser et gérer les données efficacement. Elle permet aux utilisateurs et applications de récupérer, mettre à jour et manipuler les données.

### Pourquoi c'est important en cybersécurité?

Les bases de données stockent les données les plus sensibles:
- Identifiants de connexion et password hashes
- Données clients et informations personnelles
- Historiques de transactions
- Logs de sécurité et détection d'intrusions
- Secrets d'application (API keys, tokens)

Par conséquent, les bases de données sont une **cible principale pour les attaquants**. Une fuite peut compromettre des millions de comptes utilisateurs.

### Défense en profondeur

Sécuriser une base de données demande de protéger plusieurs couches:
1. La base de données elle-même (authentification, chiffrement)
2. L'application qui l'interroge (prévention injection SQL)
3. Le serveur qui l'héberge (hardening OS, patches)
4. Le réseau qui la connecte (firewall, segmentation)

---

## Database Management System (DBMS)

Un **DBMS** est un logiciel qui fournit une interface pour interagir avec les bases de données. Il gère:
- Créer, lire, mettre à jour, supprimer des données (CRUD)
- L'authentification et les permissions
- La sauvegarde et la restauration
- La performance et l'optimisation
- La sécurité et le chiffrement

### Exemples courants

**Relationnel (SQL)**:
- PostgreSQL (recommandé, open-source)
- MySQL
- Microsoft SQL Server

**Non-relationnel (NoSQL)**:
- MongoDB (document)
- Redis (clé-valeur)
- Cassandra (column-family)
- Neo4j (graphe)

---

# Partie 2: Types de bases de données

## Bases relationnelles (SQL)

Les bases **relationnelles** stockent les données dans des **tables** structurées avec un schéma prédéfini.

### Structure

**Table**: Un ensemble de lignes et colonnes (comme un spreadsheet)

**Colonne (Field)**: Représente un type de donnée spécifique
- INT: entiers (1, -23, 1000)
- FLOAT: nombres décimaux (2.56)
- TEXT: texte de longueur variable
- DATE: dates (YYYY-MM-DD)
- NULL: valeur manquante ou inconnue

**Ligne (Record)**: Une instance spécifique dans la table (ex: un client)

**Schéma**: L'ensemble des tables et leurs relations

### Clés

**Primary Key**: Identifiant unique pour chaque ligne
- Doit être unique et non NULL
- Une seule par table
- Exemple: customer_id

**Foreign Key**: Lien vers une autre table
- Crée les relations entre tables
- Exemple: order.customer_id référence customer.id
- Garantit l'intégrité référentielle

### Avantages

- Structuré et prévisible
- Données cohérentes et intègres
- Requêtes complexes possibles (JOINs)
- Idéal pour: systèmes financiers, CRM, e-commerce, inventaires

### Désavantages

- Schéma rigide (modification difficile)
- Scaling vertical (ajouter plus de puissance au serveur)
- Nécessite de prédéfinir la structure

---

## Bases non-relationnelles (NoSQL)

Les bases **NoSQL** offrent plus de flexibilité et sont conçues pour la scalabilité horizontale (distribuer sur plusieurs serveurs).

### Types principaux

#### Document (MongoDB)

Stocke les données comme des documents JSON (BSON).

Exemple:
```json
{
  "_id": ObjectId("123..."),
  "name": { "first": "Alice", "last": "Smith" },
  "email": "alice@example.com",
  "orders": ["ORDER1", "ORDER2"],
  "age": 30
}
```

**Avantages**: Flexible, documents imbriqués possibles, rapide

**Cas d'usage**: CMS, applications agiles, données unstructurées

#### Clé-Valeur (Redis)

Stocke les données en paires clé-valeur. Très rapide (en mémoire RAM).

Exemple:
```
session:abc123 → {"user_id": 1001, "role": "admin"}
cache:product:42 → {...}
```

**Avantages**: Ultra-rapide, idéal pour le caching et les sessions

**Cas d'usage**: Caching, session management, real-time analytics

#### Column-Family (Cassandra)

Organise les données comme des maps imbriquées, optimisées pour la distribution massive.

Exemple:
```
Row Key: user:alice
  ├─ Column Family "profile"
  │   ├─ firstname: Alice
  │   ├─ lastname: Smith
  │   └─ birthdate: 1990-05-12
  │
  └─ Column Family "activity"
      ├─ last_login: 2025-10-28
      └─ followers: 156
```

**Avantages**: Massive scalabilité, high write throughput, no single point of failure

**Cas d'usage**: Big Data, données de séries temporelles (logs, capteurs), services haute disponibilité

#### Graphe (Neo4j)

Représente les données comme des nœuds et arêtes avec propriétés.

Exemple:
```
(Alice) -[WORKS_AT]-> (TechCorp)
(Alice) -[FOLLOWS]-> (Bob)
(Bob) -[WORKS_AT]-> (TechCorp)
```

**Avantages**: Requêtes de relations très efficaces, pas de JOINs coûteux

**Cas d'usage**: Réseaux sociaux, détection de fraude, systèmes de recommandation

---

## SQL vs NoSQL: Comment choisir?

### Choisir SQL si:

- Les données sont structurées et stables
- Vous avez besoin de l'intégrité des données (constraints, foreign keys)
- Les requêtes sont complexes (JOINs multiples, agrégations)
- Les données sont naturellement relationnelles
- Exemple: banque, CRM, e-commerce

### Choisir NoSQL si:

- Le schéma change fréquemment
- Vous avez besoin de massive scalabilité horizontale
- Les requêtes sont simples (lookup par clé)
- Vous acceptez l'eventual consistency au lieu de la forte cohérence
- Exemple: logs, cache, réseaux sociaux, big data

### En pratique

Les applications modernes utilisent **souvent les deux**:
- PostgreSQL pour les transactions métier
- Redis pour le caching et les sessions
- MongoDB pour les logs et contenus flexibles
- Elasticsearch pour la recherche full-text

---

# Partie 3: SQL en profondeur

## Opérations CRUD

Les 4 opérations de base pour manipuler les données.

### CREATE TABLE

Créer une table avec colonnes et types:
```sql
CREATE TABLE customers (
    id SERIAL PRIMARY KEY,
    name TEXT NOT NULL,
    email VARCHAR(255),
    orders_count INT DEFAULT 0,
    created_at DATE
);
```

### INSERT

Ajouter des lignes:
```sql
INSERT INTO customers (name, email) VALUES ('Alice', 'alice@example.com');
INSERT INTO customers (name, email, orders_count) VALUES 
    ('Bob', 'bob@example.com', 5),
    ('Carol', 'carol@example.com', 3);
```

### SELECT

Récupérer des données:
```sql
SELECT * FROM customers;  -- Toutes les colonnes
SELECT name, email FROM customers;  -- Colonnes spécifiques
SELECT DISTINCT name FROM customers;  -- Valeurs uniques
```

### UPDATE

Modifier des données:
```sql
UPDATE customers SET email = 'newemail@example.com' WHERE name = 'Alice';
UPDATE customers SET orders_count = orders_count + 1 WHERE id = 1;
```

### DELETE

Supprimer des données:
```sql
DELETE FROM customers WHERE name = 'Carol';
```

---

## Filtrer et trier

### WHERE

Filtrer les résultats:
```sql
SELECT * FROM customers WHERE orders_count > 5;
SELECT * FROM customers WHERE name = 'Alice' AND email LIKE '%example.com';
SELECT * FROM customers WHERE orders_count IS NULL;
```

Opérateurs:
- `=` égal
- `>`, `<`, `>=`, `<=` comparaison
- `AND`, `OR`, `NOT` logique
- `LIKE` pattern matching
- `IN` liste de valeurs
- `IS NULL` valeur manquante

### ORDER BY

Trier les résultats:
```sql
SELECT * FROM customers ORDER BY orders_count DESC;  -- Décroissant
SELECT * FROM customers ORDER BY name ASC;  -- Croissant (défaut)
SELECT * FROM customers ORDER BY orders_count DESC, name ASC;  -- Multi-colonne
```

---

## JOINs: Combiner les tables

Les JOINs permettent de combiner les données de plusieurs tables.

### INNER JOIN

Seulement les correspondances dans les deux tables:
```sql
SELECT customers.name, orders.product
FROM customers
INNER JOIN orders ON customers.id = orders.customer_id;
```

### LEFT JOIN

Tous les records de la table de gauche + correspondances de droite:
```sql
SELECT customers.name, orders.product
FROM customers
LEFT JOIN orders ON customers.id = orders.customer_id;
```

Les clients sans commandes verront NULL pour la colonne product.

### Autres JOINs

- `RIGHT JOIN`: Inverser LEFT (tous les records de droite)
- `FULL JOIN`: Tous les records des deux tables (avec NULL où pas de match)
- `CROSS JOIN`: Produit cartésien (attention, explosif!)

---

## Agrégations et GROUP BY

Combiner plusieurs lignes en une seule valeur.

### Fonctions d'agrégation

```sql
SELECT COUNT(*) FROM customers;  -- 1234
SELECT SUM(orders_count) FROM customers;  -- Total des commandes
SELECT AVG(orders_count) FROM customers;  -- Moyenne
SELECT MAX(orders_count) FROM customers;  -- Maximum
SELECT MIN(orders_count) FROM customers;  -- Minimum
```

### GROUP BY

Grouper les résultats:
```sql
-- Nombre de clients par domaine email
SELECT 
    SPLIT_PART(email, '@', 2) AS domain,
    COUNT(*) AS customer_count
FROM customers
GROUP BY domain;

-- Résultat:
-- domain       | customer_count
-- example.com  | 523
-- gmail.com    | 421
-- work.com     | 290
```

---

# Partie 4: Optimisation des bases de données

## EXPLAIN: Analyser les requêtes

La commande `EXPLAIN` montre le plan d'exécution d'une requête **sans l'exécuter**.

```sql
EXPLAIN
SELECT * FROM deliveries
WHERE distance = 24.5
ORDER BY actual_delivery_time DESC;
```

Résultat:
```
Sort  (cost=101.43..101.48 rows=20 width=63)
  Sort Key: actual_delivery_time DESC
  ->  Seq Scan on deliveries  (cost=0.00..101.00 rows=20 width=63)
       Filter: (distance = 24.5)
```

**Analyse**:
- `Seq Scan`: Scanne toute la table (lent pour les grandes tables!)
- `cost=0.00..101.00`: Coût arbitraire (CPU, mémoire, I/O)
- `rows=20`: Estime 20 lignes seront retournées

**Problem**: Sur des millions de lignes, le Seq Scan devient lent.

**Solution**: Créer des index!

---

## Index

Un **index** est une structure de données qui accélère la recherche, comme un index dans un livre.

### Créer un index

```sql
CREATE INDEX idx_distance ON deliveries (distance);
```

Maintenant la même requête:
```
Sort  (cost=73.05..73.10 rows=20 width=63)
  Sort Key: actual_delivery_time DESC
  ->  Index Scan using idx_distance on deliveries  (cost=0.28..72.62 rows=20 width=63)
       Index Cond: (distance = 24.5)
```

**Changement**: `Seq Scan` → `Index Scan`, coût réduit de 101 à 72!

### Quand utiliser les index

✓ Créer des index sur:
- Colonnes avec WHERE clauses fréquentes
- Primary keys et foreign keys
- Colonnes utilisées pour les JOINs

✗ Éviter les index sur:
- Colonnes qui changent fréquemment (ralentit les INSERTs/UPDATEs)
- Colonnes avec peu de valeurs uniques
- Colonnes rarement utilisées dans les requêtes

---

## Optimisation des requêtes

Bonnes pratiques:

**1. Éviter SELECT ***
```sql
-- Mauvais: récupère toutes les colonnes
SELECT * FROM customers;

-- Bon: seulement les colonnes nécessaires
SELECT name, email FROM customers;
```

**2. Utiliser des WHERE clauses**
```sql
-- Mauvais: récupère tout puis filtre
SELECT * FROM customers;  -- puis filtrer en application

-- Bon: filtrer à la base de données
SELECT * FROM customers WHERE orders_count > 10;
```

**3. Éviter les fonctions sur les colonnes indexées**
```sql
-- Mauvais: n'utilise pas l'index
SELECT * FROM customers WHERE LOWER(name) = 'alice';

-- Bon: utilise l'index
SELECT * FROM customers WHERE name = 'Alice';
```

**4. Utiliser LIMIT**
```sql
-- Récupérer seulement 10 résultats
SELECT * FROM customers ORDER BY orders_count DESC LIMIT 10;
```

---

## Normalisation des données

La **normalisation** réduit la redondance et améliore l'intégrité.

### Mauvaise conception (données dupliquées)

```sql
CREATE TABLE sales (
    customer_name VARCHAR(100),
    customer_address VARCHAR(200),
    order_date DATE,
    product_name VARCHAR(100),
    quantity INT,
    price DECIMAL(10, 2)
);
```

Problèmes:
- Adresse du client répétée pour chaque commande
- Si l'adresse change, il faut mettre à jour plusieurs lignes
- Risque d'inconsistance

### Bonne conception (normalisée)

```sql
CREATE TABLE customers (
    customer_id INT PRIMARY KEY,
    customer_name VARCHAR(100),
    customer_address VARCHAR(200)
);

CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    customer_id INT,
    order_date DATE,
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
);

CREATE TABLE products (
    product_id INT PRIMARY KEY,
    product_name VARCHAR(100),
    price DECIMAL(10, 2)
);

CREATE TABLE order_items (
    order_id INT,
    product_id INT,
    quantity INT,
    PRIMARY KEY (order_id, product_id),
    FOREIGN KEY (order_id) REFERENCES orders(order_id),
    FOREIGN KEY (product_id) REFERENCES products(product_id)
);
```

Avantages:
- Pas de duplication
- Changements faciles et consistants
- Requêtes plus efficaces

---

## Partitioning

Le **partitioning** divise une grande table en parties plus petites pour améliorer les performances.

Exemple: Partitionner par année pour les commandes
```sql
CREATE TABLE orders_partitioned (
    order_id INT,
    customer_id INT,
    order_date DATE,
    total_amount DECIMAL(10, 2)
) PARTITION BY RANGE (order_date);

CREATE TABLE orders_2023 PARTITION OF orders_partitioned
FOR VALUES FROM ('2023-01-01') TO ('2024-01-01');

CREATE TABLE orders_2024 PARTITION OF orders_partitioned
FOR VALUES FROM ('2024-01-01') TO ('2025-01-01');
```

Avantages:
- Requêtes plus rapides (scanne seulement la partition pertinente)
- Maintenance simplifiée (index sur une partition)
- Meilleure scalabilité

---

# Partie 5: Sécurité des bases de données

## Menaces courantes

### Injection SQL

L'attaquant injecte du code SQL dans une entrée utilisateur.

**Exemple vulnérable**:
```python
query = f"SELECT * FROM users WHERE email = '{user_input}'"
# Si user_input = "' OR '1'='1"
# Requête exécutée: SELECT * FROM users WHERE email = '' OR '1'='1'
# Retourne TOUS les users!
```

**Protection**: Utiliser des prepared statements
```python
cursor.execute("SELECT * FROM users WHERE email = ?", (user_input,))
```

### Accès non autorisé

Les bases de données doivent requérir l'authentification et implémenter des permissions granulaires.

```sql
CREATE USER analyst WITH PASSWORD 'secure_password';
GRANT SELECT ON customers TO analyst;
REVOKE UPDATE ON customers FROM analyst;
```

### Données en clair

Les données sensibles (passwords, API keys) doivent être chiffrées.

- **Password hashing**: Utiliser bcrypt, scrypt, ou Argon2 (JAMAIS du plaintext!)
- **Chiffrement au repos**: TDE (Transparent Data Encryption)
- **Chiffrement en transit**: SSL/TLS

### Injection par pièces jointes

Certains DBMSs permettent d'exécuter du code stocké en pièces jointes. Désactiver cette fonctionnalité!

---

## Bonnes pratiques de sécurité

1. **Authentification forte**: MFA si possible, passwords robustes
2. **Principle of least privilege**: Donner seulement les permissions nécessaires
3. **Chiffrement**: Données sensibles toujours chiffrées
4. **Logs et audit**: Tracker qui accède à quoi et quand
5. **Sauvegardes régulières**: Pouvoir récupérer en cas de ransomware
6. **Patcher régulièrement**: Les DBMS ont des vulnerabilités
7. **Firewall et segmentation**: Limiter l'accès réseau à la base
8. **Monitoring**: Détecter les accès anormaux ou patterns d'attaque

---

# Résumé: SQL vs NoSQL

## SQL (Relationnel)

**Quand l'utiliser**:
- Données structurées et stables
- Intégrité critique (finance, santé)
- Requêtes complexes nécessaires
- Transactions ACID importantes

**Exemples**: PostgreSQL, MySQL, Oracle

## NoSQL (Non-relationnel)

**Quand l'utiliser**:
- Schéma flexible ou changeant
- Massive scalabilité (millions/billions de records)
- Requêtes simples (lookup par clé)
- Disponibilité > Cohérence

**Exemples**: MongoDB, Redis, Cassandra, Neo4j

## En pratique

Les applications réelles utilisent les **deux** pour différents cas:
```
Application
├─ PostgreSQL (données métier)
├─ Redis (cache + sessions)
├─ MongoDB (logs + contenus flexibles)
└─ Elasticsearch (recherche full-text)
```
# Database Security Wiki

## Vue d'ensemble

La sécurité des bases de données est un pilier fondamental de la cybersécurité. Les bases de données stockent les données les plus sensibles d'une organisation:
- Identifiants et mots de passe hachés
- Données clients (noms, emails, adresses)
- Informations financières
- Dossiers médicaux
- Logs de sécurité

Une brèche de base de données peut exposer **millions de records** et coûter des millions d'euros en dégâts, amendes légales et perte de confiance client.

Ce module couvre les trois piliers de la sécurité des données:
- **Confidentialité**: Qui a accès aux données?
- **Intégrité**: Les données sont-elles correctes et non modifiées?
- **Disponibilité**: Les données sont-elles accessibles en cas de sinistre?

---

## Table des matières

1. [Backups & Disaster Recovery](#backups--disaster-recovery)
2. [Securing Access](#securing-access)
3. [Database Encryption](#database-encryption)
4. [Best Practices & Checklist](#best-practices--checklist)

---

# Backups & Disaster Recovery

## Pourquoi les backups sont critiques ⚠️

Chaque administrateur système fera face à la **perte de données** à cause de:
- Défaillances matérielles (disque dur qui crash)
- Attaques ransomware (données verrouillées, demande de rançon)
- Suppression accidentelle
- Corruption logicielle
- Désastres naturels (incendies, inondations)

**Sans stratégie de backup**, la récupération est impossible ou extrêmement coûteuse.

### Cas d'usage des backups

#### Point-in-Time Recovery (PITR)

Restaurer la base de données à un état exact avant un incident:
- Annuler une suppression accidentelle
- Récupérer après une corruption de données
- Revenir avant un déploiement échoué

#### Conformité réglementaire

Certains secteurs exigent la conservation long-terme des données:
- Finance: 7 ans minimum
- Santé: 10+ ans
- Gouvernement: Indéfini
- RGPD: Droit à l'oubli mais audit trails

#### Disaster Recovery

Reprendre les opérations après une catastrophe majeure:
- Ransomware attack → Restaurer à partir d'un backup off-site
- Incendie du datacenter → Basculer vers un backup autre région
- Hardware failure → Recréer l'infrastructure

---

## Types de backups

### Physical Backups

Copie brute des fichiers de la base de données (données, logs, configuration).

**Caractéristiques**:
- ✓ Rapide à effectuer et restaurer
- ✓ Efficace pour la récupération complète
- ✗ Non portable entre versions/architectures
- ✗ Requiert les fichiers PostgreSQL exacts

**Exemple**: pg_basebackup (PostgreSQL)

### Logical Backups

Export des données dans un format structuré (SQL dump, JSON, CSV).

**Caractéristiques**:
- ✓ Portable entre versions et architectures
- ✓ Peut restaurer des tables spécifiques
- ✗ Prend plus de temps à exécuter
- ✗ Plus lent à restaurer

**Exemple**: pg_dump (PostgreSQL)

---

## Méthodes de backup

### Full Backup (Complet)

Copie **ENTIÈRE** de la base de données (toutes les tables, indexes, records).

```bash
pg_dump -U postgres -F c -f full_backup.dump mydb
```

**Avantages**:
- Restauration simple et rapide
- Contient tout ce qui est nécessaire

**Désavantages**:
- Demande beaucoup d'espace disque
- Prend du temps sur grandes bases (heures/jours)

**Cas d'usage**: Sauvegardes hebdomadaires, archivage long-terme

---

### Incremental Backup (Incrémental)

Stocke **SEULEMENT les changements** depuis le dernier backup.

```
Day 1: Full backup (1 GB)
Day 2: Incremental: +100 MB (seulement les changements)
Day 3: Incremental: +150 MB (seulement les changements)
```

**Avantages**:
- Demande peu d'espace (seulement les changements)
- Rapide à créer

**Désavantages**:
- Restauration **lente**: doit réappliquer tous les backups incrémentaux séquentiellement
- Chaîne de dépendances (si un backup est corrompu, tous les suivants sont inutilisables)

**Cas d'usage**: Backups quotidiens de grandes bases

---

### Differential Backup (Différentiel)

Stocke **TOUS les changements depuis le dernier full backup**.

```
Day 1: Full backup (1 GB)
Day 2: Differential: +100 MB (tous les changements depuis Day 1)
Day 3: Differential: +150 MB (tous les changements depuis Day 1)
Day 4: Differential: +200 MB (tous les changements depuis Day 1)
```

**Avantages**:
- Restauration rapide: Full backup + dernier Differential
- Plus sûr que l'incrémental (moins de dépendances)
- Espace raisonnable

**Désavantages**:
- Grandit avec le temps
- Plus d'espace que l'incrémental

**Cas d'usage**: Équilibre idéal pour la plupart des cas

---

## Comparison des 3 méthodes

| Aspect | Full | Incremental | Differential |
|--------|------|-------------|--------------|
| **Espace** | ⭐⭐⭐⭐⭐ (max) | ⭐ (min) | ⭐⭐⭐ (mid) |
| **Vitesse backup** | ⭐ (lent) | ⭐⭐⭐⭐⭐ (rapide) | ⭐⭐⭐⭐⭐ (rapide) |
| **Vitesse restauration** | ⭐⭐⭐⭐⭐ (rapide) | ⭐ (lent) | ⭐⭐⭐⭐ (rapide) |
| **Complexité** | ⭐ (simple) | ⭐⭐⭐⭐⭐ (complexe) | ⭐⭐⭐ (moyen) |
| **Fiabilité** | ⭐⭐⭐⭐⭐ (indépendant) | ⭐⭐ (dépendances) | ⭐⭐⭐⭐ (dépendances min) |

---

## SQL vs NoSQL Backups

### SQL (PostgreSQL, MySQL)

Utilise les 3 méthodes classiques (Full, Incremental, Differential).

```bash
# Logical backup
pg_dump -U user -F c -f backup.dump database

# Physical backup
pg_basebackup -D /backup_directory -Ft -z -P -U user
```

### NoSQL (MongoDB, Cassandra)

Approches différentes car distribuées:
- **Snapshot-based**: Capture l'état à un moment donné
- **Replication**: Réplique sur plusieurs nœuds
- **Streaming backups**: Capture continue des changements

```javascript
// MongoDB backup
mongodump --uri "mongodb://..." --out backup_directory

// MongoDB restore
mongorestore --uri "mongodb://..." backup_directory
```

---

## Stratégie de backup optimale

### Identifier les données critiques

Toutes les données ne sont pas égales:
- **Critique**: Données métier (clients, commandes) → Backups fréquents
- **Important**: Logs de sécurité → Backups quotidiens
- **Non-critique**: Données temporaires → Backups hebdomadaires

### Backup Window (Fenêtre de sauvegarde)

Les backups consomment des ressources. Planifier pendant les heures creuses:

```
Peak hours (9h-18h): Transactions métier
Off-peak (22h-6h): Backups, maintenance
```

### RTO & RPO

- **RTO** (Recovery Time Objective): Combien de temps pour restaurer?
  - Full backup: 1 heure
  - Incremental: 6 heures (applique plusieurs backups)
  - Differential: 2 heures

- **RPO** (Recovery Point Objective): Quelle perte de données acceptable?
  - Backup horaire: Max 1 heure de perte
  - Backup quotidien: Max 1 jour de perte

**Décision**: Balancer RTO/RPO vs coût (espace, CPU)

---

## Best Practices: Backups

✓ **Automatiser** les backups (cron jobs, pgAgent, third-party tools)
✓ **Tester régulièrement** les restaurations (vérifie que ça marche réellement!)
✓ **Chiffrer** les backups en transit et au repos
✓ **Dupliquer** les backups (on-site + off-site)
✓ **Valider** l'intégrité des backups régulièrement
✓ **Stocker off-site** pour protection ransomware
✓ **Documenter** la procédure de restauration (RTO/RPO)

---

# Securing Access

## Authentification: Vérifier l'identité 🪪

L'authentification vérifie que vous êtes vraiment qui vous dites être.

### Password Authentication

```bash
psql -h 11.10.10.25 -p 5432 -U postgres_user -d mydb
Password for user postgres_user:
```

**Problème**: Les passwords peuvent être:
- Faibles (123456, password)
- Réutilisés (même password partout)
- Stockés de manière insécurisée (fichiers config, repos Git, emails)

### Méthodes de stockage password

| Méthode | Sécurité | Recommandation |
|---------|----------|---|
| **plaintext** | ⭐ (terrible!) | ❌ JAMAIS |
| **MD5** | ⭐⭐ (faible) | ❌ Obsolète |
| **SCRAM-SHA-256** | ⭐⭐⭐⭐⭐ | ✓ Standard |

### Certificate-Based Authentication

Authentifier avec un certificat digital au lieu d'un password.

**Avantages**:
- Pas de password à voler
- Impossible à phisher
- Idéal pour authentification machine-to-machine

**Désavantages**:
- Gestion des certificats complexe
- Expirations à gérer
- Révocation plus lente que password reset

```sql
-- Créer un utilisateur avec certificat
CREATE ROLE cert_user WITH LOGIN;
```

### External Authentication

Déléguer l'authentification à un système externe:

**LDAP** (Active Directory):
```
Utilisateur se connecte → Database demande à LDAP → LDAP valide
```

Cas d'usage: Grandes entreprises (AD déjà en place)

**Kerberos**:
```
SSO (Single Sign-On) centralisé
Une connexion = accès à tous les services
```

Cas d'usage: Environnements critiques

---

## User Management: Organiser les comptes 👤

Au lieu de donner accès admin à tout le monde, créer des utilisateurs avec permissions spécifiques.

### Exemple: E-commerce

```
Database: orders, customers, inventory

Rôles:
- Sales team: Read orders + customers
- Inventory manager: Manage inventory
- Finance: Read-only ALL
- Admin: Full access
```

### Créer des utilisateurs

```sql
-- Créer un utilisateur
CREATE ROLE alice WITH LOGIN PASSWORD 'securepassword';

-- Créer un groupe (sans login)
CREATE ROLE sales NOLOGIN;

-- Ajouter l'utilisateur au groupe
GRANT sales TO alice;

-- Lister les utilisateurs
\du

-- Voir les groupes d'un utilisateur
SELECT grantee, role_name
FROM information_schema.applicable_roles
WHERE grantee = 'alice';

-- Retirer du groupe
REVOKE sales FROM alice;

-- Supprimer l'utilisateur
DROP ROLE alice;
```

### Hiérarchie des permissions

```
Database permissions
    ↓
Schema permissions (public, private, etc.)
    ↓
Table permissions
    ↓
Column permissions (pour encryption)
```

---

## Authorization: Contrôler les permissions 🚦

Définir **qui** peut faire **quoi** sur **quelle table/colonne**.

### Principe du Least Privilege

Donner seulement les permissions nécessaires au travail.

```sql
-- Mauvais: Donner admin à tout le monde
GRANT ALL ON ALL TABLES IN SCHEMA public TO analyst;

-- Bon: Donner seulement SELECT
GRANT SELECT ON customers, orders TO analyst;
```

### Niveaux de permissions

#### Database-Level

```sql
GRANT CONNECT ON DATABASE mydb TO analyst;      -- Connexion
GRANT CREATE ON DATABASE mydb TO developer;     -- Créer schemas
GRANT TEMPORARY ON DATABASE mydb TO temp_user;  -- Tables temporaires
```

#### Schema-Level

```sql
GRANT USAGE ON SCHEMA public TO analyst;        -- Accéder aux objets
GRANT CREATE ON SCHEMA public TO developer;     -- Créer tables/fonctions
```

#### Table-Level

```sql
GRANT SELECT ON customers TO analyst;           -- Lire
GRANT INSERT ON orders TO sales;                -- Insérer
GRANT UPDATE ON inventory TO warehouse;         -- Modifier
GRANT DELETE ON logs TO admin;                  -- Supprimer
GRANT REFERENCES ON customers TO developer;     -- Foreign keys
```

### Créer un rôle read-only complet

```sql
-- 1. Créer le rôle
CREATE ROLE read_only NOLOGIN;

-- 2. Permissions base + schema
GRANT CONNECT ON DATABASE mydb TO read_only;
GRANT USAGE ON SCHEMA public TO read_only;

-- 3. Permissions tables existantes
GRANT SELECT ON ALL TABLES IN SCHEMA public TO read_only;

-- 4. Permissions tables futures
ALTER DEFAULT PRIVILEGES IN SCHEMA public
GRANT SELECT ON TABLES TO read_only;

-- 5. Assigner à un utilisateur
GRANT read_only TO alice;
```

### Vérifier les permissions

```sql
-- Voir toutes les permissions
\z

-- Voir la permission sur une table spécifique
\z customers
```

Résultat:
```
                        Access privileges
     Schema |   Name    | Type  | Access privileges
    --------+-----------+-------+--------------------------------------
     public | customers | table | postgres_user=arwdDxtm/postgres_user
            |           |       | read_only=r/postgres_user
```

Légende:
- `a` = INSERT
- `r` = SELECT (read)
- `w` = UPDATE (write)
- `d` = DELETE
- `m` = TRUNCATE

---

## Monitoring User Activity 🎥

Même avec une bonne authentication/authorization, il faut **monitorer** pour détecter:
- Accès non autorisés
- Violations de politique
- Activité suspecte
- Actions administratives

### Logging PostgreSQL

```sql
-- Voir les fichiers de log
SHOW config_file;
-- /var/lib/postgresql/data/postgresql.conf

-- Activer le logging détaillé
log_min_messages = 'LOG'           -- Tous les messages
log_statement = 'all'               -- Logguer chaque statement SQL
log_duration = on                   -- Durée d'exécution
log_connections = on                -- Connexions/déconnexions
log_disconnections = on
```

### Extension pgAudit

```sql
-- Activer pgAudit
CREATE EXTENSION pgaudit;

-- Logger tous les SELECTs
SET pgaudit.log = 'READ';

-- Logger modifications
SET pgaudit.log = 'WRITE';
```

### Outils de monitoring

- **pgBadger**: Analyse des logs avec dashboard visuel
- **Datadog**: Monitoring cloud
- **New Relic**: APM + Database monitoring
- **pgAdmin**: Interface graphique

---

# Database Encryption

## Pourquoi chiffrer? 🔐

Même si vous avez sécurisé l'accès, le chiffrement ajoute une couche finale de défense.

**Scénario**:
```
Attaquant qui:
- Vole le serveur physique (hard drive)
- Breache l'accès (injection SQL)
- Sabote les sauvegardes

Mais n'a PAS la clé → Données = inutilisables
```

---

## Data-at-Rest Encryption 💾

Protéger les données **stockées** sur disque.

### Transparent Data Encryption (TDE)

Chiffre **TOUS les fichiers** de la base de données automatiquement.

**How it works**:
```
Application → Database → Chiffrement TDE → Disque (données chiffrées)
Disque (données chiffrées) → Déchiffrement TDE → Database → Application
```

**Avantages**:
- ✓ Transparent (pas de changement app)
- ✓ Efficient (chiffre au niveau fichier)
- ✓ Inclut logs et backups

**Désavantages**:
- ✗ Pas de contrôle fin (tout ou rien)
- ✗ PostgreSQL ne supporte pas nativement

**Implémentation PostgreSQL**:
```bash
# Option 1: Chiffrement filesystem (LUKS Linux)
# Option 2: Cloud managed (AWS RDS, Azure Database)
# Option 3: Extensions tiers (Percona, PGEE)
```

---

### Column-Level Encryption

Chiffrer seulement les colonnes sensibles.

**Données sensibles**:
- Numéros de sécurité sociale
- Numéros de carte de crédit
- Informations médicales

**How it works**:

```sql
-- 1. Activer pgcrypto
CREATE EXTENSION pgcrypto;

-- 2. Créer table avec colonne BYTEA (binary data)
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    name TEXT NOT NULL,
    ssn BYTEA  -- Stocke données chiffrées
);

-- 3. Insérer données chiffrées
INSERT INTO users (name, ssn) VALUES 
('Alice', pgp_sym_encrypt('123-45-6789', 'SECRET_KEY'));

-- 4. Données chiffrées = inutilisables
SELECT * FROM users;
-- ssn = \xc30d040703027c63c338...

-- 5. Déchiffrer seulement si autorisé
SELECT 
    name,
    pgp_sym_decrypt(ssn, 'SECRET_KEY') AS ssn_clear
FROM users
WHERE id = 1;
-- ssn_clear = 123-45-6789
```

**Avantages**:
- ✓ Flexible (chiffre seulement le sensible)
- ✓ Moins de perf overhead que TDE
- ✓ Contrôle d'accès fin

**Désavantages**:
- ✗ Colonnes chiffrées pas indexables
- ✗ WHERE/ORDER BY lent sur colonnes chiffrées
- ✗ Requiert changements app

### Indexing Encrypted Data

Colonnes chiffrées = non-indexables. Solution: Hash!

```sql
-- Ajouter colonne hash
ALTER TABLE users ADD COLUMN ssn_hash TEXT;

-- Remplir hash
UPDATE users SET ssn_hash = 
    digest(pgp_sym_decrypt(ssn, 'SECRET_KEY'), 'sha256');

-- Créer index sur hash
CREATE INDEX idx_ssn_hash ON users (ssn_hash);

-- Chercher par hash
SELECT * FROM users 
WHERE ssn_hash = digest('123-45-6789', 'sha256');
```

---

### Key Management 🔑

**Règle d'or**: Plus la clé est sécurisée, plus les données sont sécurisées.

#### ❌ À ÉVITER

```python
# Mauvais: Clé en plaintext dans le code
SECRET_KEY = "my_secret_key"

# Mauvais: Clé dans .env (versionné)
SECRET_KEY=my_secret_key

# Mauvais: Clé stockée dans la base (attaquant a clé + données)
SELECT * FROM secrets WHERE key_id = 1;
```

#### ✓ À FAIRE

**Option 1**: Environment variables (développement)
```bash
export DB_ENCRYPTION_KEY="..."
# Accès via os.environ['DB_ENCRYPTION_KEY']
```

**Option 2**: Secrets manager (production)
```
AWS Secrets Manager
Azure Key Vault
Google Cloud Secret Manager
HashiCorp Vault
```

Architecture sécurisée:
```
Application → Demande clé à Secrets Manager
Secrets Manager → Valide permissions → Donne clé
Application → Chiffre/Déchiffre
```

**Option 3**: Key Rotation

Remplacer les vieilles clés régulièrement:
```
Mois 1: Générer clé K1
Mois 6: Générer clé K2, re-chiffrer données avec K1 → K2
Mois 12: Générer clé K3, re-chiffrer avec K2 → K3
```

Minimise l'exposition si une clé est compromise.

---

## Data-in-Transit Encryption 🚌

Protéger les données **en transmission** client ↔ serveur.

### Menace: Man-in-the-Middle (MITM)

```
Client → [ATTACKER] → Server
Attaquant:
- Voie les credentials
- Voie les requêtes
- Modifie les réponses
```

### Solution: SSL/TLS

Chiffre le canal de communication.

```bash
# Connection sécurisée
psql -h database.example.com -U user -d mydb \
    --ssl=require \
    --sslmode=verify-full
```

### Configuration PostgreSQL

```
# postgresql.conf
ssl = on
ssl_cert_file = '/etc/postgresql/server.crt'
ssl_key_file = '/etc/postgresql/server.key'
ssl_ca_file = '/etc/postgresql/rootCA.crt'

# pg_hba.conf
hostssl all all all scram-sha-256  # Force SSL
hostnossl all all all reject        # Refuse non-SSL
```

### Best Practices

✓ Toujours utiliser SSL/TLS pour les connexions
✓ TLS 1.2 minimum (1.3 recommandé)
✓ Vérifier les certificats (certificate pinning)
✓ Renouveler certificats avant expiration

---

## Application-Level Encryption

Chiffrer les données **avant** qu'elles arrivent à la base.

```python
# Chiffrer côté app
encrypted_ssn = encrypt(ssn, key)
query = "INSERT INTO users (ssn) VALUES (?)"
cursor.execute(query, (encrypted_ssn,))

# Base ne voit que du chiffré
# Déchiffrer côté app seulement
decrypted_ssn = decrypt(encrypted_ssn, key)
```

**Avantages**:
- ✓ Donnée jamais en plaintext dans la base
- ✓ Protège même contre admins DB

**Désavantages**:
- ✗ Pas de WHERE/ORDER BY sur colonnes chiffrées
- ✗ Requiert implémentation app
- ✗ Performance overhead

---

## Ce que le chiffrement NE protège PAS ❌

### SQL Injection

```sql
-- Même avec chiffrement:
SELECT * FROM users WHERE id = '; DROP TABLE users; --

-- Le chiffrement n'aide pas car la requête elle-même est le problème
```

### Accès autorisé

```
Attaquant avec credentials valides:
- Peut lire données déchiffrées comme utilisateur normal
- Chiffrement ne protège pas contre cet accès

Solution: Access controls (permissions) + audit logs
```

### Clé compromise

```
Si attaquant a la clé de chiffrement:
- Tout le chiffrement devient inutile
- TOUTES les données sont lisibles

Solution: Sécuriser KEY MANAGEMENT!
```

---

# Best Practices & Checklist

## Avant de déployer en production

### Authentication ✓

- [ ] Pas de mot de passe par défaut (postgres/postgres)
- [ ] Passwords forts (12+ caractères, spéciaux)
- [ ] MFA si possible (certificates, 2FA)
- [ ] Externe auth (LDAP/Kerberos) si applicable
- [ ] SSL/TLS obligatoire pour les connexions

### Authorization ✓

- [ ] Principe du least privilege appliqué
- [ ] Rôles créés par fonctions (sales, finance, admin)
- [ ] Pas de permissions granulaires par utilisateur
- [ ] Audit des permissions régulier
- [ ] Utilisateur app ≠ admin (user séparé pour l'app)

### Encryption ✓

- [ ] Données sensibles chiffrées (SSN, CC, auth)
- [ ] Clés stockées en Secrets Manager
- [ ] TLS obligatoire en transit
- [ ] Backups chiffrés
- [ ] Key rotation policy définie

### Backups ✓

- [ ] Stratégie définie (Full/Differential/Incremental)
- [ ] Automation via cron/pgAgent
- [ ] Backups testés régulièrement
- [ ] Off-site backups pour disaster recovery
- [ ] RTO/RPO documentés
- [ ] Encryption des backups

### Monitoring ✓

- [ ] Logging activé (connections, modifications)
- [ ] pgAudit ou équivalent pour audit trail
- [ ] Alertes sur accès anormaux
- [ ] Logs centralisés + retention long-term
- [ ] Régulier audit des logs

### Hardening ✓

- [ ] DB sur network privé (pas d'accès public)
- [ ] Firewall restrictif (IP whitelist)
- [ ] Patches appliqués régulièrement
- [ ] Audit de sécurité bimestriel
- [ ] Incident response plan

---

## Checklist Audit

### Questions à poser

**Accès**:
- Qui a admin access? (liste actuelle?)
- Quels users existent? (encore utilisés?)
- Quels accounts sont inactifs? (à supprimer?)

**Données sensibles**:
- Quelles données sont critiques?
- Comment sont protégées?
- Qui a accès?
- Logs de qui accède?

**Encryption**:
- Données sensibles chiffrées?
- TLS obligatoire?
- Où sont les clés?
- Qui peut accéder aux clés?

**Backups**:
- Quand le dernier backup?
- Backups testés?
- Sont-ils chiffrés?
- Off-site?

**Logs**:
- Logging activé?
- Où sont stockés les logs?
- Combien de temps conservés?
- Qui peut accéder?

---

## Outils PostgreSQL

| Outil | Fonction |
|-------|----------|
| `pg_dump` | Logical backups |
| `pg_basebackup` | Physical backups |
| `pgAudit` | Audit trail |
| `pgBadger` | Log analysis |
| `pgAdmin` | GUI management |
| `pgcrypto` | Column-level encryption |

---

## Ressources

- [PostgreSQL Security](https://www.postgresql.org/docs/current/sql-syntax.html)
- [OWASP Database Security](https://owasp.org/www-community/attacks/SQL_Injection)
- [CWE-89 SQL Injection](https://cwe.mitre.org/data/definitions/89.html)
- [Cloud Security: Secrets Management](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)

---

## Progression d'apprentissage

### Phase 1: Fondamentaux (2-3 jours)
1. Comprendre les 3 piliers (Confidentiality, Integrity, Availability)
2. Mettre en place une stratégie de backup
3. Créer utilisateurs avec least privilege

### Phase 2: Intermédiaire (1-2 semaines)
1. Implémenter column-level encryption
2. Configurer SSL/TLS
3. Activer pgAudit et analyser logs

### Phase 3: Avancé (1 mois)
1. Sécuriser key management
2. Audit de sécurité complet
3. Incident response plan

### Phase 4: Production (Continu)
1. Regular audits
2. Penetration testing
3. Security patches
4. Backup testing

---

**Status**: ✓ Wiki Database Security complète

Prêt à auditer et sécuriser tes bases de données! 🔐

