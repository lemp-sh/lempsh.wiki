Beta channel packages are available on Launchpad PPA for Ubuntu 16.04 and 18.04, these packages can be used for testing purpose. To set up beta channel, run:

```
sudo add-apt-repository ppa:lemp-sh/beta
sudo apt-get update
```

Then use `sudo apt-get install lemp-sh` to install the packages from this PPA, dependencies will be satisfied from either the distribution's main repository, or from this PPA if an appropriate update is required for some package to work correctly.

Additional features in nginx-extras:
1. ct
2. http-brotli-filter
3. http-geoip2
4. tls-1.3*

*: Please note that in Ubuntu 16.04, OpenSSL 1.1.1 is not yet made available, so that TLSv1.3 is not supported.