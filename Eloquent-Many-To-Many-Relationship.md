![ERD](https://github.com/Tuong-Nguyen/Laravel-Sample/blob/master/wiki/ERD.JPG)

## Define the relationship in Model classes: User and Document

'Adjustment' table is used when defining the relationship. If we do not specify, _the convention is 'entity1_entity2' - the name is in ascending order (ex: User and Document will be document_user)._

```php
class Document extends Model
{
    // ...
    /**
     * Relation to Users who have updated the document
     * @return BelongsToMany
     */
    public function users()
    {
        return $this->belongsToMany('App\User', 'adjustments')->withTimestamps();
    }
    // ...
}

class User extends Authenticatable
{
    // ...
    public function documents()
    {
        return $this->belongsToMany("App\Document", 'adjustments')->withTimestamps();
    }
    // ...
```

## Define DB schema
Create relationship between User-Adjustment and Document-Adjustment, foreign keys are defined with Delete cascading.

```php
class Adjustment extends Migration
{
    /**
     * Run the migrations.
     *
     * @return void
     */
    public function up()
    {
        Schema::create('adjustments', function (Blueprint $table){
            $table->increments('id');

            $table->integer('user_id')->unsigned()->index();
            // foreign key
            $table->foreign('user_id')->references('id')->on('users')->onDelete('cascade');

            $table->integer('document_id')->unsigned()->index();
            // foreign key
            $table->foreign('document_id')->references('id')->on('documents')->onDelete('cascade');

            $table->timestamps();
        });
    }

    /**
     * Reverse the migrations.
     *
     * @return void
     */
    public function down()
    {
        Schema::dropIfExists('adjustments');
    }
}
```

## Add relationship between 2 entities
**attach** method is used for adding the relationship between 2 entities.

```php
class Document extends Model
{
    function updateByUser(array $info, User $user)
    {
        $this->update($info);

        // save relationship
        $this->users()->attach($user);
    }
}
```

**sync** method is used for setting the relationship between 2 entities: remove what are not in the listed and add what are in the list.

```php
class Document extends Model
{
    function updateByUser(array $info, User $user)
    {
        $this->update($info);

        // save relationship
        $this->users()->sync($user);
    }
}
```

## Test example

```php
class DocumentTest extends TestCase
{
    use DatabaseTransactions;

    /**
     * @test
     */
    public function User_is_recorded_when_he_edits_a_document()
    {
        $document = factory(Document::class)->create();
        $user = factory(User::class)->create();

        $document->updateByUser(['title' => 'New Title'], $user);

        $this->assertEquals(1, $user->documents()->count());
    }
}
```

## Example

[Full Example with UI](https://github.com/Tuong-Nguyen/Laravel-Sample/wiki/Many-to-many-relationship-in-Laravel)