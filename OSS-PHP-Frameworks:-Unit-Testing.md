As part of our effort towards PHP runtime parity, [we are utilizing the unit tests of many major open source PHP frameworks](http://www.hhvm.com/blog/?p=875) to determine where HHVM is lacking functionality or failing with current functionality.

Below is a list of the frameworks we are currently testing. Here is a common set of infrastructure and setup instructions that was used as we conducted the unit tests:


## Development Environment

The unit tests are being run on a CentOS 6.3 development machine with Dual 8-core Intel Xeon E5-2660 2.2 GHz processors and 144 GB RAM.


## HHVM

The unit tests are always being run with the latest internal build of HHVM. To ensure that you are working with the closest version of HHVM to our internal build, [use the instructions for building HHVM from the source on CentOS 6.3](https://github.com/facebook/hiphop-php/wiki/Building-and-installing-HHVM-on-CentOS-6.3).


## Composer

Many of the frameworks tests require additional dependencies beyond just the framework source in order to run the tests successfully. Composer is used to retrieve the dependencies since the frameworks provide a composer.json file specifying what needs to be downloaded. To install and use Composer with HHVM, follow these steps:

* [Download the latest `composer.phar`](http://getcomposer.org/download/) to your development machine.
* Place `composer.phar` in a directory of your choosing (e.g., `~/bin`). It may be helpful to have the directory where the `composer.phar` is located as part of your `$PATH`.
* To download the dependencies for any given framework, run the following command from the directory containing the `composer.json` file:

% `hhvm [path-to-composer-phar]/composer.phar install --dev`

It may be helpful to create an executable "shortcut" script to run Compose when installing the dependencies. For example, create a script called `composer-install-hhvm` that has the above command as its contents.


## PHPUnit

PHPUnit is the primary unit testing tool for the frameworks (although, it is important to note that not all frameworks use PHPUnit as their testing framework - these will be called out specifically when describing the testing for that framework). To install and use PHPUnit, follow these steps:

[Download the latest phpunit.phar](http://phpunit.de/manual/3.7/en/installation.html#installation.phar) to your development machine
Follow the phar based installation instructions. For our testing, we just placed the phpunit.phar into a directory (e.g., `~/bin`) and ran PHPUnit directly from the phar. It may be helpful to have the directory where the `composer.phar` is located as part of your `$PATH`.
To run PHPUnit, use the following command line sequence from the directory specified in the particular framework's instructions below (usually the directory containing a `phpunit.xml` or `phpunit.xml.dist` file):

% `hhvm [path-to-phpunit-phar]/phpunit.phar [optional arguments]`

It may be helpful to create an executable "shortcut" script to run PHPUnit. For example, create a script called `phpunit-hhvm` that has as its contents:

`hhvm [path-to-phpunit-phar]/phpunit.phar "$@"`


## Zend


# The Frameworks