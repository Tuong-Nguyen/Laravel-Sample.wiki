# Tool

* List route:
`php artisan route:list`

# The Default Route Files 
* routes/web.php

  File defines routes that are for your web interface.
* routes/api.php

   The routes in routes/api.php are stateless and are assigned the api middleware group.

# Available Router Methods
  The router allows you to register routes that respond to any HTTP verb:
 * Route::get($uri, $callback);
 * Route::get($uri, $callback);
 * Route::post($uri, $callback);
 * Route::put($uri, $callback);
 * Route::patch($uri, $callback);
 * Route::delete($uri, $callback);
 * Route::options($uri, $callback);

  Sometimes you may need to register a route that responds to multiple HTTP verbs. You may do so using the match method:
```php     
Route::match(['get', 'post'], '/', function () {
    //
     });
```
  You may even register a route that responds to all HTTP verbs using the any method:
```php    
Route::any('foo', function () {
    //
   });
```
# Route to the controller
 Route to the controller action like so:
 ```php
Route::get('user/{id}', 'UserController@showProfile');
```
 So we can replace function() by routing to controller.
# Route Parameters
## Required Parameters
 When you need to capture segments of the URI within your route.

 For example: you may need to capture a user's ID from the URL
```php
Route::get('user/{id}', function ($id) {
    return 'User '.$id;
});
```
 You may define as many route parameters as required by your route:
```php
Route::get('posts/{post}/comments/{comment}', function ($postId, $commentId) {
    //
});
```
## Optional Parameters

 When you need to specify a route parameter, you may do so by placing a ? mark after the parameter name. Make sure to give the route's corresponding variable a default value:
```php
Route::get('user/{name?}', function ($name = null) {
    return $name;
});
```
## Regular Expression Constraints
```php
Route::get('user/{id}/{name}', function ($id, $name) {
    //
})->where(['id' => '[0-9]+', 'name' => '[a-z]+']);
```
## Named Routes
```php
Route::get('user/profile', function () {
    //
})->name('profile');

// Generating URLs...
$url = route('profile');

// Generating Redirects...
return redirect()->route('profile');
```
 Can specify route names for controller actions:
```php
Route::get('user/profile', 'UserController@showProfile')->name('profile');

// Generating URLs...
$url = route('profile');

// Generating Redirects...
return redirect()->route('profile');
```