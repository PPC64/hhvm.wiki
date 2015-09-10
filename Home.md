HHVM is an open-source virtual machine designed for executing programs written in Hack and PHP. This is the home page for the HHVM port to Power (ppc64el).

## Task List

***

* [Task list] (https://github.com/PPC64/hhvm/labels/task)
* [Creating a new task] (https://github.com/PPC64/hhvm/wiki/Creating-a-new-task)

## Project Wiki

To further information about our project, access our [Wiki](https://github.com/PPC64/hhvm/wiki/HHVM-on-POWER-64-LE)


## Dependencies

```
sudo apt-get install git-core gawk cmake g++ libmysqlclient-dev \
  libxml2-dev libmcrypt-dev libicu-dev openssl build-essential binutils-dev \
  libcap-dev libgd2-xpm-dev zlib1g-dev libtbb-dev libonig-dev libpcre3-dev \
  autoconf automake libtool libcurl4-openssl-dev \
  wget memcached libreadline-dev libncurses-dev libmemcached-dev libbz2-dev \
  libc-client2007e-dev php5-mcrypt php5-imagick libgoogle-perftools-dev \
  libcloog-ppl0 libelf-dev libdwarf-dev subversion python-software-properties \
  libmagickwand-dev libxslt1-dev libevent-dev gawk \
  libyaml-dev gperf libevent-dev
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