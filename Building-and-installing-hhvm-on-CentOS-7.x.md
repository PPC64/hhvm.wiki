    cd /tmp
    wget http://dl.fedoraproject.org/pub/epel/7/x86_64/e/epel-release-7-2.noarch.rpm
    yum install epel-release-7-2.noarch.rpm

    yum install gcc gcc-c++ cmake git

    yum install psmisc binutils-devel boost-devel libmcrypt-devel libmemcached-devel jemalloc-devel libevent-devel sqlite-devel libxslt-devel libicu-devel tbb-devel libzip-devel bzip2-devel openldap-devel readline-devel  elfutils-libelf-devel libdwarf-devel libcap-devel libyaml-devel libedit-devel lz4-devel libvpx-devel unixODBC-devel libgmp-devel libpng-devel ImageMagick-devel curl-devel expat-devel
    yum install mariadb-devel curl-devel expat-devel libpng-devel


    cd /tmp
    wget https://google-glog.googlecode.com/files/glog-0.3.3.tar.gz
    tar xvzf glog-0.3.3.tar.gz
    cd glog-0.3.3
    ./configure 
    make
    make install

    cd /tmp
    wget http://www.geocities.jp/kosako3/oniguruma/archive/onig-5.9.5.tar.gz
    tar xvzf onig-5.9.5.tar.gz
    cd onig-5.9.5 
    ./configure
    make
    make install


    cd /tmp
    git clone https://github.com/facebook/hhvm -b master  hhvm  --recursive

    cd /tmp/hhvm
    ./configure

    ## use newer ImageMagick from remi
    wget http://rpms.famillecollet.com/enterprise/remi-release-7.rpm 
    sudo rpm -Uvh remi-release-7*.rpm
    ## remove the obsolete ImageMagick version
    yum remove ImageMagick
    yum install ImageMagick-last* --enablerepo=remi
    cmake  -D LIBMAGICKWAND_INCLUDE_DIRS="/usr/include/ImageMagick-6" -D LIBODBC_INCLUDE_DIRS="/usr/lib64" -D LIBODBC_LIBRARIES="/usr/lib64" -D LIBVPX_INCLUDE_DIRS="/usr/lib64" -D LIBXSLT_INCLUDE_DIR="/usr/lib64" -D LIBXSLT_LIBRARIES="/usr/lib64/libxslt.so"  -D LIBMAGICKWAND_LIBRARIES="/usr/lib64/libMagickWand-6.Q16.so" -D LIBMAGICKCORE_LIBRARIES="/usr/lib64/libMagickCore-6.Q16.so" .

    make -j4

    ./hphp/hhvm/hhvm --version

    ## adding HHVM to services
    vim /etc/systemd/system/hhvm.service :

    [Unit]
    Description=HHVM HipHop Virtual Machine (FCGI)
 
    [Service]
    ExecStart=/usr/local/bin/hhvm --config /etc/hhvm/server.hdf --user nobody --mode daemon -vServer.Type=fastcgi -vServer.Port=9000
 
    [Install]
    WantedBy=multi-user.target

    --

    systemctl enable hhvm
    systemctl start hhvm
    systemctl status hhvm