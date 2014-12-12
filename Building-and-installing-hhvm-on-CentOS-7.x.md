## Prepare
We are not using sudo here because it makes the columns so long. Do it yourself or just be root here, for a short while.

First of all, you need something from epel and remi:

```sh
rpm -Uvh http://dl.fedoraproject.org/pub/epel/7/x86_64/e/epel-release-7-5.noarch.rpm
rpm -Uvh http://rpms.famillecollet.com/enterprise/remi-release-7.rpm # ImageMagick
```

Then get some development packages:
```Bash
# Use bash brace extension here or the list would be really frightening
yum install cpp gcc-c++ cmake git psmisc {binutils,boost,jemalloc}-devel \
{sqlite,tbb,bzip2,openldap,readline,elfutils-libelf,libdwarf}-devel \
{libedit,gmp,lz4,unixODBC,curl,expat,mariadb,ImageMagick}-devel \
lib{xslt,event,yaml,vpx,png,zip,icu,mcrypt,memcached,cap,dwarf}-devel \
libmemcached-devel mysql-devel pcre-devel libevent-devel libcurl-devel \
libxml2-devel libxslt-devel expat-devel libicu-devel 
# Not really sure about what we are doing, don't do this if you don't want to
yum remove ImageMagick
yum install ImageMagick-last* --enablerepo=remi # Newer one
```
If you decided to use `clang` instead of `gcc/g++` stuffs, replace `gcc-c++` with `clang-devel` (of cource you can install both.) `clang` uses less memory and time to build hhvm.

### Google Glog
```Bash
cd /tmp
wget https://google-glog.googlecode.com/files/glog-0.3.3.tar.gz &&
tar xvzf glog-0.3.3.tar.gz && cd glog-0.3.3 &&
./configure && make && sudo make install
```

### Onig
```Bash
cd /tmp
wget http://www.geocities.jp/kosako3/oniguruma/archive/onig-5.9.5.tar.gz &&
tar xvzf onig-5.9.5.tar.gz && cd onig-5.9.5 &&
./configure && make && sudo make install
```

## Grab the Source
```Bash
cd /tmp
git clone https://github.com/facebook/hhvm -b master  hhvm  --recursive
cd hhvm
```
## Then build it!
```Bash
# ./configure # That is a cmake wrapper, ignore it.
cmake -DLIB{XSLT,ODBC}_LIBRARIES="/usr/lib64" \
-DLIB{VPX,ODBC,XSLT}_INCLUDE_DIRS="/usr/lib64" \
-DLIBMAGICKWAND_INCLUDE_DIRS="/usr/include/ImageMagick-6" \
-DLIBMAGICK{CORE,WAND}_LIBRARIES="/usr/lib64/libMagickWand-6.Q16.so" .
make -j$(($(nproc)+1)) # make with CORE_COUNT+1 threads, that would be fast.
# Test..
./hphp/hhvm/hhvm --version
# Install it..
sudo make install
```

If you are using clang, add these to the cmake options:
```Bash
-DCMAKE_CXX_COMPILER=/usr/bin/clang++ -DCMAKE_{C,ASM}_COMPILER=/usr/bin/clang
```

### HELP NEEDED in this chapter
We need someone to make sure all those cmake defines are necessary and more importantly, correct.

As you can see, we are using the version we got from remi. Comment those ImageMagick stuffs if you did nothing with the remi repo. 

The `LIB{VPX,ODBC,XSLT}_INCLUDE_DIRS` define looks suspicious. We need someone to test this — maybe we don't need to force lib64.


## Add HHVM to services
Add these to `/etc/systemd/system/hhvm.service`:
```ini
[Unit]
Description=HHVM HipHop Virtual Machine (FCGI)
 
[Service]
ExecStart=/usr/local/bin/hhvm --config /etc/hhvm/server.hdf --user nobody --mode daemon -vServer.Type=fastcgi -vServer.Port=9000
 
[Install]
WantedBy=multi-user.target
```
And do some systemctl work to make it start automatically:
```Bash
systemctl enable hhvm
systemctl start hhvm
systemctl status hhvm
```