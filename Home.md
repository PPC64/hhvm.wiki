HHVM is an open-source virtual machine designed for executing programs written in Hack and PHP. This is the home page for the HHVM port to Power (ppc64el).

## Task List

***

* [Task list] (https://github.com/PPC64/hhvm/labels/task)
* [Creating a new task] (https://github.com/PPC64/hhvm/wiki/Creating-a-new-task)

## Issues/Pull Requests to upstream or related libraries

#### Open

* [Enable interpreter mode of HHVM to PPC64 architecture] (https://github.com/facebook/hhvm/pull/5913)
* libicu - [Different behavior between x86_64 and ppc64le in overflow in locale_get_display_name] (http://bugs.icu-project.org/trac/ticket/11936)
* [Create initial asm for PPC64] (https://github.com/facebook/hhvm/pull/6317)

#### Closed/Merged

* [Bug on casting double to uint64_t] (https://github.com/facebook/hhvm/issues/5932)
* [Bug - Hash tiger is based on x64 undefined behavior] (https://github.com/facebook/hhvm/issues/6284)

## Project Wiki

To further information about our project, access our [Wiki](https://github.com/PPC64/hhvm/wiki/HHVM-on-POWER-64-LE)

## Ubuntu 14.04

### Dependencies

```
sudo apt-get install git-core gawk cmake g++ libmysqlclient-dev \
  libxml2-dev libmcrypt-dev libicu-dev openssl build-essential binutils-dev \
  libcap-dev libgd2-xpm-dev zlib1g-dev libtbb-dev libonig-dev libpcre3-dev \
  autoconf automake libtool libcurl4-openssl-dev \
  wget memcached libreadline-dev libncurses-dev libmemcached-dev libbz2-dev \
  libc-client2007e-dev php5-mcrypt php5-imagick libgoogle-perftools-dev \
  libgoogle-glog-dev libelf-dev libdwarf-dev subversion python-software-properties \
  libmagickwand-dev libxslt1-dev libevent-dev gawk \
  libyaml-dev gperf libevent-dev libboost1.58-all-dev \ libiberty-dev libxslt1-dev libsqlite3-dev libyaml-dev libgmp3-dev gperf libkrb5-dev libnotify-dev libevent-dev libmagickwand-dev libinotifytools0-dev libiconv-hook-dev libedit-dev   libjemalloc-dev libmcrypt-dev libmemcached-dev libmysqlclient-dev libncurses-dev   libboost-system-dev libboost-thread-dev libboost-context-dev libbz2-dev libc-client-dev libldap2-dev \
  libboost-dev libboost-filesystem-dev libboost-program-options-dev libboost-regex-dev \
  liblz4-dev
```

### Tips

Use GCC version 4.8
```
$ sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-4.8 50
$ sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-4.8 50
```
Also, use libbost version 1.55 other than 1.54 because libbost-context 1.54 contains no files inside it, and cause ```configure``` to fail.

And disable use of ld.gold:

```
$ cmake -DENABLE_LD_GOLD=OFF
```
 
## Hacks to get it compiled
```
sudo cp /usr/lib/powerpc64le-linux-gnu/libevent.a /usr/lib/
```

## reverting the JIT mode
This is the way to run HHVM in the interpreted mode

``` 
$ git revert 5333b8b815b76c2e878bb959a70509d9cb6de890
```

## libevent issue
On my current system with Ubuntu 15.04, it is failing to build due to libevent. So, I need to apply this patch
```
@@ -68,7 +68,7 @@ IF(LibEvent_FOUND)
       SET(CMAKE_REQUIRED_DEFINITIONS -DEVENT_VERSION_WANTED=0x1040300)
       CHECK_C_SOURCE_COMPILES("${VERSION_CHECK_SOURCE}" HAVE_LIBEVENT_143)
       IF(NOT LIBEVENT_VERSION_143)
-        message(FATAL_ERROR "Couldn't find at least libevent 1.4.3+")
+        message("Couldn't find at least libevent 1.4.3+")
       ENDIF()
     ELSE()
```

## Relocation issue
As relocation code for HHVM has ```x64``` specific code, for now, it must to be disable to run it in ```PPC64``` architecture.
In order to disable relocation, set the variable ```hhvm.jit_relocation_size``` to ```0```.
This variable is located in the php.ini that must be located in ```/etc/hhvm/php.ini```.

```php.ini``` Example:

```.ini
[date]
date.timezone = America/Los_Angeles

[php]
error_reporting = E_ALL & ~E_NOTICE

[hhvm]
hhvm.jit = true
hhvm.jit_a_size = 10485760
hhvm.jit_a_cold_size = 4194304
hhvm.jit_a_frozen_size = 6291456
hhvm.jit_global_data_size = 2097152
hhvm.enable_zend_compat = true
hhvm.mysql.read_timeout = 5000
hhvm.error_handling.notice_frequency = 1
hhvm.error_handling.warning_frequency = 1
hhvm.http.slow_query_threshold = 0
hhvm.resource_limit.serialization_size_limit = 134217728
hhvm.libxml.ext_entity_whitelist = "file"
; We run the typechecker in our CI systems anyway; running it usually isn't
; a good idea if you have a full framework_downloads/ directory.
hhvm.hack.lang.auto_typecheck = 0
hhvm.jit_relocation_size = 0
```
## Enable Hack

In order to use hack you need to install ocaml. Ubuntu 15.04 doesn't have a .deb package so you need to install it from the repository:

Clone the repository and enter the directory.

```
# git clone https://github.com/ocaml/ocaml.git
# cd ocaml
```

Checkout the following commit: 

```
# git checkout b626516a327688487054913d9d61cef3473c29b9
```

Run configure script. By default it will install be installed on /usr/local but you can install it at another 
location using prefix option:

```
# ./configure --prefix /usr
```

Run make:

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

With ocaml installed you can compile hack. You can go to folder ```hphp/hack``` and do:
```
# bash ./configure
# make all
# make install
``` 
Additionally you can run make hack_tests to run tests.
 
Troubleshooting

Depending on ocaml version you may get a warning like `Please disambiguate if this is wrong` this is happens with ocaml < 4.02 versions because it doesn't support type ambiguities and the compilation will fail because if the option warn-error is enabled. So you can edit ```hack/src/_tags``` and remove the ```, warn_error_A``` from the first line.
