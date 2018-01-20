# Data Types:

## Strings
[CHAR](https://dev.mysql.com/doc/refman/5.7/en/char.html)

The length of a CHAR column is fixed to the length that you declare when you create the table. The length can be any value from 0 to 255. When CHAR values are stored, they are right-padded with spaces to the specified length. When CHAR values are retrieved, trailing spaces are removed unless the PAD_CHAR_TO_FULL_LENGTH SQL mode is enabled.

Example
```sql
CREATE TABLE "table_name" (
    name CHAR(25)
)
```

[VARCHAR](https://dev.mysql.com/doc/refman/5.7/en/char.html)

Values in VARCHAR columns are variable-length strings. The length can be specified as a value from 0 to 65,535. The effective maximum length of a VARCHAR is subject to the maximum row size (65,535 bytes, which is shared among all columns) and the character set used.

In contrast to CHAR, VARCHAR values are stored as a 1-byte or 2-byte length prefix plus data. The length prefix indicates the number of bytes in the value. A column uses one length byte if values require no more than 255 bytes, two length bytes if values may require more than 255 bytes.

Example
```sql
CREATE TABLE "table_name" (
    name VARCHAR(25)
)
```

## Numbers
[DECIMAL](https://dev.mysql.com/doc/refman/5.7/en/precision-math-decimal-characteristics.html)(5, 2)
  5 digits total, 2 digits after the decimal.

[INT](https://dev.mysql.com/doc/refman/5.7/en/integer-types.html)

[DOUBLE](https://dev.mysql.com/doc/refman/5.7/en/floating-point-types.html)

[FLOAT](https://dev.mysql.com/doc/refman/5.7/en/floating-point-types.html)

## Dates/Times
[DATE](https://dev.mysql.com/doc/refman/5.7/en/date-and-time-types.html)

[DATETIME](https://dev.mysql.com/doc/refman/5.7/en/date-and-time-types.html)

[TIMESTAMP](https://dev.mysql.com/doc/refman/5.7/en/date-and-time-types.html)

Unix Timestamp?

[TIME](https://dev.mysql.com/doc/refman/5.7/en/date-and-time-types.html)

[YEAR](https://dev.mysql.com/doc/refman/5.7/en/date-and-time-types.html)

