**These are community-provided packages, and not supported by the HHVM team; for instructions on building from source, see https://github.com/facebook/hhvm/wiki/Building-and-installing-HHVM-on-CentOS-6.4**

**In particular, these packages are known to be missing Hack support (no `hh_client` binary) and should not be used if you intend to write Hack code.**

Taken from [nareshv.blogspot.com](http://nareshv.blogspot.com/2014/04/installing-hhvm-301-on-centos-65-64-bit.html)

1. Install Centos 6.4 64-bit (minimal is preferred)

2. Install epel repository

```
sudo yum install http://ftp.riken.jp/Linux/fedora/epel/6/i386/epel-release-6-8.noarch.rpm
```

3. download the hop5 repository configuration file

```
cd /etc/yum.repos.d

sudo wget http://www.hop5.in/yum/el6/hop5.repo
```

4. Install hhvm (hiphop-php)

```
sudo yum install hhvm
```
5. You can install olderversions from http://www.hop5.in/yum/el6/repoview/hhvm.html

## Package naming convention

```
hhvm-VERSION [VERSION -> hhvm/version)

hhvm-3.1.0-1.el6.x86_64 is 3.1.0 HHVM Version
```