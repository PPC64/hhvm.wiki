# HipHop-PHP install in FreeBSD 8.2
You can try to build on any FreeBSD with gcc44 available, I've successfully built ot on 8.1, 8.2 and 9.0, all 64bit.

## Fix before FreeBSD update
> mkdir -p /usr/src/lib/libc/gen

## Update FreeBSD
> freebsd-update fetch

> freebsd-update install

## Add required packages to build HPHP and HPHPI
> pkg_add -r cmake flex bison re2c openssl gd libxml2 pcre oniguruma boost-libs libmemcached libmcrypt binutils expat mysql50-client wget tbb icu openldap24-client libexecinfo gcc44 gawk git cclient mc

 _* gcc44 seems to be the most optimal option since other versions produce broken or buggy builds._

## Fix for CClient 2007
<pre>
cd /usr/local/lib
ln -s libc-client4.a libc-client.a
ln -s libc-client4.so libc-client.so
ln -s libc-client4.so.9 libc-client.so.9
</pre>

## Create a directory for build
<pre>
mkdir ~/hhbuild
cd ~/hhbuild
</pre>

## Get the latest HipHop code
<pre>
git clone git://github.com/facebook/hiphop-php.git
cd hiphop-php
git submodule init
git submodule update
</pre>

## Configure environment
You'll have to do this every time you're going to use HipHop.
<pre>
export CC=/usr/local/bin/gcc44
export CXX=/usr/local/bin/g++44
export HPHP_HOME=`pwd`
export HPHP_LIB=`pwd`/bin
</pre>
With FreeBSD 9.0, you're also have to explicitly link to iconv library:
<pre>
export LDFLAGS="-liconv"
</pre>

## Build patched libevent
<pre>
cd ..
fetch https://github.com/downloads/libevent/libevent/libevent-1.4.13-stable.tar.gz
tar -zxf libevent-1.4.13-stable.tar.gz
cd libevent-1.4.13-stable
patch -p1 &lt; ../hiphop-php/src/third_party/libevent-1.4.13.fb-changes.diff
./configure
make
make install
cd ..
rm -rf libevent-1.4.13-stable
</pre>

## Build patched CURL
<pre>
fetch http://curl.haxx.se/download/curl-7.20.0.tar.gz
tar -zxf curl-7.20.0.tar.gz
cd curl-7.20.0
patch -p1 &lt; ../hiphop-php/src/third_party/libcurl.fb-changes.diff
./configure
make
make install
cd ..
rm -rf curl-7.20.0
</pre>

## Apply unofficial patches (until official fixes)
<pre>
fetch http://cpp.in/dev/hphp-freebsd-20120211.patch
cd hiphop-php
patch &lt; ../hphp-freebsd-20120211.patch
</pre>
For FreeBSD 9.0 you need to download and apply additional libmemcached patch:
<pre>
cd ..
fetch http://cpp.in/dev/hphp-libmemcached-1.0.patch
cd hiphop-php
patch &lt; ../hphp-libmemcached-1.0.patch
</pre>

## Configure libmap
Since we're using new gcc, we should make HipHop to use new libstdc++. Put this to /etc/libmap.conf:
<pre>
[hphp]
libstdc++.so.6 gcc44/libstdc++.so.6

[hphpi]
libstdc++.so.6 gcc44/libstdc++.so.6

[program]
libstdc++.so.6 gcc44/libstdc++.so.6
</pre>

## Build HipHop
<pre>
cmake .
make
</pre>
