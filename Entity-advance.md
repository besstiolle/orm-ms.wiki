### UML Diagram

![uml diagram of OrmSkeleton entities](http://yuml.me/diagram/plain;/class/%5Bnote:%20generated%20:%202013-12-10%7Bbg:cornsilk%7D%5D,%5BBookSkeleton|book_id%20%20%28key%20auto-increment%29;title%20%28unique%29;description%20%28default=It%27s%20a%20great%20Book%29;uuid;%5D.png)

Additionally to the [basics Entity](Entity-the-basic), the module OrmSkeleton provide some Entities with more functionalities.

### The Index and the Unique Index 
The index in the BookSkeleton Entity on the Field UUID could accelerate the research (select * from table where UUID = 'xxx'). 

The code after adding all your fields : 

```php
$this->addIndexes('uuid');
```

The unique index in the BookSkeleton Entity will forbid persisting 2 books with the same title in the database. Instead of that, an Exception will be throw by the framework.

The code after adding all your fields : 

```php
$this->addIndexes('title', true);
```

### The Default value

The default value will automatically assign a value if the Field is Null before saving it in the database. 

> You can't assign a default value if the Field is Nullable !

The code after adding all your fields : 

```php
$this->garnishDefaultValue('description',"It's a great Book");
```

### Mysql autoincrement

In CmsMadeSimple the sequence used to the auto-increment is made with a second table for backward compatibility with older database. For your entity you can change this functionality for using the inner functionality of Mysql : the field is auto-increment without any additional table.

The code after adding all your fields : 

```php
$this->garnishAutoincrement();
```

### The UUID Field

The UUID Field is a shortcut to define a varchar(36) which need to match the pattern of an [UUID](http://en.wikipedia.org/wiki/Universally_unique_identifier)

The code : 

```php
$this->add(new OrmField('uuid'		
  , OrmCAST::$UUID
));
```

> An UUID Field can be nullable if you specified it

### Set a default OrderBy for your entity

You can add a default OrderBy that [can be still overloaded](CRUD-advanced#overload-the-default-orderby-of-an-entity) in your code. Simply add this code to your Entity declaration.

```php
$this->garnishDefaultOrderBy(new OrmOrderBy(array('field1'=>OrmOrderBy::$ASC,'field2'=>OrmOrderBy::$DESC)));
```

This code is also available.

```php
$this->addAsc('field1');
$this->addDesc('field2');
```

Each Find* function will now return the result ordered by the field1 ASC and field2 DESC
