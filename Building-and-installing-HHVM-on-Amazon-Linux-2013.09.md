WORK IN PROGRESS

## Packages installation

```sh
sudo yum -y update && \
sudo yum -y install \
	autoconf \
	automake \
	binutils-devel \
	boost-devel \
	bzip2-devel \
	chrpath \
	cmake \
	cpp \
	curl-devel \
	elfutils-libelf-devel \
	expat-devel \
	gd-devel \
	git \
	gcc47-c++ \
	jemalloc-devel \
	libc-client-devel \
	libcap-devel \
	libicu-devel \
	libIDL-devel \
	libmcrypt-devel \
	libtool \
	libxml2-devel \
	make \
	memcached \
	mysql-devel \
	oniguruma-devel \
	openldap-devel \
	pam-devel \
	patch \
	pcre-devel \
	readline-devel \
	svn \
	wget \
;
```

## Building Dependencies

```sh
cd ~ && \
git clone git://github.com/facebook/hhvm.git && \
cd hhvm && \
git submodule init && \
git submodule update && \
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
cd .. && \
sudo mkdir -p /usr/include/serial && \
sudo cp -a include/serial/* /usr/include/serial/ && \
sudo mkdir -p /usr/include/tbb && \
sudo cp -a include/tbb/* /usr/include/tbb/ && \
sudo cp build/linux_intel64*/libtbb.so.2 /usr/lib64/ && \
sudo ln -s /usr/lib64/libtbb.so.2 /usr/lib64/libtbb.so && \
cd ..
```

### libDwarf

```sh
git clone git://libdwarf.git.sourceforge.net/gitroot/libdwarf/libdwarf && \
cd libdwarf/libdwarf && \
./configure && \
make && \
sudo cp libdwarf.a /usr/lib64/ && \
sudo cp libdwarf.h /usr/include/ && \
sudo cp dwarf.h /usr/include/ && \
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
sudo make install && \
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
sudo make install && \
cd ..
```

### libmemcached
```sh
wget http://launchpad.net/libmemcached/1.0/0.49/+download/libmemcached-0.49.tar.gz && \
tar -xzvf libmemcached-0.49.tar.gz && \
cd libmemcached-0.49 && \
./configure --prefix=$CMAKE_PREFIX_PATH && \
make && \
sudo make install && \
cd ..
```

## Building HHVM

### Refreshing library cache

```sh
sudo ldconfig
```

### Compiling and installing

```sh
cd hhvm && \
export HPHP_HOME=`pwd` && \
cmake . && \
make
```