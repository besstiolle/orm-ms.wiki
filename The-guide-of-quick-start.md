## Install the Orm Framework

### Step 0 : Install the Orm Framework

*  The Orm framework is wrapped into a cmsmadesimple's module. You don't have to change anything. You can download it on [the forge page](http://dev.cmsmadesimple.org/project/files/1250)

*  You can also test the framework with the nightly builds. Download [the project on github](https://github.com/besstiolle/orm-ms/archive/master.zip) and copy/past the directory /src/Orm inside the directory ./modules of your CmsMadeSimple installation.

#### Install the OrmSkeleton (optional)

*  This project is the perfect kit-starter module to begin your own development. It's need the Orm Framework for working

*  This module is a simple CmsMadeSimple's module. You can download it on [the forge page](http://dev.cmsmadesimple.org/project/files/1250). As for the framework you can find the last developments into the [master.zip file ](https://github.com/besstiolle/orm-ms/archive/master.zip). Since the version 0.1.0 of OrmSkeleton you only need to upgrade your current version of OrmSkeleton to reset all its informations.

#### Install the OrmUT (optional)

*  This project will only contain some unit test. You don't need it for your own development.  It's need the Orm Framework for working

#### Install the OrmExtension (optional)

*  This project will contain some great functionalities like a retro-generator (will generate the entity from the selected table in the database. It's need the Orm Framework for working

### Step 1 : Extends the Orm Framework

* In the file `./modules/Foo/Foo.module.php` , just after the start of the file `<?php` add this code to force the loading of the Orm Classes. ([bug #25](https://github.com/besstiolle/orm-ms/issues/25))

```php
/* Force the loading of Orm Framework BEFORE this module */
$config = cmsms()->GetConfig();
$Orm = $config['root_path'].'/modules/Orm/Orm.module.php';
if( !is_readable( $Orm ) ) {
  echo '<h1><font color="red">ERROR: The Orm Framework could not be found [<a href="https://github.com/besstiolle/orm-ms/wiki">help</a>].</font></h1>';
  return;
}
require_once($Orm);
```
*  Always in the file `./modules/Foo/Foo.module.php`, your module Foo usually extends the CmsModule class like this

```php
class Foo extends CMSModule
```
You just have to change this to extends the Orm framework.
```php
class Foo extends Orm
```
> Note : don't worry about the CMSModule functions, You will still be able to use them.

### Step 2 **Version 0.3.x** : 

You can skip this part

### Step 2 **Version 0.2.2** : Add you own constructor
```php
	function __construct() {
		spl_autoload_register(array($this,'autoload_framework'));
		$this->scan();
	}
```

### Step 3 : Define your own Entities

*  Read more about the definitions of the [Basic Entities](Entity-the-basic) and the [Advances Entities](Entity-advance)

### Step 4 : Code baby, code...

*  You can using the CRUD methods to start your module. Create Read Update and Delete operations are very simple functions into the Orm Framework. [Read more](https://github.com/besstiolle/orm-ms/wiki/CRUD-the-basic)

*  For an advance use of the framework (count, criteria, ...) you can also take a look inside the [second part of the CRUD](CRUD-advanced) functions

*  Finally you can learn more about our inner functionalities : the [console of log ](log-management), [The caching system](Mechanism-Advanced) and all the rest.


## Upgrade the Orm Framework

Even if we hardly try to avoid problems between different versions, we need to accept to break compatibility between 2 majors versions.

Here some advice when you want to change versions.

### You had a 0.3.x version

You're up to date :)

### You had a 0.2.x version

* Remove the constructor in your own module.
* Uninstall OrmSkeleton and OrmUt if it's necessary.
* When using a function findBy*, the AK Field is not an array of number/ids anymore but an array of PHP Object : all the linked Entities
* When using a function findBy*, the AK Field is not a number/id anymore but a PHP Object : the linked Entity