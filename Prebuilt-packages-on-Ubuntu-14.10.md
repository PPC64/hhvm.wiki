To install prebuilt packages for Ubuntu 14.10:

```sh
# installs add-apt-repository
sudo apt-get install software-properties-common

sudo apt-key adv --recv-keys --keyserver hkp://keyserver.ubuntu.com:80 0x5a16e7281be7a449
sudo add-apt-repository 'deb http://dl.hhvm.com/ubuntu utopic main'
sudo apt-get update
sudo apt-get install hhvm
```
```sh
# If you are getting segfaults
sudo apt-get install hhvm-dbg
# Living on the edge (rebuilt everyday, unstable)
sudo apt-get install hhvm-nightly
# Segfaults in the nightly
sudo apt-get install hhvm-nightly-dbg
```

```sh
# If you got a libgmp.so.10 error
sudo apt-get install libgmp-dev
# If you got a libmemcachedutil.so.2 error
sudo apt-get install libmemcached-dev
```

```sh
# If you get a GPG error updating package list
wget http://dl.hhvm.com/conf/hhvm.gpg.key
sudo apt-key add hhvm.gpg.key
```

If this repo is slow for you, choose a different [[Mirror]].

----
See also:
 * [repositories for LTS releases](../Long-term-support-%28LTS%29)