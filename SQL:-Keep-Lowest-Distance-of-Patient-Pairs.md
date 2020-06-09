```SQL
SELECT * 
FROM 
  MAV_H87_matrix806cfonly as a
INNER JOIN
  (SELECT comparison, min(Dist) as id
   FROM MAV_H87_matrix806cfonly
   GROUP BY comparison) as b
ON
  a.comparison = b.comparison
  AND a.Dist = b.id

```

```sql
SELECT *
FROM MAV_H87_matrix806cfonly
```