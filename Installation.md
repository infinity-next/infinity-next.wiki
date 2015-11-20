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

# Webserver Configuration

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

## nginx
nginx is a little bit more complicated but a lot quicker than Apache. This is the `server {}` we use.

### server config in nginx
```
server {
	# Ports to listen to.
	listen 80; # HTTP
	listen [::]:80; # HTTP IPv6
	
	# Our main URL.
	server_name localhost;
	
	# The /public/ directory within your installation directory.
	# Do not point this at your root. It is a security risk.
	root /my/path/to/next/public;
	index index.php;
	
	# This routes localhost/attachments through a different directory.
	# This is important if you want to skip using php as a webserver, which you should.
	location /attachments {
		internal;
		# Yes, this must be an absolute path.
		# You're in for a bad time if it isn't.
		alias /my/path/to/next/storage/app/attachments;
	}
	
	# All requests become arguments to index.php
	# Unless they actually exist.
	location / {
			try_files /$uri /$uri/ /index.php$is_args$args;
	}
}
```

### php in nginx
nginx needs to be instructed how to open php files. If you do not do this, you will instead render index.php as text. You may insert these into your `server {}` directive directly, or you may add it to another config file next to `nginx.conf` and use `include fpm.conf;` instead to keep it tidy.

#### PHP-FPM
This works with PHP5 or PHP7. Be sure to check the `fastcgi_pass` so that it matches what you're actually using.

```
location ~ \.php$ {
	fastcgi_split_path_info ^(.+\.php)(/.+)$;
	
	include         fastcgi_params;
	fastcgi_index   index.php;
	fastcgi_param   SCRIPT_FILENAME $document_root$fastcgi_script_name;
	fastcgi_param   SERVER_NAME $host;
	fastcgi_pass    unix:/var/run/php5-fpm.sock;
	#fastcgi_pass    127.0.0.1:9000;
}
```

#### HHVM
[infinitydev.org](http://infinitydev.org) uses HHVM and it has never crashed, so I will say it's safe to use HHVM. Again, check your `fastcgi_pass` instructions to make sure they match what you have.

```
location ~ \.(hh|php)$ {
	include        fastcgi_params;
	fastcgi_keep_conn on;
	fastcgi_pass   unix:/var/run/hhvm/hhvm.sock;
	fastcgi_index  index.php;
	fastcgi_param  SCRIPT_FILENAME $document_root$fastcgi_script_name;
}
```

#### HHVM and FPM
If you're feeling particularly clever, this also works so that HHVM falls back to the slower FPM in the event of a crash.

```
location ~ \.(hh|php)$ {
	fastcgi_intercept_errors on;
	error_page 502 = @fallback;
	
	# Rest of HHVM config ...
}

location @fallback {
	# PHP-FPM config ...
}
```