Beta channel packages are available on Launchpad PPA for Ubuntu 16.04 and 18.04, these packages can be used for testing purpose. To set up beta channel, run:

```
sudo add-apt-repository ppa:lemp-sh/beta
sudo apt-get update
```

Then use `sudo apt-get install lemp-sh` to install the packages from this PPA, dependencies will be satisfied from either the distribution's main repository, or from this PPA if an appropriate update is required for some package to work correctly.