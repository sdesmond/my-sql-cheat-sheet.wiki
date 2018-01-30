# Data Types
[Strings](#strings)

[Numbers](#numbers)

[Date/Time](#dates-and-times)

## Strings
[CHAR](https://dev.mysql.com/doc/refman/5.7/en/char.html)

The length of a CHAR column is fixed to the length that you declare when you create the table. The length can be any value from 0 to 255. When CHAR values are stored, they are right-padded with spaces to the specified length. When CHAR values are retrieved, trailing spaces are removed unless the PAD_CHAR_TO_FULL_LENGTH SQL mode is enabled.

Example
```sql
name CHAR(25)
```

[VARCHAR](https://dev.mysql.com/doc/refman/5.7/en/char.html)

Values in VARCHAR columns are variable-length strings. The length can be specified as a value from 0 to 65,535. The effective maximum length of a VARCHAR is subject to the maximum row size (65,535 bytes, which is shared among all columns) and the character set used.

In contrast to CHAR, VARCHAR values are stored as a 1-byte or 2-byte length prefix plus data. The length prefix indicates the number of bytes in the value. A column uses one length byte if values require no more than 255 bytes, two length bytes if values may require more than 255 bytes.

Example
```sql
name VARCHAR(25)
```

## Some Useful [String Functions](https://dev.mysql.com/doc/refman/5.7/en/string-functions.html)
This isn't everything, but here are a few common functions.

[CONCAT(str1, str1, ...](https://dev.mysql.com/doc/refman/5.7/en/string-functions.html#function_concat)
Returns the string that results from concatenating the arguments. May have one or more arguments. If all arguments are nonbinary strings, the result is a nonbinary string. If the arguments include any binary strings, the result is a binary string. A numeric argument is converted to its equivalent nonbinary string form. Returns `NULL` if any argument is `NULL`.

```sql
SELECT CONCAT('My', 'S', 'Q', 'L');
    ->'MySQL'
SELECT CONCAT('My', NULL, 'QL');
    -> NULL
SELECT CONCAT('Average is ', 14.3);
    -> 'Average is 14.3'
```

[CONCAT_WS(separator, str1, str2, ...](https://dev.mysql.com/doc/refman/5.7/en/string-functions.html#function_concat-ws)
stands for Concatenate With Separator and is a special form of CONCAT(). The first argument is the separator for the rest of the arguments. The separator is added between the strings to be concatenated. The separator can be a string, as can the rest of the arguments. If the separator is `NULL`, the result is `NULL`.

```sql
SELECT CONCAT_WS(' ', 'Look', 'at', 'this', 'string', '!');
    -> 'Look at this string !'
SELECT CONCAT_WS('CAT', 'con', 'enation');
    -> 'conCATenation'
```

[SUBSTRING(str, pos, len)](https://dev.mysql.com/doc/refman/5.7/en/string-functions.html#function_substring)
The forms without a len argument return a substring from string str starting at position pos. The forms with a len argument return a substring len characters long from string str, starting at position pos. The forms that use FROM are standard SQL syntax. It is also possible to use a negative value for pos. In this case, the beginning of the substring is pos characters from the end of the string, rather than the beginning. A negative value may be used for pos in any of the forms of this function.

For all forms of `SUBSTRING()`, the position of the first character in the string from which the substring is to be extracted is reckoned as 1.

```sql
SELECT SUBSTRING('Quadratically', 5);
    -> 'ratically'
SELECT SUBSTRING('foobarbar', 4);
    -> 'barbar'
SELECT SUBSTRING('Quadratically', 5, 6);
    -> 'ratica'
SELECT SUBSTRING('Sakila', -3);
    -> 'ila'
SELECT SUBSTRING('Sakila', -5, 3);
    -> 'aki'
SELECT SUBSTRING('Sakila', -4, 2);
    -> 'ki'
```

[REPLACE(str, from_str, to_str)](https://dev.mysql.com/doc/refman/5.7/en/string-functions.html#function_replace)
Returns the string str with all occurrences of the string from_str replaced by the string to_str. REPLACE() performs a case-sensitive match when searching for from_str.

```sql
SELECT REPLACE('The Commanders commanded common commands', 'com', 'de'); # notice this is case sensitive.
    -> 'The Commanders demanded demon demands' 
```

[CHAR_LENGTH(str)](https://dev.mysql.com/doc/refman/5.7/en/string-functions.html#function_char-length)
Returns the length of the string str, measured in characters.

```sql
SELECT CHAR_LENGTH('Hello there');
    -> 11
```

[The whole list is here.](https://dev.mysql.com/doc/refman/5.7/en/string-functions.html)

## Numbers
[DECIMAL](https://dev.mysql.com/doc/refman/5.7/en/precision-math-decimal-characteristics.html)
  The declaration syntax for a DECIMAL column is DECIMAL(M,D). The ranges of values for the arguments are as follows:
  * M is the maximum number of digits (the precision). It has a range of 1 to 65.
  * D is the number of digits to the right of the decimal point (the scale). It has a range of 0 to 30 and must be no larger than M.

The maximum value of 65 for M means that calculations on DECIMAL values are accurate up to 65 digits.

Example
```sql
salary DECIMAL(5, 2)
```
The above example would handle numbers from -999.99 - 999.99.

[INT](https://dev.mysql.com/doc/refman/5.7/en/integer-types.html)

Example
```sql
age INT
```

[DOUBLE](https://dev.mysql.com/doc/refman/5.7/en/floating-point-types.html) and [FLOAT](https://dev.mysql.com/doc/refman/5.7/en/floating-point-types.html)

Example
```sql
price DOUBLE
price FLOAT
```

## Dates and Times
[DATE](https://dev.mysql.com/doc/refman/5.7/en/datetime.html)

The DATE type is used for values with a date part but no time part. MySQL retrieves and displays DATE values in 'YYYY-MM-DD' format. The supported range is '1000-01-01' to '9999-12-31'.

Example
```sql
due_date DATE
```
[DATETIME](https://dev.mysql.com/doc/refman/5.7/en/datetime.html)

The DATETIME type is used for values that contain both date and time parts. MySQL retrieves and displays DATETIME values in 'YYYY-MM-DD HH:MM:SS' format. The supported range is '1000-01-01 00:00:00' to '9999-12-31 23:59:59'.

Example
```sql
create_date DATETIME
```

[TIMESTAMP](https://dev.mysql.com/doc/refman/5.7/en/datetime.html)

The TIMESTAMP data type is used for values that contain both date and time parts. TIMESTAMP has a range of '1970-01-01 00:00:01' UTC to '2038-01-19 03:14:07' UTC.

Example
```sql
last_modified TIMESTAMP
```

[TIME](https://dev.mysql.com/doc/refman/5.7/en/time.html)

MySQL retrieves and displays TIME values in 'HH:MM:SS' format (or 'HHH:MM:SS' format for large hours values). TIME values may range from '-838:59:59' to '838:59:59'. The hours part may be so large because the TIME type can be used not only to represent a time of day (which must be less than 24 hours), but also elapsed time or a time interval between two events (which may be much greater than 24 hours, or even negative).

Example
```sql
meeting_time TIME
```

[YEAR](https://dev.mysql.com/doc/refman/5.7/en/year.html)

MySQL displays YEAR values in YYYY format, with a range of 1901 to 2155, or 0000.

Example
```sql
member_since YEAR
```

