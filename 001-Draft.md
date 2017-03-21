# Install generators

* Create new project
```php
laravel new eloquent-series
```

* Update `homestead.yaml`

* Install `laracasts/generators` 
> Note: use version `dev-master` for working with Laravel 5.4

```php
composer require laracasts/generators -v dev-master --dev
```

* Install `laracast/testdummy`

```php
composer require laracasts/testdummy --dev
```

* Update `config\app.php`, add `Laracasts\Generators\GeneratorsServiceProvider::class` to `providers`

* Check new commands by `php artisan`

# Usage

* Create migration with schema
```php
php artisan make:migration:schema create_posts_table --schema="user_id:integer:unsigned:foreign, title:string, body: text"
```
** Note: Because of auto increment primary key is always `integer unsigned`, the foreign key must has the same type. If not, the foreign key constraint cannot be created. **
