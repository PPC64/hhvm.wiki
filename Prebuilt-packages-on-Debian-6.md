**Warning: this page is a work in progress!**

To install prebuilt packages for Debian 6 (amd64), add the repository to your /etc/apt/sources.list:
```sh
echo "deb http://packages.kiezo.nl/repos/apt/debian squeeze main" >> /etc/apt/sources.list
```

Currently, you have to install dependencies manually. I will fix this next week.
```sh
echo "deb http://ftp.nl.debian.org/debian testing main" >> /etc/apt/sources.list
echo 'APT::Default-release "stable";' > /etc/apt/apt.conf.d/51stable
apt-get update

apt-get install git-core cmake libmysqlclient-dev \
  libxml2-dev libmcrypt-dev libicu-dev openssl build-essential binutils-dev \
  libcap-dev libgd2-xpm-dev zlib1g-dev libtbb-dev libonig-dev libpcre3-dev \
  autoconf libtool libcurl4-openssl-dev wget memcached \
  libreadline-dev libncurses-dev libmemcached-dev libbz2-dev \
  libc-client2007e-dev php5-mcrypt php5-imagick libgoogle-perftools-dev \
  libcloog-ppl0 libelf-dev libdwarf-dev libunwind7-dev subversion \
  libtbb2/wheezy libtbb-dev/wheezy g++-4.7/wheezy gcc-4.7/wheezy \
  libc6-dev/wheezy libmpfr4/wheezy libgcc1/wheezy binutils/wheezy \
  libc6/wheezy libc-dev-bin/wheezy libc-bin/wheezy libgomp1/wheezy \
  libstdc++6-4.7-dev/wheezy libstdc++6/wheezy cmake/wheezy \
  libarchive12/wheezy cmake-data/wheezy libacl1/wheezy libattr1/wheezy \
  g++/wheezy cpp/wheezy gcc/wheezy make/wheezy libboost-thread1.49.0/wheezy \
  libboost-thread-dev/wheezy libgd2-xpm-dev/squeeze libfontconfig1-dev/squeeze \
  pkg-config/wheezy libdwarf-dev/wheezy binutils-dev/wheezy libboost-system1.49-dev/wheezy \
  libboost-program-options1.49-dev/wheezy libboost-filesystem1.49-dev/wheezy
```

Then import the public key and update your package index:

```sh
wget -O - http://packages.kiezo.nl/repos/apt/debian/public.gpg.key|apt-key add -
apt-get update
```

Finally, you can install (or update) your package with the normal apt-get install process:

```sh
apt-get install hiphop-php
```