# Defining Models
The easiest way to create a model instance is using the **_make:model_**
```php
php artisan make:model User
```
If you would like to generate a database migration when you generate the model, you may use the  **_--migration_** or _**-m **_option:
```php
php artisan make:model User --migrate
php artisan make:model User -m
```
# Eloquent Model Conventions
## Table Names
Note that we did not tell Eloquent which table to use for our Flight model. By convention, plural name of the class will be used as the table name unless another name is explicitly specified. So, in this case, Eloquent will assume the **User **model stores records in the **Users **table. You may specify a custom table by defining a table property on your model:

```php
class User extends Model
{
    /**
     * The table associated with the model.
     *
     * @var string
     */
    protected $table = 'my_table';
}
```
## Primary Keys
Eloquent will also assume that each table has a primary key column named **_id_**. You may define a  $primaryKey property to override this convention.
 Eloquent assumes that the primary key is an incrementing integer value, which means that by default the primary key will be cast to an int automatically. If you wish to use a non-incrementing or a non-numeric primary key you must set the public **_$incrementing_** property on your model to **_false_**.
```php
class User extends Model
{
    protected $primaryKey = 'User_id';
    public $incrementing = false;
}
```
## Timestamps
By default, Eloquent expects created_at and updated_at columns to exist on your tables.

If you do not wish to have these columns automatically managed by Eloquent, set the $timestamps property on your model to false:
```php
class User extends Model
{
 
    public $timestamps = false;
}
```
## Database Connection
By default, all Eloquent models will use the default database connection configured for your application. If you would like to specify a different connection for the model, use the $connection property:
```php
class User extends Model
{
    /**
     * The connection name for the model.
     *
     * @var string
     */
    protected $connection = 'connection-name';
}
```
# Retrieving Models

