NB: 13.04 is not officially supported. Please use either 12.04 or 13.10 if you run into problems.

### Packages installation

Using sudo or as root user: (you may have to run `sudo apt-get update` first)

```sh
sudo apt-get install git-core cmake g++ libboost-dev libmysqlclient-dev \
  libxml2-dev libmcrypt-dev libicu-dev openssl build-essential binutils-dev \
  libcap-dev libgd2-xpm-dev zlib1g-dev libtbb-dev libonig-dev libpcre3-dev \
  autoconf libtool libcurl4-openssl-dev libboost-system-dev \
  libboost-program-options-dev libboost-filesystem-dev libboost-thread-dev \
  memcached libreadline-dev libncurses-dev libmemcached-dev libbz2-dev \
  libc-client2007e-dev php5-mcrypt php5-imagick libgoogle-perftools-dev \
  libelf-dev libdwarf-dev libboost-regex-dev libcurl4-openssl-dev \
  libgoogle-glog-dev libjemalloc-dev libunwind8-dev libmagickwand-dev libxslt1-dev \
  ocaml-nox ocaml-native-compilers
```

### Getting HipHop source-code

```sh
mkdir dev
cd dev
export CMAKE_PREFIX_PATH=`pwd`
git clone git://github.com/facebook/hhvm.git
cd hhvm
git submodule init
cd ..
```

### Building third-party libraries

#### libevent (Optional if you want builtin web-server support)

```sh
git clone git://github.com/libevent/libevent.git
cd libevent
git checkout release-1.4.14b-stable
cat ../hhvm/hphp/third_party/libevent-1.4.14.fb-changes.diff | patch -p1
./autogen.sh
./configure --prefix=$CMAKE_PREFIX_PATH
make
make install
cd ..
```

### Building HipHop

Make sure your machine has more than 1GB RAM
```sh
cd hhvm
git submodule update
export HPHP_HOME=`pwd`
cmake .
make
```

### Running programs

The hhvm binary can be found in `hphp/hhvm/hhvm`.

## Errors

If any errors occur, it may be required to remove the `CMakeCache.txt` file in the checkout. 

If your failure was on the `make` command, try to correct the error and run `make` again, it should restart from the point it stops. If the error persists, try to remove as explained above.
