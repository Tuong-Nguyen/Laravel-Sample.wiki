# Creating View
 Views are stored in the resources/views directory.

 Create a PHP file and replace extension by **_.blade.php_**

 Example: home.blade.php

# HTML Builder

[HTML Builder](https://github.com/Tuong-Nguyen/Laravel-Sample/wiki/View-with-HTML-Builder)

## Blade Template
### Displaying Data

You may display data passed to your Blade views by wrapping the variable in curly braces.
```php
Route::get('greeting', function () {
    return view('welcome', ['name' => 'Samantha']);
});
```
Display the contents of the name variable like so:
```php
Hello, {{ $name }}.
```
### Blade & JavaScript Frameworks

Since many JavaScript frameworks also use "curly" braces to indicate a given expression should be displayed in the browser, you may use the @ symbol to inform the Blade rendering engine an expression should remain untouched.
```php
<h1>Laravel</h1>

Hello, @{{ name }}.
```
### Control Structures
Blade also provides convenient shortcuts for common PHP control structures, such as conditional statements and loops.
We add @ before stament key.
```php
@if (count($records) === 1)
    I have one record!
@elseif (count($records) > 1)
    I have multiple records!
@else
    I don't have any records!
@endif
```
#### PHP

In some situations, it's useful to embed PHP code into your views. You can use the Blade @php directive to execute a block of plain PHP within your template:
```php
@php
//
@endphp
```
## Common views
### Layout
#### Defining A Layout

Two of the primary benefits of using Blade are _template inheritance and sections_.
```php
<html>
    <head>
        <title>App Name - @yield('title')</title>
    </head>
    <body>
        @section('sidebar')
            This is the master sidebar.
        @show

        <div class="container">
            @yield('content')
        </div>
    </body>
</html>
```
The @section directive, as the name implies, defines a section of content, while the @yield directive is used to display the contents of a given section.

#### Extending A Layout

When defining a child view, use the Blade **@extends **directive to specify which layout the child view should **"inherit"**. Views which extend a Blade layout may inject content into the layout's sections using** @section.**

```php
@extends('layouts.app')

@section('title', 'Page Title')

@section('sidebar')
    @parent

    <p>This is appended to the master sidebar.</p>
@endsection

@section('content')
    <p>This is my body content.</p>
@endsection
```
Blade views may be returned from routes using the global view helper:

```php
Route::get('blade', function () {
    return view('child');
});
```

### Including Sub-Views (Partial view)

Blade's @include directive allows you to include a Blade view from within another view.

```php
<div>
    @include('shared.errors')

    <form>
        <!-- Form Contents -->
    </form>
</div>
```
## Route - Controller - View

Route:
```php
   post/{id}/{name}/{age}', 'userController@show_myView');
```
Controller
 with($key, $value): It's easy to pass a single variable.
```php
   public function showView($id) {
        return view('myView')->with('id', $id);
    }
```
 If you want to pass multiple variable, you put them into array and passing this array. It's pretty complicated. 
 Another way,that is using compact(), you can follow example below:
```php
    public function showView($id, $name, $age) {
        return view('myView', compact('id','name', 'age'));
    }
```
View
```php
 <div class="panel-heading">This is {{$id}} and {{$name}} and {{$age}}</div>
```