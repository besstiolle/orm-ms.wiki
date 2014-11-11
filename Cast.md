Each Field of your Entity must be defined with a CAST value. Here some examples of valid values for each CAST type.

> For ADODB equivalent, you can take a look to the [documentation](http://phplens.com/lens/adodb/docs-datadict.htm)

### CAST::$STRING

ADODB : Is equivalent to the type **C**

Mysql : Is equivalent to the type **varchar** in Mysql.
 
Size : Must be defined. Must be set between 1 and 255

Nullable : can be nullable or required

### CAST::$BUFFER

ADODB : Is equivalent to the type **X**

Mysql : Is equivalent to the type **text** in Mysql. 

Size : Must be null, is naturally limited to 4 000 characters.

Nullable : can be nullable or required

### CAST::$INTEGER

ADODB : Is equivalent to the type **I** ( == I4), **I1**, **I2**, **I4** ( == I), **I8** depending the size

Mysql : Is equivalent to the type signed **TINYINT**, **SMALLINT**, **INT**, **BIGINT** depending the size. The MySqL Type **MEDIUMINT** is not implemented due to the ADODB limitation

Size : Must be defined

Nullable : can be nullable or required

CAST::$INTEGER can accept value between -9223372036854775807 and 9223372036854775807 in accordance with the [PHP limitations](http://php.net/manual/en/language.types.integer.php) and [Mysql limitations](http://dev.mysql.com/doc/refman/5.0/en/integer-types.html) on system 64bits. Note that in some case (32bits) the php limitation will force you to use number < 100 000 000 000 000 ([learn more](https://github.com/besstiolle/orm-ms/issues/92))

* value "" will produce an OrmIllegalArgumentException
* value "  " will produce an OrmIllegalArgumentException
* value NULL will produce an OrmIllegalArgumentException
* value "aaa9" will produce an OrmCastFormatException
* value "99.99" will produce an OrmCastFormatException
* value "0.0" will produce an OrmCastFormatException
* value < "-9223372036854775807" will produce an OrmCastFormatException
* value > "9223372036854775807" will produce an OrmCastFormatException

CAST::$INTEGER will be persisted in database under different Mysql types depending on the size's value.

 * Size 1-2 => TINYINT limited from -99 to 99
 * Size 3-4 => SMALLINT limited from -9999 to 9999
 * Size 5-9 => INT limited from -999 999 999 to 999 999 999
 * Size 10-19 => BIGINT (limited from -9223372036854775807 to 9223372036854775807 in accordance with the [PHP limitations](http://php.net/manual/en/language.types.integer.php) and [Mysql limitations](http://dev.mysql.com/doc/refman/5.0/en/integer-types.html)


### CAST::$NUMERIC
### CAST::$DOUBLE
### CAST::$DATE
### CAST::$TIME
### CAST::$TS
### CAST::$DATETIME
### CAST::$UUID
### CAST::$NONE