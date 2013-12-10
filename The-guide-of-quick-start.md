## Step 0 : Install the Orm Framework

*  [Learn more](The-Guide-Of-Installation) about the installation of the Orm Framework

## Step 1 : Extends the Orm Framework

*  In the file `./modules/Foo/Foo.module.php` your module Foo usually will extend the CmsModule class like this

```php
class Foo extends CMSModule
```
You just have to change to extends the Orm framework.
```php
class Foo extends Orm
```
> Note : don't worry about the CMSModule functions, You will still be able to use them.

## Step 2 : Define your own Entities

*  Read more about the definitions of the [Basic Entities](Entity-the-basic) and the [Advances Entities](Entity-advance)

## Step 3 : Code baby, code...

*  You can using the CRUD methods to start your module. Create Read Update and Delete operations are very simple functions into the Orm Framework. [Read more](https://github.com/besstiolle/orm-ms/wiki/CRUD-the-basic)

*  For an advance use of the framework (count, criteria, ...) you can also take a look inside the [second part of the CRUD](CRUD-advanced) functions

*  Finally you can learn more about our inner functionalities : the [console of log ](log-management), [The caching system](Mechanism-Advanced) and all the rest.