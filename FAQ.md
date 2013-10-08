* [General](https://github.com/facebook/hiphop-php/wiki/FAQ#general)
* [Users](https://github.com/facebook/hiphop-php/wiki/FAQ#users)
* [Contributors](https://github.com/facebook/hiphop-php/wiki/FAQ#contributors)

# General

### What is the history of HHVM?

> For a history of what is now HHVM, please visit [our Wikipedia page](http://en.wikipedia.org/wiki/HHVM)

### How does Facebook use and run HHVM?

> Facebook's entire desktop site runs on HHVM. 

### What platforms is HHVM supported on?

### What is the roadmap for HHVM? 

### Are there are any videos, presentations, etc. about HHVM?

> For a discussion about HHVM and its benefits, please see [this PHP UK Conference 2013 presentation]
 (http://www.youtube.com/watch?v=Dwek7dZDFN0)
> For a deep dive into the HHVM internals, please see [this QCon 2012 presentation](http://www.infoq.com/presentations/PHP-HHVM-Facebook).
> Other information can be found in the references of [our Wikipedia page](http://en.wikipedia.org/wiki/HHVM).

### Who are the key players on the HHVM team?

> You can see a list of common contributors to HHVM [on the Github contributors page]. Key people include [Sara Golemon](https://github.com/sgolemon), [Paul Tarjan](https://github.com/ptarjan) and [Sean Cannella](https://github.com/scannell).

# Users

### How do I install HHVM? Where are the binaries?

### How do I configure HHVM? What are my options?

### What code does HHVM currently run?

### What is known to be broken with HHVM?

### What do I do if I run into a problem (e.g., an error, fatal or segfault)?

>Please [submit an issue](https://github.com/facebook/hiphop-php/wiki/How-to-Report-Issues).
>
>Other areas for discussion and support are on [#hhvm on IRC](http://webchat.freenode.net/?channels=hhvm), [HHVM on Facebook](https://www.facebook.com/hphp)

### When is HHVM going to run my code?

### When will HHVM support Apache?

### What PHP extensions does HHVM currently support?

> The list of supported extensions can be found in the extensions directory of the hhvm codebase: https://github.com/facebook/hiphop-php/tree/master/hphp/runtime/ext

# Contributors

### How do I contribute to HHVM?

### What is the HHVM team currently working on?

### I want to port extensions to HHVM. How do I do that?

### Where are ported extensions located in the codebase?

### What is the process for committing code to HHVM?

### How do I test code that I write for HHVM?

> Tests are written in the same format as Zend PHP. 

> * One `.php` file containing the test ([example](https://github.com/facebook/hiphop-php/blob/master/hphp/test/quick/traits.php))
> * One of a `.php.expect`, `.php.expectf`, or `.php.expectregex` file ([example](https://github.com/facebook/hiphop-php/blob/master/hphp/test/quick/traits.php.expect))

> A test is generally put in the `hphp/test/[quick | slow]` directory and run with the test runner script `hphp/test/run` (e.g., `hphp/test/run/ test/quick` runs all the tests in the quick directory).

> See the [test readme](https://github.com/facebook/hiphop-php/blob/master/hphp/test/README.md) for further information.

### Where are the technical specifications for the HHVM runtime (e.g., bytecode spec)?

> All of the HHVM technical specifications are located in the [`hphp/doc`](https://github.com/facebook/hiphop-php/tree/master/hphp/doc) directory. Some specifications of interest are:

> * [Command line options when running hhvm](https://github.com/facebook/hiphop-php/blob/master/hphp/doc/command.compiled)
> * [Options for HHVM when running a program](https://github.com/facebook/hiphop-php/blob/master/hphp/doc/options.compiled)
> * [Bytecode specification](https://github.com/facebook/hiphop-php/blob/master/hphp/doc/bytecode.specification)

### I need a feature, but don't know how to implement it? What can I do to get this feature into HHVM?