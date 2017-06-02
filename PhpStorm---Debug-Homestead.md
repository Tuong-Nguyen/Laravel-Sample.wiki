# Introduction

Laravel web project is running on Homestead machine but the PHPStorm IDE is running on local machine. We need to debug the Laravel web project from PHPStorm.

# How to:
XDebug is used for debugging Laravel web application.

## Install the plugin on the browser:
- [Xdebug Helper](https://chrome.google.com/webstore/detail/xdebug-helper/eadndfjplgieldjbigjakmdgkmoaaaoc) for Chrome.
- [The easiest Xdebug](https://addons.mozilla.org/en-US/firefox/addon/the-easiest-xdebug/) for Firefox.
- [Xdebug Toggler](https://github.com/benmatselby/xdebug-toggler) for Safari.
- [Xdebug launcher](https://addons.opera.com/addons/extensions/details/xdebug-launcher/?display=en) for Opera.

## Configure the plugin
On browser, configure the plugin by setting "IDE key" to "PhpStorm"
![Configure XDebug Helper](https://github.com/thaoln87/food-nutritions/blob/food_creation_view/wiki_images/XDebug%20Helper%20-%20IDE%20key%20config%20-%20Chrome.png)

## Setup for `artisan serve` 
Homestead uses NGINX web server to run Laravel project (/home/vagrant/Code/food-nutritions/**public**). This is deployed version and cannot be used for debugging.  

Enable XDebug remote debugging for PHP CLI used by `artisan serve`:   

`sudo cp /etc/php/7.1/fpm/conf.d/20-xdebug.ini /etc/php/7.1/cli/conf.d/20-xdebug.ini`  
  
To debug Lavarel project, we need to start the web application using `artisan serve`: `artisan serve --host=0.0.0.0 --port=8080`.  
  
## PHPStorm configuration:
* Set PHP Interpreter:
    * File > Settings (Ctrl + Alt + S) - Languages & Frameworks > PHP > Click on `...` of CLI Interpreter
    * Add a remote PHP Interpreter to Homestead server.

![Add remote PHP Interpreter](https://github.com/thaoln87/food-nutritions/blob/food_creation_view/wiki_images/PHPStorm%20-%20Add%20Remote%20vagrant%20PHP%20Interpreter.png)  

![Add remote PHP Interpreter Result](https://github.com/thaoln87/food-nutritions/blob/food_creation_view/wiki_images/PHPStorm%20-%20Add%20Remote%20vagrant%20PHP%20Interpreter%20Result.png)  

## Debugging
* On PhpStorm, select `Run > Start Listening for PHP Debug Connections`
* Set breakpoints
* On Homestead, start `artisan serve --host=0.0.0.0 --port=8080`
* On Chrome, enable XDebug Helper, go to the page -> PHPStorm should stop at the breakpoint.

![Enable XDebug Helper](https://github.com/thaoln87/food-nutritions/blob/food_creation_view/wiki_images/XDebug%20Helper%20-%20Enable%20-%20Chrome.png)


## XDebug remote port
XDebug remote port on Homestead and PHPStorm must be the same:  
* Homestead: 
Check in file /etc/php/7.1/cli/conf.d/20-xdebug.ini  
xdebug.remote_port = 9000

* PHPStorm: Ctrl + Alt + S > Languages & Frameworks > PHP > Debug
![](https://github.com/thaoln87/food-nutritions/blob/food_creation_view/wiki_images/PHPStorm%20-%20Set%20XDebug%20Remote%20Port.jpg)

## PHPStorm - Break at first line in PHP scripts
When we are not sure what will be executed first - This option will stop at first line in PHP scripts.

![](https://github.com/thaoln87/food-nutritions/blob/food_creation_view/wiki_images/PHPStorm%20-%20Break%20at%20first%20line.jpg)



# Reference
[Debugging Laravel Apps on Homestead (PhpStorm + Xdebug + Postman setup)](http://blog.elenakolevska.com/debugging-laravel-on-homestead/)