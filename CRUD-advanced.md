### Overload the default OrderBy of an Entity

When you want changing [the default OrderBy](Entity-advance#set-a-default-orderby-for-your-entity) of an Entity, you can pass a second parameter to the find* function

```php
$all = OrmCore::findAll(new BookSkeleton(),  
	new OrmOrderBy(array('description' => OrmOrderBy::$ASC, 'title' => OrmOrderBy::$DESC)));
```

this parameter can be combined with the Limit parameter.

### Set a limit to a Find* Query.

If you want to limit the number of occurrence the functions find* will return, you can pass a third parameter.


```php
$all = OrmCore::findAll(new BookSkeleton(),  
	null,
	new OrmLimit(0, 2));
```

this parameter can be combined with the OrderBy parameter.
