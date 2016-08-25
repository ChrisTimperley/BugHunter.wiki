## Redis
Requires `make distclean` to be called prior to `make`, otherwise the following compilation error will occur (when running on Ubuntu 14.04): https://github.com/antirez/redis/issues/722

```
sudo apt-get install -y libjemalloc-dev
```

Several bug fixes fail to compile, due to a missing header include: https://github.com/antirez/redis/issues/336.