Create a new folder where your future application should live. For example:

`/var/www/vhosts $> mkdir faulancer`

Then change to this directory and install the dependencies via composer:

`/var/www/vhosts $> cd faulancer`

If you dont have composer, install it:

`/var/www/vhosts/faulancer $> curl -s https://getcomposer.org/installer | php`

Finally install the dependencies via composer:

`php composer.phar require floknapp/faulancer dev-master`

