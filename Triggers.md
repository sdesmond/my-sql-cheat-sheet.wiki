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