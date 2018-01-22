# [Create a Table](https://dev.mysql.com/doc/refman/5.7/en/create-table.html)

Simple example
```sql
CREATE TABLE "table_name" (
    name VARCHAR(100),
    age INT
);
```

Create only if it doesn't already exist
```sql
CREATE TABLE "table_name" IF NOT EXISTS (
    name VARCHAR(100),
    age INT
);
```

Create with primary key
```sql
CREATE TABLE "table_name" (
    id INT NOT NULL AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    age INT
)
```

or, with this alternate syntax, you can specify a composite primary key

```sql
CREATE TABLE "table_name" (
    id INT NOT NULL AUTO_INCREMENT,
    name VARCHAR(100),
    age INT,
    PRIMARY KEY(id, name)
)
```

See more about [some common data types here](Data-Types).