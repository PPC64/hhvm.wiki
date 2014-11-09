## Prepare
First of all, you need something from epel and remi:

```sh
rpm -Uvh http://dl.fedoraproject.org/pub/epel/7/x86_64/e/epel-release-7-2.noarch.rpm
rpm -Uvh http://rpms.famillecollet.com/enterprise/remi-release-7.rpm # ImageMagick
```

Then get some development packages:
```Bash
# Use bash brace extension here or the list would be really frightening
yum install gcc gcc-c++ cmake git psmisc {binutils,boost,jemalloc}-devel \
{sqlite,tbb,bzip2,openldap,readline,elfutils-libelf,libdwarf}-devel \
{ibedit,lz4,unixODBC,curl,expat,mariadb,ImageMagick}-devel \
lib{xslt,event,yaml,vpx,gmp,png,zip,icu,mcrypt,memcached,cap,dwarf}-devel
# Not really sure about what we are doing.
yum remove ImageMagick
yum install ImageMagick-last* --enablerepo=remi # Newer one
```

### Google Glog
```Bash
cd /tmp
wget https://google-glog.googlecode.com/files/glog-0.3.3.tar.gz &&
tar xvzf glog-0.3.3.tar.gz && cd glog-0.3.3 &&
./configure && make && make install
```

### Onig
```Bash
cd /tmp
wget http://www.geocities.jp/kosako3/oniguruma/archive/onig-5.9.5.tar.gz &&
tar xvzf onig-5.9.5.tar.gz && cd onig-5.9.5 &&
./configure && make && make install
```

## Grab the Source
```Bash
cd /tmp
git clone https://github.com/facebook/hhvm -b master  hhvm  --recursive
cd hhvm
```
## Then build it!
```Bash
./configure
# As you can see, we seem to be using the version we got from remi:
cmake -D LIBMAGICKWAND_INCLUDE_DIRS="/usr/include/ImageMagick-6" \
-D LIBODBC_INCLUDE_DIRS="/usr/lib64" -D LIBODBC_LIBRARIES="/usr/lib64" \
-D LIBVPX_INCLUDE_DIRS="/usr/lib64" -D LIBXSLT_INCLUDE_DIR="/usr/lib64" \
-D LIBXSLT_LIBRARIES="/usr/lib64/libxslt.so" \
-D LIBMAGICKWAND_LIBRARIES="/usr/lib64/libMagickWand-6.Q16.so" \
-D LIBMAGICKCORE_LIBRARIES="/usr/lib64/libMagickCore-6.Q16.so" .
make -j$(($(nproc)+1)) # make with CORE_COUNT+1 threads, that would be fast.
# Test..
./hphp/hhvm/hhvm --version
```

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