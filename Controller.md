# Introduce
 Controllers are stored in the _**app/Http/Controllers**_ directory.
# Basic Controllers
## Controllers & Namespaces
  It's familiar with package in Java.
```php
<?php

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
<?php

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
```\
 Define in Route
```php
Route::get('user/{id}', 'ShowProfile');
```
