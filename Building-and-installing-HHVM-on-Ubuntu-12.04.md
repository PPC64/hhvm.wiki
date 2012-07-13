_(This page is a work in progress. Instructions are for building the HipHop VM, or HHVM for Ubuntu 12.04 64bit. HHVM is currently found only in the VM branch)_

## Easy installation

There is an easy installation script that will install all dependencies, patch files where appropriate, and install hiphop-php (hphp) as well as the hiphop-vm (hhvm).  The easy installation does not include the optional JEMalloc 3.0 support however.  This script is included as a part of the [easy-ubuntu project](https://github.com/ambelovsky/easy-ubuntu).  To install using [easy-ubuntu](https://github.com/ambelovsky/easy-ubuntu), do the following:

Using sudo or as root user:

```sh
sudo apt-get install git-core
git clone git://github.com/ambelovsky/easy-ubuntu.git
cd easy-ubuntu
chmod 777 ./install-hiphop-php.sh
./install-hiphop-php.sh
```

## Standard Installation

By building manually, you can optionally include JEMalloc 3.0 support.

### Packages installation

Using sudo or as root user:

```sh
sudo apt-get install git-core cmake g++ libboost-dev libmysqlclient-dev libxml2-dev libmcrypt-dev libicu-dev openssl build-essential binutils-dev libcap-dev libgd2-xpm-dev zlib1g-dev libtbb-dev libonig-dev libpcre3-dev autoconf libtool libcurl4-openssl-dev libboost-system-dev libboost-program-options-dev libboost-filesystem-dev wget memcached libreadline-dev libncurses-dev libmemcached-dev libbz2-dev libc-client2007e-dev php5-mcrypt php5-imagick libgoogle-perftools-dev libcloog-ppl0 libelf-dev libdwarf-dev
```

### Getting HipHop source-code

```sh
mkdir dev
cd dev
git clone -b vm git://github.com/facebook/hiphop-php.git
cd hiphop-php
export CMAKE_PREFIX_PATH=`/bin/pwd`/../
export HPHP_HOME=`/bin/pwd`
export HPHP_LIB=`/bin/pwd`/bin
export USE_HHVM=1
cd ..
```

### Building third-party libraries

#### libevent

```sh
wget http://www.monkey.org/~provos/libevent-1.4.14b-stable.tar.gz
tar -xzvf libevent-1.4.14b-stable.tar.gz
cd libevent-1.4.14b-stable
cp ../hiphop-php/src/third_party/libevent-1.4.14.fb-changes.diff .
patch -p1 < libevent-1.4.14.fb-changes.diff
./configure --prefix=$CMAKE_PREFIX_PATH
make
make install
cd ..
```

#### libCurl

Make sure that your system time is correct, otherwise ./configure will fail.

```sh
wget http://curl.haxx.se/download/curl-7.21.2.tar.gz
tar -xvzf curl-7.21.2.tar.gz
cd curl-7.21.2
cp ../hiphop-php/src/third_party/libcurl.fb-changes.diff .
patch -p1 < libcurl.fb-changes.diff
./configure --prefix=$CMAKE_PREFIX_PATH
```

Note: you'll likely need to add the following change:

As per: https://github.com/bagder/curl/commit/26b487a5d6ed9da5bc8e4a134a88d3125884b852
* Edit lib/ssluse.c

```sh
make
make install
cd ..
```

#### libmemcached

```sh
wget http://launchpad.net/libmemcached/1.0/0.49/+download/libmemcached-0.49.tar.gz
tar -xzvf libmemcached-0.49.tar.gz
cd libmemcached-0.49
./configure --prefix=$CMAKE_PREFIX_PATH
make
make install
cd ..
```

#### (optional) JEMalloc 3.0

```sh
wget http://www.canonware.com/download/jemalloc/jemalloc-3.0.0.tar.bz2
tar xjvf jemalloc-3.0.0.tar.bz2
cd jemalloc-3.0.0
./configure --prefix=$CMAKE_PREFIX_PATH
make
make install
cd ..
```

### Building HipHop

```sh
cd hiphop-php
git submodule init
git submodule update
export HPHP_HOME=`pwd`
export HPHP_LIB=`pwd`/bin
cmake .
make
```

hphp binary can be found in src/hphp folder and is called hphp
hhvm binary can be found in src/hhvm folder and is called hhvm

If any errors occur, it may be required to remove the CMakeCache.txt directory in the checkout. 

If your failure was on the @make@ command, try to correct the error and run @make@ again, it should restart from the point it stops. If don't, try to remove as explained above.