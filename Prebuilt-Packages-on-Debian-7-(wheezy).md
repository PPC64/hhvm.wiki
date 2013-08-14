
***


To install prebuilt packages for Debian 7 (amd64), add the repository to your /etc/apt/sources.list:
```sh
echo "deb http://debian.lisgames.ru/ wheezy soft" >> /etc/apt/sources.list
```

Then import the public key and update the package index:

```sh
wget http://debian.lisgames.ru/lisgames_key.asc
apt-key add lisgames_key.asc
apt-get update
```

Finally, you can install (or update) your package with the normal apt-get install process:
```sh
apt-get install hiphop-php
```

## Testing HHVM

```sh
hhvm  /opt/hiphop-php/hello.php
```
It should say "Hello world!".