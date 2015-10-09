# Requirements
Larachan runs on Laravel 5 and has the same requirements.

* `PHP 5.5.9` or greater.
  * `php5-mcrypt` for bcrypt functions.
  * `php5-curl` for Stripe.
  * `php5-gd` for captcha codes and other image manipulation.

When installing from source,
* `composer`

# Installation
Infinity Next is currently below its first release version. When it is finished, a compiled archive will be available with an installation process. Right now, however, you must build it yourself and have access to a command line interface.

1. Pull the code and navigate to the directory where the `.env` file is.
2. Edit the `.env` to your liking. This is where you enter database details.
3. Issue the command `composer update` and wait as 3rd party libraries are added.
4. Issue the command `php artisan migrate` or `./artisan migrate`
5. Issue the command `php artisan db:seed` or `./artisan db:seed`
    * Take note of the Admin account password that will be created for you.
6. Optionally, if you would like CRON services for content pruning, add the Laravel CRON service provided in `crontab.txt`
7. Restart your PHP daemon, using a command such as `service apache2 restart` or `service php5-fpm restart`.

You should now have a `/test/` board. The admin account will be named `Admin`.