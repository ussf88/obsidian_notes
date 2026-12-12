## Basic SQL Commands

Commandes courantes utilisées en SQL :
sympathique
purteaux
SELECT, INSERT, UPDATE, DELETE, CREATE, ALTER, DROP, TRUNCATE, BEGIN, COMMIT, ROLLBACK, SAVEPOINT, GRANT, REVOKE.

---

## SQL Sub-Languages Categories

### 1. Data Definition Language (DDL) 🏗️

Les commandes DDL sont utilisées pour **définir ou modifier la structure** des objets de base de données (tables, index, schémas, etc.).  
Ces commandes sont **auto-committed**, c’est-à-dire que les changements sont permanents et ne peuvent pas être annulés via `ROLLBACK`.

|**Command**|**Purpose**|**Example**|
|---|---|---|
|**`CREATE`**|Créer de nouveaux objets dans la base de données.|`CREATE TABLE Employees (...)`|
|**`ALTER`**|Modifier la structure d’un objet existant (ex. ajouter ou supprimer une colonne).|`ALTER TABLE Employees ADD Salary INT`|
|**`DROP`**|Supprimer complètement un objet (et toutes ses données).|`DROP TABLE Employees`|
|**`TRUNCATE`**|Supprimer **tous les enregistrements** d’une table de façon efficace, tout en gardant la structure.|`TRUNCATE TABLE Employees`|

#### ❓ Pourquoi `TRUNCATE` est une DDL ?

Parce que `TRUNCATE` modifie les **métadonnées** de la table, et non les données ligne par ligne. C’est considéré comme DDL car :

1. **Réinitialise le compteur d’identity** (modifie les métadonnées internes de la table).
    
2. **Désalloue toutes les pages de données d’un coup** (et pas ligne par ligne comme `DELETE`).
    
3. **Est auto-committed** (ne peut pas être rollback dans beaucoup de SGBD, même si SQL Server l’autorise dans un bloc de transaction).
    

---

### 2. Data Manipulation Language (DML) ✍️

Les commandes DML sont utilisées pour **manipuler les données** (lignes) stockées dans les objets de base de données (tables).  
Ces commandes ne sont **pas auto-committed** et peuvent être annulées en utilisant des commandes TCL.

|**Command**|**Purpose**|**Example**|
|---|---|---|
|**`INSERT`**|Ajouter de nouvelles lignes/enregistrements dans une table.|`INSERT INTO Employees VALUES (...)`|
|**`UPDATE`**|Modifier des données existantes dans les lignes d’une table.|`UPDATE Employees SET Salary = 50000`|
|**`DELETE`**|Supprimer des lignes/enregistrements spécifiques d’une table.|`DELETE FROM Employees WHERE ID = 101`|

---

### 3. Data Query Language (DQL) 🔍

DQL est techniquement un sous-ensemble de DML, mais on le liste souvent séparément car sa fonction principale est strictement la **récupération de données**, pas la modification.

|**Command**|**Purpose**|**Example**|
|---|---|---|
|**`SELECT`**|Récupérer des données depuis la base.|`SELECT Name, Salary FROM Employees`|

---

### 4. Data Control Language (DCL) 🔒

Les commandes DCL gèrent les **droits, permissions et accès** des utilisateurs à la base et à ses objets.

|**Command**|**Purpose**|**Example**|
|---|---|---|
|**`GRANT`**|Donner à un utilisateur des privilèges spécifiques.|`GRANT SELECT ON Employees TO UserA`|
|**`REVOKE`**|Retirer des privilèges d’accès à un utilisateur.|`REVOKE INSERT ON Employees FROM UserA`|

---

### 5. Transaction Control Language (TCL) 🔄

Les commandes TCL sont utilisées pour **gérer les changements** effectués par les instructions DML, en assurant la cohérence et l’intégrité des données en les regroupant en unités logiques appelées transactions.

|**Command**|**Purpose**|**Example**|
|---|---|---|
|**`COMMIT`**|Rendre permanents tous les changements effectués durant la transaction courante.|`COMMIT`|
|**`ROLLBACK`**|Annuler tous les changements de la transaction courante et revenir au dernier `COMMIT`.|`ROLLBACK`|
|**`SAVEPOINT`**|Sauvegarder temporairement une transaction jusqu’à un point donné, permettant un rollback partiel.|`SAVEPOINT S1`|

---

# Joins

Un JOIN combine les lignes de deux tables sur la base d’une relation.

