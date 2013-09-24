phpBB is a popular, free bulletin board system written in PHP.

## Source Download

Download the latest master branch from [Github](https://github.com/phpbb/phpbb3)

## Official Testing Documentation

The general documentation to run the phpBB unit tests are found here: <https://github.com/phpbb/phpbb3/blob/develop/tests/RUNNING_TESTS.md>

For the most part, we followed the instructions found in the phpBB testing documentation. Below are some additional steps we took to get the tests running correctly.

## Initial Setup

In order to run the phpBB unit tests successfully, make sure you have [HHVM, Composer and other basic packages ready to go](https://github.com/facebook/hiphop-php/wiki/OSS-PHP-Frameworks-Unit-Testing:-General).

Some initial configuration is required for phpBB, particularly around a sample database and dependencies. 

### Sample Database

A sample database is necessary to run the unit tests. We used MySQL to setup the sample database. There are many links online to help install MySQL on CentOS 6. Here is one: <http://centoshelp.org/servers/database/installing-configuring-mysql-server/> 

In MySQL

```SQL
CREATE DATABASE phpbb_tests;
CREATE USER 'phpbbuser'@'127.0.0.1' IDENTIFIED BY 'mypass';
GRANT ALL PRIVILEGES ON phpbb_tests.* TO 'phpbbuser'@'127.0.0.1';
GRANT CREATE, DROP, FILE ON *.* TO 'phpbbuser'@'127.0.0.1';
CREATE USER 'phpbbuser'@'localhost' IDENTIFIED BY 'mypass';
GRANT ALL PRIVILEGES ON phpbb_tests.* TO 'phpbbuser'@'localhost';
GRANT CREATE, DROP, FILE ON *.* TO 'phpbbuser'@'localhost';
```

Create `test_config.php` in tests direcotry

```php
<?php
$dbms = 'phpbb_db_driver_mysql';
$dbhost = '127.0.0.1';
$dbport = '3306';
$dbname = 'phpbb_tests';
$dbuser = 'phpbbuser';
$dbpasswd = 'mypass';
```

### Dependencies

We [used composer to install the dependencies](https://github.com/facebook/hiphop-php/wiki/OSS-PHP-Frameworks-Unit-Testing:-General#composer). In the root phpBB directory, you will find the `composer.json` file that will be used to download the required dependencies to run the unit tests.

`hhvm [path-to-composer-phar]/composer.phar install --dev`


### Notes

We did not install the [phpredis extension](https://github.com/nicolasff/phpredis) that is used for some of these tests. 


## Running the Tests

We [used our `phpunit` binary to run the unit tests](https://github.com/facebook/hiphop-php/wiki/OSS-PHP-Frameworks-Unit-Testing:-General#phpunit). To run the phpBB unit tests, use the following command from the root phpBB directory:

    `hhvm [path-to-vendor-parent]/vendor/bin/phpunit` [--group slow]

Use the optional `--group slow` to run tests around UTF8 and DNS.

It is interesting to note that the phpBB testing documentation says to use the phpunit that is installed when the dependencies are downloaded. 

    `phpBB/vendor/bin/phpunit` [--group slow]
 
This may actually be the better way to run the tests, but we don't believe any of our errors were as a result of using the phpBB version of PHPUnit instead of ours that we installed.


## Fatals

### preg_replace

A near immediate fatal around `preg_replace` occurred.

```bash
Starting test 'phpbb_bbcode_parser_test::test_bbcode_firstpass with data set #0 ('Test default bbcodes: simple bold', '[b]bold[/b]', '[b:]bold[/b:]')'.
HipHop Fatal error: preg_replace is not going to be supported: Modifier /e must be used with the form f("<replacement string>") or f("<replacement string>"); in /data/users/joelm/php-open-source-projects/phpbb3/phpBB/includes/message_parser.php on line 70
```

In order to get around this error, we modified the following files:

<pre>
tests/bbcode/parser_test.php  [line 264/266]
tests/bbcode/url_bbcode_test.php  [line 62/64]
tests/text_processing/make_clickable_test.php  [line 101/105]
</pre>

### Arrays and Traversable

In HHVM, arrays implement the `Traversable` interface. This is not the case in the PHP runtime.

```bash
Starting test 'phpbb_template_template_test::test_template with data set #16 ('loop_advanced.html', array(), array(array(array(), array(), array(), array(), array(), array(), array())), array(), '101234561
x
101234561
x
101234561
x
1234561
x
1
x
101
x
234
x
10
x
561
x
561')'.
HipHop Fatal error: Argument must implement interface Traversable in /data/users/joelm/php-open-source-projects/phpbb3/phpBB/vendor/twig/twig/lib/Twig/Extension/Core.php on line 624
```

In order to get around this error, we modified the following files with our "[get around fatals] ((https://github.com/facebook/hiphop-php/wiki/OSS-PHP-Frameworks-Unit-Testing:-General#dealing-with-fatals)" scheme:

<pre>
tests/template/template_test.php  [line 355/565]
</pre>


## Failures and Errors

After getting through the fatals, there were errors and failures in functionality. In this particular case, we failed all 2010 tests.

```bash
Tests: 2010, Assertions: 13379, Errors: 2010, Skipped: 8.
```

### setValue

All 2010 errors were of the form:

```bash
000) phpbb_wrapper_phpbb_php_ini_test::test_get_bytes with data set #5 (-12345, '-12345')
setValue() expects exactly 2 parameters, 1 given
```


## Call To Action

The HHVM team has tasks out to fix the fataling issues. The `setValue()` failure has already been fixed by the community.