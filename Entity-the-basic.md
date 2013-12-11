### UML Diagram

This is the uml diagram of the module OrmSkeleton

![uml diagram of OrmSkeleton entities](http://yuml.me/diagram/class/%5Bnote:%20generated%20:%202013-12-06%7Bbg:cornsilk%7D%5D,%5BUserSkeleton|user_id%20%20%28key%20auto-increment%29;login;name;description;date_creation;hour_last_modification%5D,%5BCitySkeleton|city_id%20%28key%29;labelCity;country%5D,%5BCountrySkeleton|country_id%20%28key%29;labelCountry;cities%20%28transient%20field%29%5D,%5BCitySkeleton%5D%3C%3E1-cities%200..*%3E%5BCountrySkeleton%5D)

As you can see, this module is made to help you to understand the basic notions of the Entity. In OrmSkeleton you have 3 entities.

#### UserSkeleton

It's a single entity without any relation to another one.
*  We can delete it without any controls.
*  We can't access to another entity from this one.

This entity have also a primary key. It's a simple id, a number that will be auto-incremented. In CmsMadeSimple the sequence used to auto-increment is made with a second table for backward compatibility with older database. You have the possibility to [change this mechanism](Entity-advance#mysql-autoincrement). 

#### CitySkeleton

Each city must have one and only one Country, we need to persist the id of this country to make the relation. 
*  We can delete any City without any controls.
*  We speak of "One to Many" relation and it needs a **Foreign Key** in the definition of the Entity.

This entity have also a primary key but in this case i choose to let the default functionality of CmsMadeSimple. To make the link i will add a **Foreign Key** inside the definition of the Entity. A **Foreign Key** is a real field into the database like all the others but the framework will be able to make a virtual connexion to the entity CountrySkeleton.

#### CountrySkeleton

A CountrySkeleton may have zero or many Cities but instead of saving a second time this information, we will let the framework making the connection.
*  We can't delete the country it at least a city is still linked.
*  We speak of "Many to One" relation and it needs a **Associative Key** in the definition of the Entity.
*  An **Associative Key** is always a **transient field** eg: it's a virtual field witch won't be saved into the database.

This entity have also a primary key and like for the Entity CitySkeleton i choose to let the default functionality of CmsMadeSimple. To make the link i will add a **Associative Key** inside the definition of the Entity. This is the framework that will make all the works for me.

### The definition of an Entity

#### The base

Each Entity have the same templating. For example, this is the Entity **Bar** used in the module **Foo**.

##### The name of the php file : 

Each definition of Entity must be made into the file ./modules/**Foo**/lib/class.entity.**Bar**.php
Inside this file, you will be able to call it simply like ``` new Bar(); ```

##### The template :

```php
<?php

class Bar extends OrmEntity {
	public function __construct() {
		parent::__construct('Foo','Bar');
		
		$this->add(new OrmField('field_one'	
			[...]
		));

		$this->add(new OrmField('field_two'	
			[...]
		));

		// repeat for each field of your entity
	}	
}
?>
```
The constructor ``` parent::__construct('Foo','Bar'); ``` will let the framework knowing the existence of your Entity and the fact that it's an Entity of the module Foo.

> /!\ even if an entity is linked to a module, you can't define 2 entities with the same class name inside two different modules

##### The OrmField class :

The constructor `new OrmField('field_two' ...)` has a numerous parameters and you can have all the details on [its apidoc](http://orm.furie.be/apidoc/Orm/OrmField.html#__construct). The minimum required by this constructor is the first two parameters : the name of the field (both in php and mysql) and the type of data that the field will contain (both in php and mysql).

Some type will necessitate a third parameter : the max size of the data.

Examples with only 2 parameters : 
```php
new OrmField('myNumber',OrmCAST::INTEGER);
new OrmField('aLargeField',OrmCAST::BUFFER);
```
Examples with a third parameters : 
```php
new OrmField('myName',OrmCAST::TEXT,32);
```
The class OrmCAST has some other types for your modules. You can have all the supporting type into [its apidoc](http://orm.furie.be/apidoc/Orm/OrmCAST.html)

The OrmField constructor have 6 parameters :

*  parameter \#1 : the name of the field
*  parameter \#2 : the type with the class OrmCAST
*  parameter \#3 : (not always required) the size of the max value
*  parameter \#4 : (not required) set it to TRUE if the field can be null in database. By default is FALSE
*  parameter \#5 : (not required) the type of the [OrmKey](http://orm.furie.be/apidoc/Orm/OrmKEY.html) : OrmKEY::$PK, OrmKEY::$FK, OrmKEY::$AK for define a **Primary Key**, a **Foreign Key** and an **Associate Key**
*  parameter \#6 : (not always required) the name of the distant field. Required if the parameter \#5 is set to OrmKEY::$FK or OrmKEY::$AK.

#### Other parameters

There is also other parameters but we will see them in the next documentation of the Entities : 

### UserSkeleton

![uml diagram of OrmSkeleton entities](http://yuml.me/diagram/class/%5Bnote:%20generated%20:%202013-12-06%7Bbg:cornsilk%7D%5D,%5BUserSkeleton|user_id%20%20%28key%20auto-increment%29;login;name;description;date_creation;hour_last_modification%5D)

#### Explanation of the code

you can find the [last version of this entity](https://github.com/besstiolle/orm-ms/blob/master/src/OrmSkeleton/lib/class.entity.userSkeleton.php) on github.
```php
$this->add(
   [...]
);
```
this part of the code is a function of the [OrmEntity](http://orm.furie.be/apidoc/Orm/OrmEntity.html#add) Class. It's take a [OrmField](http://orm.furie.be/apidoc/Orm/OrmField.html) object in parameter and return nothing. You can call it in two ways : `$this->add( [new OrmField(...)]);` or `$myField = new OrmField(...); $this->add($myField);` It's obviously the same.

```php
$this->add(new OrmField('user_id'	
	, OrmCAST::$INTEGER 
	, null	        
	, null 		// is required ! 
	, OrmKEY::$PK	// is a primary key (auto-incremented)
));
```
The first field of my entity is its primary key and i give its the name of user_id. Like it's a OrmKEY::$PK, i don't need to add the parameter \#6.
```php
$this->add(new OrmField('login'		
	, OrmCAST::$STRING
	, 50	
));
```
The second field of my entity is a text, a varchar(50) into my database and as it's required i don't need to add more than the three first parameters 
```php
$this->add(new OrmField('name'		
	, OrmCAST::$STRING
	, 50	
));
```
Same explanation. 
```php		
$this->add(new OrmField('description'		
	, OrmCAST::$BUFFER
	, null
	, TRUE
));
```
This time i need a larger field for the description. I also define this field at TRUE so it won't be required.

```php	
$this->add(new OrmField('date_creation'
	, OrmCAST::$DATE
));
```
A single field that will persist and will return the data under the pattern : YYYY-MM-DD 00:00:00

```php	
$this->add(new OrmField('hour_last_modification'		
	, OrmCAST::$TIME
));
```
A single field that will persist and will return the data under the pattern : hh:mm:ss

### CitySkeleton

![uml diagram of CitySkeleton entity](http://yuml.me/diagram/class/%5Bnote:%20generated%20:%202013-12-06%7Bbg:cornsilk%7D%5D,%5BCitySkeleton|city_id%20%28key%29;labelCity;country%5D,%5BCountrySkeleton|country_id%20%28key%29;...%5D,%5BCitySkeleton%5D%3C%3E1-cities%200..*%3E%5BCountrySkeleton%5D)

#### Explanation of the code

you can find the [last version of this entity](https://github.com/besstiolle/orm-ms/blob/master/src/OrmSkeleton/lib/class.entity.citySkeleton.php) on github.

```php
$this->add(new OrmField('country'	
	, OrmCAST::$INTEGER 
	, null	
	, null 		// is required ! 
	, OrmKEY::$FK	// is a foreign key
	, "countrySkeleton.country_id"  // It's simply "nameOfTheOtherEntity.nameOfTheField 
));
```
This field is a Foreign Key. It will be persist into the database and will content the **country_id** value of a **countrySkeleton** Entity. That's why we can't delete any country without control.
Please note that `$myCity->get('country');` will return a integer and not a Entity Country.

### CitySkeleton

![uml diagram of CitySkeleton entity](http://yuml.me/diagram/class/%5Bnote:%20generated%20:%202013-12-06%7Bbg:cornsilk%7D%5D,%5BCitySkeleton|city_id%20%28key%29;...%5D,%5BCountrySkeleton|country_id%20%28key%29;labelCountry;cities%20%28transient%20field%29%5D,%5BCitySkeleton%5D%3C%3E1-cities%200..*%3E%5BCountrySkeleton%5D)

#### Explanation of the code

you can find the [last version of this entity](https://github.com/besstiolle/orm-ms/blob/master/src/OrmSkeleton/lib/class.entity.countrySkeleton.php) on github.

```php
$this->add(new OrmField('cities'	
	, OrmCAST::$NONE   // It won't be persist into the database
	, null	
	, TRUE 		// it's not required. A country can have zero city.
	, OrmKEY::$AK	// it's a associate key as soon it's a virtual link to a bunch of Cities
	, "citySkeleton.country" // It's simply "nameOfTheOtherEntity.nameOfMyFKCorrespondence
));
```

the field cities, as it's an Associative Key won't be persist into the database. It will content an array : all the ids of CitySkeleton that are still used the current Country.

```
public function initTable(){
	$country1 = new CountrySkeleton();
	$country1->set('labelCountry', 'France');
	$country1->save();
	
	[...]
}
```php

The function initTable() can be define in each Entity. It will be call just after you call the OrmCORE::createTable(), usually in the method.install.php file of your module. It's the best localisation to insert some Entity into your database. When you try to save a CountrySkeleton you don't need to populate it's country_id because this field is auto-incremental. you don't need to populate the field cities : it's a virtual field.
