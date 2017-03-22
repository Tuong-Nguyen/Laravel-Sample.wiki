# IoC Container - Inversion of Control
A container allow us to set up dependencies between classes and avoiding hard-coded them.

The pattern when using IoC Container is:
* Register - Set up the dependencies (ex: Interface - Class, singleton, ...) 
* Resolve - Get the instance from container
* Remove - Remove the instance

## Resolve dependencies
### Via Closure callbacks
1. Binding a `Type` to the `Container`
```php
App::bind('foo', function($app)
{
    return new FooBar;
});
```

2. Resolving a `Type` from the `Container`
```php
$value = App::make('foo');
```

### Automatic resolution
Use **constructor**'s type-hints and resolve it
```php
class FooBar {

    public function __construct(Baz $baz)
    {
        $this->baz = $baz;
    }
}
$fooBar = App::make('FooBar');
```
**Note that even though we did not register the `FooBar` class in the container, the container will still be able to resolve the class, even injecting the `Baz` dependency automatically! PHP's Reflection did it.**

## Binding (Register) an Interface to an Implementation
In some cases, a class may depend on an **interface implementation**, not a "concrete type".
* Inform the container which **interface implementation** to inject
```php
App::bind('UserRepositoryInterface', 'DbUserRepository');
```

* Example
```php
class UserController extends BaseController {
    public function __construct(UserRepositoryInterface $users)
    {
        $this->users = $users;
    }
}
```
The `UserRepositoryInterface` was bound to a concrete type, the `DbUserRepository` will automatically be injected into the `UserController` when it is created.

# Dependency Injection & Controllers
There are 2 injection ways in Controller
## Constructor Injection
Able to **type-hint** any dependencies the controller may need in its **constructor**
```php
<?php

namespace App\Http\Controllers;

use App\Repositories\UserRepository;

class UserController extends Controller
{
    /**
     * The user repository instance.
     */
    protected $users;

    /**
     * Create a new controller instance.
     *
     * @param  UserRepository  $users
     * @return void
     */
    public function __construct(UserRepository $users)
    {
        $this->users = $users;
    }
}
```
**Note: We can type-hint any Laravel contract. If the container can resolve it, we can type-hint it**

## Method Injection
Common use-case is injecting the `Illuminate\Http\Request` instance to the controller methods

Route
```php
Route::put('user/{id}', 'UserController@update');
```

Controller
```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;

class UserController extends Controller
{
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
```

## Bootstrap location - Where to put Binding code

ServiceProvider class is the good place for setting up binding code.

* Create a ServiceProvider class
* Add binding code in register method of this class
* Register this class in bootstrap/app.php

### Special register
*Singleton: the single instance will be returned for next resolving calls

```php
App::singleton('foo', function()
{
    return new FooBar;
});
```

*instance: set the instance and it will be returned by the container for next resolving calls

```php
$api = new HelpSpot\API(new HttpClient);

$this->app->instance('HelpSpot\Api', $api);
```

*Contextual binding: add condition for returning the correct implementation

```php
use Illuminate\Support\Facades\Storage;
use App\Http\Controllers\PhotoController;
use App\Http\Controllers\VideoController;
use Illuminate\Contracts\Filesystem\Filesystem;

$this->app->when(PhotoController::class)
          ->needs(Filesystem::class)
          ->give(function () {
              return Storage::disk('local');
          });

$this->app->when(VideoController::class)
          ->needs(Filesystem::class)
          ->give(function () {
              return Storage::disk('s3');
          });
```


***

Read more 

https://laravel.com/docs/4.2/ioc

https://laravel.com/docs/5.4/controllers