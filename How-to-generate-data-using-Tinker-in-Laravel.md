* There are a `Document` table in database with 2 fields: `sentence` and `paragraph`
* Create `Document` model
* Update `/database/factories/ModelFactory.php`
```php
$factory->define(App\Model\Document::class, function (Faker\Generator $faker) {
    return [
        'sentence' => $faker->sentence,
        'paragraph' => $faker->paragraph
    ];
});
```
* Ssh to homestead, open tinker
`php artisan tinker`

* Generate data
`factory('App\Model\Document', 4)->create()`

* Result

![Tinker generate data](https://github.com/Tuong-Nguyen/Laravel-Sample/blob/master/wiki/tinker_generate_data.JPG)