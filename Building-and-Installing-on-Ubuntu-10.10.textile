HipHop has been developed on CentOS and Fedora, building on Ubuntu 10.10 is experimental.
At the moment, HipHop can only run on 64 bits systems.

h3. Packages installation

Using sudo or as root user:

@sudo apt-get install git-core cmake g++ libboost-dev libmysqlclient-dev libxml2-dev libmcrypt-dev libicu-dev openssl binutils-dev libcap-dev libgd2-xpm-dev zlib1g-dev libtbb-dev libonig-dev libpcre3-dev autoconf libtool libcurl4-openssl-dev libboost-system-dev libboost-program-options-dev libboost-filesystem-dev wget memcached libreadline-dev libncurses-dev libmemcached-dev libicu-dev libbz2-dev@

h3. Getting HipHop source-code

@mkdir hiphop@
@cd hiphop@
@git clone git://github.com/facebook/hiphop-php.git@
@cd hiphop-php@
@export CMAKE_PREFIX_PATH=`/bin/pwd`/../@
@export HPHP_HOME=`/bin/pwd`@
@export HPHP_LIB=`/bin/pwd`/bin@
@git submodule init@
@git submodule update@
@cd ..@

h3. Building third-party libraries

h4. libevent

@wget http://www.monkey.org/~provos/libevent-1.4.13-stable.tar.gz@
@tar -xzvf libevent-1.4.13-stable.tar.gz@
@cd libevent-1.4.13-stable@
@cp ../hiphop-php/src/third_party/libevent-1.4.13.fb-changes.diff .@
@patch -p1 < libevent-1.4.13.fb-changes.diff@
@./configure --prefix=$CMAKE_PREFIX_PATH@
@make@
@make install@
@cd ..@

h4. libCurl

Make sure that your system time is correct, otherwise ./configure will fail.

@wget http://curl.haxx.se/download/curl-7.20.0.tar.gz@
@tar -xvzf curl-7.20.0.tar.gz@
@cd curl-7.20.0@
@cp ../hiphop-php/src/third_party/libcurl.fb-changes.diff .@
@patch -p1 < libcurl.fb-changes.diff@
@./configure --prefix=$CMAKE_PREFIX_PATH@
@make@
@make install@
@cd ..@

h3. Building HipHop

@cd hiphop-php@
@cmake .@
@make@
