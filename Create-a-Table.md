# [Create a Table](https://dev.mysql.com/doc/refman/5.7/en/create-table.html)
* [Simple Example](#simple-example)
* [Primary Key](#primary-key)
* [Foreign Key](#foreign-key)
* [Cascading]()

### Simple example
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

### Primary Key

```sql
CREATE TABLE "table_name" (
  id INT NOT NULL AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(100),
  age INT
)
```
or
```sql
CREATE TABLE "table_name" (
  id INT NOT NULL AUTO_INCREMENT,
  name VARCHAR(100),
  age INT,
  PRIMARY KEY(id, name)
)
```
Composite primary key
```sql
CREATE TABLE "table_name" (
  id INT NOT NULL AUTO_INCREMENT,
  name VARCHAR(100),
  age INT,
  PRIMARY KEY(id, name)
)
```

### Foreign Key

```sql
CREATE TABLE department (
  id INT NOT NULL
)

CREATE TABLE employee (
  id INT NOT NULL, 
  dept_id INT NOT NULL, 
  FOREIGN KEY (dept_id) REFERENCES department(id)
)
```


See more about [some common data types here](Data-Types).