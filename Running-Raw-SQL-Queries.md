 The  DB facade provides methods for each type of query: select, update, insert, delete, and  statement.
# Running A Select Query
```php
$users = DB::select('select * from users where active = ?', [1]);
```
The select method will always return an array of results. Each result within the array will be a PHP StdClass object, allowing you to access the values of the results:
```php
foreach ($users as $user) {
         echo $user->name;
}
```
## Using Named Bindings
```php
$result = DB:select('select * from users where id = :id', ['id' => 1]);
```
# Running An Insert Statement
```php
DB::insert('insert into users (id, name) values (?, ?)', [1, 'Happy']);
```
# Running An Update Statement
 The number of rows affected by the statement will be returned:
```php
$affected = DB::update('update users set name = 'Helen' where id = ?', [1]);
```
# Running A Delete Statement
The number of rows affected will be returned:
```php
$deleted = DB::delete('delete from users where id = ?',[1]);
```
# Running A General Statement
Some database statements do not return any value. For these types of operations, you may use the  statement method on the DB facade:
```php
DB::statement('drop table users');
```
# Database Transactions

(Need more researching... To be continue)

The transaction method on the DB facade to run a set of operations within a database transaction. If an exception is thrown within the transaction Closure, the transaction will automatically be rolled back. If the Closure executes successfully, the transaction will automatically be committed. You don't need to worry about manually rolling back or committing while using the transaction method:
```php
DB::transaction(function () {
    DB::table('users')->update(['votes' => 1]);
    DB::table('posts')->delete();
});
```
## Manually Using Transactions
If you would like to begin a transaction manually and have complete control over rollbacks and commits, you may use the beginTransaction method on the DB facade:
```php
DB::beginTransaction();
```
You can rollback the transaction via the rollBack method:
```php
DB::rollBack();
```
Lastly, you can commit a transaction via the commit method:
```php
DB::commit();
```