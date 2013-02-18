**This is a work in progress!**

Please follow the instructions on https://github.com/facebook/hiphop-php/wiki/Building-and-installing-HHVM-on-Debian-6 , but **skip** the "cmake" and "make" part. Credits go primarily to [Mark A. Hershberger](http://github.com/h4ck3rm1k3/).

Go to your hiphop-php directory:
```sh
cd ~/dev/hiphop-php
mkdir debian
```

Edit **debian/changelog**:
```sh
hiphop-php (0.1-1) unstable; urgency=low

  * Initial package

 -- Your Name <your-email@example.com>  Tue, 1 Jan 2013 0:0:0 +010
```
