### Packages Installation

> **Please Note:** You must be running a 64-bit OS to compile & install HHVM.

> **Please Note:** Ubuntu 14.04 Trusty Tahr is not currently released as stable, and may require packages
> from earlier releases (e.g. from 13.10 'saucy')


Using sudo or as root user: (it is recommended to run `sudo apt-get update` and `sudo apt-get upgrade` first, or you may receive errors)

```sh
sudo apt-get install autoconf automake binutils-dev build-essential cmake g++ git \
  libboost-dev libboost-filesystem-dev libboost-program-options-dev libboost-regex-dev \
  libboost-system-dev libboost-thread-dev libbz2-dev libc-client-dev \
  libc-client2007e-dev libcap-dev libcurl4-openssl-dev libdwarf-dev libelf-dev \
  libexpat-dev libgd2-xpm-dev libgoogle-glog-dev libgoogle-perftools-dev libicu-dev \
  libjemalloc-dev libmcrypt-dev libmemcached-dev libmysqlclient-dev libncurses-dev \
  libonig-dev libpcre3-dev libreadline-dev libtbb-dev libtool libxml2-dev zlib1g-dev libevent-dev \
  libmagickwand-dev libinotifytools0-dev libiconv-hook-dev libedit-dev libiberty-dev
```

### Downloading the HHVM source-code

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

### Building HHVM

Please ensure that your machine has more than 1GB of RAM
```sh
cd hhvm
git submodule update --init
export HPHP_HOME=`pwd`
cmake .
make
sudo make install
```

### Running programs

The hhvm binary can be found in `/usr/local/bin`.

## Errors

If any errors occur, it may be required to remove the `CMakeCache.txt` file in the checkout. 

If your failure was on the `make` command, try to correct the error and run `make` again, it should restart from the point it stops. If the error persists, try to remove as explained above.
