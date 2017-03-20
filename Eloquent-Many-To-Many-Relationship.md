![ERD](https://github.com/Tuong-Nguyen/Laravel-Sample/blob/master/wiki/ERD.JPG)

## Define the relationship in Model classes: User and Document

'Adjustment' table is used when defining the relationship. If we do not specify, the convention is 'entity1_entity2' - the name is in ascending order (ex: User and Document will be document_user).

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
attach method is used for storing the relationship between 2 entities.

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

## Example testing

[Full Example with UI](https://github.com/Tuong-Nguyen/Laravel-Sample/wiki/Many-to-many-relationship-in-Laravel)