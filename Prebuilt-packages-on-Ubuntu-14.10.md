The installation process for HHVM on Ubuntu 14.10 (Utopic Unicorn) is about the same as [[Ubuntu 14.04 (Trusty Tahr)|Prebuilt packages on Ubuntu 14.04]] except that in addition to these packages you'll need to install some other packages that are not available in the Ubuntu 14.10 Official Repositories, [libmemcached10][1] ([Direct Link][2]), [librtmp0][3] ([Direct Link][4], depends on libgnutls26 that is installable via apt).

[1]:http://www.ubuntuupdates.org/package/core/trusty/main/base/libmemcached10
[2]:http://security.ubuntu.com/ubuntu/pool/main/libm/libmemcached/libmemcached10_1.0.8-1ubuntu2_amd64.deb
[3]:http://packages.ubuntu.com/trusty/amd64/librtmp0
[4]:http://mirrors.kernel.org/ubuntu/pool/main/r/rtmpdump/librtmp0_2.4+20121230.gitdf6c518-1_amd64.deb