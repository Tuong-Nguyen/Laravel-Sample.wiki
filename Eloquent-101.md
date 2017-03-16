Eloquent is an ORM which uses ActiveRecord pattern

### ActiveRecord pattern:
An object represents a record in Database

### Create a model

`php artisan make:model NewsArticle`

```php
class NewsArticle extends Model
{
    //
}
```

Model has many methods for interacting with DB.

### Playground with Tinker
Tinker is a command line tool for running Laravel code.

`php artisan tinker`

### Create a record in DB
```php
$article = new NewsArticle;
$article->title = 'Title';
$article->content = 'content';

$article->save();
```

### Update

```php
$article = NewsArticle::find(1);

$article->title = 'New title';

$article->save();
```

### Mass field update

```php
$article = NewsArticle::create(['title' => 'Title', 'content' => 'content', 'published_date' => Carbon:now()]);
```

Fields which can be mass updated must be declared in Model

```php
class NewsArticle extends Model
{
    protected $fillable = ["title", 'content', 'published_date'];
}
```

### All records

`NewsArticles::all()`

### Find records with Where 

NewsArticle::where('title', 'Lorem')->get();

### Update a record

```php
$article = NewsArticle::find(1);

$article->update(['title' => 'New title']);
```