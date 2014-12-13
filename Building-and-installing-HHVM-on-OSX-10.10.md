# Important: Work in Progress - Check back later.

## Install by hand

### Install dependencies
```sh
brew install freetype gettext cmake git libtool mcrypt oniguruma re2c  \
             autoconf libelf readline automake mysql-connector-c pcre  \
             gd icu4c libmemcached pkg-config tbb imagemagick binutils \
             curl imap-uw libxslt libevent sqlite openssl glog boost
```

Install some packages that are not (yet) part of homebrew:

```sh
brew install \
  https://gist.githubusercontent.com/slbmeh/9059260/raw/1cbf0f6f5639b4a066395bedb702cdd6bd895d15/libdwarf.rb \
  https://gist.githubusercontent.com/sgolemon/8fdc7e2afcd73a960b9c/raw/1211e21151ed3443dbc027e5383fb49e9eb1ab91/jemallocfb.rb \
  https://gist.githubusercontent.com/danslo/7bfa0b8a33271ce0089d/raw/72dbc13c0608ac558520441e194f64630e97e213/binutilsfb.rb
```