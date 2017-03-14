This is next part of [Recording adjustments](https://github.com/Tuong-Nguyen/Laravel-Sample/wiki/Many-to-many-relationship-in-Laravel)

***

# Update Database
Add 2 fields `before` and `after` to record the changes before and after updating
* Update adjustment migration file `/database/migrations/yyyy_mm_dd_hhmmyy_create_adjustments_table.php`, function `up`
```php
            $table->text('before');
            $table->text('after');
```
* Run `php artisan migrate:refresh` command
* [Generate data](https://github.com/Tuong-Nguyen/Laravel-Sample/wiki/How-to-generate-data-using-Tinker-in-Laravel)

# Update Document model
## Fill `before` and `after` fields to Adjustment table
Update `updating` event in `boot()` method
* Store __ALL__ original data fields and the changes to adjustment
```php
           $document->adjustments()->attach(Auth::id(), [
               'before' => $document->fresh()->toJson(),
               'after' => json_encode($document->getDirty())
           ]);
```
`$document->fresh()->toJson()`: get the record's original data in json

`json_encode($document->getDirty())`: get the changes after updating and parse to json string, ex: If user updates document's title to 'New title', it returns `{"title":"New title"}`

* Store original data fields and the changes only
```php
           $document->adjustments()->attach(Auth::id(), [
               'before' => json_encode(array_intersect_key($document->fresh()->toArray(), $document->getDirty())),
               'after' => json_encode($document->getDirty())
           ]);
```

`$document->fresh()->toArray()`: get array of the record's original data 

`array_intersect_key(...)`: returns an array containing all the entries of all original data fields which have keys that are present in the changes. 

## Attach `before` and `after` fields to `pivot`
Update 'adjustments` method
```php
            ->withPivot(['before', 'after'])
```

# Quick test with Tinker
```php
vagrant@homestead:~/Code/telkomsel$ php artisan tinker
Psy Shell v0.8.2 (PHP 7.1.2-3+deb.sury.org~xenial+1 â€” cli) by Justin Hileman
>>> $d = App\Model\Document::first()
=> App\Model\Document {#694
     id: 1,
     title: "Change neew 1111",
     body: "Voluptas qui aut vel et fugiat voluptatem. Hic rerum ex soluta dolorem quam quia. Voluptate qui provident enim aspernatur et. Enim dignissimos voluptas voluptatem ipsa exercitationem amet dolor facere. Est eum ut sint esse molestiae voluptatibus ad.",
     created_at: "2017-03-14 04:05:03",
     updated_at: "2017-03-14 04:37:37",
   }
>>> $d->title = 'NEW TITLE abc'
=> "NEW TITLE abc"
>>> $d->body = 'NEW CONTENTTTTTTTTTTTTTTT'
=> "NEW CONTENTTTTTTTTTTTTTTT"
>>> $d->save()
=> true
>>> App\Model\Adjustment::all()
=> Illuminate\Database\Eloquent\Collection {#717
     all: [
       ...,
       App\Model\Adjustment {#721
         id: 4,
         user_id: 1,
         document_id: 1,
         before: "{"title":"Change neew 1111","body":"Voluptas qui aut vel et fugiat voluptatem. Hic rerum ex soluta dolorem quam quia. Voluptate qui provident enim aspernatur et. Enim dignissimos voluptas voluptatem ipsa exercitationem amet dolor facere. Est eum ut sint esse molestiae voluptatibus ad."}",
         after: "{"title":"NEW TITLE abc","body":"NEW CONTENTTTTTTTTTTTTTTT"}",
         created_at: "2017-03-14 04:50:04",
         updated_at: "2017-03-14 04:50:04",
       },
     ],
   }
```