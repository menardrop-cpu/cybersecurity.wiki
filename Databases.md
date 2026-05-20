# Databases Wiki

## Vue d'ensemble

Ce module couvre les **bases de données relationnelles (SQL)** et **non-relationnelles (NoSQL)**, essentielles pour comprendre le stockage et la gestion des données en cybersécurité.

Les bases de données sont une **cible critique** pour les attaquants. Elles stockent:
- Identifiants et mots de passe hachés
- Données clients sensibles
- Logs de sécurité
- Secrets d'application

Maîtriser les databases est fondamental pour:
- Détecter les failles de sécurité (injection SQL, accès non autorisé)
- Auditer les configurations
- Implémenter des défenses robustes

---

## Contenu du module

### 📚 Documentation de référence

| Document | Contenu | Durée |
|----------|---------|-------|
| **databases-wiki.md** | Guide complet: types de bases, SQL/NoSQL, optimisation | 60 min |
| **sql-cheatsheet.md** | Référence rapide: syntaxe, CRUD, JOINs, agrégations | À garder à portée |
| **nosql-quickstart.md** | Présentation MongoDB, Redis, Cassandra, Neo4j | 30 min |

### 🏋️ Exercices pratiques

| Document | Objectif | Durée |
|----------|----------|-------|
| **sql-employee-exercise.md** | Maîtriser CRUD avec PostgreSQL | 30 min |
| **sql-optimization.md** | Utiliser EXPLAIN, indexes, denormalisation | 45 min |

---

## Concepts clés

### Types de bases de données

#### SQL (Relationnel)

**Structure**: Tables avec colonnes et lignes

**Quand l'utiliser**:
- Données structurées et stables
- Intégrité critique (finance, santé)
- Requêtes complexes (JOINs multiples)
- Transactions ACID importantes

**Exemples**: PostgreSQL, MySQL, Oracle

```sql
-- Exemple simple
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    email VARCHAR(255) UNIQUE NOT NULL,
    age INT DEFAULT 18
);

INSERT INTO users (email, age) VALUES ('alice@example.com', 25);
SELECT * FROM users WHERE age > 20;
```

#### NoSQL (Non-relationnel)

**4 types principaux**:

1. **Document (MongoDB)** - Stocke JSON
   ```javascript
   db.users.insertOne({ name: "Alice", age: 25, hobbies: ["coding"] })
   ```

2. **Clé-Valeur (Redis)** - Très rapide, en mémoire
   ```bash
   SET session:123 '{"user_id": 1}'
   GET session:123
   ```

3. **Column-Family (Cassandra)** - Distribué, massive scalabilité
   ```
   Optimisé pour billions de lignes
   Pas de single point of failure
   ```

4. **Graphe (Neo4j)** - Relations complexes
   ```cypher
   MATCH (alice:Person)-[:KNOWS]->(bob)
   RETURN alice, bob
   ```

**Quand l'utiliser**:
- Schéma flexible ou changeant
- Massive scalabilité (millions/billions de records)
- Haute disponibilité
- Données non-structurées

---

## SQL: Opérations fondamentales

### CRUD (Create, Read, Update, Delete)

#### CREATE TABLE

```sql
CREATE TABLE employees (
    id SERIAL PRIMARY KEY,           -- Auto-increment, unique
    name TEXT NOT NULL,              -- Obligatoire
    position VARCHAR(100),           -- Optionnel
    salary INT CHECK (salary > 0),   -- Validation
    hired_date DATE DEFAULT NOW()    -- Valeur par défaut
);
```

#### INSERT (Ajouter)

```sql
-- Une seule ligne
INSERT INTO employees (name, position, salary) 
VALUES ('Alice', 'Engineer', 75000);

-- Plusieurs lignes
INSERT INTO employees (name, position, salary) VALUES 
('Bob', 'Manager', 80000),
('Carol', 'Analyst', 65000);
```

#### SELECT (Lire)

