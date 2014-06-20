**These are community-provided packages not supported by the HHVM team; for instructions on building from source, see https://github.com/facebook/hhvm/wiki/Building-and-installing-HHVM-on-CentOS-6.4**

## Install epel and hhvm repository configuration
    sudo rpm -Uvh http://dl.fedoraproject.org/pub/epel/6/x86_64/epel-release-6-8.noarch.rpm
    sudo rpm -Uvh http://dheche.fedorapeople.org/hhvm/el6/RPMS/x86_64/hhvm-release-6-1.noarch.rpm
    

## Install hhvm
    sudo yum install hhvm


## Alternatives

There are also some up-to-date packages for HHVM available from http://www.hop5.in/ -- beware, along with being unofficial, unsupported, community-maintained packages, they are **known to be missing Hack support** (no `hh_client` binary) and **should not be used if you intend to write Hack code**.