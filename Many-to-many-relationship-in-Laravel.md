# Description
Create a page that displays Document details with adjustments made by users

![ERD](https://github.com/Tuong-Nguyen/Laravel-Sample/blob/master/wiki/ERD.JPG)

# Steps
* Create models with migration option: User, Document, Adjustment
```
php artisan make:model User -m
```

* Update migration files at `/database/migrations/yyyy_mm_dd_hhmmyy_create_xxx_table.php`
```php
    public function up()
    {
        Schema::create('users', function (Blueprint $table) {
            $table->increments('id');
            $table->string('name');
            $table->string('email')->unique();
            $table->timestamps();
        });
    }
```

```php
    public function up()
    {
        Schema::create('documents', function (Blueprint $table) {
            $table->increments('id');
            $table->string('title');
            $table->string('body');
            $table->timestamps();
        });
    }
```

```php
    public function up()
    {
        Schema::create('adjustments', function (Blueprint $table) {
            $table->increments('id');
            $table->integer('user_id')->index()->unsigned();
            $table->integer('document_id')->index()->unsigned();
            $table->timestamps();
        });
    }
```

* Generate data for User and Document  
[Generate data using Tinker](https://github.com/Tuong-Nguyen/Laravel-Sample/wiki/How-to-generate-data-using-Tinker-in-Laravel)


* Create DocumentsController
```
php artisan make:controller DocumentsController
```
Return a view with `$document`
```php
    public function show(Document $document)
    {
        return view('document')->withDocument($document);
    }
```

* Update routes at `/routes/web.php`
```php
Route::get('documents/{document}', 'DocumentsController@show');
```

* Update `Document` model to get `adjustments` list
```php
    public function adjustments()
    {
        return $this->belongsToMany(User::class, 'adjustments')
            ->withTimestamps()
            ->latest('pivot_updated_at');
    }
```
`withTimestamps()`: pivot table to have automatically maintained created_at and updated_at timestamps

`latest('pivot_updated_at')`: data is ordered descending by `updated_at` field of `pivot` table

* Use `tinker` to add some adjustment
```php
>>> $user = App\Model\User::find(2);
=> App\Model\User {#702
     id: 2,
     name: "lnthao",
     email: "lnthao@tma.com.vn",
     remember_token: null,
     created_at: "2017-03-13 08:17:28",
     updated_at: "2017-03-13 08:17:28",
   }
>>> $document
=> App\Model\Document {#697
     id: 1,
     title: "Natus sit adipisci facere est assumenda voluptatem.",
     body: "Sed ut qui aut tempora ut. Quam cumque quam autem nesciunt rerum eveniet quasi. Dolorem et qui dolore.",
     created_at: "2017-03-13 07:12:28",
     updated_at: "2017-03-13 07:12:28",
     adjustments: Illuminate\Database\Eloquent\Collection {#694
       all: [
         App\Model\User {#693
           id: 1,
           name: "nctuong",
           email: "nctuong@tma.com.vn",
           remember_token: "CRWhOKvAvRKenDKvYQz6NQKDoBRoVoOuIHsKhyNzCKSk5sAhSHMVkBcN3i8F",
           created_at: "2017-03-13 07:30:00",
           updated_at: "2017-03-13 07:30:00",
           pivot: Illuminate\Database\Eloquent\Relations\Pivot {#698
             document_id: 1,
             user_id: 1,
             created_at: "2017-03-13 07:54:10",
             updated_at: "2017-03-13 07:54:10",
           },
         },
       ],
     },
   }
>>> $document->adjustments()->attach($user->id);
=> null
```

* Create view at `/resources/views/document.blade.php`
```php
@extends('layouts.app')

@section('content')
    <div class="container" ng-controller="userController">
        <div class="row">
            <div class="panel panel-default">
                <div class="panel-heading">
                    <h2>{{ $document->title }}</h2>
                </div>

                <div class="panel-body">
                    <div class="container-fluid">
                        <div> {{ $document->body }}</div>
                        <hr />
                        <ul>
                            <tbody>
                            @foreach($document->adjustments as $user)
                                <li>
                                    {{ $user->email }} on {{ $user->pivot->updated_at->diffForHumans() }}
                                </li>
                            @endforeach
                        </ul>
                    </div>
                </div>
            </div>
        </div>
    </div>
@endsection
```
`diffForHumans()`: getting "time ago" from a timestamp

# Browse the page
https://telkomsel.com/documents/1

# Next
[Record data changes](https://github.com/Tuong-Nguyen/Laravel-Sample/wiki/Eloquent-Record-Data-Changes)