```sql
-- Toutes les colonnes
SELECT * FROM employees;

-- Colonnes spécifiques
SELECT name, salary FROM employees;

-- Avec conditions (WHERE)
SELECT * FROM employees WHERE salary > 70000;

-- Avec tri (ORDER BY)
SELECT * FROM employees ORDER BY salary DESC;

-- Avec limite
SELECT * FROM employees LIMIT 10;
```

#### UPDATE (Modifier)

```sql
-- Augmenter le salaire d'Alice
UPDATE employees 
SET salary = 80000 
WHERE name = 'Alice';

-- Modifier plusieurs colonnes
UPDATE employees 
SET salary = 75000, position = 'Senior Engineer' 
WHERE id = 1;
```

#### DELETE (Supprimer)

```sql
-- Supprimer un employé
DELETE FROM employees WHERE name = 'Bob';

-- ⚠️ DANGER: Sans WHERE, supprime TOUT!
DELETE FROM employees;  -- DON'T!
```

---

## JOINs: Combiner les tables

Les JOINs permettent de requêter plusieurs tables liées.

### Setup

```sql
CREATE TABLE customers (
    id INT PRIMARY KEY,
    name VARCHAR(100)
);

CREATE TABLE orders (
    id INT PRIMARY KEY,
    customer_id INT,
    amount DECIMAL(10,2),
    FOREIGN KEY (customer_id) REFERENCES customers(id)
);
```

### Types de JOINs

#### INNER JOIN (Intersection)

```sql
-- Seulement les clients avec commandes
SELECT c.name, o.amount
FROM customers c
INNER JOIN orders o ON c.id = o.customer_id;
```

#### LEFT JOIN (Tous de gauche)

```sql
-- Tous les clients + leurs commandes (NULL si aucune)
SELECT c.name, COUNT(o.id) as order_count
FROM customers c
LEFT JOIN orders o ON c.id = o.customer_id
GROUP BY c.id;
```

#### RIGHT JOIN (Tous de droite)

```sql
-- Toutes les commandes + clients
SELECT c.name, o.amount
FROM customers c
RIGHT JOIN orders o ON c.id = o.customer_id;
```

#### FULL JOIN (Tous)

```sql
-- Union de left et right join
SELECT c.name, o.amount
FROM customers c
FULL OUTER JOIN orders o ON c.id = o.customer_id;
```

---

## Agrégations et GROUP BY

### Fonctions d'agrégation

```sql
-- COUNT: Compter
SELECT COUNT(*) FROM users;                    -- 1234
SELECT COUNT(DISTINCT country) FROM users;     -- 45 pays uniques

-- SUM: Somme
SELECT SUM(amount) FROM orders;                -- Total

-- AVG: Moyenne
SELECT AVG(salary) FROM employees;             -- Salaire moyen

-- MAX / MIN: Max/Min
SELECT MAX(salary), MIN(salary) FROM employees;

-- STRING_AGG: Concaténer
SELECT STRING_AGG(name, ', ') FROM users;     -- Alice, Bob, Carol
```

### GROUP BY

```sql
-- Clients par pays
SELECT country, COUNT(*) as customer_count
FROM customers
GROUP BY country
ORDER BY customer_count DESC;

-- Avec filtre (HAVING)
SELECT country, COUNT(*) as count
FROM customers
GROUP BY country
HAVING COUNT(*) > 100;  -- Seulement pays avec >100 clients
```

---

## Optimisation des requêtes

### EXPLAIN: Analyser une requête

```sql
-- Voir le plan d'exécution
EXPLAIN 
SELECT * FROM orders 
WHERE amount > 1000;

-- Résultat:
-- Seq Scan on orders  (cost=0.00..101.00 rows=20)
--   Filter: (amount > 1000)
```

**Problème identifié**: `Seq Scan` = scanne TOUTE la table (lent!)

### INDEX: Accélérer les recherches

```sql
-- Créer un index sur la colonne amount
CREATE INDEX idx_amount ON orders(amount);

-- Maintenant la même requête utilisera l'index
EXPLAIN 
SELECT * FROM orders 
WHERE amount > 1000;

-- Résultat amélioré:
-- Index Scan using idx_amount  (cost=0.28..72.62)
```

