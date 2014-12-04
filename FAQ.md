* [General](https://github.com/facebook/hhvm/wiki/FAQ#general)
* [Users](https://github.com/facebook/hhvm/wiki/FAQ#users)
* [Contributors](https://github.com/facebook/hhvm/wiki/FAQ#contributors)

# General

### What is the history of HHVM?

> For a history of what is now HHVM, please visit [our Wikipedia page](http://en.wikipedia.org/wiki/HHVM)

### How does Facebook use and run HHVM?

> Facebook's entire site runs on HHVM (desktop, api and mobile), both in development and production.

### What platforms is HHVM supported on?

> * **Linux**: HHVM has broad support on various flavors of Linux (Ubuntu, Debian, CentOS)
> * **Mac OS X**: HHVM has some support for Mac OS X. It runs in interpreted mode only right now (no JITted code).
> * **Windows**: There is currently no support for HHVM on Windows.

### What is the roadmap for HHVM? 

> We are always working to increase the performance of HHVM. That is a continuous effort on the HHVM roadmap.

> We are also always working to ensure that we engage with the HHVM community as much as possible, and make it even easier for the community to engage with us. We take that relationship very seriously. 

> However, beyond performance and community, the team has established goals to ensure that HHVM is a first class runtime for PHP.

> * Enhance Underlying HHVM Infastructure
>  * Support for Apache web server.
>  * Support for `php.ini` and associated options.
>  * Streamlining the installation process.
>  * Support for the ARMv8 (AArch64) architecture.

> * Parity
>  * Ensuring HHVM passes all unit tests for the top 20-30 PHP Frameworks.
>  * Continuing adding missing functionality and extensions so that more PHP code runs.
>  * Fixing bugs.

> * HHVM in the Real World
>  * Run the top 20-30 PHP Frameworks in real world scenarios.
>  * First-class documentation around HHVM.
>  * Super easy install on as many distributions as possible.

### Are there are any videos, presentations, etc. about HHVM?

> * For a discussion about HHVM and its benefits, please see [this PHP UK Conference 2013 presentation]
 (http://www.youtube.com/watch?v=Dwek7dZDFN0)
> * For a deep dive into the HHVM internals, please see [this QCon 2012 presentation](http://www.infoq.com/presentations/PHP-HHVM-Facebook).
> * Other information can be found in the references of [our Wikipedia page](http://en.wikipedia.org/wiki/HHVM).
> * Presentations from the [HACK Dev Days 2014](https://www.youtube.com/playlist?list=PLb0IAmt7-GS2fdbb1vVdP8Z8zx1l2L8YS)

# Users

### How do I install HHVM? Where are the binaries?

> New users may want to try our high-level overview [getting started guide](https://github.com/facebook/hhvm/wiki/Getting-Started).

> On various flavors of Linux, HHVM can be installed [from pre-packaged binaries](https://github.com/facebook/hhvm/wiki/Prebuilt%20Packages%20for%20HHVM) or [built from the HHVM source code](https://github.com/facebook/hhvm/wiki/Building%20and%20Installing%20HHVM). The pre-packaged binaries can be behind the source code builds in terms of functionality and bug fixes on the order of weeks.

> HHVM on Mac OS X can currently only be [built from the source code](https://github.com/facebook/hhvm/wiki/Building-and-installing-HHVM-on-OSX-10.8).

> Please note that HHVM is unsupported on 32-bit OSes and there are no current plans to ever add support.

### When does HHVM release a new version?

> [Every 8 weeks](https://github.com/facebook/hhvm/wiki/Release%20Schedule).

### How do I configure HHVM? What are my options?

> Many times, HHVM can be run directly from the command line without any additional configuration: `hhvm file.php` or, for a server, `sudo hhvm -m server`.

> However, we understand that more fine tuned configuration may be necessary, particularly in server mode.

> HHVM allows for many [runtime option variations](https://github.com/facebook/hhvm/wiki/Runtime-options). For some configuration options, they can be set at the command line (e.g., `hhvm -m server -v Log.Level=Error`). However, many times you will use a `config.hdf` file and run HHVM with a command similar to: `hhvm -m server -c config.hdf`.

> For other options that can be given to HHVM, type `hhvm --help` at the command line.

### What code does HHVM currently run?

> * **Facebook**: HHVM runs Facebook.com in production. 
> * **WordPress**: [hhvm.com](http://hhvm.com), a WordPress blog, is running on HHVM.
> * **MediaWiki**: MediaWiki installations can run on HHVM.
> * All the top 20 PHP frameworks. See the [frameworks test page](http://hhvm.com/frameworks/) to see what % of their unit tests we pass. Most frameworks will run perfectly fine even if we don't pass every test, as the tests might be verifying error message matching, etc.

> Here are some other places HHVM is being used: https://github.com/facebook/hhvm/wiki/Users

> The HHVM team is on a [big push towards parity](http://www.hhvm.com/blog/875/wow-hhvm-is-fast-too-bad-it-doesnt-run-my-code).

### What is known to be broken with HHVM?

> There are definitely issues that need to be addressed with HHVM. We have many instances where [HHVM fatals when running unit tests for popular PHP frameworks](http://www.hhvm.com/blog/875/wow-hhvm-is-fast-too-bad-it-doesnt-run-my-code).

> Also, the [HHVM GitHub issues](https://github.com/facebook/hhvm/issues?labels=&page=1&state=open) describe bugs that exist with the current implementation.

> The HHVM team is working really hard to enhance functionality and fix bugs that currently exist.
 
### What do I do if I run into a problem (e.g., an error, fatal or segfault)?

>Please [submit an issue](https://github.com/facebook/hhvm/wiki/How-to-Report-Issues).
>
>Other areas for discussion and support are on [#hhvm on IRC](http://webchat.freenode.net/?channels=hhvm), [HHVM on Facebook](https://www.facebook.com/hphp)

### When is HHVM going to run my code?

> Given our [parity work](http://www.hhvm.com/blog/875/wow-hhvm-is-fast-too-bad-it-doesnt-run-my-code), we hope to be able to run most PHP code by the end of 2013 or Q1 2014.

### When will HHVM support Apache or Nginx?

> [We do.](https://github.com/facebook/hhvm/wiki/FastCGI)

### What PHP extensions does HHVM currently support?

> The list of supported extensions can be found in the extensions directory of the hhvm codebase: https://github.com/facebook/hhvm/tree/master/hphp/runtime/ext

# Contributors

### How do I contribute to HHVM?

> We are trying to make [contributing to HHVM](https://github.com/facebook/hhvm/blob/master/README.md#contributing) as painless as possible.


### What is the HHVM team currently working on?

> The HHVM teams is currently working on two primary areas: performance and parity. HHVM performance is a continuous effort given Facebook's scale. Parity and compatibility has become an extremely high priority for the HHVM team. Tactically, parity currently consists of [ensuring that HHVM does not fail when running many of the popular PHP frameworks](http://www.hhvm.com/blog/875/wow-hhvm-is-fast-too-bad-it-doesnt-run-my-code).

### I want to port extensions to HHVM. How do I do that?

### Where are ported extensions located in the codebase?

> Depending on whether the extensions are written in C++ or PHP, ported extensions can be found in [`/hphp/runtime/ext`](https://github.com/facebook/hhvm/tree/master/hphp/runtime/ext) or [`hphp/system/php`](https://github.com/facebook/hhvm/tree/master/hphp/system/php), respectively.

### What is the process for committing code to HHVM?

> Code is committed to HHVM via [pull requests](https://github.com/facebook/hhvm/pulls). After you provide a pull request, it gets imported into [Phabricator](https://reviews.facebook.net) and the HHVM team will review the changes and either accept the diff or ask for further updates or clarifications. Once the pull request is accepted, it is pushed and landed into the HHVM source base. 

> We are looking to see if it is possible to make this process more direct moving forward.

### How do I test code that I write for HHVM?

> Tests are written in the same format as Zend PHP. 

> * One `.php` file containing the test ([example](https://github.com/facebook/hhvm/blob/master/hphp/test/quick/traits.php))
> * One of a `.php.expect`, `.php.expectf`, or `.php.expectregex` file ([example](https://github.com/facebook/hhvm/blob/master/hphp/test/quick/traits.php.expect))

> A test is generally put in the `hphp/test/slow` directory and run with the test runner script `hphp/test/run` (e.g., `hphp/test/run/ test/slow` runs all the tests in the slow directory).

> See the [test readme](https://github.com/facebook/hhvm/blob/master/hphp/test/README.md) for further information.

### How to attach GDB to the HHVM Server process?

> Prepend `gdb --args` to your `hhvm` start command, e.g.

> $ gdb --args /usr/local/etc/dev/hhvm/hphp/hhvm/hhvm --mode server -vServer.Type=fastcgi -vServer.Port=9000

### Where are the technical specifications for the HHVM runtime (e.g., bytecode spec)?

> All of the HHVM technical specifications are located in the [`hphp/doc`](https://github.com/facebook/hhvm/tree/master/hphp/doc) directory. Some specifications of interest are:

> * [Command line options when running hhvm](https://github.com/facebook/hhvm/blob/master/hphp/doc/command.compiled)
> * [Options for HHVM when running a program](https://github.com/facebook/hhvm/blob/master/hphp/doc/options.compiled)
> * [Bytecode specification](https://github.com/facebook/hhvm/blob/master/hphp/doc/bytecode.specification)

### I need a feature, but don't know how to implement it? What can I do to get this feature into HHVM?
>Please [submit an issue](https://github.com/facebook/hhvm/wiki/How-to-Report-Issues). HHVM team or someone
>else might want to implement it, if the feature is reasonable and the implementation is good enough,
>it could mostly be merged. 