As of yet, HHVM does not completely work on OSX. This page serves as a work in progress for getting it partially working.

### Packages installation

Install [homebrew](http://mxcl.github.io/homebrew/).

Install the following packages with homebrew:

```sh
brew install git jemalloc libtool mcrypt glog oniguruma re2c autoconf libelf readline automake mysql pcre gd icu4c libmemcached mysql-connector-c pkg-config tbb boost imagemagick mysql-connector-c++ binutils ncurses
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

Install patched cmake (<a href="https://github.com/mxcl/homebrew/pull/19894">PR pending</a>):

```sh
brew install https://gist.github.com/danslo/5621408/raw/3fd4b4747f7c4d077ff05772c46138034604a947/cmake.rb
```

Homebrew carries a package called dwarf, but it is not libdwarf from elftoolchain. Install this custom libdwarf formula until homebrew creates an elftoolchain package.

```sh
brew install https://gist.github.com/danslo/5621394/raw/7826e6046bf77bea549265099c306debfcbe6b04/libdwarf.rb
```

Install custom libunwind because the one in homebrew is broken.

```sh
brew install https://gist.github.com/danslo/5677985/raw/bba9da0bcf23ee264dd5364a1d7193ec1cf260dd/libunwind.rb
```

Downgrade libmemcached due to <a href="https://github.com/facebook/hiphop-php/issues/560">this</a> bug.

```sh
cd /usr/local
git checkout e029db5 Library/Formula/libmemcached.rb
brew unlink libmemcached
brew install libmemcached
brew switch libmemcached 1.0.4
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

Note, you may have issues with configure.in which can be solved by manually editing the file.

### Building HipHop

```sh
cd hiphop-php
export HPHP_HOME=`pwd`
cmake . \
    -DCMAKE_PREFIX_PATH=$CMAKE_PREFIX_PATH \
    -DMYSQL_INCLUDE_DIR=$(brew --prefix mysql)/include \
    -DMYSQL_LIB_DIR=$(brew --prefix mysql)/lib \
    -DICU_INCLUDE_DIR=$(brew --prefix icu4c)/include \
    -DICU_LIBRARY=$(brew --prefix icu4c)/lib/libicui18n.a \
    -DLIBDWARF_INCLUDE_DIRS=$(brew --prefix libdwarf)/include \
    -DLIBDWARF_LIBRARIES=$(brew --prefix libdwarf)/lib/libdwarf.a \
    -DBINUTIL_LIB=$(brew --prefix binutils)/lib/x86_64/libiberty.a \
    -DLIBUNWIND_INCLUDE_DIR=$(brew --prefix libunwind)/include \
    -DLIBUNWIND_LIBRARY=$(brew --prefix libunwind)/lib/libunwind.a \
    -DCMAKE_CXX_COMPILER=$(brew --prefix gcc47)/bin/g++-4.7 \
    -DCMAKE_C_COMPILER=$(brew --prefix gcc47)/bin/gcc-4.7 \
    -DCMAKE_ASM_COMPILER=$(brew --prefix gcc47)/bin/gcc-4.7 \
    -DREADLINE_INCLUDE_DIR=$(brew --prefix readline)/include \
    -DREADLINE_LIBRARY=$(brew --prefix readline)/lib/libreadline.a \
    -DNCURSES_LIBRARY=$(brew --prefix ncurses)/lib/libncurses.a
make
```

And sadly there is an **ERROR**: hphp/util/alloc.h:94:39: error: 'dallocm' was not declared in this scope