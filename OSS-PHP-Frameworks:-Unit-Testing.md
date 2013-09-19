As part of our effort towards PHP runtime parity, [we are utilizing the unit tests of many major open source PHP frameworks](http://www.hhvm.com/blog/?p=875) to determine where HHVM is lacking functionality or failing with current functionality.

Below is a list of the frameworks we are currently testing. Here is a common set of infrastructure and setup instructions that was used as we conducted the unit tests:


_Development Environment_

The unit tests are being run on a CentOS 6.3 development machine with Dual 8-core Intel Xeon E5-2660 2.2 GHz processors and 144 GB RAM.


_HHVM_

The unit tests are always being run with the latest internal build of HHVM. To ensure that you are working with the closest version of HHVM to our internal build, [use the instructions for building HHVM from the source on CentOS 6.3](https://github.com/facebook/hiphop-php/wiki/Building-and-installing-HHVM-on-CentOS-6.3).


_Composer_

Many of the frameworks tests require additional dependencies beyond just the framework source in order to run the tests successfully. Composer is used to retrieve the dependencies since the frameworks provide a composer.json file specifying what needs to be downloaded. To install and use Composer with HHVM, follow these steps:

* [Download the latest composer.phar](http://getcomposer.org/download/) to your development machine.
* Place composer.phar in a directory of your choosing (e.g., ~/bin). It may be helpful to have the directory where the composer.phar is located as part of your $PATH.
* To download the dependencies for any given framework, run the following command from the directory containing the composer.json file:

hhvm /home/joelm/bin/composer.phar install --dev

It may be helpful to create an executable "shortcut" script to run composer when installing the dependencies. For example, create a script called "composer-install-hhvm" that has the above command as its contents.

PHPUnit


Zend

The Frameworks