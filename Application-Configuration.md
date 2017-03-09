Settings for web application (such as: environment (local - test - production - ...), database connection, ...) can be done with **Environment Configuration** or **Configuration**.

## Environment Configuration:
They are defined in .env and .env.example.
Even though .env.example is not used, all settings must be done here for reference. On dev machine, this file should be cloned to .env and updated accordingly.

### Retrieving the environment configuration

`env("APP_DEBUG", false)`

First argument: setting name
Second argument: default value if the setting is not defined.

_Special for APP_ENV  _
  
    `# Get value from App facade:`  
    `$environment = App::environment()`  
    
    `# Check value (true if it is 'local' or 'staging'`  
    `App:environment('local', 'staging')`

## Configuration
They are defined in files in Configuration folder; such as: app.config, database.config

### Accessing values

    ```
    // Get value of timezone from app.config file
    $value = config('app.timezone')

    // Set value
    config(['app.timezone' => 'American/Chicago']);
    ```
