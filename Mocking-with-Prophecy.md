Prophecy is used for test doubles. It is installed with PHPUnit.

### Creating test doubles

```php
$prophet = new Prophecy\Prophet;

// Create a test double
$testDouble = $prophet->prophesize();

// setting test double to mock Class - Interface
$testDouble->willExtend('stdClass');
$testDouble->willImplement('Interface');

```

### Dummy: return null and never throw exception

```php
$dummy = $testDouble->reveal();
```

### Stub: specify the output from the specific input

```php

$testDouble->read('123')->willReturn('value');

```
#### Promise: what value is returned

```php
// Return a value
$testDouble->read('123')->willReturn('value');

// Return nth argument from the call
$testDouble->read('123')->willReturnArgument(nth);

// Throw exception:
$testDouble->read('123')->willThrow(new Exception);

// custom logic:
$testDouble->read('123')->will($callback);
```

#### Argument wildcarding
When define many promises for a single method, arguments are used to determine which promise will be used. The most precise wins.

```php
// Identical match
$testDouble->read(Argument::is('123'))->willReturn(1);

// Exact match
$testDouble->read(Argument::exact('123'))->willReturn(1);

// Type match
$testDouble->read(Argument::type(Type::class))->willReturn(1);

// Object state match
$testDouble->read(Argument::which($method, $value))->willReturn(1);

// Callback match
$testDouble->read(Argument::that(callback))->willReturn(1);

// Any
$testDouble->read(Argument::any)->willReturn(1);

// Any cetera
$testDouble->read(Argument::cetera())->willReturn(1);

// String contain
$testDouble->read(Argument::containingString('123'))->willReturn(1);
```

### Mock
Test doubles remember method calls.

```php
// Set up checking
$testDouble->read('123')->shouldBeCalled();
$testDouble->read('123')->shouldNotBeCalled();
$testDouble->read('123')->shouldBeCalledTimes();
$testDouble->read('123')->should($callback);

$prophet->checkPredictions();
```

### Spy

```php
$em->flush()->shouldHaveBeenCalled();
```