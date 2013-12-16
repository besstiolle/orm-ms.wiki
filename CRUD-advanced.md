### Overload the default OrderBy of an Entity

When you want changing [the default OrderBy](Entity-advance#set-a-default-orderby-for-your-entity) of an Entity, you can pass a parameter to the find* function

$all = OrmCore::findAll(new BookSkeleton(),  
	new OrmOrderBy(array('description' => OrmOrderBy::$ASC, 'title' => OrmOrderBy::$DESC)),
	new OrmLimit(0, 2));

### Set a limit to a Find* Query.

If you want to limit the number of occurrence the functions find* will return, you can pass a parameter.