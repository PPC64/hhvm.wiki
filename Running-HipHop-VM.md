## Hello World

First, create `hello.php`:

```
echo -e "<?php\necho 'Hello from Hiphop';" > hello.php
```

Next, run hhvm as a server:

```
sudo hphp/hhvm/hhvm -m server ./
```

And it's running:

```
curl localhost/hello.php
```

## Set port number
If you want to set a port number, add -p option as below.  
```
hphp/hhvm/hhvm -m server -p 8000 ./
```

## More options

For more complicated setups, you'll want to create a `config.hdf` file. See the [documentation](https://github.com/facebook/hiphop-php/blob/master/hphp/doc/options.compiled) for possible options. Then run it like:

```
hphp/hhvm/hhvm -m server -c config.hdf
```