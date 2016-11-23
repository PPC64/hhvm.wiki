## Installation via apt-get

There is a binary package for Ubuntu 16.04 available. To install it you must add our ppa:
```
 sudo add-apt-repository ppa:ibmpackages/hhvm
 sudo apt-get update
```
and then do:
```
sudo apt-get install hhvm
```

## Build from source

### Packages Installation

Using sudo or as root user: (it is recommended that you run sudo apt-get update and sudo apt-get upgrade first, or you may receive errors)

```
sudo apt-get install git-core gawk cmake gcc g++ libmysqlclient-dev \
  libxml2-dev libmcrypt-dev libicu-dev openssl build-essential binutils-dev \
  libcap-dev libgd2-xpm-dev zlib1g-dev libtbb-dev libonig-dev libpcre3-dev \
  autoconf automake libtool libcurl4-openssl-dev \
  wget memcached libreadline-dev libncurses-dev libmemcached-dev libbz2-dev \
  libc-client2007e-dev php php7-mcrypt php-imagick libgoogle-perftools-dev \
  libgoogle-glog-dev libelf-dev libdwarf-dev subversion python-software-properties \
  libmagickwand-dev libxslt1-dev libevent-dev gawk \
  libyaml-dev gperf libevent-dev libboost1.58-all-dev \ libiberty-dev libxslt1-dev libsqlite3-dev \ 
  libyaml-dev libgmp3-dev gperf libkrb5-dev libnotify-dev libevent-dev libmagickwand-dev \ 
  libinotifytools0-dev libiconv-hook-dev libedit-dev libjemalloc-dev libmcrypt-dev 
  libmemcached-dev libmysqlclient-dev libncurses-dev libboost-system-dev libboost-thread-dev \ 
  libboost-context-dev libbz2-dev libc-client-dev libldap2-dev \
  libboost-dev libboost-filesystem-dev libboost-program-options-dev libboost-regex-dev \
  liblz4-dev
```

### Install OCAML

In order to use hack you need to install ocaml. Ubuntu 16.04 doesn't have a .deb package so you need to install it from the repository:

Clone the repository and enter the directory.

```
# git clone https://github.com/ocaml/ocaml.git
# cd ocaml
```

Checkout the following commit*: 

```
# git checkout b626516a327688487054913d9d61cef3473c29b9
```
***Note:** Checkout this commit will revert OCAML to ver. 4.03.0+dev12-2015-11-20. New versions of OCAML causes 
a compilation error. See: https://github.com/PPC64/hhvm/issues/128


Run configure script. By default it will install be installed on /usr/local but you can install it at another 
location using prefix option:

```
# ./configure --prefix /usr
```

Run make (**Important:** do not run parallel instances (**-j** parameter) as the build may fail):

```
# make world.opt
```

There is a test suite. And yes, it is 'make tests', not 'test' or 'check'. 
Does not work with parallel jobs.

```
# make tests
```

Now you can finally install.

```
# make install
```

**Note:** Depending on ocaml version you may get a warning like `Please disambiguate if this is wrong` this is happens with ocaml < 4.02 versions because it doesn't support type ambiguities and the compilation will fail because if the option warn-error is enabled. So you can edit ```hack/src/_tags``` and remove the ```, warn_error_A``` from the first line.

### Getting HHVM source-code
```
mkdir dev
cd dev
git clone -b next git://github.com/PPC64/hhvm.git --depth=1
export CMAKE_PREFIX_PATH=`pwd`
```
### Building HHVM


**Note** If you want to build HHVM 3.15.1 tag (LTS release) on POWER you have to apply some patches otherwise it wont build. This patches are available at https://github.com/racardoso/hhvm-patches

``` 
cd hhvm
git submodule update --init --recursive
cmake .
make
```
**Note[1]:** It's highly recommend to run cmake with `-DENABLE_LD_GOLD=OFF` option. Otherwise the compilation time will increase due a reordering section optimization used by `ld_gold`.

**Note[2]:** You can specify the build type using `-DCMAKE_BUILD_TYPE=`. The supported options are: `Debug, Release, RelWithDebInfo`. Default is `Release`
 
### Troubleshoting

If any errors occur you can do a make clean and remove the CMakeCache.txt and, CMakeFiles folder from checkout directory.