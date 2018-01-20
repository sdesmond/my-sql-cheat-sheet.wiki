# [Create a Table](https://dev.mysql.com/doc/refman/5.7/en/create-table.html)

Simple Example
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

See more about [some common data types here](Data-Types).