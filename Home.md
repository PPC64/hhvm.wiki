HHVM is an open-source virtual machine designed for executing programs written in Hack and PHP. HHVM uses a just-in-time compilation approach to achieve superior performance while maintaining the flexibility and ease of use that PHP developers are accustomed to (dynamic features like eval(), rapid run-edit-debug cycle, etc).

HHVM is used by Facebook to serve billions of web requests per day. To date, HHVM (and its predecessor HPHPc before it) has realized over a 9x increase in web request throughput and over a 5x reduction in memory consumption for Facebook compared with the Zend PHP 5.2 engine + APC.

For general discussion and the latest news about HHVM, check out [hhvm.com](http://hhvm.com/) and our [Facebook page](http://www.facebook.com/hphp).

If you would like to report a bug or are having difficulty using HHVM, find us in the #hhvm chat room on freenode or open a [github issue](https://github.com/facebook/hhvm/issues). We are also happy to review and take [code contributions](https://github.com/facebook/hhvm/pulls).

## Why HHVM

One of the explicit design goals of HHVM was the ability to continue writing complex logic directly within PHP. Companies with large PHP codebases will generally rewrite their complex functionality directly as PHP extensions in either C or C++. Doing so ends up reducing the number of people who are able to work on the company's entire codebase. By keeping this logic in PHP, Facebook is able to move fast and maintain a high number of engineers who are able to work across the entire codebase.

## Installing pre-built packages for HHVM

Prebuilt (64-bit) packages for some distributions are available as shown below (mostly built from [this repo](https://github.com/hhvm/packaging/)):

* [[Ubuntu 10.04 (lucid)|Prebuilt packages on Ubuntu 10.04]] / [[Ubuntu 12.04 (precise)|Prebuilt packages on Ubuntu 12.04]] / [[Ubuntu 14.04 (trusty)|Prebuilt packages on Ubuntu 14.04]]
* [[Debian 7 (wheezy)|Prebuilt packages on Debian 7]] / [[Debian 8 (jessie)|Prebuilt packages on Debian 8]]
* [[Fedora 20|Prebuilt packages on Fedora 20]]
* [[Mint 16 (petra)|Prebuilt packages on Mint 16]]
* [[CentOS 6.4|HHVM Pre built packages for Centos 6.4]] / [[6.x|Prebuilt-Packages-on-Centos-6.x]] (unofficial)

## [Building HHVM](Building-and-Installing-HHVM)

## Other things you can do with HHVM

* [[Extensions]]
* [[Tools]]

The wiki content is licensed under [Creative Commons Attribution-ShareAlike License](http://creativecommons.org/licenses/by-sa/3.0/)