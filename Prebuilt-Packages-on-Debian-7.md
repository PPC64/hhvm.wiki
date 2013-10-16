To install prebuilt packages for Debian 7 (amd64), add the HHVM repository to your `/etc/apt/sources.list`

```
deb http://dl.hhvm.com/debian wheezy main
```

Then update your package index:

```sh
sudo apt-get update
```

Finally, you can install (or update) your package with the normal apt-get install process:

```sh
sudo apt-get install hhvm
```