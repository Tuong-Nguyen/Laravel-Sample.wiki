# Table Structure
 Polymorphic relations allow a model to belong to more than one other model on a single association.
 For example: Imagine users of your application can "comment" both posts and videos. 
posts
    id - integer
    title - string
    body - text

videos
    id - integer
    title - string
    url - string

comments
    id - integer
    body - text
    commentable_id - integer
    commentable_type - string


