Some components should be tested using Integration Test instead of Unit Test. For example, Model classes should be tested along with the Database. It would be hard for mocking the data for the database and the mocking part will distract the purpose of the test.

## Setup tests
- Extends tests\TestCase class


```php
use Tests\TestCase;

class TeamTest extends TestCase
{
}
```

## Testing with Database
There are some difficulties when testing with database:

### Setup data using ModelFactory
Data must be presented in database for testing. We can use ModelFactory for generating data for testing.

```php
    /**
     * @test
     */
    public function a_team_can_add_members()
    {
        $team = factory(Team::class)->create();

        $userOne = factory(User::class)->create();
        $userTwo = factory(User::class)->create();

        $team->add($userOne);
        $team->add($userTwo);

        $this->assertEquals(2, $team->count());
    }
```
In this test, 2 users are created in the DB using Model Factory.

### Transaction for cleanup
When the test is run, data is added into DB and it may affect other tests. Therefore, after running a test, data must be deleted. One way is to use Transaction: start the test with a transaction and rollback the transaction at the end of the test.
Laravel has a trait DatabaseTransactions for this purpose. Just add it to the test class for using.

```php

use DatabaseTransactions;

```php
use Tests\TestCase;

class TeamTest extends TestCase
{
   use DatabaseTransactions;
}
```
