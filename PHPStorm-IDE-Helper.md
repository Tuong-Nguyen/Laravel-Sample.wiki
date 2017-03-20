Generate information for PHPStorm to understand the Laravel classes and give intellisense while typing code. This is a very good experience and cannot be missed.

## Install

`composer require barryvdh/laravel-ide-helper`

Add service provider to `providers` array in `config/app.php`

```php
Barryvdh\LaravelIdeHelper\IdeHelperServiceProvider::class,
```

Load database information

`composer require doctrine/dbal`

## Usage

* phpDoc generation for Laravel Facades

`php artisan ide-helper:generate`

It can be put in `composer.json` for re-generating after updating the packages

`"scripts":{`  
    `"post-update-cmd": [`  
        `"Illuminate\\Foundation\\ComposerScripts::postUpdate",`  
        `"php artisan ide-helper:generate",`  
        `"php artisan ide-helper:meta",`  
        `"php artisan optimize"`  
    `]`  
`},`  

* phpDoc generation for Models in app folder

`php artisan ide-helper:models -D app`

* Meta for Container instances (IoC)

`php artisan ide-helper:meta`

## Reference
[Laravel IDE helper](https://github.com/barryvdh/laravel-ide-helper)
