As of November 2020, all of our Ubuntu servers and workstations (*zebra*, *finch*, *corvus*, *aquila*, *tucana*, *strfinator*, *goats*) are running Ubuntu 16.04.

Unfortunately, [16.04 is reaching is end of life (EOL) in April 2021](https://computing.cs.cmu.edu/news/2020/eol-ubuntu-1604) (rip). It will no longer be supported and will not receive security updates and bug fixes. This means that we should move toward upgrading these systems to the latest version of Ubuntu, 20.04, which has a EOL of 2025.

I am going to upgrade *goats* as a test, from Ubuntu 16.04.6 LTS to the latest Ubuntu 20.04, and take notes on this here.

Since you cannot upgrade directly from 16.04, I will upgrade from 16.04 to 18.04 [following these instructions](https://www.zdnet.com/article/how-to-upgrade-from-ubuntu-linux-16-04-to-18-04/), and then upgrade from 18.04 to 20.04 [following these instructions](https://ubuntu.com/blog/how-to-upgrade-from-ubuntu-18-04-lts-to-20-04-lts-today), from the command line.

## Preparing for upgrade to 18.04

```shell
sudo apt update
sudo apt upgrade          # This can take quite a while if you haven't updated in a while
sudo apt dist-upgrade     # Changes software dependencies with new versions of packages
sudo apt-get autoremove   # removes dependencies of uninstalled applications
```

## Upgrading to 18.04

```shell
sudo apt install update-manager-core
sudo do-release-upgrade
```