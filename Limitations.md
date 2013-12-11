### It doesn't work yet, but it will work on the next versions :

*  We don't manage the "indexing" system of Mysql (but we will into the [0.2.x](https://github.com/besstiolle/orm-ms/issues/milestones))
*  An Entity can't have a "compound key" (but we will into the [0.2.x](https://github.com/besstiolle/orm-ms/issues/milestones))

### It will work soon :

*  the functions find/delete/...ByExamples aren't not implemented yet (but they will be soon implemented)

### We currently have no idea... maybe, maybe not...

*  The lazy load system is not  implemented yet (but it will be implemented... on day)

### It doesn't work, it's a CmsMadeSimple limitation...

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

