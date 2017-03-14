```php
//hello world
$this->test();
```

# Run Test

`php artisan dusk`

## Dusk environment
Create .env.dusk.{environment} with correct settings for running tests.
Dusk will replace .env with this file when it runs then it rolls back the .env

_Note_: Run Dusk with explicit environment
`php artisan dusk --env=local`

# Add a Test

`php artisan dusk:make LoginUser`

# Interactive with Elements

Laravel Dusk identifies an element using **CSS Selector**.

```php
// Click on an Element
$browser->clickLink($linkText);

// Element Value
// Retrieve the value...
$value = $browser->value('selector');

// Set the value...
$browser->value('selector', 'value');

// Retrieve element's text
$value = $browser->text('selector');

// Retrieve element's Attribute
$value = $browser->attribute('selector');

// Form: name - value
// input text
$browser->type('email', 'taylor@laravel.com');
$browser->clear('email');

// Dropdown box
$browser->select('size', 'Large');
$browser->select('size'); // random value

// Checkbox
$browser->check('terms');
$browser->uncheck('terms');

// Radio button
$browser->radio('version', 'php7');

// Attach file: file input element
$browser->attach('photo', __DIR__.'/photos/me.png');

// Keyboard
$browser->keys('selector', ['{shift}', 'taylor'], 'otwell');
$browser->keys('.app', ['{command}', 'j']);

// Mouse
$browser->click('.selector'); // Click
$browser->mouseover('.selector'); // Mouse over

$browser->drag('.from-selector', '.to-selector'); // Drag-drop
$browser->dragLeft('.selector', 10);
$browser->dragRight('.selector', 10);
$browser->dragUp('.selector', 10);
$browser->dragDown('.selector', 10);
```

### Scoping Selector

Select element inside an element
 
```php
$browser->with('.table', function ($table) {
    $table->assertSee('Hello World')
          ->clickLink('Delete');
});
```

### Wait

```php

$browser->pause(1000);

// Wait a maximum of five seconds for the selector...
$browser->waitFor('.selector');
$browser->waitFor('.selector', 1); // Wait a maximum of one second for the selector...

$browser->waitUntilMissing('.selector');
$browser->waitUntilMissing('.selector', 1);

// Wait for modal dialog - scope in this modal
$browser->whenAvailable('.modal', function ($modal) {
    $modal->assertSee('Hello World')
          ->press('OK');
});

// Wait for the text
$browser->waitForText('Hello World');
$browser->waitForText('Hello World', 1);

// Wait for the link
$browser->waitForLink('Create');
$browser->waitForLink('Create', 1);

// Wait for Javascript expression to be true...
$browser->waitUntil('App.dataLoaded');
$browser->waitUntil('App.data.servers.length > 0');
$browser->waitUntil('App.data.servers.length > 0', 1);
```

### Assertion
[Assertions](https://laravel.com/docs/5.4/dusk#available-assertions)

## Page Object Model

Generate a page:
`php artisan dusk:page Login`

### url method
Used for navigating to the page

```php
/**
 * Get the URL for the page.
 *
 * @return string
 */
public function url()
{
    return '/login';
}
```

### assert method
Used for checking the page is the correct one.

```php
/**
 * Assert that the browser is on the page.
 *
 * @return void
 */
public function assert(Browser $browser)
{
    $browser->assertPathIs($this->url());
}
```

### navigate to a Page

```php
$browser->visit(new Login);
```

```php
$browser->visit('/dashboard')
        ->clickLink('Create Playlist')
        ->on(new CreatePlaylist)
        ->assertSee('@create');
```

### elements method

```php
/**
 * Get the element shortcuts for the page.
 *
 * @return array
 */
public function elements()
{
    return [
        '@email' => 'input[name=email]',
    ];
}
```

Short-cut access the element

```php
$browser->type('@email', 'taylor@laravel.com');
```
Global element shortcuts - Page class

```php
/**
 * Get the global element shortcuts for the site.
 *
 * @return array
 */
public static function siteElements()
{
    return [
        '@element' => '#selector',
    ];
}
```

### Page methods

Use for creating common actions on the page

```php
class Dashboard extends Page
{
    // Other page methods...

    /**
     * Create a new playlist.
     *
     * @param  \Laravel\Dusk\Browser  $browser
     * @param  string  $name
     * @return void
     */
    public function createPlaylist(Browser $browser, $name)
    {
        $browser->type('name', $name)
                ->check('share')
                ->press('Create Playlist');
    }
}
```

Calling the Page method - the $browser parameter is passed in automatically

```php
$browser->visit(new Dashboard)
        ->createPlaylist('My Playlist')
        ->assertSee('My Playlist');
```
## 
# API Reference 
[Laravel Dusk](https://laravel.com/docs/5.4/dusk)