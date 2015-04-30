# Important: Work in Progress - Check back later.

## 1. Install GCC Version 4.9.2

The version of GCC which comes with CentOS is too old.

<kbd>1</kbd> Install Tools & Packages necessary for building GCC

````
sudo yum install gcc-c++ libgcc glibc-devel libgcc.i686 glibc-devel.i686 binutils gzip bzip2 make tar perl zip unzip
```

Note: Here we also installs 32-bit ('i386') C library and headers (`libgcc.i686` `glibc-devel.i686`). If you don't need to compile programs in 32-bits on your system, just configure with `--disable-multilib`

<kbd>2</kbd> Download GCC v4.9.2
````
cd /tmp && sudo wget ftp://ftp.gnu.org/gnu/gcc/gcc-4.9.2/gcc-4.9.2.tar.gz -O gcc-current.tar.gz && \
sudo mkdir gcc-current && sudo tar -zxvf gcc-current.tar.gz  -C /tmp/gcc-current --strip-components=1
````

<kbd>3</kbd> Download Support Libraries: GMP, MPFR, MPC, ISL, CLOOG

````
### gmp
cd /tmp/gcc-current && sudo wget https://gmplib.org/download/gmp-6.0.0/gmp-6.0.0.tar.bz2 -O gmp-current.tar.bz2 && \
sudo mkdir gmp && sudo tar -jxvf gmp-current.tar.bz2  -C /tmp/gcc-current/gmp --strip-components=1

### mpfr
cd /tmp/gcc-current && sudo wget http://www.mpfr.org/mpfr-current/mpfr-3.1.2.tar.bz2 -O mpfr-current.tar.bz2 && \
sudo mkdir mpfr && sudo tar -jxvf mpfr-current.tar.bz2  -C /tmp/gcc-current/mpfr --strip-components=1

### mpc
cd /tmp/gcc-current && sudo wget http://www.multiprecision.org/mpc/download/mpc-1.0.3.tar.gz -O mpc-current.tar.gz && \
sudo mkdir mpc && sudo tar -zxvf mpc-current.tar.gz  -C /tmp/gcc-current/mpc --strip-components=1

### isl
cd /tmp/gcc-current && sudo wget ftp://ftp.irisa.fr/pub/mirrors/gcc.gnu.org/gcc/infrastructure/isl-0.12.2.tar.bz2 -O isl-current.tar.bz2 && \
sudo mkdir isl && sudo tar -jxvf isl-current.tar.bz2  -C /tmp/gcc-current/isl --strip-components=1

### cloog
cd /tmp/gcc-current && sudo wget http://bastoul.net/cloog/pages/download/cloog-0.18.2.tar.gz -O cloog-current.tar.gz && \
sudo mkdir cloog && sudo tar -zxvf cloog-current.tar.gz  -C /tmp/gcc-current/cloog --strip-components=1
````

<kbd>4</kbd> Compile GCC

````
sudo mkdir /tmp/gcc-build && cd /tmp/gcc-build
sudo ../gcc-current/configure --enable-languages=c,c++,fortran --enable-multilib --prefix=/usr/local/gcc
sudo make
sudo make install
````

<kbd>5</kbd> Move Old GCC and Replace With New Version

````
sudo mv /usr/bin/gcc  /usr/bin/gcc_old
sudo mv /usr/bin/g++  /usr/bin/g++_old
sudo mv /usr/bin/c++ /usr/bin/c++_old
sudo mv /usr/bin/cpp /usr/bin/cpp_old

sudo ln -s -f /usr/local/gcc/bin/gcc  /usr/bin/gcc
sudo ln -s -f /usr/local/gcc/bin/g++  /usr/bin/g++
sudo ln -s -f /usr/local/gcc/bin/c++ /usr/bin/c++
sudo ln -s -f /usr/local/gcc/bin/cpp /usr/bin/cpp
sudo ln -s -f /usr/local/gcc/bin/gfortran /usr/bin/gfortran
sudo ln -s -f /usr/local/gcc/bin/gcov /usr/bin/gcov

sudo cp /usr/local/gcc/lib64/libstdc++.so.6.0.20 /usr/lib64/.
sudo mv /usr/lib64/libstdc++.so.6 /usr/lib64/libstdc++.so.6.bak
sudo ln -s -f /usr/lib64/libstdc++.so.6.0.20 /usr/lib64/libstdc++.so.6
````