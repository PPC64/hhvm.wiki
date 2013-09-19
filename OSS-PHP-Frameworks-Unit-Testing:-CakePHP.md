CakePHP is a very popular rapid development framework for PHP, highlighting design patterns such as MVC.

_Note: This is a framework that does not directly use PHPUnit to run its unit tests._ While PHPUnit is the underlying framework, the tests are run via a wrapper around PHPUnit.


## Source Download

Download the latest master branch from [Github](https://github.com/cakephp/cakephp)


## Testing Documentation

The documentation to run the unit tests are found here: <http://book.cakephp.org/2.0/en/development/testing.html>

We followed the instructions for running the tests at the command line (see the "Running tests from command line" in the link above). Below are some additional steps we took to get the tests running correctly.


## Initial Setup

In order to run the CakePHP unit tests successfully, some initial configuration is required, particularly around a sample database and dependencies. 

### Sample Database

A sample database is necessary to run the unit tests. We used MySQL to setup the sample database. There are many links online to help install MySQL on CentOS 6. Here is one: <http://centoshelp.org/servers/database/installing-configuring-mysql-server/> 

Copy `app/Config/database.php.default` to `app/Config/database.php` and change the `$test` variable to look something like this (particular to your sample database setup):

``` php
public $test = array(
  'datasource' => 'Database/Mysql',
  'persistent' => false,
  'host' => '127.0.0.1',
  'login' => 'cakeuser',
  'password' => 'mypass',
  'database' => 'test_cakephp',
  'prefix' => '',
  //'encoding' => 'utf8',
  );
```

### Dependencies

The CakePHP source comes with an empty `vendors` directory, implying that some dependencies may be needed to run the unit tests. Indeed, since CakePHP has an underlying dependency on PHPUnit, PHPUnit dependencies are needed. So, we created a `composer.json` file in the root CakePHP directory that looked like this:

```
{
  "config": {
    "vendor-dir": "vendors"
  },
  "require-dev": {
    "phpunit/phpunit": "3.7.*"
  }
}
```

Then we [used composer to install the dependencies](https://github.com/facebook/hiphop-php/wiki/OSS-PHP-Frameworks-Unit-Testing:-General#composer).


### Code Changes

We are hoping this is a mistake on our end, but we had to make some code changes in order to get the tests to run correctly:

In `lib/Cake/Console/cake`, change the `exec` line to look like:

`exec hhvm "$CONSOLE"/cake.php -working "$APP" "$@"`

We removed `-q` as well from the line above.

In `lib/Cake/TestSuite/CakeTestSuiteDispatcher.php`, we had to change

`if (is_dir($vendor . DS . 'PHPUnit')) {`

to

`if (is_dir($vendor . DS . 'phpunit' . DS . 'phpunit' . DS . 'PHPUnit')) {`

AND

`include 'PHPUnit' . DS . 'Autoload.php';`

to 

`include 'phpunit'. DS . 'phpunit'. DS . 'PHPUnit' . DS . 'Autoload.php';`