* [Create a Trigger](#create-a-trigger)
* [Show Triggers](#show-triggers)
* [Delete a Trigger](#delete-a-trigger)


### Create a Trigger

Here's the basic outline:
```sql
DELIMITER $$ # Change the delimiter so we can use ';' in the trigger syntax

CREATE TRIGGER trigger_name
  trigger_time trigger_event ON table_name FOR EACH ROW
  BEGIN

  END;
$$

DELIMITER ; # Change the delimiter back to normal
```

Here's an example that runs before each insert and prevents inserting a person under age 10.  Assume we have a `users` database with `name` and `age` columns. 
```sql
DELIMITER $$

CREATE TRIGGER prevent_young_users
  BEFORE INSERT ON users FOR EACH ROW
  BEGIN
    IF NEW.age < 10
    THEN
      SIGNAL SQLSTATE '45000' # 45000 is the SQLSTATE code for a user-defined error.
        SET MESSAGE_TEXT = 'Age cannot be below 10';
    END IF;
  END;
$$

DELIMITER ;
```

Here's an example that runs after a delete.  This will copy users that get deleted to a separate table.  Assume the table from the previous example still exists.
```sql
DELIMITER $$

CREATE TRIGGER capture_unfollow
    AFTER DELETE ON users FOR EACH ROW
    BEGIN
        INSERT INTO old_users(name, age) 
        VALUES (OLD.name, OLD.age);
    END;
$$

DELIMITER ;
```

### Show Triggers
```sql
SHOW TRIGGERS;
```

### Delete a Trigger
```sql
DROP TRIGGER trigger_name;
```

### Word of Warning
Triggers are hard to debug.  They're not really visible and can be creating/deleting data when you wouldn't normally expect it.