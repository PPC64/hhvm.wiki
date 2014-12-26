You may wish to refer to [our directions on installing a prebuilt package on Ubuntu 14.04](https://github.com/facebook/hhvm/wiki/Prebuilt-packages-on-Ubuntu-14.04). The following installation sequence does not include nice things like our init script or automatic updates via `apt-get`, and so isn't recommended until you get a basic install working and have a better feel for what you're doing.

### Packages Installation

> **Please Note:** You must be running a 64-bit OS to compile & install HHVM.

Using sudo or as root user: (it is recommended to run `sudo apt-get update` and `sudo apt-get upgrade` first, or you may receive errors)

```sh
sudo apt-get install autoconf automake binutils-dev build-essential cmake g++ gawk git \
  libboost-dev libboost-filesystem-dev libboost-program-options-dev libboost-regex-dev \
  libboost-system-dev libboost-thread-dev libbz2-dev libc-client-dev libldap2-dev \
  libc-client2007e-dev libcap-dev libcurl4-openssl-dev libdwarf-dev libelf-dev \
  libexpat-dev libgd2-xpm-dev libgoogle-glog-dev libgoogle-perftools-dev libicu-dev \
  libjemalloc-dev libmcrypt-dev libmemcached-dev libmysqlclient-dev libncurses-dev \
  libonig-dev libpcre3-dev libreadline-dev libtbb-dev libtool libxml2-dev zlib1g-dev \
  libevent-dev libmagickwand-dev libinotifytools0-dev libiconv-hook-dev libedit-dev \
  libiberty-dev libxslt1-dev ocaml-native-compilers libsqlite3-dev libyaml-dev libgmp3-dev \
  php5
```

### Downloading the HHVM source-code

```sh
git clone git://github.com/facebook/hhvm.git --depth=1
cd hhvm
git submodule update --init --recursive
cd ..
```

### Building HHVM

Please ensure that your machine has more than 1GB of RAM. Expect a long compilation time if you are compiling on a virtual machine with one virtual core.
```sh
cd hhvm
cmake .
make -j [number_of_processor_cores] # eg. make -j 4
sudo make install
```

### Running programs

The hhvm binary can be found in `/usr/local/bin`.

## Errors

If any errors occur, it may be required to remove the `CMakeCache.txt` file in the checkout. 

If your failure was on the `make` command, try to correct the error and run `make` again, it should restart from the point it stops. If the error persists, try to remove as explained above.