Illuminate/HTML is a library which helps us to build HTML easier

### Install

`composer require Illuminate/html`

Add service provider and facades in Config\app.config

```php

  'providers' => [
    // ...
    Collective\Html\HtmlServiceProvider::class,
    // ...
  ],

 'aliases' => [
    // ...
      'Form' => Collective\Html\FormFacade::class,
      'Html' => Collective\Html\HtmlFacade::class,
    // ...
  ],
```

### Usage

```php
{!! Form::open(['url' => 'foo/bar']) !!}
    echo Form::label('email', 'E-Mail Address');
    echo Form::label('email', 'E-Mail Address', ['class' => 'awesome']);
{!! Form::close() !!}
```

### Reference
[LaravelCollective\Html](https://laravelcollective.com/docs/5.3/html)