Here is [The Offical Documentation on SELECT.](https://dev.mysql.com/doc/refman/5.7/en/select.html)

Let's assume we have a `people` table with `name`, `age`, `birthday`, `favorite_color` columns.  

Here are some examples.

```sql
# Get everyone older than 12
SELECT * FROM people
WHERE age>12
```

