## Hello World

First, create `hello.php`:
```
<?php echo 'Hello from Hiphop'; ?>
```

Here's how to run a PHP program at the command line:
```
hhvm hello.php
```

## Configuring HHVM
If you need to change any of HHVM's default settings (which you probably will), you'll want to create a `config.hdf` file. See the [documentation](https://github.com/facebook/hhvm/wiki/Runtime-options) for possible options. When you run HHVM, you can point it at your config file like so:

```
hphp/hhvm/hhvm -c config.hdf <additional arguments>
```

## [[Performance Tuning|Performance-Tuning]]