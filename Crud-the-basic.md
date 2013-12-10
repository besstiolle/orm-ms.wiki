## Create

To initiate a new Entity you simply need to call it

```php
$bar = new Bar();
```

the object **$bar** will automatically let you set its own values defined in the file `./modules/Foo/lib/class.entity.bar.php` ([learn more](Entity-the-basic))

example : 

```php
$bar->set('myField', 'myValue');
```

> /!\ If you try to set a value to a non-existent field, an Exception will be thrown

To save the Bar Object into the database you simply need to call the save() function.

```php
$bar->save();
```

> Note : You can also use this code : 

```php
CORE::insert(new Bar(),$bar);
```

##Research

Here you will find some advice to retrieve your persisted data

```php
Core::findAll(new Bar());
```

Will return all the Bar entity persisted in the database into a single array.

```php
Core::findById(new Bar(),23);
Core::findByIds(new Bar(), array(23,24,25));
```

Will return the Bar(s) with the id(s) in parameter. It may return null or a empty array if there is no Bar with the id(s) in your database

## Update

Basically the function is exactly the same than creation

```php
$bar = Core::findById(new Bar(),23);
if($bar != null) {
  $bar->set('myField', 'myNewValue');
  $bar->save();
}
```

> Note : You can also use this code : 

```php
CORE::update(new Bar(),$bar);
```

Delete


And Also 