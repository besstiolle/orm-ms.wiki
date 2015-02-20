### The Cache system into ORM

You can change the behavior of the cache in the admin panel of ORM simply by switching the current value

![](http://img11.hostingpics.net/pics/840522tlchargement.png)

**The "None" Cache**

Will disable the cache system.

**The "Script" Cache**

Will active the cache for the current HTTP request

**The "99' Timed" Cache**

(Not yet implemented) Will active the cache for any HTTP requests for xx minutes

**The "no limit" Cache**

(Not yet implemented) Will active the cache for any HTTP requests with no limit of time

### The generator

With the module OrmExtension, you can add a new functionality : the capacity to selecting a table in you database and generating the Entity php file with every configuration "ready-to-go".

But you will still write the code for : 
* The Foreign Key (the link to other entity)
* The Mysql Autoincrement (if desired) [read more](https://github.com/besstiolle/orm-ms/wiki/Entity-advance#mysql-autoincrement)
* The default order [read more](https://github.com/besstiolle/orm-ms/wiki/Entity-advance#set-a-default-orderby-for-your-entity)


### The LazyMode

### The Checker