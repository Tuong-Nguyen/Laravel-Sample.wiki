# One To Many Polymorphic Relations
## Table Structure
 Polymorphic relations allow a model to belong to more than one other model on a single association.
 For example: Imagine users of your application can "comment" both posts and videos. 
posts.
![Polymorphic_Relationship_One_To_Many](https://github.com/Tuong-Nguyen/Laravel-Sample/blob/master/wiki/Pholymorphic_Relationship_One_To_Many.png)

## Model Structure

```php
class Comment extends Model
{
    /**
     * Get all of the owning commentable models.
     */
    public function commentable()
    {
        return $this->morphTo();
    }
}

class Post extends Model
{
    /**
     * Get all of the post's comments.
     */
    public function comments()
    {
        return $this->morphMany('App\Comment', 'commentable');
    }
}

class Video extends Model
{
    /**
     * Get all of the video's comments.
     */
    public function comments()
    {
        return $this->morphMany('App\Comment', 'commentable');
    }
```
## Retrieving Polymorphic Relations
```php
$post = App\Post::find(1);

foreach ($post->comments as $comment) {
    //
}
```
# Many To Many Polymorphic Relations
## Table Structure
 Example: A blog Post and Video model could share a polymorphic relation to a Tag model. 
![Polymorphic_Relationship_Many_To_Many](https://github.com/Tuong-Nguyen/Laravel-Sample/blob/master/wiki/Polymorphic_Relationships_Many_To_Many.png)
## Model Structure
```php
class Post extends Model
{
    /**
     * Get all of the tags for the post.
     */
    public function tags()
    {
        return $this->morphToMany('App\Tag', 'taggable');
    }
```
## Defining The Inverse Of The Relationship
```php
class Tag extends Model
{
    /**
     * Get all of the posts that are assigned this tag.
     */
    public function posts()
    {
        return $this->morphedByMany('App\Post', 'taggable');
    }

    /**
     * Get all of the videos that are assigned this tag.
     */
    public function videos()
    {
        return $this->morphedByMany('App\Video', 'taggable');
    }
```
## Retrieving The Relationship

```php
$post = App\Post::find(1);

foreach ($post->tags as $tag) {
    //
}
$tag = App\Tag::find(1);

foreach ($tag->videos as $video) {
    //
}
```



