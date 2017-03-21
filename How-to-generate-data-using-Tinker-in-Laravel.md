*ModelFactory* can be used for generating data in DB.

* There are a `Document` table with 2 fields: `title` and `body`
* Create `Document` model with migration option
```
php artisan make:model Document -m
```
* Update `/database/factories/ModelFactory.php`
```php
$factory->define(App\Model\Document::class, function (Faker\Generator $faker) {
    return [
        'title' => $faker->sentence,
        'body' => $faker->paragraph
    ];
});
```
* Ssh to homestead, open tinker
`php artisan tinker`

* Generate data
`factory('App\Model\Document', 4)->create()`

* Result

![Tinker generate data](https://github.com/Tuong-Nguyen/Laravel-Sample/blob/master/wiki/tinker_generate_data.JPG)