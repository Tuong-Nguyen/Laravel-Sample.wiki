# XDebug Configuration
## Install XDebug
### Windows
https://xdebug.org/download.php
### Mac
Search for xDebug
`brew search xdebug`
Install xDebug
`brew install homebrew/php/php71-xdebug`
## Configure XDebug
Specify php.ini with command
`php --ini`
Edit php.ini file and add following section

> [xdebug]  
> ; xdebug location 
> zend_extension="/usr/local/Cellar/php71-xdebug/2.5.1/xdebug.so"  
> xdebug.remote_enable=1  
> xdebug.remote_host=localhost  
> xdebug.remote_port=9000  
> xdebug.remote_autostart=1  
> xdebug.profiler_enable=1  
> xdebug.profiler_output_dir="/usr/local/Cellar/tmp"  
> xdebug.idekey=PHPSTORM

## Configure XDebug on PHPStorm
Restart PHPStorm, open Preference section.  
Select Languages and Frameworks > PHP.  
Click `...` for CLI Interpreter.  
Click Add and select PHP.  

## Debug a PHP script
On a PHP Script - Select Run > Debug and select the script to debug it.