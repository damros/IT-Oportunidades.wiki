Para hacer un leftJoin ordenado por dos columnas

`$categorys = Category::leftJoin('category_groups', 'category_groups.id', '=', 'category_group_id')`
	`->orderBy('category_groups.name', 'asc')`
	`->orderBy('categorys.name', 'asc')`
	`->select('categorys.id','category_groups.name as cgName','categorys.name as catName')`
	`->get();`