**Quand créer des index**:
- ✓ Colonnes avec WHERE fréquentes
- ✓ Primary keys et foreign keys
- ✓ Colonnes utilisées dans JOINs
- ✗ Colonnes qui changent souvent (INSERT/UPDATE ralenti)
- ✗ Colonnes rarement utilisées

---

## Normalisation vs Denormalisation

### Normalisation (SQL)

**Objectif**: Éliminer la redondance

**Mauvais** (données dupliquées):
```sql
-- Adresse du client répétée pour chaque commande
customer_name | customer_address | order_id | amount
Alice        | 123 Main St      | 1        | 100
Alice        | 123 Main St      | 2        | 50
```

**Bon** (normalisé):
```sql
-- Deux tables, pas de duplication
CREATE TABLE customers (
    id INT PRIMARY KEY,
    name VARCHAR(100),
    address VARCHAR(200)
);

CREATE TABLE orders (
    id INT PRIMARY KEY,
    customer_id INT,
    amount DECIMAL(10,2),
    FOREIGN KEY (customer_id) REFERENCES customers(id)
);
```

### Denormalisation (NoSQL)

**Objectif**: Optimiser pour la lecture

En NoSQL, la denormalisation est **bonne pratique** pour éviter les JOINs coûteux:

```javascript
// Document MongoDB denormalisé
{
    _id: 1,
    name: "Alice",
    address: "123 Main St",
    orders: [
        { id: 1, amount: 100, date: "2025-01-01" },
        { id: 2, amount: 50, date: "2025-01-02" }
    ]
}
```

---

## Sécurité des bases de données

### 1. Injection SQL

**Vulnérable**:
```python
query = f"SELECT * FROM users WHERE email = '{user_input}'"
# Si user_input = "' OR '1'='1"
# Exécute: SELECT * FROM users WHERE email = '' OR '1'='1'
# Retourne TOUS les users!
```

**Sécurisé** (Prepared statements):
```python
cursor.execute("SELECT * FROM users WHERE email = ?", (user_input,))
```

### 2. Authentification

```sql
-- Créer un utilisateur
CREATE USER analyst WITH PASSWORD 'strong_password';

-- Donner seulement les permissions nécessaires
GRANT SELECT ON customers TO analyst;
REVOKE UPDATE ON customers FROM analyst;
```

### 3. Chiffrement

- **Passwords**: Hasher avec bcrypt, scrypt ou Argon2 (JAMAIS plaintext!)
- **Données sensibles**: Chiffrer en repos (TDE)
- **En transit**: SSL/TLS

### 4. Logs et audit

```sql
-- Qui a modifié quoi?
SELECT * FROM audit_log 
WHERE table_name = 'users' 
AND action = 'UPDATE'
ORDER BY timestamp DESC;
```

---

## Comparaison rapide: SQL vs NoSQL

| Aspect | SQL | NoSQL |
|--------|-----|-------|
| **Structure** | Tables rigides | Flexible (docs, graphes) |
| **Schéma** | Prédéfini | Évolutif |
| **Transactions** | ACID fort | Eventual consistency |
| **Scaling** | Vertical | Horizontal |
| **JOINs** | Rapides | Coûteux/non supportés |
| **Cas d'usage** | Finance, CRM, e-commerce | Logs, cache, big data |
| **Apprentissage** | Progressif (SQL standard) | Par DBMS (query language propre) |

---

## En pratique: Erreurs courantes

### ❌ À ÉVITER

```sql
-- 1. UPDATE/DELETE sans WHERE
UPDATE users SET status = 'inactive';  -- Tous les users!
DELETE FROM users;                      -- Tous supprimés!

-- 2. SELECT * sur grandes tables
SELECT * FROM logs;  -- Millions de lignes

-- 3. Index sur toutes les colonnes
CREATE INDEX idx_all ON users(id, email, name, ...);

-- 4. Requêtes dans une boucle (N+1 problem)
for user in users:
    orders = db.query("SELECT * FROM orders WHERE user_id = " + user.id)

-- 5. Passwords en plaintext
INSERT INTO users VALUES ('alice', 'password123');  -- JAMAIS!
```

