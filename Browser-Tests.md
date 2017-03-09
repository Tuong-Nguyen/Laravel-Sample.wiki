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

_Note:_ for Homestead we need to start the XVFB for running Chrome  
`Xvfb -ac :0 -screen 0 1280x1024x16 &`

# Setup Chrome browser on Homestead

    `# makes sure all your repos are up to date`
    `sudo apt-get update`
    
    `# chrome dependencies I think`
    `sudo apt-get -y install libxpm4 libxrender1 libgtk2.0-0 libnss3 libgconf-2-4`
    
    `# chromium is what I had success with on Codeship, so seemed a good option`
    `sudo apt-get install chromium-browser`
    
    `# XVFB for headless applications`
    `sudo apt-get -y install xvfb gtk2-engines-pixbuf`
    
    `# fonts for the browser`
    `sudo apt-get -y install xfonts-cyrillic xfonts-100dpi xfonts-75dpi xfonts-base xfonts-scalable`
    
    `# support for screenshot capturing`
    `sudo apt-get -y install imagemagick x11-apps`
