The following page outlines how to create BackupPC 4 packages from the latest git sources.
For instructions on how to do a traditional install, see [[Installing BackupPC 4 from tarball or git on Ubuntu]]

# (Ab)Use docker to build your packages
Please refer to the following Dockerfile to help build your packages: https://gist.github.com/raoulbhatia/00141b74cd4b27f95f14ac31a27090b9

# Debian / Ubuntu
Unfortunately, there are currently no pre-build packages available for Debian and it's derivatives like Ubuntu, Mint, etc.

This section outlines the steps to build your own packages to benefit from the functionality of a package manager.

## Build Preparations
```sh
# Update APT repositories and install build tools
sudo -i apt update
sudo -i apt install -y build-essential fakeroot git sudo curl
# Add local backuppc user
sudo -i addgroup --system backuppc
sudo -i adduser --system --gecos "BackupPC" --ingroup backuppc \
  --shell /bin/sh --home /var/lib/backuppc backuppc
```

## `rsync-bpc` Package
```sh
cd $HOME
git clone https://github.com/raoulbhatia/rsync-bpc rsync-bpc
sudo -i apt install -y debhelper autoconf zlib1g-dev libpopt-dev libacl1-dev libattr1-dev
cd rsync-bpc && git checkout 3.0.9.15-DEBIAN
fakeroot dpkg-buildpackage -uc -us
```

## `libbackuppc-xs-perl`
(aligned with Debian, see [Package libbackuppc-xs-perl](http://packages.debian.org/libbackuppc-xs-perl) with debhelper-compat decreased to allow builds on i.e. Debian 10/Buster and Ubuntu 18.04 LTS)
```sh
cd $HOME
curl --location https://github.com/backuppc/backuppc-xs/releases/download/0.62/BackupPC-XS-0.62.tar.gz > $HOME/libbackuppc-xs-perl_0.62.orig.tar.gz
git clone https://github.com/raoulbhatia/libbackuppc-xs-perl libbackuppc-xs-perl
sudo -i apt install -y debhelper zlib1g-dev
cd libbackuppc-xs-perl
fakeroot dpkg-buildpackage -uc -us
```

## `backuppc` Package
```sh
cd $HOME
# Install backuppc for 
sudo -i dpkg -i $HOME/*backuppc-xs*.deb
git clone https://github.com/raoulbhatia/backuppc backuppc
sudo -i apt install -y debhelper libtime-parsedate-perl libxml-rss-perl libcgi-pm-perl libarchive-zip-perl
cd backuppc && git checkout DEBIAN
fakeroot dpkg-buildpackage -uc -us
```

## Install the Packages
```sh
ls -al $HOME/*.deb

sudo -i dpkg -i $HOME/*.deb
sudo -i apt install -f
```

# Downloads
Unofficial, pre-build packages are available. Ubuntu 18.04 and 20.04 are in production use on my own servers.  Still, use at your own risk!

## Ubuntu 20.04 LTS (Bionic Beaver)
### 4.4.x
* [backuppc_4.4.0_amd64.deb](https://backuppc4.s3-eu-west-1.amazonaws.com/Ubuntu2004/backuppc_4.4.0_amd64.deb)
* [rsync-bpc_3.0.9.15_amd64.deb](https://s3-eu-west-1.amazonaws.com/backuppc4/Ubuntu2004/rsync-bpc_3.0.9.15_amd64.deb)
* [libbackuppc-xs-perl_0.62-1_amd64.deb](https://backuppc4.s3-eu-west-1.amazonaws.com/Ubuntu2004/libbackuppc-xs-perl_0.62-1_amd64.deb)

## Ubuntu 18.04 LTS (Bionic Beaver)
### 4.4.x
* [backuppc_4.4.0_amd64.deb](https://backuppc4.s3-eu-west-1.amazonaws.com/Ubuntu1804/backuppc_4.4.0_amd64.deb)
* [rsync-bpc_3.0.9.15_amd64.deb](https://s3-eu-west-1.amazonaws.com/backuppc4/Ubuntu1804/rsync-bpc_3.0.9.15_amd64.deb)
* [libbackuppc-xs-perl_0.62-1_amd64.deb](https://backuppc4.s3-eu-west-1.amazonaws.com/Ubuntu1804/libbackuppc-xs-perl_0.62-1_amd64.deb)

### 4.3.x
* [backuppc_4.3.2_amd64.deb](https://backuppc4.s3-eu-west-1.amazonaws.com/Ubuntu1804/backuppc_4.3.2_amd64.deb)
* [rsync-bpc_3.0.9.14_amd64.deb](https://s3-eu-west-1.amazonaws.com/backuppc4/Ubuntu1804/rsync-bpc_3.0.9.14_amd64.deb)

Note: You can download libbackuppc-xs-perl for BackupPC 4.3.x from https://packages.ubuntu.com/libbackuppc-xs-perl

## Debian 10 Buster
### 4.4.x
* [backuppc_4.4.0_amd64.deb](https://backuppc4.s3-eu-west-1.amazonaws.com/Debian10/backuppc_4.4.0_amd64.deb)
* [rsync-bpc_3.0.9.15_amd64.deb](https://backuppc4.s3-eu-west-1.amazonaws.com/Debian10/rsync-bpc_3.0.9.15_amd64.deb)
* [libbackuppc-xs-perl_0.62-1_amd64.deb](https://backuppc4.s3-eu-west-1.amazonaws.com/Debian10/libbackuppc-xs-perl_0.62-1_amd64.deb)

### 4.3.x
* [backuppc_4.3.2_amd64.deb](https://backuppc4.s3-eu-west-1.amazonaws.com/Debian10/backuppc_4.3.2_amd64.deb)
* [rsync-bpc_3.0.9.14_amd64.deb](https://backuppc4.s3-eu-west-1.amazonaws.com/Debian10/rsync-bpc_3.0.9.14_amd64.deb)

Note: You can download libbackuppc-xs-perl from https://packages.debian.org/libbackuppc-xs-perl