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
Set the attribute value before saving to DB.

In the model, create a method with convention: set[fieldName]Attribute. The parameter is the value of the field.

```php
    public function setPublishedDateAttribute($date)
    {
        $this->attributes['published_date'] = $date;
    }
```
## Query Scope
Convention: scope[QueryName]

Add more data into the query.

```php
    public function scopePublished($query)
    {
        return $query->where('published_date', "<=", Carbon::now());
    }
```

With this ability, Model can be used as Repository class.