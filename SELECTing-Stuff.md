Here is [The Offical Documentation on SELECT.](https://dev.mysql.com/doc/refman/5.7/en/select.html)

Let's assume we have a `people` table with `name`, `age`, `birthday`, `favorite_color` columns.  

Here are some examples.

## General SELECT

### Select Everything
```sql
SELECT * FROM people;
```

### Select certain columns
```sql
SELECT name, age FROM people;
```

## WHERE

### Select based on a column
```sql
# Get everyone older than 12
SELECT * FROM people
WHERE age > 12;
```

### AND
```sql
# Get everyone older than 12 and less than 18
SELECT * FROM people
WHERE age > 12 AND age < 18;
```

### OR
```sql 
# Get everyone older than 12 and less than 18
SELECT * FROM people
WHERE favorite_color = 'Orange' OR favorite_color = 'Blue';
```