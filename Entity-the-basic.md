## UML Diagram

This is the uml diagram of the module OrmSkeleton

![uml diagram of OrmSkeleton entities](http://yuml.me/diagram/class/%5Bnote:%20generated%20:%202013-12-05%7Bbg:cornsilk%7D%5D,%5BUserSkeleton|user_id%20%20%28key%20auto-increment%29;login;name;description;date_creation;hour_last_modification%5D,%5BCitySkeleton|city_id%20%28key%29;labelCity;country%5D,%5BCountrySkeleton|country_id%20%28key%29;labelCountry;cities%20%28transient%20field%29%5D,%5BCitySkeleton%5D%3C%3E1-cities%200..*%3E%5BCountrySkeleton%5D,%5BCountrySkeleton%5D1-country%200..*%5BCitySkeleton%5D)

As you can see, this module is made to help you to understand the basic notions of the Entity. In OrmSkeleton you have 3 entities.

### UserSkeleton

It's a single entity without any relation to another one.
*  We can delete it without any controls.
*  We can't access to another entity from this one.

This entity have also a primary key. It's a simple id, a number that will be auto-incremented. In CmsMadeSimple the sequence used to auto-increment is made with a second table for backward compatibility with older database. For the entity UserSkeleton i chooses to change this functionality for using the inner functionality of Mysql : the field is auto-increment without any additional table.

### CitySkeleton

Each city must have one and only one Country, we need to persist the id of this country to make the relation. 
*  We can delete any City without any controls.
*  We speak of "One to Many" relation and it needs a **Foreign Key** in the definition of the Entity.

This entity have also a primary key but in this case i choose to let the default functionality of CmsMadeSimple. To make the link i will add a **Foreign Key** inside the definition of the Entity. A **Foreign Key** is a real field into the database like all the others but the framework will be able to make a virtual connexion to the entity CountrySkeleton.

### CountrySkeleton

A CountrySkeleton may have zero or many Cities but instead of saving a second time this information, we will let the framework making the connection.
*  We can't delete the country it at least a city is still linked.
*  We speak of "Many to One" relation and it needs a **Associative Key** in the definition of the Entity.
*  An **Associative Key** is always a **Transient Field** eg: it's a virtual field witch won't be saved into the database.

This entity have also a primary key and like for the Entity CitySkeleton i choose to let the default functionality of CmsMadeSimple. To make the link i will add a **Associative Key** inside the definition of the Entity. This is the framework that will make all the works for me.