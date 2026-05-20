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

