## Redis
Requires `make distclean` to be called prior to `make`, otherwise the following compilation error will occur (when running on Ubuntu 14.04): https://github.com/antirez/redis/issues/722

```
sudo apt-get install -y libjemalloc-dev
```

Several bug fixes fail to compile, due to a missing header include: https://github.com/antirez/redis/issues/336.

## JQ
Requires `autoreconf -i` to be called prior to `./configure` and `make`.

```
sudo apt-get install -y autoreconf
sudo apt-get install -y libtool
sudo apt-get install -y flex
sudo apt-get install -y bison
```

## Toxcore

```
# requires libsodium - https://gist.github.com/jonathanpmartins/2510f38abee1e65c6d92
sudo add-apt-repository -y ppa:chris-lea/libsodium;
sudo echo "deb http://ppa.launchpad.net/chris-lea/libsodium/ubuntu trusty main" >> /etc/apt/sources.list;
sudo echo "deb-src http://ppa.launchpad.net/chris-lea/libsodium/ubuntu trusty main" >> /etc/apt/sources.list;
sudo apt-get update && sudo apt-get install -y libsodium-dev;
```