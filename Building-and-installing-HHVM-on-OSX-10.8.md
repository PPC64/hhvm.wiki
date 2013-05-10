As of yet, HHVM does not completely work on HHVM. This page serves as a work in progress for getting it partially working.

### Packages installation

Install [homebrew](http://mxcl.github.io/homebrew/).

Install the following packages with homebrew:

```sh
brew install cmake git jemalloc libtool \
 mcrypt glog oniguruma re2c autoconf \ 
 libelf readline automake mysql pcre gd \
 icu4c libmemcached mysql-connector-c \ 
 pkg-config tbb boost imagemagick mysql-connector-c++
```

### Getting HipHop source-code

```sh
mkdir dev
cd dev
git clone git://github.com/facebook/hiphop-php.git
cd hiphop-php
export CMAKE_PREFIX_PATH=`/bin/pwd`/..
export HPHP_HOME=`/bin/pwd`
cd ..
```

#### libevent

```sh
git clone git://github.com/libevent/libevent.git
cd libevent
git checkout release-1.4.14b-stable
cat ../hiphop-php/hphp/third_party/libevent-1.4.14.fb-changes.diff | patch -p1
./autogen.sh
./configure --prefix=$CMAKE_PREFIX_PATH
make
make install
cd ..
```

Note, you may have issues with configure.in which can be solved by manually editing the file.

### Building HipHop

```sh
cd hiphop-php
git submodule init
git submodule update
export HPHP_HOME=`pwd`
export HPHP_LIB=`pwd`/bin
cmake . -DCMAKE_PREFIX_PATH=$CMAKE_PREFIX_PATH -DMYSQL_INCLUDE_DIR=/usr/local/include/
make
```