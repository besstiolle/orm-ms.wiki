### Before starting your migration.

If you read these lines, you are currently trying to migrate your module with the Orm Framework (btw : thank you). If you are starting a NEW module with the Orm Framework, please take a look inside [this documentation](The-Guide-Of-Quick-Start) instead.

The Orm Framework is compatible with the default API of CmsMadeSimple. So you can't have to rewrite all the parts of your modules ! For example you can migrate your backend first, and your frontend in a second time. You can also migrate the management of one of your entities from SQL to Orm.

If you are stuck in the migration, you still revert your code to came back to pure SQL queries (we won't judge you if you prefer the horrible queries... It takes all kinds to make a world).

### Step 0 : Install the Orm Framework

*  The Orm framework is wrapped into a cmsmadesimple's module. You don't have to change anything. You can download it on [the forge page](http://dev.cmsmadesimple.org/project/files/1250)

*  You can also test the framework with the nightly builds. Download [the project on github](https://github.com/besstiolle/orm-ms/archive/master.zip) and copy/past the directory /src/Orm inside the directory ./modules of your CmsMadeSimple installation.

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

> Note : if your module already extends CgExtensions, here [you will find some tips](#it-doesnt-work-its-a-cmsmadesimple-limitation)

**Before the next step, test your module to be sure that the extends is okay.**

### Step 2 : Define your own Entities

*  Read more about the definitions of the [Basic Entities](Entity-the-basic) and the [Advances Entities](Entity-advance)

**Before the next step, test your module to be sure that your definitions are okay.**

### Step 3 : Code baby, code...

Now you can replace your Sql Queries for Orm Queries.

Example : 
```php
Select * from cms_modules_foo_bar where id = 23
``` 
can be easily replace by 
```php
OrmCore::findById(new Bar(), 23);
``` 
We won't write here all the possible replacements, there is too much possibility but you can take a look inside the documentation of our CRUD services for [beginners](CRUD-the-basic) and for an [advanced usage](CRUD-advanced).

If you are stuck you have two possibilities : 
 * [Ask us](How-Participate)
 * It may be too difficult to use it under an Orm layer ? Don't try to change it. No problem, the Orm Framework knows live with SQL queries at its sides.

### Step 4 : don't forget

Hey it's not done yet... have you thought about the **install/upgrade/uninstall** files ? take a look inside the [OrmSkeleton](http://dev.cmsmadesimple.org/project/files/1250) to understand how reduce their code to 4 little lines ;)

### Step 5 : no, just kidding... there no more step...

Maybe it could be a good idea to tell us how it was to use the framework :)