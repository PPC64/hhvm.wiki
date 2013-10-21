WORK IN PROGRESS (Very similar to CentOS 6.4)

## Switch to root

```sh
sudo -i
```

## Packages installation

```sh
yum -y install git svn cpp make autoconf automake libtool patch memcached gcc-c++ cmake wget boost-devel mysql-devel pcre-devel gd-devel libxml2-devel expat-devel libicu-devel bzip2-devel oniguruma-devel openldap-devel readline-devel libc-client-devel libcap-devel binutils-devel pam-devel elfutils-libelf-devel curl-devel chrpath cmake jemalloc-devel libIDL-devel libmcrypt-devel
```

## Building Dependencies

```sh
cd ~ && \
git clone git://github.com/facebook/hhvm.git && \
cd hhvm && \
export CMAKE_PREFIX_PATH=`pwd`/.. && \
export HPHP_HOME=`pwd` && \
cd ..
```

### tbb (4.0 or newer)

```sh
wget https://www.threadingbuildingblocks.org/sites/default/files/software_releases/source/tbb42_20130725oss_src.tgz && \
tar zxvf tbb42*.tgz && \
cd tbb42* && \
cd src && \
make && \
mkdir -p /usr/include/serial && \
cp -a include/serial/* /usr/include/serial/ && \
mkdir -p /usr/include/tbb && \
cp -a include/tbb/* /usr/include/tbb/ && \
cp build/linux_intel64*/libtbb.so.2 /usr/lib64/ && \
ln -s /usr/lib64/libtbb.so.2 /usr/lib64/libtbb.so && \
cd ../..
```

### libDwarf

```sh
git clone git://libdwarf.git.sourceforge.net/gitroot/libdwarf/libdwarf && \
cd libdwarf/libdwarf && \
./configure && \
make && \
cp libdwarf.a /usr/lib64/ && \
cp libdwarf.h /usr/include/ && \
cp dwarf.h /usr/include/ && \
cd ../..
```

### libevent

```sh
git clone git://github.com/libevent/libevent.git && \
cd libevent && \
git checkout release-1.4.14b-stable && \
cat ../hhvm/hphp/third_party/libevent-1.4.14.fb-changes.diff | patch -p1 && \
./autogen.sh && \
./configure --prefix=$CMAKE_PREFIX_PATH && \
make && \
make install && \
cd ..
```

### Google glog

```sh
wget https://google-glog.googlecode.com/files/glog-0.3.3.tar.gz && \
tar zxvf glog-0.3.3.tar.gz && \
svn checkout http://google-glog.googlecode.com/svn/trunk/ google-glog && \
cd google-glog && \
./configure --prefix=$CMAKE_PREFIX_PATH && \
make && \
make install && \
cd ..
```

### libmemcached
```sh
wget http://launchpad.net/libmemcached/1.0/0.49/+download/libmemcached-0.49.tar.gz && \
tar -xzvf libmemcached-0.49.tar.gz && \
cd libmemcached-0.49 && \
./configure --prefix=$CMAKE_PREFIX_PATH && \
make && \
make install && \
cd ..
```

### JEMalloc 3.0

```sh
wget http://www.canonware.com/download/jemalloc/jemalloc-3.0.0.tar.bz2 && \
tar xjvf jemalloc-3.0.0.tar.bz2 && \
cd jemalloc-3.0.0 && \
./configure --prefix=$CMAKE_PREFIX_PATH && \
make && \
make install && \
cd ..
```

## Building HHVM

### Refreshing library cache

```sh
ldconfig
```

### Compiling and installing

```sh
cd hhvm && \
export HPHP_HOME=`pwd` && \
cmake . && \
make
```