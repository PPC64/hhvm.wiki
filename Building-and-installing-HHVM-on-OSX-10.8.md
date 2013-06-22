As of yet, HHVM does not completely work on OSX. This page serves as a work in progress for getting it partially working.

### Packages installation

Install [homebrew](http://mxcl.github.io/homebrew/).

Install the following packages with homebrew:

```sh
brew install cmake git jemalloc libtool mcrypt glog oniguruma re2c autoconf libelf readline automake mysql pcre gd icu4c libmemcached mysql-connector-c pkg-config tbb boost imagemagick mysql-connector-c++ binutils ncurses
```

Install cclient separately, since it is not yet part of official homebrew repository yet:

```sh
brew install https://raw.github.com/msonnabaum/megalodon/master/formulas/cclient.rb
```

We need gcc to build:

```sh
brew tap homebrew/versions
brew install --enable-cxx --use-llvm gcc47
```

Homebrew carries a package called dwarf, but it is not libdwarf from elftoolchain. Install this custom libdwarf formula until homebrew creates an elftoolchain package.

```sh
brew install https://gist.github.com/danslo/5621394/raw/7826e6046bf77bea549265099c306debfcbe6b04/libdwarf.rb
```

Downgrade libmemcached due to <a href="https://github.com/facebook/hiphop-php/issues/560">this</a> bug.

```sh
cd /usr/local
git checkout e029db5 Library/Formula/libmemcached.rb
brew unlink libmemcached
brew install libmemcached
brew switch libmemcached 1.0.4
```

These libraries are keg-only, so for now force them to symlink.

```sh
brew link --force icu4c
brew link --force readline
```

### Getting HipHop source-code

```sh
cd ~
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

### Building HipHop

```sh
cd hiphop-php
export HPHP_HOME=`pwd`
cmake . \
    -DCMAKE_PREFIX_PATH=$CMAKE_PREFIX_PATH \
    -DCMAKE_CXX_COMPILER=$(brew --prefix gcc47)/bin/g++-4.7 \
    -DCMAKE_C_COMPILER=$(brew --prefix gcc47)/bin/gcc-4.7 \
    -DCMAKE_ASM_COMPILER=$(brew --prefix gcc47)/bin/gcc-4.7 \
    -DBINUTIL_LIB=$(brew --prefix binutils)/lib/x86_64/libiberty.a \
    -DCMAKE_INCLUDE_PATH="/usr/local/include:/usr/include:" \
    -DCMAKE_LIBRARY_PATH="/usr/local/lib:/usr/lib"
make
```