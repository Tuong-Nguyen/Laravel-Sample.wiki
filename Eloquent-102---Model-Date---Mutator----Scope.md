## Date
Carbon type is used for 'created_at' and 'updated_at' fields in the Model

If we add a datetime field into the Model, it is treated as Date type. To use Carbon for new field, declare it in $dates field

```php

class NewsArticle extends Model
{
    // ...
    protected $dates = ['published_date'];
    // ...
}

```

## Mutator

## Scope
