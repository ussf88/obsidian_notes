| EmployeeId | Name  | DepartmentId | Salary | ManagerId |
| ---------: | ----- | -----------: | -----: | --------: |
|          1 | John  |           10 |   9000 |      NULL |
|          2 | Alice |           10 |   8000 |         1 |
|          3 | Bob   |           20 |   6000 |         1 |
|          4 | David |           20 |   8500 |         2 |
|          5 | Emma  |           30 |   5000 |         2 |
|          6 | James |           30 |   9000 |         1 |
|          7 | Sarah |         NULL |   7000 |         3 |

| DepartmentId | Name      |
| -----------: | --------- |
|           10 | IT        |
|           20 | Finance   |
|           30 | Risk      |
|           40 | Marketing |

|Question|Your answer|Correct|Result|
|---|---|---|---|
|Q1|D|C|❌|
|Q2|B|A|❌|
|Q3|B|B|✅|
|Q4|A|A|✅|
|Q5|A|C|❌|
|Q6|C|B|❌|
- Any comparison with `NULL` (`=`, `<>`, `!=`, `<`, `>`) evaluates to **`UNKNOWN`**, not `TRUE` or `FALSE`. `WHERE` only keeps rows where the predicate is **`TRUE`**, so **`NULL` rows are dropped**.
- in SQL Server (`ORDER BY col ASC`), `NULL` is placed **before** any non-null value (including negative numbers, `0`, `''`, and `1900-01-01`).
- In SQL Server, `ORDER BY col DESC` puts **`NULL`s last**—so they act as if they sit at the very end of the descending sort,
![[Pasted image 20261219172923.png]]
![[Pasted image 20261219173114.png]]
![[Pasted image 20261219180142.png]]

![[Pasted image 20261220090105.png]]

![[Pasted image 20261220093757.png]]
![[Pasted image 20261220093950.png]]
row_number , each row wihtin a group gets a  unique number , rank ,each rows in one group same number , next group same thing but nto nessacrly continous , cna have gaps, dense_rank same as rank ut cintinous