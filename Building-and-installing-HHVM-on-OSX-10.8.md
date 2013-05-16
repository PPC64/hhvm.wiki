As of yet, HHVM does not completely work on OSX. This page serves as a work in progress for getting it partially working.

### Packages installation

Install [homebrew](http://mxcl.github.io/homebrew/).

Install the following packages with homebrew:

```sh
brew install cmake git jemalloc libtool mcrypt glog oniguruma re2c autoconf libelf readline automake mysql pcre gd icu4c libmemcached mysql-connector-c pkg-config tbb boost imagemagick mysql-connector-c++ dwarf binutils
```

Install cclient separately, since it is not yet part of official homebrew repository yet:

```sh
brew install https://raw.github.com/msonnabaum/megalodon/master/formulas/cclient.rb
```

Same goes for libunwind, but we can tap it:

```sh
brew tap henrik-muehe/hyper
brew install libunwind
```

### Getting HipHop source-code

```sh
mkdir dev
cd dev
export CMAKE_PREFIX_PATH=`/bin/pwd`
git clone git://github.com/facebook/hiphop-php.git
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
git submodule update --init
export HPHP_HOME=`pwd`
export HPHP_LIB=`pwd`/bin
cmake . -DCMAKE_PREFIX_PATH=$CMAKE_PREFIX_PATH -DMYSQL_INCLUDE_DIR=/usr/local/include/ -DICU_INCLUDE_DIR=$(brew --prefix icu4c)/include -DICU_LIBRARY=$(brew --prefix icu4c)/lib -DLIBDWARF_INCLUDE_DIRS=$(brew --prefix dwarf)/include -DLIBDWARF_LIBRARIES=$(brew --prefix dwarf)/lib -DBINUTIL_LIB=$(brew --prefix binutils)/lib
make
```