# Description
We are going to create a simple CREATE, READ, UPDATE, and DELETE - CRUD application. It's used to manage Users account. 
The User table has structure:

![User table](https://github.com/Tuong-Nguyen/Laravel-Sample/blob/master/wiki/UserTable.JPG)

Output application:

![CRUD Application](https://github.com/Tuong-Nguyen/Laravel-Sample/blob/master/wiki/CRUDApp.JPG)

# Assumption
We have Laravel project and development environments. There are authentication feature that was created automatically by command `php artisan make:auth` and the database with User table was migrated by commmand `php artisan migrate`.

# Laravel RESTful API
## Add User model
Create `/app/Model/User.php` file with content

```php
namespace App\Model;
use Illuminate\Database\Eloquent\Model;

class User extends Model
{
    protected $fillable = array('id', 'name', 'email', 'created_at','updated_at');
    protected $hidden = [
        'password'
    ];
}
```
## Add User controller
Create `/app/Http/Controllers/UserController.php` file with content

```php
namespace App\Http\Controllers;

use Illuminate\Support\Facades\DB;
use Illuminate\Http\Request;
use App\Http\Requests;
use App\Model\User;
use App\Http\Controllers\Controller;

class UserController extends Controller {
    const PASSWORD_DEFAULT = '12345678';

    public function index($id = null) {
        if ($id == null) {
            return User::orderBy('id', 'asc')->get();
        } else {
            return $this->show($id);
        }
//        $users = DB::table('users')->paginate(2);
//        return view('user', ['users' => $users]);
    }

    public function show($id) {
        return User::find($id)->get();
    }

    /**
     * Store a newly created resource in storage.
     *
     * @param  Request  $request
     * @return Response
     */
    public function store(Request $request) {
        $user = new User;

        $user->name = $request->input('name');
        $user->email = $request->input('email');
        $user->password = bcrypt(PASSWORD_DEFAULT);
        $user->save();

        return 'User record successfully created with id ' . $user->id;
    }

    /**
     * Update the specified resource in storage.
     *
     * @param  Request  $request
     * @param  int  $id
     * @return Response
     */
    public function update(Request $request, $id) {
        $user = User::find($id);

        $user->name = $request->input('name');
        $user->email = $request->input('email');
        // updated_at will be edited automatically
        $user->update();

        return "Sucess updating user #" . $user->id;
    }

    /**
     * Remove the specified resource from storage.
     *
     * @param  int  $id
     * @return Response
     */
    public function destroy($id) {
        $user = User::find($id);
        $user->delete();

        return "User record successfully deleted #" . $id;
    }
}
```
## Define Routes to RESTful API
Update routes in `/routes/web.php`
* Route returns main view
```php
Route::get('/user', function() { return View::make("user"); });
```
* Routes for APIs
```php
Route::get('/api/v1/user/{id?}', 'UserController@index');
Route::post('/api/v1/user', 'UserController@store');
Route::post('/api/v1/user/{id}', 'UserController@update');
Route::delete('/api/v1/user/{id}', 'UserController@destroy');
```

# AngularJS Frontend Application
## AngularJS Application structure
* `app` – contains all AngularJS related JavaScript files
* `app/controllers` – contains all AngularJS controllers
* `app/lib` – this directory will contain all AngularJS core files. You can also load AngularJS from a CDN network.
* `css` – contains all CSS files
* `js` – contains all regular JavaScript files for our UI.

![AngularJS application Structure](https://github.com/Tuong-Nguyen/Laravel-Sample/blob/master/wiki/AngularJS_Application_Structure.JPG)

### AngularJS library
Download `angular.min.js`, `angular-animate.min.js`, `angular-route.min.js` from https://code.angularjs.org/1.6.2/ and save to `/public/app/lib/angular`

### app.js
Add the following code to `/public/app/lib/app.js` to define angular `app` module

```javascript
var app = angular.module('app', [], function($interpolateProvider) {
        $interpolateProvider.startSymbol('<%');
        $interpolateProvider.endSymbol('%>');
    }).constant('API_URL', '/api/v1/');
```
> **Note: use `$interpolateProvider` to change angular tags to resolve AngularJS and Blade conflict (both of them use double curly brackets `{{ variable }}`)**
>
> After resolving, `{{ }}` is used for Blade and `<% %>` is used for AngularJS

### users.js AngularJS controller
This controller will be responsible for interacting with our API.

* `app.controller('userController', function($scope, $http, APIURL){…}` defines a controller userController in the app variable that we created in /app/app.js. We have **injected** `$scope`, `$http`, and a constant API_URL as **dependencies**

* `$http.get(API_URL + "user").then(function(response) {$scope.users = response.data;});` uses Angular `$http` to call the API. API_URL + "user" is passed as a parameter to $http. If the call is successful, the response to passed to the first anonymous function of `.then`. The anonymous function assigns the response to $scope.users variable. The $scope.users variable will be available in our view.

* `$scope.toggle = function(modalstate, id) {…}` displays the modal form
* `$scope.save = function(modalstate, id){…}` saves a new record / updates an existing record
* `$scope.confirmDelete = function(id){…}` deletes an existing record

Update the file `/public/app/controllers/users.js`

```javascript
app.controller('userController', function($scope, $http, API_URL) {
    //retrieve employees listing from API
    $http.get(API_URL + "user")
        .then(function(response) {
            $scope.users = response.data;
        });

    //show modal form
    $scope.toggle = function(modalstate, id) {
        $scope.modalstate = modalstate;

        switch (modalstate) {
            case 'add':
                $scope.form_title = "Add New User";
                break;
            case 'edit':
                $scope.form_title = "User Detail";
                $scope.id = id;
                $http.get(API_URL + 'user/' + id)
                    .then(function(response) {
                        console.log(response.data[0]);
                        $scope.user = response.data[0];
                    });
                break;
            default:
                break;
        }
        console.log(id);
        $('#myModal').modal('show');
    }

    //save new record / update existing record
    $scope.save = function(modalstate, id) {
        var url = API_URL + "user";

        //append employee id to the URL if the form is in edit mode
        if (modalstate === 'edit'){
            url += "/" + id;
        }

        $http({
            method: 'POST',
            url: url,
            data: $.param($scope.user),
            headers: {'Content-Type': 'application/x-www-form-urlencoded'}
        }).then(function(response) {
            console.log(response);
            location.reload();
        }, function(response) {
            console.log(response);
            alert('This is embarassing. An error has occured. Please check the log for details');
        });
    }

    //delete record
    $scope.confirmDelete = function(id) {
        var isConfirmDelete = confirm('Are you sure you want this record?');
        if (isConfirmDelete) {
            $http({
                method: 'DELETE',
                url: API_URL + 'user/' + id
            }).
            then(function(data) {
                console.log(data);
                location.reload();
            }, function(data) {
                console.log(data);
                alert('Unable to delete');
            });
        } else {
            return false;
        }
    }
});
```
### Display data from RESTful API using AngularJS
The view `user.blade.php` use `layout.blade.php` as its layout.

* Register `app` module in `/resources/views/layouts/layout.blade.php`
```php
<html lang="{{ config('app.locale') }}" ng-app="app">
```
* Links to `userController` in `/resources/views/user.blade.php`
```php
<div class="container" ng-controller="userController">
```
* Update the view `/resources/views/user.blade.php`
   * `<tr ng-repeat="user in users">` used the AngularJS directive ng-repeat to loop through the results of the collection variable users. `ng-repeat` is similar to the foreach loop.
   * `<form name="frmUser" class="form-horizontal" novalidate=""> defines a form frmUser and add the `novalidate` attribute to stop HTML5 from validating our form
   * `<input type… ng-model="user.name" ng-required="true">` `ng-model` is used for data binding. For example, anything entered in name text box is made available to user.name variable. When AngularJS changes the value of user.name, it is made available to the textbox too. `ng-required= "true"` validates our form and checks if a value has been supplied. If no value is supplied, a glass of `$invalid` is added to our form
   * `<span class="help-block" ng-show="frmUser.name.$invalid && frmUser.name.$touched">` Name field is required `ng-show` only displays this element if the name text box has an invalid class
   * `ng-disabled="frmUser.$invalid"` disables the submit button if the form has an invalid class. If the user enters all required details in the correct format, the submit button is enabled.

```php
@extends('layouts.app')

@section('content')
    <div class="container" ng-controller="userController">
        <div class="row">
            <div class="panel panel-default">
                <div class="panel-heading">
                    <h2>@lang('user.page_title')</h2>
                </div>

                <div class="panel-body">
                    <div class="container-fluid">
                        <table class="table table-bordered" id="users-table">
                            <thead>
                            <tr>
                                <th>@lang('user.id')</th>
                                <th>@lang('user.name')</th>
                                <th>@lang('user.email')</th>
                                <th>@lang('user.created_at')</th>
                                <th>@lang('user.updated_at')</th>
                                <th>
                                    <button id="btn-add" class="btn btn-primary btn-xs" ng-click="toggle('add', 0)">
                                        @lang('user.add')
                                    </button>
                                </th>
                            </tr>
                            </thead>
                            <tbody>
                            <tr ng-repeat="user in users">
                                <td><% user.id %></td>
                                <td><% user.name %></td>
                                <td><% user.email %></td>
                                <td><% user.created_at %></td>
                                <td><% user.updated_at %></td>
                                <td>
                                    <button class="btn btn-default btn-xs btn-detail" ng-click="toggle('edit', user.id)">Edit</button>
                                    <button class="btn btn-danger btn-xs btn-delete" ng-click="confirmDelete(user.id)">Delete</button>
                                </td>
                            </tr>
                            </tbody>
                        </table>

                        <!-- End of Table-to-load-the-data Part -->
                        <!-- Modal (Pop up when detail button clicked) -->
                        <div class="modal fade" id="myModal" tabindex="-1" role="dialog" aria-labelledby="myModalLabel"
                             aria-hidden="true">
                            <div class="modal-dialog">
                                <div class="modal-content">
                                    <div class="modal-header">
                                        <button type="button" class="close" data-dismiss="modal" aria-label="Close"><span
                                                    aria-hidden="true">×</span></button>
                                        <h4 class="modal-title" id="myModalLabel"><%form_title%></h4>
                                    </div>
                                    <div class="modal-body">
                                        <form name="frmUser" class="form-horizontal" novalidate="">

                                            <div class="form-group error">
                                                <label for="inputEmail3" class="col-sm-3 control-label">Name</label>
                                                <div class="col-sm-9">
                                                    <input type="text" class="form-control has-error" id="name" name="name"
                                                           placeholder="@lang('user.name_holder')" value="<%name%>"
                                                           ng-model="user.name" ng-required="true">
                                                    <span class="help-block"
                                                          ng-show="frmUser.name.$invalid && frmUser.name.$touched">Name field is required</span>
                                                </div>
                                            </div>

                                            <div class="form-group">
                                                <label for="inputEmail3" class="col-sm-3 control-label">Email</label>
                                                <div class="col-sm-9">
                                                    <input type="email" class="form-control" id="email" name="email"
                                                           placeholder="@lang('user.email_holder')" value="<%email%>"
                                                           ng-model="user.email" ng-required="true">
                                                    <span class="help-block"
                                                          ng-show="frmUser.email.$invalid && frmUser.email.$touched">Valid Email field is required</span>
                                                </div>
                                            </div>

                                        </form>
                                    </div>
                                    <div class="modal-footer">
                                        <button type="button" class="btn btn-primary" id="btn-save" ng-click="save(modalstate, id)"
                                                ng-disabled="frmUser.$invalid">Save changes
                                        </button>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                    </div>
                </div>
            </div>
        </div>
    </div>
@endsection
```
# Browse the page
https://telkomsel.com/user

# Reference
* https://tutorials.kode-blog.com/laravel-5-angularjs-tutorial
* https://scotch.io/tutorials/quick-tip-using-laravel-blade-with-angularjs