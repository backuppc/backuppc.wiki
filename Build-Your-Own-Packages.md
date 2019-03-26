The following page outlines how to create BackupPC 4 packages from the latest git sources.
For instructions on how to do a traditional install, see [[Installing BackupPC 4 from git on Ubuntu Xenial 16.04 LTS]]

# (Ab)Use docker to build your packages
Please refer to the following Dockerfile to help build your packages: https://gist.github.com/raoulbhatia/00141b74cd4b27f95f14ac31a27090b9

# Debian / Ubuntu
Unfortunately, there are currently no pre-build packages available for Debian and it's derivatives like Ubuntu, Mint, etc.

This section outlines the steps to build your own packages to benefit from the functionality of a package manager.

## Build Preparations
```sh
# Update APT repositories and install build tools
sudo -i apt update
sudo -i apt -y install build-essential fakeroot git sudo curl
# Add local backuppc user
sudo -i addgroup --system backuppc
sudo -i adduser --system --gecos "BackupPC" --ingroup backuppc \
  --shell /bin/sh --home /var/lib/backuppc backuppc
```

## `rsync-bpc` Package
```sh
cd $HOME
git clone https://github.com/raoulbhatia/rsync-bpc rsync-bpc
sudo -i apt -y install debhelper autoconf zlib1g-dev libpopt-dev libacl1-dev libattr1-dev
cd rsync-bpc && git checkout 3.0.9.12-DEBIAN
fakeroot dpkg-buildpackage -uc -us
```

## `libbackuppc-xs-perl` Package
(supersedes backuppc-xs and align with Debian, see [Package libbackuppc-xs-perl](http://packages.debian.org/libbackuppc-xs-perl))
```sh
cd $HOME
curl --location https://github.com/backuppc/backuppc-xs/releases/download/0.58/BackupPC-XS-0.58.tar.gz > $HOME/libbackuppc-xs-perl_0.58.orig.tar.gz
git clone https://github.com/raoulbhatia/libbackuppc-xs-perl libbackuppc-xs-perl
sudo -i apt -y install debhelper zlib1g-dev
cd libbackuppc-xs-perl
fakeroot dpkg-buildpackage -uc -us
```

## `backuppc` Package
```sh
cd $HOME
# Install backuppc for 
sudo -i dpkg -i $HOME/*backuppc-xs*.deb
git clone https://github.com/raoulbhatia/backuppc backuppc
sudo -i apt install -y debhelper backuppc-xs libtime-parsedate-perl libxml-rss-perl libcgi-pm-perl libarchive-zip-perl
cd backuppc && git checkout DEBIAN
fakeroot dpkg-buildpackage -uc -us
```

## Install the Packages
```sh
ls -al $HOME/*.deb

sudo -i dpkg -i $HOME/*.deb
sudo -i apt-get -f install
```

# Downloads
Unofficial, pre-build packages are available. Use at your own risk!

## Ubuntu 18.04 LTS (Bionic Beaver) Testers wanted!
I'd like to request testers for the following packages
* https://s3-eu-west-1.amazonaws.com/backuppc4/Ubuntu1804/backuppc_4.3.0-1_amd64.deb (testers wanted!)
* https://s3-eu-west-1.amazonaws.com/backuppc4/Ubuntu1804/libbackuppc-xs-perl_0.58-1_amd64.deb (testers wanted!)
* https://s3-eu-west-1.amazonaws.com/backuppc4/Ubuntu1804/rsync-bpc_3.0.9.13_amd64.deb (testers wanted!)
* https://s3-eu-west-1.amazonaws.com/backuppc4/Ubuntu1804/backuppc-xs_0.58-1_all.deb (testers wanted!)

## Ubuntu 18.04 LTS (Bionic Beaver) Tested
* https://s3-eu-west-1.amazonaws.com/backuppc4/Ubuntu1804/backuppc_4.2.1_amd64.deb
* https://s3-eu-west-1.amazonaws.com/backuppc4/Ubuntu1804/backuppc-xs_0.57_amd64.deb
* https://s3-eu-west-1.amazonaws.com/backuppc4/Ubuntu1804/rsync-bpc_3.0.9.12_amd64.deb

## Ubuntu 17.10
* https://s3-eu-west-1.amazonaws.com/backuppc4/Ubuntu1710/backuppc_4.1.5_amd64.deb
* https://s3-eu-west-1.amazonaws.com/backuppc4/Ubuntu1710/backuppc-xs_0.57_amd64.deb
* https://s3-eu-west-1.amazonaws.com/backuppc4/Ubuntu1710/rsync-bpc_3.0.9.12_amd64.deb

## Ubuntu 16.04 LTS
Untested. Personally, I run a more recent Ubuntu release ;-)
* https://s3-eu-west-1.amazonaws.com/backuppc4/Ubuntu1604/backuppc_4.1.5_amd64.deb
* https://s3-eu-west-1.amazonaws.com/backuppc4/Ubuntu1604/backuppc-xs_0.57_amd64.deb
* https://s3-eu-west-1.amazonaws.com/backuppc4/Ubuntu1604/rsync-bpc_3.0.9.11_amd64.deb

## Debian 10.x Buster (Testing)
* https://s3-eu-west-1.amazonaws.com/backuppc4/Debian10/backuppc_4.3.0_amd64.deb
* https://s3-eu-west-1.amazonaws.com/backuppc4/Debian10/libbackuppc-xs-perl_0.58-1_amd64.deb
* https://s3-eu-west-1.amazonaws.com/backuppc4/Debian10/rsync-bpc_3.0.9.12_amd64.deb

## Debian 9.x Stretch (Stable) Testers wanted!
backuppc_4.3.0 **WIP**
* https://s3-eu-west-1.amazonaws.com/backuppc4/Debian9/libbackuppc-xs-perl_0.58-1_amd64.deb (replaces/breaks backuppc-xs) (testers wanted!)
* https://s3-eu-west-1.amazonaws.com/backuppc4/Debian9/rsync-bpc_3.0.9.13_amd64.deb (testers wanted!)


## Debian 9.x Stretch (Stable)
* https://s3-eu-west-1.amazonaws.com/backuppc4/Debian9/backuppc-xs_0.57_amd64.deb
* https://s3-eu-west-1.amazonaws.com/backuppc4/Debian9/backuppc_4.2.1_amd64.deb
* https://s3-eu-west-1.amazonaws.com/backuppc4/Debian9/rsync-bpc_3.0.9.12_amd64.deb