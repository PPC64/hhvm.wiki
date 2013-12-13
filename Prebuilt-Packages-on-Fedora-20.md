To install prebuilt packages for Fedora 20 (amd64), add the HHVM repository to your `/etc/yum.repos.d/hhvm.repo`

```
[hhvm]
name=HHVM for Fedora $releasever - $basearch
baseurl=http://dl.hhvm.com/fedora/$releasever/$basearch/
enabled=1
gpgcheck=0
```

You can now install (or update) your package with the normal yum install process:

```sh
sudo yum install hhvm
```