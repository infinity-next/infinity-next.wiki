# Requirements
Larachan runs on Laravel 5 and has the same requirements.

* `PHP 5.5.9` or greater.
  * `php5-mcrypt` for bcrypt functions.
  * `php5-curl` for Stripe.
  * `php5-gd` for captcha codes and other image manipulation.

When installing from source,
* `composer`

# Installing source code on GNU/Linux 
Infinity Next is currently below its first release version. When it is finished, a compiled archive will be available with an installation process. Right now, however, you must build it yourself and have access to a command line interface.

1. Pull the code and navigate to the directory where the `.env` file is.
2. Edit the `.env` to your liking. This is where you enter database details.
3. Issue the command `composer update` and wait as 3rd party libraries are added.
4. Issue the command `php artisan migrate`
5. Issue the command `php artisan db:seed`
    * Take note of the Admin account password that will be created for you.
6. Optionally, if you would like CRON services for content pruning, add the Laravel CRON service provided in `crontab.txt`
7. Restart your PHP daemon, using a command such as `service apache2 restart` or `service php5-fpm restart`.

You should now have a `/test/` board. The admin account will be named `Admin`.

# Pretty URLs

## Apache
```
<VirtualHost *:80>
	# Accepts http://infinity.next or any subdomain.
	ServerName	infinity.next
	ServerAlias	*.infinity.next
	
	# /var/www/next is where the composer.phar and all other directories are listed.
	# This will be different based on how your webserver is set up.
	# DocumentRoot must be the /public/ directory.
	DocumentRoot /var/www/next/public
	
	# index.php is our front-end controller.
	# All requests must go through it.
	DirectoryIndex	index.php
	
	# XSendFile is an OPTIONAL module, but I strongly suggest installing it.
	# Without XSendFile, PHP has to serve your files, which is slow and consumes
	# many more resources than XSendFile would.
	XSendFile	On
	# XSendFile utilizes contents in your /storage/ directory.
	XSendFilePath	/var/www/next/storage
</VirtualHost>
```