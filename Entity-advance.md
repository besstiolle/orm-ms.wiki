## UML Diagram

![uml diagram of OrmSkeleton entities](http://yuml.me/diagram/plain;/class/%5Bnote:%20generated%20:%202013-12-10%7Bbg:cornsilk%7D%5D,%5BBookSkeleton|book_id%20%20%28key%20auto-increment%29;title%20%28unique%29;description%20%28default=It%27s%20a%20great%20Book%29;uuid;%5D.png)

Additionally to the [basics Entity](Entity-the-basic), the module OrmSkeleton provide some Entities with more functionality.

### The Unique Key

The unique Key in the BookSkeleton Entity will forbid persisting 2 books with the same title in the database. Instead of that, an Exception will be throw by the framework.

The code : 

### The Default value

The default value will automatically assign a value if the Field is Null before saving it in the database. 

> You can't assign a default value if the Field is Nullable !

The code : 

### Mysql autoincrement

In CmsMadeSimple the sequence used to the auto-increment is made with a second table for backward compatibility with older database. For your entity you can change this functionality for using the inner functionality of Mysql : the field is auto-increment without any additional table.

The code : 