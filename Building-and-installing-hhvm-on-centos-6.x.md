We are using the older source (2.x) package from the repository here. You can just add the repository, and do some regular `rpm install hhvm` since there is no significant difference.

This page is somehow outdated, since the version from that repository is only 2.3.0. Read [[Prebuilt Packages on Centos 6.x]] and try to grab the source package from some other repositories.

### Additional Repository Config Installation
As CentOS doesn't provide some library/packages and some package provided by CentOS are too old, we can use the EPEL and HHVM Repository for CentOS/RHEL.

```sh
sudo rpm -Uvh http://dl.fedoraproject.org/pub/epel/6/x86_64/epel-release-6-8.noarch.rpm
sudo rpm -Uvh http://dheche.fedorapeople.org/hhvm/el6/RPMS/x86_64/hhvm-release-6-1.noarch.rpm
```

### Development Packages Installation

```sh
sudo yum install git cpp make autoconf automake libtool patch memcached gcc-c++ cmake \
  wget expat-devel binutils-devel elfutils-libelf-devel elfutils-libelf-devel-static rpmdevtools yum-utils
```

### Installation of Package that Needed by HHVM

```sh
sudo yum install libmcrypt-devel glog-devel jemalloc-devel tbb-devel libdwarf-devel mysql-devel \
  libxml2-devel libicu-devel pcre-devel gd-devel boost-devel sqlite-devel pam-devel \
  bzip2-devel oniguruma-devel openldap-devel readline-devel libc-client-devel libcap-devel \
  libevent-devel libcurl-devel libmemcached-devel
```

### Create rpmbuild Environment

```sh
rpmdev-setuptree
```

### Getting HHVM Source RPM

```sh
yumdownloader --source hhvm
```

### Building HHVM

```sh
rpmbuild --rebuild hhvm-2.3.0-0.2.el6.src.rpm 
```

### Installing HHVM

```sh
sudo yum localinstall ~/rpmbuild/RPMS/x86_64/hhvm-2.3.0-0.2.el6.x86_64.rpm
```

### Running Programs

* The hhvm binary can be found in `/usr/bin/hhvm`.
* You can start hhvm as daemon using `sudo /etc/init.d/hhvm start`
* If you want hhvm automagicly start every boot, run `sudo chkconfig hhvm on`
* Log files can be found in `/var/log/hhvm`

### The Hack language

See <https://github.com/facebook/hhvm/wiki/Building-the-Hack-Typechecker>.