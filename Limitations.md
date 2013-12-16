### The Compound Keys :

*  An Entity can't have a "compound key" (planned for the [0.3.x](https://github.com/besstiolle/orm-ms/issues/milestones))

### Functions with Criterias :

*  the functions find/delete/...ByExamples aren't not implemented yet (planned for the [0.3.x](https://github.com/besstiolle/orm-ms/issues/milestones))

### Lazy Mode

*  The lazy load system is not implemented yet (but it will be implemented... on day... maybe)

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

