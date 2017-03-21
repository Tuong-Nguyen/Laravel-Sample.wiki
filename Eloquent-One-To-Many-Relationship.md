An user can create many Article

## Define relationship in Model

```php
class User extends Authenticatable
{
    /**
     * Relation to many articles
     * @return \Illuminate\Database\Eloquent\Relations\HasMany
     */
    public function articles()
    {
        return $this->hasMany('App\Article');
    }
}

class Article extends Model
{
    // ...

    /**
     * Relationship to an user
     * @return \Illuminate\Database\Eloquent\Relations\BelongsTo
     */
    public function user()
    {
        return $this->belongsTo('App\User');
    }

    // ...
}
```

By convention 'user_id' field is added into Article class
 
## Add a column 'user_id' to Article table and a foreign key

```php
class AddArticleUserRelationship extends Migration
{
    /**
     * Run the migrations.
     *
     * @return void
     */
    public function up()
    {
        Schema::table('articles', function (Blueprint $table) {
            $table->addColumn('integer', 'user_id')->unsigned();
            $table->foreign('user_id')->references('id')->on('users')->onDelete('cascade');
        });
    }

    /**
     * Reverse the migrations.
     *
     * @return void
     */
    public function down()
    {
        Schema::table('articles', function (Blueprint $table){
           $table->removeColumn('user_id');
        });
    }
}

```

## Update data with relationship

'user_id' is used for setting user id to article object.

```php
        $article = new Article;
        $article->title = 'title';
        $article->user_id = $user->id;
        $article->save();
```