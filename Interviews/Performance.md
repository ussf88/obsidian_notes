# **1 - Database (SQL Server)**

## **1. Partitioning**

- Le partitionnement consiste à diviser une table en plusieurs structures de stockage indépendantes, tout en conservant une seule table logique.
    
- Il améliore les performances de lecture grâce à la **Partition Elimination** : SQL Server ignore les partitions non concernées par la requête.
    

### **Création d'une table partitionnée**

**1. Définir une fonction de partitionnement :** elle définit les frontières (_boundaries_) entre les partitions.

- N boundaries = N + 1 partitions.
    
- `RANGE LEFT / RIGHT` détermine à quelle partition appartient une valeur égale à une frontière.
    

```
CREATE PARTITION FUNCTION pf_TradeDate (DATE)
AS RANGE RIGHT FOR VALUES (
    '2026-09-01',
    '2026-10-01',
    '2026-11-01',
    '2026-12-01',
    '2027-01-01'
);
```

**2. Définir un partition scheme :** il associe les partitions aux filegroups.

```
CREATE PARTITION SCHEME ps_TradeDate
AS PARTITION pf_TradeDate
ALL TO ([PRIMARY]);
```

**3. Créer la table** en spécifiant le partition scheme et la colonne de partitionnement (une seule colonne dans SQL Server).

```
CREATE TABLE FactTrades (
    TradeId BIGINT NOT NULL,
    TradeDate DATE NOT NULL,
    InstrumentId INT NOT NULL,
    Amount DECIMAL(18, 2)
)
ON ps_TradeDate(TradeDate);
```

### **Gestion des partitions**

- **SPLIT RANGE :** ajouter une frontière et créer une partition supplémentaire.
    
- **MERGE RANGE :** supprimer une frontière et fusionner deux partitions adjacentes.
    
- **SWITCH :** transférer une table ou une partition entière vers une destination vide et compatible, sans copier les lignes.
    
- **Sliding Window :** automatiser la création des futures partitions et la suppression des anciennes via SQL Server Agent.
    
- **Archivage :** le partitionnement n'élimine pas le coût du transfert vers une base d'archives, mais évite les suppressions ligne par ligne grâce au `TRUNCATE` de la partition.
    

## **2. Indexing**

Sans index adapté, SQL Server peut être amené à parcourir l'intégralité de la table (_scan_).

Un index est une structure de données permettant au moteur d'accéder plus efficacement aux données recherchées.

### **Rowstore indexes**

Basés sur une structure en arbre B+.

- **Clustered index :** les feuilles de l'arbre contiennent les données réelles de la table. Un seul par table, car il définit l'organisation principale des données.
    
- **Nonclustered index :** structure séparée dont les feuilles contiennent les clés indexées et un _row locator_ permettant de retrouver la ligne correspondante. Plusieurs par table.
    
- **Index Seek :** accès ciblé à une valeur ou une plage de valeurs.
    
- **Index Scan :** parcours des données de l'index.
    
- **Composite index :** index composé de plusieurs colonnes. L'ordre des colonnes est important.
    

### **Columnstore indexes**

Stockent les données par colonne au sein de groupes de lignes plutôt que par ligne.

Particulièrement adaptés aux Data Warehouses :

- Agrégations sur de gros volumes (`SUM`, `AVG`, `GROUP BY`).
    
- Lecture uniquement des colonnes nécessaires.
    
- Compression des données et traitement par lots (_Batch Mode_).
    

**Attention :** un index rowstore ordonné peut être plus performant pour un `MAX` ou un `MIN`.

### **Avantages et inconvénients**

- Amélioration des performances de lecture.
    
- Coût supplémentaire en stockage.
    
- Surcoût lors des insertions, modifications et suppressions.
    

## **3. Partitioning + Indexing**

Les deux techniques sont complémentaires :

- **Partitioning :** réduit le volume de données à parcourir.
    
- **Rowstore :** permet de localiser efficacement des enregistrements.
    
- **Columnstore :** permet de traiter efficacement de gros volumes de données.
    

Un index est créé au niveau de la table. Lorsqu'il est aligné sur son partitionnement (_Aligned Index_), chaque partition possède sa propre structure d'index.

Les index alignés facilitent également le **Partition Switching**.

| Besoin                               | Solution                   |
| ------------------------------------ | -------------------------- |
| Rechercher une transaction précise   | Rowstore                   |
| Agréger des millions de transactions | Columnstore                |
| Consulter les données d'une période  | Partitioning               |
| Calculer le P&L d'un mois            | Partitioning + Columnstore |
| Archiver les anciennes données       | Partitioning + Truncate    |

# Tests
# agilité scurm po 
# fin collat
# tower of hanoi 
OOP with demonstartion and exmaples
design patterns
solid dry kiss
archtectures
rabitmq
idisposable
GC
finilizers
string interning and stirng pool
CI CD teamcity 
small desktop apps to collect health metrcis from vms in raina experience
dapper
DISADVANTGES OF SINGELTON AND OTHER STUFF
profilers , verify peroformance
Tests UT , and every test
Locks and lock ona specific value , thread safe strctutres
thread safety interlock
thread sleep vs task delay vs etc ...
conacellation tokens 




