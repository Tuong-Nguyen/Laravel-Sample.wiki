Test HTTP requests - This could be lighter than Browser test and can be useful for Restful API testing

# Setup test
* Extends tests/TestCase

```php
class HomePageTest extends TestCase
{
    /**
     * A basic test example.
     *
     * @return void
     */
    public function testHomePageShowsGreeting()
    {
        $response = $this->get("/");
        $response->assertStatus(200)
            ->assertSee('Laravel');
    }
}
```

TestCase class has methods for sending HTTP requests with different method GET - POST - PUT ...
It also has method for sending HTTP requests with JSON data (prefix with json)

$response object has methods for assertion the HTTP response or converting Json data into array.

## Session
`withSesison` method can be used to set Session data.

## Athentication
`actingAs` method can be used for authenticating the User as the current login user. 

## Reference
[HTTP Test](https://laravel.com/docs/5.4/http-tests)