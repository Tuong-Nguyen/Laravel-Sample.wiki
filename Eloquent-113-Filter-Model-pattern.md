# Description
There is a page that shows a list of lessons. The list is paginated and can be filter by URL query string.

For example: if url is https://telkomsel.com/lessons?popular&difficulty=intermediate, the lessons list is filtered by intermediate difficulty and order by views descending

# Steps
1. Create `Lesson` model and [migration](https://github.com/Tuong-Nguyen/Laravel-Sample/wiki/Migration)
2. [Generate](https://github.com/Tuong-Nguyen/Laravel-Sample/wiki/How-to-generate-data-using-Tinker-in-Laravel) lessons data
3. Add Lessons view page
4. Filter lessons list in `LessonsController`
```php
class LessonsController extends Controller
 {
     const ITEM_PER_PAGE = 15;
     public function index(Request $request)
     {
         $lessons = (new Lesson)->newQuery();
         if ($request->exists('popular')) {
             $lessons->orderBy('views', 'desc');
         }
         if ($request->has('difficulty')) {
             $lessons->where('difficulty', $request->difficulty);
         }
         
         return view('lesson', ['lessons' => $lessons->paginate(self::ITEM_PER_PAGE)]);
     }
 }
```

# Refactoring
Needs to define a pattern so that we have to define the filter rules only.

## Class diagram

![Model filter pattern diagram](https://github.com/Tuong-Nguyen/Laravel-Sample/blob/master/wiki/Model_Filter_Pattern.jpg)

* `QueryFilters` class: builds filters from `Request`'s params and return a `Builder` object
* `LessonFilters` class: uses Eloquent to define filter rules
* `Lesson` class: use scope query to execute the lesson's filters and return result.

## Implementation
* `QueryFilters` class
```php
class QueryFilters
{
    protected $request;
    protected $builder;

    public function __construct(Request $request)
    {
        $this->request = $request;
    }

    public function apply(Builder $builder)
    {
        $this->builder = $builder;
        foreach ($this->filters() as $name => $value) {
            if(method_exists($this, $name)) {
                call_user_func_array([$this, $name], array_filter([$value]));
            }
        }
        return $this->builder;
    }

    public function filters()
    {
        return $this->request->all();
    }
}
```

* `LessonFilters` class
```php
class LessonFilters extends QueryFilters
{
    public function popular($order = 'desc')
    {
        return $this->builder->orderBy('views', $order);
    }

    public function difficulty($level)
    {
        return $this->builder->where('difficulty', $level);
    }

    // ...
}
```

* `Lesson` class
```php
class Lesson extends Model
{
    public function scopeFilter($query, QueryFilters $filters)
    {
        return $filters->apply($query);
    }
}
```

* `LessonsController` class
```php
class LessonsController extends Controller
{
    const ITEM_PER_PAGE = 15;

    public function index(LessonFilters $filters)
    {
        return view('lesson', ['lessons' => Lesson::filter($filters)->paginate(self::ITEM_PER_PAGE)]);
    }
}
```

# Conclusion
Applying Filter Model pattern helps us build a data list page with filtering or searching easier. All things we need to do is define the rules :cake:.
