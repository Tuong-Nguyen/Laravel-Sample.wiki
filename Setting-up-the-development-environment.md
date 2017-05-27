## Homestead environment
Homestead is a vagrant virtual machine which contains softwares for running an web application (such as: database - web server ...).  
We can use it for running a Laravel web application.

[Setup PHP development environments with Laravel homestead using Virtualbox provider](https://github.com/Tuong-Nguyen/Laravel-Sample/wiki/Setup-PHP-development-environments-with-Laravel-homestead-using-Virtualbox-provider)

## PHPStorm IDE

PHPStorm IDE is very good for developing PHP application.

[PHPStorm Intellisense for Laravel libraries](https://github.com/Tuong-Nguyen/Laravel-Sample/wiki/PHPStorm-IDE-Helper)  
[Debug Laravel application on Homestead using PHPStorm](https://github.com/Tuong-Nguyen/Laravel-Sample/wiki/PhpStorm---Debug-Homestead)  


## Setup environment for a Laravel project on GitHub
GitHub is a GIT repository. Here are steps to set up development environment for a Laravel project on GitHub:  
* In Homestead share folder "Code", clone the project from GitHub.  
* In Homestead.yaml, add a site map for the new web application and point to correct project folder
```yaml
sites:
    - map: food-nutritions.app
      to: /home/vagrant/Code/food-nutritions/public
```
* Run `vagrant provision` for applying the new configuration
* Copy app/.env.example to app/.env 
* ssh to Homestead and move to the project folder
* Run `composer install` to install libraries.
* Check the web application by running: `http://[homestead's IP]`