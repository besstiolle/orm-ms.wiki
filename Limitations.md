### Orm is Required into other modules

*  Your module Foo need to add some code on the top of your file /modules/Foo/Foo.module.php to be sure that the Orm Framework will be load **BEFORE** your own module : 

```php
$config = cmsms()->GetConfig();
$Orm = $config['root_path'].'modules/Orm/Orm.module.php';
if( !is_readable( $Orm ) ) {
  echo '<h1><font color="red">ERROR: The Orm Framework could not be found [<a href="https://github.com/besstiolle/orm-ms/wiki">help</a>].</font></h1>';
  return;
}
require_once($Orm);
```

### choosing between ```extends CgExtensions``` or ```extends Orm``` ?

*  If your module inherit from CgExtensions you won't be able to use the Orm Framework since that PHP doesn't allow multiple inheritance. A solution is to modify the file ```/modules/Orm/Orm.module.php``` change the first lines ```class Orm extends CMSModule {``` to ```class Orm extends CgExtensions {```. Now your modules can inherit from Orm instead of CgExtensions and they can still using the CgExtensions functionalities. Obviously this modification will need to be done each time you upgrade the Orm module.

### Orm is not capable to make custom/complexe Mysql Queries

```php
Select max(field) from table;
Select min(field) from table;
Select Distinct field from table;
Select * from table t where exists (Select null from table2 t2 where t2.id != t1.id and ...)
...
```

For these cases we can propose you to execute directly your query with this code : [learn more](http://orm.furie.be/apidoc3.x/classes/OrmDb.html#method_execute)

```php
$adodbResult = OrmDb::execute($queryVeryComplex);
while ($row = $adodbResult->FetchRow()) {
 //Do something with $row
}
```

Note : you can also play with the function ```OrmCore::rowToEntity(new YourEntity(), $row);``` to get back your entity if it's possible