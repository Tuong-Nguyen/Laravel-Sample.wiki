# Defining Models
The easiest way to create a model instance is using the **_make:model_**
```php
php artisan make:model User
```
If you would like to generate a database migration when you generate the model, you may use the  **_--migration_** or **_-m_** option:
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
By default, all Eloquent models will use the default database connection configured for your application. If you would like to specify a different connection for the model, use the **_ $connection_** property:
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
## Retrieving all records
```php
$users = User::all();
foreach ($users as $user) {
    echo $user->name;
}
```
## Adding Additional Constraints
```php
$users = User::where('id_address', 1)
              ->orderBy('name', 'desc')
              ->take(2)
              ->get()
```
## Chunking Results
If you need to process thousands of Eloquent records, use the chunk command. The chunk method will retrieve a "chunk" of Eloquent models, feeding them to a given Closure for processing. Using the chunk method will conserve memory when working with large result sets:
```php
User::chunk(200, function ($users) {
    foreach ($users as $user) {
        echo user->name;
    }
});
```
## Using Cursors
```php
foreach (User::where('id_address', 1)->cursor() as $user) {
    echo user->name;
}
```
# Retrieving Single Models / Aggregates
```php
// Retrieve a model by its primary key...
$user = User::find(1);
// Retrieve the first model matching the query constraints...
$user = User::find('id_address', 1)->first;
```
You may also call the find method with an array of primary keys, which will return a collection of the matching records:
```php
$user = User::find([1,2,3]);
```
## Not Found Exceptions
The**_ findOrFail_** and **_firstOrFail_** methods will retrieve the first result of the query; however, if no result is found, a **_Illuminate\Database\Eloquent\ModelNotFoundException_ **will be thrown:

```php
$user = User::findOrFail(1);
$user = User::where('id',>, 1)->firstOrFail();
```
example:
```php
Route::get(/user/{$id}, function($id) {
 return User::findOrFail(1);
})
```
## Retrieving Aggregates
You may also use the count, sum, max, and other aggregate methods provided by the query builder.
```php
$numberOfStudents = Student::where('id_class', 1)->count();
$max = User::where('id_class', 1)->max('mark');
```
## Inserting & Updating Models
### Inserts
```php
class UserController extends Controller{

public function store(Request $request){
    $user = new User;
    $user->name = $request->name;
    $user->save();
   }
}
```
### Updates
```php
$user = new User;
$user->name = "new name";
$user->save();
```
_**Mass Updates**_
```php
Student::where('id_class', 1)
        ->where('id_subject', 3)
        ->update(['teacher'=>'Mr.Trump']);
```