![Image de SQL joins Venn diagram](https://encrypted-tbn2.gstatic.com/licensed-image?q=tbn:ANd9GcRJQKTKzFeQB8OhJ7hS-zYZ9EAhEP0mfJOJExT5knsHpPY8S3LtxH_muyrR7qnwSJBau5HLEl8PaVqdtll_2abeKqOu6BdANz-W19LW0qQ_1HuzVto)

### ⭐ 2️⃣ INNER JOIN (le plus utilisé)

- **Ce qu’il retourne :** uniquement les **lignes correspondantes** dans les deux tables.
    

### LEFT JOIN (Très important)

- **Ce qu’il retourne :** toutes les lignes de la table de gauche + les lignes correspondantes de la table de droite.
    
- Retourne **NULL** quand il n’y a pas de correspondance côté droit.
    

### RIGHT JOIN

- Identique au LEFT JOIN, mais inversé.
    
- **Phrase d’entretien :** « RIGHT JOIN garde toutes les lignes de la table de droite et les lignes correspondantes de la table de gauche. »
    

### FULL OUTER JOIN

- **Ce qu’il retourne :** toutes les lignes des deux tables (matches + non-matches). Retourne NULL là où il manque des données d’un côté ou de l’autre.
    

### CROSS JOIN

- **Ce qu’il retourne :** **toutes les combinaisons** possibles de lignes entre les deux tables (produit cartésien).
    
- _Exemple :_ Si la table A a 10 lignes et la table B en a 4 → 40 lignes.
    

### SELF JOIN

- **Ce qu’il fait :** joint une table avec elle-même (utile pour des données hiérarchiques comme Employés / Managers).
    

---

## ⚠️ LEFT JOIN — `WHERE` vs `ON`

_Ce concept revient souvent en entretien._

**Scénario :** On veut tous les users, même ceux qui n’ont aucune order.

### ❌ Wrong (filters kill the LEFT JOIN)

SQL

```sql
SELECT * FROM Users u
LEFT JOIN Orders o ON u.Id = o.UserId
WHERE o.Status = 'PAID';
```

This turns your LEFT JOIN → **INNER JOIN** because rows where Order is `NULL` are removed by the `WHERE` clause.

### ✔ Correct

SQL

```sql
SELECT * FROM Users u
LEFT JOIN Orders o ON u.Id = o.UserId AND o.Status = 'PAID';
```


---

# Transactions & ACID Properties

Une transaction est une séquence d’une ou plusieurs instructions SQL exécutées comme un tout indivisible.

- Même un simple `UPDATE` ou `INSERT` sans `BEGIN TRANSACTION` explicite est traité par SQL Server comme une **transaction implicite**.
    
- Par défaut, si une autre session essaie de **lire** ces mêmes données (via un `SELECT`), elle va **attendre** que la transaction implicite se termine pour ne lire que des données commit.
    

## ACID Properties

### 1. Atomicity

Tout réussit ou tout est annulé (pas de mise à jour « à moitié »).

- **Exemple :** Transférer 100$ du Compte A vers le Compte B.
    
    1. `UPDATE Accounts SET Balance = Balance - 100 WHERE ID = 'A';`
        
    2. _(Crash système ici)_
        
    3. `UPDATE Accounts SET Balance = Balance + 100 WHERE ID = 'B';`
        
- **Résultat :** Au redémarrage, la base effectue un **ROLLBACK**. Le solde du Compte A est restauré.
    

### 2. Consistency

La base doit rester valide ; les contraintes ne sont jamais violées.

- **Exemple :** Insertion d’une order liée à un customer inexistant (`CustomerID 999`).
    
- **Résultat :** S’il existe une contrainte Foreign Key, la transaction **échoue et est rollback** immédiatement.
    

### 3. Isolation

Une transaction ne doit pas interférer avec une autre.

- **Scénario :**  
    Transaction 1 met à jour un salaire mais n’a pas encore fait de `COMMIT`.  
    Transaction 2 lance un rapport.
    
- **Sans isolation :** Transaction 2 pourrait lire des données non commit (**Dirty Read**).
    
- **Avec isolation :** SQL Server empêche Transaction 2 de lire tant que Transaction 1 n’a pas commit.
    

#### Le hint `NOLOCK`

Le hint `WITH (NOLOCK)` contourne les verrous par défaut (équivalent à `READ UNCOMMITTED`).

- **Effet :** Autorise la lecture de données non commit (Dirty Reads).
    
- **Quand l’utiliser :** Rapports non critiques sur de grosses tables pour éviter les blocages.
    
- **Quand NE PAS l’utiliser :** Systèmes financiers ou toute situation où la précision des données est critique.
    

### 4. Durability

Après un `COMMIT`, les données sont sauvegardées même en cas de crash du serveur.

- **Résultat :** Les changements sont écrits dans le **Transaction Log** avant que le commit ne soit confirmé. Au redémarrage, la base utilise ce log pour **REDO** les changements si nécessaire.
    

---

## Transaction Code & Error Handling

SQL

```sql
-- Start the transaction block
BEGIN TRANSACTION
BEGIN TRY -- @@TRANCOUNT increases by 1
   
    -- ... SQL Operations ...

    COMMIT TRANSACTION; -- @@TRANCOUNT decreases by 1
END TRY
BEGIN CATCH
    -- If any error occurred in the TRY block, ROLLBACK the transaction
    IF @@TRANCOUNT > 0
        ROLLBACK TRANSACTION;
END CATCH
```

### Savepoints

Savepoints act like checkpoints inside a transaction.

SQL

```sql
BEGIN TRANSACTION
BEGIN TRY
    INSERT INTO Users (UserName, Email)
    VALUES (@NewUserName, @NewUserEmail);
    SET @NewUserID = SCOPE_IDENTITY();

    SAVE TRANSACTION UserCreated; -- Checkpoint created

    INSERT INTO UserPhotos (UserID, PhotoURL)
    VALUES (@NewUserID, @PhotoURL);

    COMMIT TRANSACTION;
    SELECT 'Transaction Succeeded: User and Photo created.' AS Status;
END TRY
BEGIN CATCH
    IF XACT_STATE() = -1 -- -1 means the transaction is doomed (uncommitable)
    BEGIN
        IF @@TRANCOUNT > 0
            ROLLBACK TRANSACTION; -- Rollback everything
        SELECT 'Transaction FAILED (Severe Error): Everything rolled back.' AS Status;
    END
    ELSE IF XACT_STATE() = 1 -- 1 means the transaction is still active
    BEGIN
        ROLLBACK TRANSACTION UserCreated; -- Partial rollback
        COMMIT TRANSACTION;
        SELECT 'Transaction SUCCEEDED (Partial): User created, but Photo FAILED.' AS Status;
    END
    ELSE
    BEGIN
        SELECT 'Transaction failed due to unknown state.' AS Status;
    END
END CATCH
```

### Important System Variables

|**Function**|**What it Measures**|**Possible Return Values**|**Purpose**|
|---|---|---|---|
|**`@@TRANCOUNT`**|**Transaction Count :** nombre d’instructions `BEGIN TRANSACTION` actives.|Entier $\ge 0$.|Assure que tu appelles `COMMIT` ou `ROLLBACK` uniquement quand une transaction est logiquement ouverte.|
|**`XACT_STATE()`**|**Transaction Committability State :** état de committabilité.|**1** (Committable), **0** (None), **-1** (Doomed).|Essentiel pour savoir si la transaction est encore récupérable après une erreur.|

---

# Isolation Levels

Les niveaux d’isolation contrôlent **comment les transactions interagissent** lorsqu’elles s’exécutent en parallèle.

|**Isolation Level**|**Dirty Read Protection**|**Non-Repeatable Read Protection**|**Phantom Read Protection**|**Performance**|**Interview Sentence**|
|---|---|---|---|---|---|
|**1. READ UNCOMMITTED**|**No**|No|No|Highest|_« Allows dirty reads; no locks. Fastest but unsafe. »_|
|**2. READ COMMITTED**|**Yes**|No|No|High (Default)|_« Prevents dirty reads using shared locks; default in SQL Server. »_|
|**3. REPEATABLE READ**|Yes|**Yes**|No|Moderate|_« Prevents non-repeatable reads by locking read rows. »_|
|**4. SNAPSHOT**|Yes|**Yes**|**Yes**|High|_« Uses row-versioning so readers don’t block writers; prevents all read anomalies. »_|
|**5. SERIALIZABLE**|Yes|Yes|**Yes**|Lowest|_« Most restrictive; prevents all anomalies with range locks. »_|

---

# Indexing

Un index accélère les recherches en créant une structure triée que SQL Server peut parcourir efficacement au lieu de scanner toute la table.

### Performance Impact

- **Les index AIDENT :** `WHERE`, `JOIN`, `ORDER BY`, `GROUP BY`, recherches de plage (`>=`, `BETWEEN`).
    
- **Les index RALENTISSENT :** `INSERT`, `UPDATE`, `DELETE` (car l’index doit être mis à jour).
    

### SQL Server Index Recap

| **Concept**             | **Definition**                                                                              | **SQL Keyword**             | **Trade-offs**                                                                        |
| ----------------------- | ------------------------------------------------------------------------------------------- | --------------------------- | ------------------------------------------------------------------------------------- |
| **Clustered Index**     | Détermine l’**ordre physique** des données sur le disque. Le niveau leaf **est** la donnée. | `CREATE CLUSTERED INDEX`    | Un seul par table. Les insert/update peuvent être plus lents à cause des page splits. |
| **Non-Clustered Index** | Structure séparée. Le niveau leaf contient un **pointeur** vers la donnée.                  | `CREATE NONCLUSTERED INDEX` | Les recherches nécessitent souvent un « Key Lookup » (double lecture).                |
| **Covering Index**      | Index non-clustered qui inclut **toutes** les colonnes nécessaires à une requête.           | Clause `INCLUDE`            | Augmente la taille de stockage et le temps de mise à jour.                            |
| **Unique Index**        | Assure l’**intégrité des données** (pas de doublons).                                       | `UNIQUE`                    | Nécessite une vérification à chaque insert/update.                                    |
| **Full-Text Index**     | Pour des recherches **linguistiques/pattern** complexes dans du texte.                      | `CREATE FULLTEXT INDEX`     | Pas adapté aux recherches classiques.                                                 |
| **Hash Index**          | Pour les recherches d’égalité **ultra rapides**.                                            | (Memory-optimized only)     | Ne peut pas être utilisé pour les plages ou le tri.                                   |
|                         |                                                                                             |                             |                                                                                       |

SQL


```sql
-- Example: Covering Index
CREATE NONCLUSTERED INDEX IX_Cover_Orders
ON Orders (CustomerID)
INCLUDE (OrderDate, TotalAmount);
```


---

# Constraints

|**Constraint**|**Purpose**|**Rules**|**Index Created (Default)**|
|---|---|---|---|
|**PRIMARY KEY** (PK)|Identifie de façon unique chaque enregistrement.|**Unique** + **Not Null**.|**Unique Clustered Index**|
|**FOREIGN KEY** (FK)|Fait respecter l’intégrité référentielle.|Lie une colonne enfant à la PK parente.|Aucun (mais recommandé)|
|**UNIQUE** (UQ)|Assure des valeurs distinctes.|Autorise un seul `NULL`.|**Unique Non-Clustered Index**|
|**NOT NULL**|Empêche les valeurs vides.|La colonne ne peut pas être `NULL`.|Aucun|
|**CHECK** (CK)|Impose des conditions.|Ex. `Salary >= 0`.|Aucun|
|**DEFAULT**|Fournit une valeur par défaut.|Appliqué à l’`INSERT` si la valeur est omise.|Aucun|

---

# Execution Plans

Un execution plan montre comment SQL Server lit les tables, fait les joins et applique les filtres. Il se lit **de droite à gauche** (droite = premières opérations, gauche = résultat final).

### Key Operators

1. **Index Seek :** SQL Server va directement aux lignes nécessaires (Good).
    
2. **Index Scan :** SQL Server lit tout l’index (plus lent). ??
    
3. **Table Scan :** SQL Server lit **toutes** les lignes (très lent sur de grosses tables).
    
    - _Causes :_ pas d’index, fonction appliquée sur la colonne, faible sélectivité.
        
4. **Key Lookup :** Utilise un index non-clustered mais doit aller chercher les colonnes manquantes dans le clustered index.
    

---

# Order of Execution

SQL **n’exécute pas** une requête dans l’ordre où tu l’écris.

|**Logical Order**|**Clause**|
|---|---|
|1|`FROM` (Construction du dataset)|
|2|`ON`|
|3|`JOIN`|
|4|`WHERE` (Filtre)|
|5|`GROUP BY`|
|6|`HAVING`|
|7|`SELECT`|
|8|`DISTINCT`|
|9|`ORDER BY`|
|10|`LIMIT` / `OFFSET`|

---

# SQL Server-Specific Features

- **Identity columns vs Sequences :** valeurs auto-incrémentées.
    
- **Temp Tables vs Table Variables :** les temp tables existent dans `tempdb` ; utiles pour la session.
    
- **CTEs :** jeux de résultats temporaires valables uniquement pour le `SELECT` suivant.
    

### Window Functions

Permettent de faire un calcul **sur un ensemble de lignes** liées à la ligne courante, sans faire de grouping.

**La clause `OVER` :**

1. **Définit la fenêtre :** précise sur quelles lignes opérer.
    
2. **Pas de grouping :** renvoie les agrégats en même temps que les lignes individuelles.
    

**Composants :**

- `PARTITION BY` : divise les lignes en groupes.
    
- `ORDER BY` : définit l’ordre dans la partition (obligatoire pour le Ranking).
    
- `ROWS`/`RANGE` : définit le « frame ».
    

#### Ranking Functions

| **Feature**      | **ROW_NUMBER()**                       | **RANK()**                                               | **DENSE_RANK()**                      |
| ---------------- | -------------------------------------- | -------------------------------------------------------- | ------------------------------------- |
| **Tie Handling** | **Ignore l'égalité.**                  | **Reconnaît l'eagalitté'.**                              | **Reconnaît les ex aequo.**           |
| **Sequence**     | Toujours séquentielle (1, 2, 3, 4...). | Saute un rang après un ex aequo (1, 2, **2**, **4**...). | Pas de trous (1, 2, **2**, **3**...). |
| **Use Case**     | Pagination / ID unique.                | Classement / position.                                   | Comptage de groupes distincts.        |

- **Détection des ex aequo :** basée sur les colonnes de `ORDER BY`.
    
- **`NTILE(N)` :** divise le résultat en `N` groupes d’à peu près la même taille.
    

---

# Stored Procedures vs Functions

### Stored Procedure

Code SQL sauvegardé dans la base, exécuté via `EXEC`.

- **Retour de valeurs :** peut utiliser `RETURN` pour des status codes ou des paramètres `OUTPUT` pour renvoyer des données.
    

SQL

```sql
-- Returning Values with RETURN 
CREATE PROCEDURE CheckStock (@ProductId INT) AS  BEGIN      IF EXISTS (SELECT 1 FROM Stock WHERE ProductId = @ProductId)           RETURN 1;      RETURN 0; END
```


### 🚀 Comparison (Very Important)

|**Feature**|**Stored Procedure**|**Function**|
|---|---|---|
|**Returns**|Rien, un scalaire ou plusieurs lignes|Doit toujours retourner une valeur (scalaire ou table)|
|**Side effects**|Peut modifier les données (DML autorisé)|❌ Ne peut pas modifier les données|
|**Transactions**|Autorisé|❌ Non autorisé|
|**Usage**|S’exécute avec `EXEC`|S’utilise dans un `SELECT` / `FROM`|
|**Error handling**|`TRY/CATCH` autorisé|Pas de `TRY/CATCH` dans l’ancien T-SQL|

---

# Performance Optimization

_Comment te démarquer en entretien._

### ✔ Diagnostics

- Lire les execution plans (Seek vs Scan).
    
- Identifier les **bottlenecks** : missing indexes, implicit conversions, problèmes de cardinalité.
    

### ✔ Anti-Patterns to Avoid

- Stocker des strings JSON au lieu de données normalisées.
    
- Utiliser `TEXT`/`NTEXT` (dépréciés).
    
- Utiliser des cursors sans nécessité.
    
- Faire des calculs dans les conditions de `JOIN`.
    
- Mettre des `SELECT *` en prod.
    

### ✔ Real-World Scenarios

- **Requête lente :** vérifier le execution plan, les missing indexes, ou un récent volume de données plus important.
    
- **Deadlocks :** vérifier l’ordre des transactions et les niveaux d’isolation.
    
- **Locking :** envisager `READ COMMITTED SNAPSHOT` ou `NOLOCK` (avec prudence).

### Control-of-flow

- `BEGIN ... END` – group statements
    
- `IF ... ELSE` – conditional logic
    
- `WHILE` – loops
    
- `BREAK`, `CONTINUE` – control loops
    
- `RETURN` – exit from procedure/function
    
- `TRY ... CATCH` – error handling
    

### 🔹 Variables & values

- `DECLARE` – declare variables
    
- `SET` / `SELECT` – assign values to variables
    
- `PRINT` – debug output
    

### 🔹 Error handling

- `THROW` (modern)
    
- `RAISERROR` (older, still used a lot)
    

### 🔹 Query / structure helpers

- `WITH` – CTE (Common Table Expression)
    
- `OVER`, `PARTITION BY`, `ORDER BY` (for window functions)
    
- `ROW_NUMBER`, `RANK`, `DENSE_RANK`, `NTILE`, `LAG`, `LEAD`
    
- `EXISTS`, `IN`, `BETWEEN`, `LIKE`
    
- `UNION`, `UNION ALL`
    
- `CROSS APPLY`, `OUTER APPLY` (SQL Server specific and very powerful)
    
- `MERGE` (upsert, but be careful: many people avoid it in prod because of bugs)