## Introduction

Magento is an open source e-commerce software and content management system for e-commerce websites based on the PHP Zend Framework. It uses MySQL or MariaDB as database backend.
This install guide shows  how to install Magento 2 with Nginx, and MariaDB as the database. This guide uses CentOS 7.2 as server operating system on POWER8 (ppc64el).

First log as sudo and then install epel and update:

```
sudo su
yum install -y epel-release
yum update -y
```

Install build tools:
```
yum autoconf automake binutils bison flex gcc gcc-c++ gettext libtool make - y
```
Alternatively you can install 'Development Tools' which have all those packages: 
```
```

Then install php/hhvm dependencies:





