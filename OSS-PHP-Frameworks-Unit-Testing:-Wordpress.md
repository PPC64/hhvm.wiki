Wordpress is one of the most popular blog and website creating platforms on the internet.

## Source Download

Download the source via SVN from [trunk](http://develop.svn.wordpress.org/trunk/)

We used the latest master svn branch found in the [official testing repository from Wordpress instructions](http://make.wordpress.org/core/handbook/automated-testing/). The command we ran to obtain the source was:

```bash
svn co http://develop.svn.wordpress.org/trunk/ wordpress-develop
```


## Official Testing Documentation

The documentation to run the unit tests are found here: https://github.com/kurtpayne/wordpress-unit-tests/blob/master/README.md, with some other information found here: http://make.wordpress.org/core/handbook/automated-testing/

Below are some additional steps we took to get the tests running correctly.


## Initial Setup

In order to run the Wordpress unit tests successfully, make sure you have [HHVM, Composer and other basic packages ready to go](https://github.com/facebook/hiphop-php/wiki/OSS-PHP-Frameworks-Unit-Testing:-General).

Some initial configuration is required for Wordpress, particularly around a sample database and dependencies. 

### Git Repository

In order to keep track of any possible code changes needed to allow the unit tests to run, we created a local git repository. From the `wordpress-unit-tests` root, we ran the following from the command line:

```bash
vim .gitignore # add build/ and .svn to this
git init
git add .
```

### Sample Database

A sample database is necessary to run the unit tests. We used MySQL to setup the sample database. There are many links online to help install MySQL on CentOS 6. Here is one: <http://centoshelp.org/servers/database/installing-configuring-mysql-server/> 

Run the something similar to the following SQL commands to create the sample database:

```sql
CREATE DATABASE wp_tests;
CREATE USER 'wptestuser'@'127.0.0.1' IDENTIFIED BY 'mypass';
GRANT ALL PRIVILEGES ON wp_tests.* TO 'wptestuser'@'127.0.0.1';
GRANT CREATE, DROP, FILE ON *.* TO 'wptestuser'@'127.0.0.1';
CREATE USER 'wptestuser'@'localhost' IDENTIFIED BY 'mypass';
GRANT ALL PRIVILEGES ON wp_tests.* TO 'wptestuser'@'localhost';
GRANT CREATE, DROP, FILE ON *.* TO 'wptestuser'@'localhost';
```

And then from the root directory, copy the file `wp-tests-config-sample.php` to `wp-tests-config.php`. In `wp-tests-config.php`, change the following lines to look something similar as:

```php
define( 'DB_NAME', 'wp_tests' );
define( 'DB_USER', 'wptestuser' );
define( 'DB_PASSWORD', 'abcd1234' );
define( 'DB_HOST', '127.0.0.1' );
define( 'DB_CHARSET', 'utf8' );
define( 'DB_COLLATE', '' );
```

### Dependencies

The Wordpress unit tests did not have any required composer-based dependencies. However, in order to run the tests, we had to patch the unit test source code. Without the following patches, we would get fatals such as 

```bash
HipHop Fatal error: Call to undefined method WP_Dependencies::add_deps from context Tests_Dependencies in /data/users/joelm/php-open-source-projects/wordpress-develop/tests/phpunit/tests/dependencies.php on line 146
```

Here are the patches we had to add to the source code:

<pre>
http://core.trac.wordpress.org/attachment/ticket/22229/js-plurals.diff
http://core.trac.wordpress.org/raw-attachment/ticket/22435/export-api.diff
http://core.trac.wordpress.org/raw-attachment/ticket/22300/map_deep.diff
</pre>

To add a patch, follow enter these at the command line from the `wordpress-unit-tests` root directory:

```bash
cd wordpress
wget http://core.trac.wordpress.org/raw-attachment/ticket/22229/js-plurals.diff
patch -p0 -i js-plurals.diff
```

Perform the above commands for all necessary patches.


## Running the Tests

We [used our `phpunit` binary to run the unit tests](https://github.com/facebook/hiphop-php/wiki/OSS-PHP-Frameworks-Unit-Testing:-General#phpunit). To run the Wordpress unit tests, use the following command from the root `wordpress-unit-tests` directory:

    `hhvm [path-to-vendor-parent]/vendor/bin/phpunit`


## Fatals

### DOMDocument

Wordpress had one fatal in its unit testing.

```bash
HipHop Fatal error: Object does not implement ArrayAccess in /data/users/joelm/php-open-source-projects/wordpress-tests/tests/import/parser.php on line 154  (and 179)
```

The fatal was a little misleading because it has nothing really to do with `ArrayAccess`. The fact is that an Error Object was passed back to a caller of an XML-type method and tried to be used as an array. 

The problem is that we are setting `DomDocument::doctype` when Zend isn't.

Here is some test code:

```php
<?php
$file = "crazy-cdata-escaped.xml";
$dom = new DOMDocument();
$success = $dom->loadXML( file_get_contents( $file ) );
$dt = $dom->doctype;
var_dump($dom->doctype);
var_dump(isset($dom->doctype));
```

_HHVM OUTPUT:_

```php
NULL
bool(true)
```

_ZEND OUTPUT:_

```php
NULL
bool(false)
```

We had to use our ["get around fatal"](https://github.com/facebook/hiphop-php/wiki/OSS-PHP-Frameworks-Unit-Testing:-General#dealing-with-fatals) mechanism on lines 154 and 179 of:

`tests/import/parser.php`


## Failures and Errors

After getting through the fatals, there were errors and failures in functionality, which we will get to soon.


## Call To Action

We believe have fixed the problem that caused the `DOMDocument` fatal. Now it is time to focus on the failures. 