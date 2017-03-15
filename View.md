# Creating View
 Views are stored in the resources/views directory.

 Create a PHP file and replace extension by **_.blade.php_**

 Example: home.blade.php
## Blade Template
### Defining A Layout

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

### Extending A Layout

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
## Displaying Data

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
## Blade & JavaScript Frameworks

Since many JavaScript frameworks also use "curly" braces to indicate a given expression should be displayed in the browser, you may use the @ symbol to inform the Blade rendering engine an expression should remain untouched.
```php
<h1>Laravel</h1>

Hello, @{{ name }}.
```
## Control Structures