### ✓ À FAIRE

```sql
-- 1. Toujours vérifier avant de modifier
SELECT * FROM users WHERE status = 'active';  -- Vérifier
UPDATE users SET status = 'inactive' WHERE status = 'active';

-- 2. Spécifier les colonnes
SELECT id, name, email FROM users LIMIT 100;

-- 3. Index stratégique
CREATE INDEX idx_email ON users(email);  -- Fréquemment interrogé
CREATE INDEX idx_user_order ON orders(user_id);  -- Pour les JOINs

-- 4. Une seule requête avec JOIN
SELECT u.name, COUNT(o.id) 
FROM users u 
LEFT JOIN orders o ON u.id = o.user_id 
GROUP BY u.id;

-- 5. Hasher les passwords
INSERT INTO users VALUES ('alice', bcrypt_hash('password123'));
```

---

## Ressources et outils

### Outils PostgreSQL

```bash
# Lancer PostgreSQL (Docker)
docker run --name postgres -e POSTGRES_PASSWORD=password -d postgres
docker exec -it postgres psql -U postgres

# Commandes utiles
\l          # Lister les bases
\c dbname   # Se connecter à une base
\dt         # Lister les tables
\d tablename # Décrire une table
\q          # Quitter
```

### Outils d'analyse

- **pgAdmin**: Interface graphique PostgreSQL
- **DBeaver**: Client universel pour SQL/NoSQL
- **Adminer**: Web UI simple pour bases de données
- **EXPLAIN ANALYZE**: Analyser les requêtes lentes

### Documentation

- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [SQL Tutorial](https://www.w3schools.com/sql/)
- [OWASP SQL Injection](https://owasp.org/www-community/attacks/SQL_Injection)

---

## Structure recommandée pour ce module

```
02-Infrastructure-&-Systems/
├── Databases/
│   ├── databases-wiki.md          (← Vous êtes ici)
│   ├── SQL/
│   │   ├── sql-cheatsheet.md      (Référence rapide)
│   │   ├── sql-employee-exercise.md (Exercice pratique)
│   │   └── sql-optimization.md    (Indexes, EXPLAIN)
│   ├── NoSQL/
│   │   ├── mongodb-guide.md
│   │   ├── redis-guide.md
│   │   └── nosql-quickstart.md
│   └── README.md
```

---

## Progression d'apprentissage

### Phase 1: Fondamentaux (SQL)
1. Lire cette wiki (30 min)
2. Faire l'exercice employee (30 min)
3. Pratiquer avec sql-cheatsheet (20 min)

### Phase 2: Intermédiaire
1. Lire sql-optimization.md (30 min)
2. Pratiquer EXPLAIN sur ses propres requêtes
3. Créer des indexes et mesurer l'impact

### Phase 3: Avancé
1. Normalisation et denormalisation
2. Transactions et ACID
3. Window functions et requêtes complexes
4. Sécurité: injection SQL, authentification

### Phase 4: NoSQL (optionnel)
1. Comprendre MongoDB (documents)
2. Redis pour le caching
3. Cassandra pour la scalabilité

---

## Notes de sécurité

**Les bases de données sont des cibles critiques:**

- 🔴 **Injection SQL**: Utiliser toujours prepared statements
- 🔴 **Accès non autorisé**: Principle of least privilege
- 🔴 **Données en clair**: Chiffrer les données sensibles
- 🔴 **Pas de logs**: Auditer qui accède à quoi
- 🟡 **Performances**: Les requêtes lentes peuvent être un DoS

En audit, toujours vérifier:
- Qui a accès à la base de données?
- Comment les passwords sont-ils stockés?
- Les données sensibles sont-elles chiffrées?
- Y a-t-il des requêtes dangereuses?

---


