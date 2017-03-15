# IoC Container - Inversion of Control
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

## Binding an Interface to an Implementation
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