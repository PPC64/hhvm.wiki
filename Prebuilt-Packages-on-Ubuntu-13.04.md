To install prebuilt packages for Ubuntu 13.04 (amd64), add the HHVM repository to your `/etc/apt/sources.list`

```
deb http://dl.hhvm.com/ubuntu precise main
```

Then update your package index:

```sh
sudo apt-get update
```

Finally, you can install (or update) your package with the normal apt-get install process:

```sh
sudo apt-get install hhvm
```