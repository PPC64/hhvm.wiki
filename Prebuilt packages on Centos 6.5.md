**These are _unofficial_ community-provided packages not supported by the HHVM team; for instructions on building from source, see https://github.com/facebook/hhvm/wiki/Building-and-installing-hhvm-on-centos-6.x**

[[Prebuilt Packages on Centos 6.x]] may provide better information. See Also [[Prebuilt Packages on Centos 6.4]].

## First, Install epel repository configuration
    
    sudo rpm -Uvh http://dl.fedoraproject.org/pub/epel/6/x86_64/epel-release-6-8.noarch.rpm


## Then, Install packages that are needed by HHVM
    sudo yum install libmcrypt-devel glog-devel jemalloc-devel tbb-devel libdwarf-devel mysql-devel \
    libxml2-devel libicu-devel pcre-devel gd-devel boost-devel sqlite-devel pam-devel \
    bzip2-devel oniguruma-devel openldap-devel readline-devel libc-client-devel libcap-devel \
    libevent-devel libcurl-devel libmemcached-devel


## Time to Install gleez repository configuration

    sudo rpm -Uvh http://yum.gleez.com/6/x86_64/gleez-repo-6-0.el6.noarch.rpm


If you get an error 403 message, saying that you have been banned from the site, you need to download the rpm file from a desktop machine, then transfer it via `FTP/SFTP/SCP`. After you have the file on the server, you can add it to your repositories:

    sudo rpm -Uvh gleez-repo-6-0.el6.noarch.rpm


## Install remi repository configuration

    sudo rpm -Uvh http://rpms.famillecollet.com/enterprise/6/remi/x86_64/remi-release-6.5-1.el6.remi.noarch.rpm


## Almost there - HHVM needs a few more packages to be installed

    yum --enablerepo=remi install libwebp mysql mysql-devel mysql-lib


## Finally, we can run the HHVM installation

    yum --nogpgcheck install hhvm

We use the `--nogpgcheck` argument, because some of the packages, installed by HHVM are not signed.

After the installation has finished, you can check whether HHVM is installed properly by running

    hhvm -a

You should be able to see something like this:

    Welcome to HipHop Debugger!
    Type "help" or "?" for a complete list of commands.

    Note: no server specified, debugging local scripts only.
    If you want to connect to a server, launch with "-h" or use:
      [m]achine [c]onnect <servername>

    hphpd> 
