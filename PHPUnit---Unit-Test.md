# Write a Test
Unit test class should be placed in tests/Unit folder  
Test class extends `PHPUnit\Framework\TestCase` class and ends with **Test** suffix.  
A test method begins with **test** prefix or @test annotation

```php
<?php
use PHPUnit\Framework\TestCase;

class StackTest extends TestCase
{
    public function testPushAndPop()
    {
        $stack = [];
        $this->assertEquals(0, count($stack));

        array_push($stack, 'foo');
        $this->assertEquals('foo', $stack[count($stack)-1]);
        $this->assertEquals(1, count($stack));

        $this->assertEquals('foo', array_pop($stack));
        $this->assertEquals(0, count($stack));
    }
}
?>
```

# Assertions

[PHPUnit Assertions](https://phpunit.de/manual/current/en/appendixes.assertions.html)

# Run test
Run tests in a folder

`phpunit tests\unit`

Run tests in a TestClass

`phpunit tests\unit\testclass`

Run a specific test case

`phpunit --filter testcasename`