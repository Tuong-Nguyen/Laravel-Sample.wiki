# Introduce
 Controllers are stored in the _**app/Http/Controllers**_ directory.
# Basic Controllers
## Controllers & Namespaces
  It's familiar with package in Java.
```php
namespace App\Http\Controllers;

use App\User;
use App\Http\Controllers\Controller;

class UserController extends Controller
{
   
}
``` 
## Single Action Controllers
If you would like to define a controller that only handles a single action, you may place a single  _**__invoke**_ method on the controller:
```php
namespace App\Http\Controllers;

use App\User;
use App\Http\Controllers\Controller;

class ShowProfile extends Controller
{
    /**
     * Show the profile for the given user.
     *
     * @param  int  $id
     * @return Response
     */
    public function __invoke($id)
    {
        return view('user.profile', ['user' => User::findOrFail($id)]);
    }
}
```
 Define in Route
```php
Route::get('user/{id}', 'ShowProfile');
```
## Resource Controllers

 Using the _**make:controller**_ Artisan command to create such a controller:

 _**php artisan make:controller PhotoController**_

 This command wil create a controller at app/Http/Controllers/PhotoController.php
 If we want to generate a controller with full some default functions.

_**php artisan make:controller PhotoController --resource**_

 Register a resourceful route to the controller:

```php
 Route::resource('photo','PhotoController');
```

 Actions Handled By Resource Controller:

| Web           | URI                 | Action        | Route Name      |
| ------------- | ------------------  | ------------- | -------------   |
| GET           | /photos             | index         | photos.index    |
| GET           | /photos/create      | create        | photos.create   |
| POST          | /photos             | store         | photos.store    |
| GET           | /photos/{photo}     | show          | photos.show     |
| GET           | /photos/{photo}/edit| edit          | photos.edit     |
| PUT/PATCH     | /photos/{photos}    | update        | photos.update   |
| DELETE        | /photos/{photo}     | destroy       | photos.destroy  |   
     