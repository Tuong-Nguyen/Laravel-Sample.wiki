Check out the source of `Model` and `Builder` classes

***

# find
* A value
```php
Post::find(101);
```

* An array
```php
Post::find([101, 103, 107]);
```

# where
* column, operator, value
```php
Post::where('id', '=', 1);
Post::where('id', '>=', 1);
Post::where('id', '<=', 1);
Post::where('id', '!=', 1);
```

* '=' implied
```php
Post:where('id', 1);
```

* A closure
```php
Post::where(function($query) {
    $query->where('foo', 'bar');
});
```

* An array
```php
Post::where(['foo'=>'bar', 'baz'=>'biz'])->get();
```

* Nested where
```php
Post::where('foo', 'bar')->where('baz', 'biz')->get();
```