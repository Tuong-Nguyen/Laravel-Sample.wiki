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

### Specifying The Resource Model
 **_php artisan make:controller PhotoController --resource --model=Photo_**
### Partial Resource Routes
```php
Route::resource('photo', 'PhotoController', ['only' => [
    'index', 'show'
]]);

Route::resource('photo', 'PhotoController', ['except' => [
    'create', 'store', 'update', 'destroy'
]]);
```
### Naming Resource Routes
 By default, all resource controller action have a route name; however, we can override these name by passing a names array with your options:
```php
 Route::resource('photo', 'PhotoController', ['names'=>['create' => 'photo.build'
                 ]]);
```     
### Naming Resource Parameters
```php
 Route::resource('user', 'AdminUserController', ['parameters' => [
    'user' => 'admin_user'
]]);
```
 The example above generates the following URIs for the resource's **_show _**route:
```php
 /user/{admin_user}
```
### Supplementing Resource Controllers
 If you need to add additional routes to a resource controller beyond the default set of resource routes, you should define those routes before your call to **_Route::resource_**; otherwise, the routes defined by the resource method may unintentionally take precedence over your supplemental routes:

```php
Route::get('photos/popular', 'PhotoController@method');

Route::resource('photos', 'PhotoController');
```
## Method Injection
  A common use-case for method injection is injecting the _**Illuminate\Http\Request**_ instance into your controller methods:
 
Route::put('user/{id}', 'UserController@update');

```php
namespace App\Http\Controllers;

use Illuminate\Http\Request;

class UserController extends Controller
{
    /**
     * Store a new user.
     *
     * @param  Request  $request
     * @return Response
     */
    public function store(Request $request)
    {
        $name = $request->name;

        //
    }
   /**
     * Update the given user.
     *
     * @param  Request  $request
     * @param  string  $id
     * @return Response
     */
 public function update(Request $request, $id)
    {
        //
    }
  }
}
```
## Route Caching

Using the route cache will drastically decrease the amount of time it takes to register all of your application's routes.
In some cases, your route registration may even be up to 100x faster. To generate a route cache, just execute the route:cache Artisan command:

 **_php artisan route:cache_**

After running this command, your cached routes file will be loaded on every request. Remember, if you add any new routes you will need to generate a fresh route cache. Because of this, you should only run the route:cache command during your project's deployment.

You may use the route:clear command to clear the route cache:

 **_php artisan route:clear_**
