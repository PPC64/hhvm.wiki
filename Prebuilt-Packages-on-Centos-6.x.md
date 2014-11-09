**These are _unofficial_ community-provided packages not supported by the HHVM team; for instructions on building from source, see https://github.com/facebook/hhvm/wiki/Building-and-installing-HHVM-on-CentOS-6.4**

**Similar Pages:**
- [[Prebuilt Packages on Centos 6.4]],
- [[Prebuilt Packages on Centos 6.5]].

## First, Install epel and hhvm repository configuration

### HHVM 2.x  (_old version_)
    sudo rpm -Uvh http://dl.fedoraproject.org/pub/epel/6/x86_64/epel-release-6-8.noarch.rpm
    sudo rpm -Uvh http://dheche.fedorapeople.org/hhvm/el6/RPMS/x86_64/hhvm-release-6-1.noarch.rpm

or
    
### HHVM 3.x
    sudo rpm -Uvh http://dl.fedoraproject.org/pub/epel/6/x86_64/epel-release-6-8.noarch.rpm
    sudo rpm -Uvh http://yum.gleez.com/6/x86_64/gleez-repo-6-0.el6.noarch.rpm


## Then, Install HHVM
    sudo yum install hhvm

## Alternatives

There are also some up-to-date packages for HHVM available from http://www.hop5.in/ -- beware, along with being unofficial, unsupported, community-maintained packages, they are **known to be missing Hack support** (no `hh_client` binary) and **should not be used if you intend to write Hack code**.