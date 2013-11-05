To install prebuilt packages for Mint 15 (amd64):

```sh
echo deb http://dl.hhvm.com/mint olivia main | sudo tee /etc/apt/sources.list.d/hhvm.list
sudo apt-get update
sudo apt-get install hhvm
```