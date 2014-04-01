Install with Homebrew
=====================

### Install homebrew

```sh
ruby -e "$(curl -fsSL https://raw.github.com/mxcl/homebrew/go/install)"
```

### Tap additional repositories

```sh
brew tap homebrew/dupes
brew tap homebrew/versions
brew tap mcuadros/homebrew-hhvm
```

### Install master HHVM version

```sh
brew install hhvm --HEAD
```


Install by hand
===============

### Install homebrew

```sh
ruby -e "$(curl -fsSL https://raw.github.com/mxcl/homebrew/go/install)"
```

### Tap additional repositories

```sh
brew tap homebrew/dupes
brew tap homebrew/versions
```

### Install dependencies
```sh
brew install freetype gettext cmake git libtool mcrypt oniguruma re2c autoconf libelf readline automake mysql-connector-c pcre gd icu4c libmemcached pkg-config tbb boost imagemagick mysql-connector-c++ binutils homebrew/dupes/ncurses curl homebrew/versions/gcc48 imap-uw libxslt
brew install --cc=gcc-4.8 glog
```

Install some packages that are not (yet) part of homebrew:

```sh
brew install https://gist.github.com/slbmeh/9059260/raw/1cbf0f6f5639b4a066395bedb702cdd6bd895d15/libdwarf.rb \
    https://gist.github.com/danslo/5841552/raw/c3a7ecd45afa4a6b549c7d76c74f96e89d11de46/libeventfb.rb \
    https://gist.github.com/danslo/5881669/raw/8f487bbe8e9d196075d4a4cbb4797c68974c7c1a/boostfb.rb \
    https://gist.github.com/danslo/6034879/raw/00be8488d2dea232b750ab8207a788032d9135b6/jemallocfb.rb
```

### Get HHVM

```sh
git clone --recursive git://github.com/facebook/hhvm.git
```

### Build HHVM

```sh
cd hhvm
cmake . \
    -DCMAKE_CXX_COMPILER=$(brew --prefix gcc48)/bin/g++-4.8 \
    -DCMAKE_C_COMPILER=$(brew --prefix gcc48)/bin/gcc-4.8 \
    -DCMAKE_ASM_COMPILER=$(brew --prefix gcc48)/bin/gcc-4.8 \
    -DLIBIBERTY_LIB=$(brew --prefix gcc48)/lib/x86_64/libiberty-4.8.a \
    -DCMAKE_INCLUDE_PATH="/usr/local/include:/usr/include" \
    -DCMAKE_LIBRARY_PATH="/usr/local/lib:/usr/lib" \
    -DLIBEVENT_LIB=$(brew --prefix libeventfb)/lib/libevent.dylib \
    -DLIBEVENT_INCLUDE_DIR=$(brew --prefix libeventfb)/include \
    -DICU_INCLUDE_DIR=$(brew --prefix icu4c)/include \
    -DICU_LIBRARY=$(brew --prefix icu4c)/lib/libicuuc.dylib \
    -DICU_I18N_LIBRARY=$(brew --prefix icu4c)/lib/libicui18n.dylib \
    -DICU_DATA_LIBRARY=$(brew --prefix icu4c)/lib/libicudata.dylib \
    -DREADLINE_INCLUDE_DIR=$(brew --prefix readline)/include \
    -DREADLINE_LIBRARY=$(brew --prefix readline)/lib/libreadline.dylib \
    -DNCURSES_LIBRARY=$(brew --prefix ncurses)/lib/libncurses.dylib \
    -DCURL_INCLUDE_DIR=$(brew --prefix curl)/include \
    -DCURL_LIBRARY=$(brew --prefix curl)/lib/libcurl.dylib \
    -DBOOST_INCLUDEDIR=$(brew --prefix boostfb)/include \
    -DBOOST_LIBRARYDIR=$(brew --prefix boostfb)/lib \
    -DBoost_USE_STATIC_LIBS=ON \
    -DJEMALLOC_INCLUDE_DIR=$(brew --prefix jemallocfb)/include \
    -DJEMALLOC_LIB=$(brew --prefix jemallocfb)/lib/libjemalloc.dylib \
    -DLIBINTL_LIBRARIES=$(brew --prefix gettext)/lib/libintl.dylib \
    -DLIBINTL_INCLUDE_DIR=$(brew --prefix gettext)/include \
    -DLIBDWARF_LIBRARIES=$(brew --prefix libdwarf)/lib/libdwarf.3.dylib \
    -DLIBDWARF_INCLUDE_DIRS=$(brew --prefix libdwarf)/include \
    -DLIBMAGICKWAND_INCLUDE_DIRS=$(brew --prefix imagemagick)/include/ImageMagick-6 \
    -DLIBMAGICKWAND_LIBRARIES=$(brew --prefix imagemagick)/lib/libMagickWand-6.Q16.dylib
make -j4
```

### Notes

Currently http://trac.macports.org/ticket/41033 affects compilation in debug builds. The workaround listed inside this issue appears to work.
