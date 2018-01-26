# PHPunit
First time you run PHPunit (click run on any of the files in tests) it will try to scare you with a big dialog box
If you already setup a PHP cli interpreter then just click the Fix button and you should be done.
Otherwise follow the **Add a PHP interpreter** section then select the new interpreter.

## Writing unit tests
I'll probably hook you up with examples later, just remind me. 

For now you can start by taking a look at files in your `{PROJECT_PATH}\tests\` folder

# Setting up XDebug with PHPStorm
We'll be mostly using the laravel debugbar and PHPunit because we need CI on our code but its
nice to be able to quickly debug things with breakpoints like any non-web language, so we'll be
installing xDebug do deal with it. 
## Getting the library
1. Download the appropriate version of [xDebug](https://xdebug.org/download.php) (Yours should be 7.2 64bit VC15 TS) [click here for direct link](https://xdebug.org/files/php_xdebug-2.6.0RC1-7.2-vc15-x86_64.dll)
2. Move it into your php path inside the ext folder : `{LARAGON_INSTALL}\bin\php\{some_php_version}\ext\`
3. Rename it to simply `php_xdebug.dll`

## Changes to php.ini 
1. Open Laragon's menu > PHP and choose php.ini
2. Copy & Paste these lines to the bottom of the file
    ```
       [XDebug]
       xdebug.remote_enable = 1
       xdebug.remote_handler = "dbgp"
       xdebug.remote_host = "127.0.0.1"
    ```
3. Finally Restart Laragon and enable xdebug in Menu > PHP > Extentions.

**Quick test :**
open the window you saw in the [PHP interpreter section](https://github.com/alexstojda/SOEN341/wiki/Installation-Instructions#add-a-php-interpreter-php-cli) and refresh your interpreter, it should now say you have xdebug 2.6.0rc1 installed as your debugger. ![debugger](http://oi64.tinypic.com/53qvbo.jpg)

## Configure PHPStorm to work with xDebug *--the proper way*
1. Open Run > Edit Configurations
2. Click +, choose PHP Web Application and write the start url as `http://soen341.oo`
3. Click on the 3 dots near server
    - Add a new entry as [name wtvr] with host `localhost` on port `80` with `XDebug`
    - Ignore path mapping, we're local
4. Back in PHP Web App config choose your new server
5. You can now run debug which will open a new XDebug session and send you to the index page.

Add breakpoints as you wish, dig through objects and step through as much as your heart desires.
  
## Setup autostart xDebug with PHPStorm *--the easy way*
You can tell PHPStorm to listen for incoming PHP Debug connections so you won't have to always run the file manually and navigate to the correct page.
1. Copy & paste these extra lines to the bottom of your php.ini 
 ```
       xdebug.remote_autostart = 1
       xdebug.idekey = "PHPSTORM"
```
2. In PHPStorm, find the Tools dropdown > DBGp proxy > Configure
3. Use the ide key `PHPSTORM`, host `localhost`, and port `9000`.
4. In the Run dropdown toogle the Start Listening to PHP Debug Connections at the bottom of the menu

You can now set your breakpoints then switch to the browser and navigate to the pages you want, 
PHPstorm will pop up on its own when the server hits your breakpoints.
