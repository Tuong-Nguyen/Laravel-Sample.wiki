# "Lazy loaded"
The relationship data is loaded when the relationship property is accessed.

```php
$books = App\Book::all();

foreach ($books as $book) {
    echo $book->author->name;
}
```

-> N+1 queries will be executed. If we have 25 books, this loop would run 26 queries: 1 for original `book`, and 25 to retrieve `author` of each book

# Eager Loading
Resolve `N+1` problem, we need just 2 queries.

## Usage
`with` method

```php
$books = App\Book::with('author')->get();

foreach ($books as $book) {
    echo $book->author->name;
}
```

Executing queries
```sql
select * from books

select * from authors where id in (1, 2, 3, 4, 5, ...)
```

## Multiple Relationship
```php
$books = App\Book::with('author', 'publisher')->get();
```

## Nested Eager Loading
Use "dot" syntax `.`
Ex: load all `book`'s authors and all the `author`'s personal `contacts`

```php
$books = App\Book::with('author.contacts')->get();
```

## Constraining Eager Loads
Pass an `array` keyed by relationship. Each array value should be `Closure` instance

__Examples:__
* Load user and user's posts where post's title contains the word `first`
```php
$users = App\User::with(['posts' => function ($query) {
    $query->where('title', 'like', '%first%');
}])->get();
```

* Load with customize order
```php
$users = App\User::with(['posts' => function ($query) {
    $query->orderBy('created_at', 'desc');
}])->get();
```

# Lazy Eager Loading
The relationship will be loaded **after** parent model has already been retrieved

## Usage
`load` method

```php
$books = App\Book::all();

if ($someCondition) {
    $books->load('author', 'publisher');
}
```

## Constraints on Lazy Eager Loading
Pass an `array` keyed by relationship. Each array value should be `Closure` instance

```php
$books->load(['author' => function ($query) {
    $query->orderBy('published_date', 'asc');
}]);
```