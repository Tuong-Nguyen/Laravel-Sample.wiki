## Setup **laravel/dusk**

### Install
`composer require laravel/dusk`

### Register DuskServiceProvider
In AppServiceProvider class, import class:  

`use Laravel\Dusk\DuskServiceProvider;`  

Update register function:  

`/**`  
 `* Register any application services.`  
 `*`  
 `* @return void`  
 `*/`  
`public function register()`  
`{`  
    `if ($this->app->environment('local', 'testing')) {`  
        `$this->app->register(DuskServiceProvider::class);`  
    `}`  
`}`  

### Install dusk into Web App
`php artisan dusk:install`  
This creates Browser folder in Tests folder and ExampleTests.
Set APP_URL in .env file with the URL used in the browser.

## Run tests
`php artisan dusk`