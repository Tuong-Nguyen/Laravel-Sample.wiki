## Benefits
- Creating schema and data for DB using code
- Can be managed using source control
- Database can be evolved along with the application

## Usage

Create a migration:
`php artisan make:migration [name] --table=[table Name]`

up method: `php artisan migrate`
down method: `php artisan migrate:rollback`

### Example
A migration for creating NewsArticle table

```php
class CreateNewsarticlesTable extends Migration
{
    /**
     * Run the migrations.
     *
     * @return void
     */
    public function up()
    {
        Schema::create('newsarticles', function (Blueprint $table) {
            $table->increments('id');
            $table->string('title');
            $table->text('content');
            $table->timestamps();
            $table->timestamp('published_date');
        });
    }

    /**
     * Reverse the migrations.
     *
     * @return void
     */
    public function down()
    {
        Schema::dropIfExists('newsarticles');
    }
}
```

A migration for adding Excerpt column to this table

```php
class AddExcerptColumnToNewsarticlesTable extends Migration
{
    /**
     * Run the migrations.
     *
     * @return void
     */
    public function up()
    {
        Schema::table('newsarticles', function (Blueprint $table) {
            $table->text('excerpt')->nullable();
        });
    }

    /**
     * Reverse the migrations.
     *
     * @return void
     */
    public function down()
    {
        Schema::table('newsarticles', function (Blueprint $table) {
            $table->dropColumn('excerpt');
        });
    }
}
```

## Migration table
This table is used for tracking migrations on the Database 

## Installation

For dropping column:

`composer require Doctrine/dbal`
