HHVM is an open-source virtual machine designed for executing programs written in Hack and PHP. This is the home page for the HHVM port to POWER (ppc64el).

For official HHVM's wiki, access [this page](https://github.com/facebook/hhvm/wiki)

* Tasks
    * [[Creating a new task|Creating-a-new-task]]
    * [Task list] (https://github.com/PPC64/hhvm/labels/task)

* Related Issues
    * Open
        * libicu
            * [Different behavior between x86_64 and ppc64le in overflow in locale_get_display_name] (http://bugs.icu-project.org/trac/ticket/11936)
        * [[libevent issue]]
        * [[Relocation issue]]

* Development topics
    * [[Performance]]
    * [[VASM Unofficial Documentation]]
    * Force only interpretation mode 
        * Use `-m interp` on the command line, or
        * Set `hhvm.jit = false` on `[HHVM]` topic on your `php.ini` configuration file or, 
        * The hardcoded way, [revert this commit](https://github.com/PPC64/hhvm/commit/5333b8b815b76c2e878bb959a70509d9cb6de890)
    * [[Branch taking too many instructions]]


* [[Install on Ubuntu system 14.04/15.04]]

* [[Install on Ubuntu system 16.04]]

* [[Install and run OSS Performance]]

* [[Install and run Magento on HHVM and Nginx]]

* [[Install HHVM, Nginx and, Magento 2 on CentOS 7]]