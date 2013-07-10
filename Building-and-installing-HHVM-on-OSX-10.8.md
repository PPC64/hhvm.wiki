As of yet, HHVM does not completely work on OSX. This page serves as a work in progress for getting it partially working.

### Packages installation

Install [homebrew](http://mxcl.github.io/homebrew/).

Install the following packages with homebrew:

```sh
brew tap homebrew/dupes
brew install gettext cmake git jemalloc libtool mcrypt glog oniguruma re2c autoconf libelf readline automake mysql pcre gd icu4c libmemcached mysql-connector-c pkg-config tbb boost imagemagick mysql-connector-c++ binutils ncurses curl
```

Install GCC:

```sh
brew tap homebrew/versions
brew install --enable-cxx --use-llvm gcc47
```

Install some packages that are not (yet) part of homebrew:

```sh
brew install https://gist.github.com/danslo/5841970/raw/9177250ed1a7466f0acf3147c9c1ca0ff8ab233b/cclient.rb
brew install https://gist.github.com/danslo/5621394/raw/7826e6046bf77bea549265099c306debfcbe6b04/libdwarf.rb
brew install https://gist.github.com/danslo/5841552/raw/12e593ac59478feb42ed435e30a18e269f2891a5/libeventfb.rb
brew install https://gist.github.com/danslo/5881669/raw/8c5a05e01e89604a2e8af5fa25482e025a85b44f/boostfb.rb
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
brew link --force icu4c readline gettext curl
```

### Getting HipHop source-code

```sh
git clone git://github.com/facebook/hiphop-php.git
```

### Building HipHop

```sh
cd hiphop-php
export HPHP_HOME=`pwd`
cmake . \
    -DCMAKE_CXX_COMPILER=$(brew --prefix gcc47)/bin/g++-4.7 \
    -DCMAKE_C_COMPILER=$(brew --prefix gcc47)/bin/gcc-4.7 \
    -DCMAKE_ASM_COMPILER=$(brew --prefix gcc47)/bin/gcc-4.7 \
    -DBINUTIL_LIB=$(brew --prefix binutils)/lib/x86_64/libiberty.a \
    -DCMAKE_INCLUDE_PATH="/usr/local/include:/usr/include" \
    -DCMAKE_LIBRARY_PATH="/usr/local/lib:/usr/lib" \
    -DLIBUNWIND_INCLUDE_DIR=/usr/include \
    -DLIBUNWIND_LIBRARY=/usr/lib \
    -DLIBEVENT_LIB=$(brew --prefix libeventfb)/lib/libevent.dylib \
    -DLIBEVENT_INCLUDE_DIR=$(brew --prefix libeventfb)/include \
    -DBOOST_ROOT=$(brew --prefix boostfb)
make
```