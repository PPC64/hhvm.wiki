**Warning: this page is a work in progress!**

To install prebuilt packages for Debian 6 (amd64), add the repository to your /etc/apt/sources.list:
```
echo "deb http://packages.kiezo.nl/apt/debian squeeze main" >> /etc/apt/sources.list
```

Then import the public key and update your package index:

```sh
wget -O - http://packages.kiezo.nl/repos/apt/debian/public.gpg.key|apt-key add -
apt-get update
```

Finally, you can install (or update) your package with the normal apt-get install process:

```sh
apt-get install hiphop-php
```