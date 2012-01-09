# HipHop-PHP install in FreeBSD 8.2

## Fix before FreeBSD update
> mkdir -p /usr/src/lib/libc/gen

## Update FreeBSD
> freebsd-update fetch

> freebsd-update install

## Add required packages to build HPHP and HPHPI
> pkg_add -r cmake flex bison re2c openssl gd libxml2 pcre oniguruma boost-libs libmemcached libmcrypt binutils expat mysql50-client wget tbb icu openldap24-client libexecinfo gcc44 gawk git cclient mc

 _* current gcc46 is buggy for HipHop build!_

## Fix for CClient 2007
> cd /usr/local/lib

> ln -s libc-client4.a libc-client.a

> ln -s libc-client4.so libc-client.so

> ln -s libc-client4.so.9 libc-client.so.9

# Some code fixes for current GIT sources - until official fixes

src/runtime/base/util/thrift_buffer.h:
<pre>
	#ifdef __FreeBSD__
	#define __FREEBSD__ 1
	#endif
</pre>

src/runtime/base/zend/zend_string.cpp:
<pre>
	#ifdef __FreeBSD__
	#define __FREEBSD__ 1
	#endif
</pre>

src/runtime/ext/ext_ipc.cpp:
<pre>
	#ifdef __FreeBSD__
	#define __FREEBSD__ 1
	#endif
</pre>

src/runtime/ext/ext_posix.cpp:
<pre>
	#ifdef __FreeBSD__
	#define __FREEBSD__ 1
	#endif
</pre>

src/runtime/ext/ext_thrift.cpp:
<pre>
	#ifdef __FreeBSD__
	#define __FREEBSD__ 1
	#endif
</pre>

src/runtime/base/builtin_functions.cpp:1087
<pre>
#ifdef __FreeBSD__
# ifdef isset
#  undef isset
# endif
#endif	
</pre>


# HipHop-PHP build script

Download **libevent** from: https://github.com/downloads/libevent/libevent/libevent-1.4.13-stable.tar.gz

Download **curl** from: http://curl.haxx.se/download/curl-7.20.0.tar.gz

**build.hphp.freebsd.sh:**
<pre>
#!/bin/tcsh
# HipHop-PHP build script by LouiSe@louise.hu

setenv BUILD_HOME /home/louise/hiphop

setenv CC /usr/local/bin/gcc43
setenv CXX /usr/local/bin/g++43
setenv CPP /usr/local/bin/g++43

## Get latest sources from GIT repository
git clone git://github.com/facebook/hiphop-php.git
cd hiphop-php
git submodule init
git submodule update
cd ..

## Patch libevent
rm -rf libevent-1.4.13-stable
tar xvzpf libevent-1.4.13-stable.tar.gz
cd libevent-1.4.13-stable
cp ../hiphop-php/src/third_party/libevent-1.4.13.fb-changes.diff .
patch -p1 < libevent-1.4.13.fb-changes.diff
./configure --prefix=${BUILD_HOME}
make
make install
cd ..

## Patch curl
rm -rf curl-7.20.0
tar xvzpf curl-7.20.0.tar.gz
cd curl-7.20.0
cp ../hiphop-php/src/third_party/libcurl.fb-changes.diff .
patch -p1 < libcurl.fb-changes.diff
./configure --prefix=${BUILD_HOME}
make
make install
cd ..

## Initializing HipHop and CMAKE environment
setenv HPHP_HOME ${BUILD_HOME}/hiphop-php
setenv HPHP_LIB ${HPHP_HOME}/bin
setenv CMAKE_PREFIX_PATH ${HPHP_HOME}/../

## Build HipHop
cd hiphop-php
rm CMakeCache.txt
cmake .
make
cd ..
</pre>