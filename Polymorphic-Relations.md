# Table Structure
 Polymorphic relations allow a model to belong to more than one other model on a single association.
 For example: Imagine users of your application can "comment" both posts and videos. 
posts.
![Polymorphic_Relationship_One_To_Many](https://github.com/Tuong-Nguyen/Laravel-Sample/blob/master/wiki/Pholymorphic_Relationship_One_To_Many.png)

# Model Structure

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


