The following page outlines how to create BackupPC 4 packages from the latest git sources.
For instructions on how to do a traditional install, see [[Installing BackupPC 4 from git on Ubuntu Xenial 16.04 LTS]]

# Debian / Ubuntu
Unfortunately, there are currently no pre-build packages available for Debian and it's derivatives like Ubuntu, Mint, etc.

This section outlines the steps to build your own packages to benefit from the functionality of a package manager.

## Build Preparations
```sh
# Update APT repositories and install build tools
sudo -i apt update
sudo -i apt -y install build-essential fakeroot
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

## `backuppc-xs` Package
```sh
cd $HOME
git clone https://github.com/raoulbhatia/backuppc-xs backuppc-xs
sudo -i apt -y install debhelper autotools-dev
cd backuppc-xs && git checkout DEBIAN
fakeroot dpkg-buildpackage -uc -us
```

## `backuppc` Package
```sh
cd $HOME
# Install backuppc for 
sudo -i dpkg -i $HOME/backuppc-xs*.deb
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
Unofficial pre-build packages are available. Use at your own risk.

## Ubuntu 16.04 LTS
Untested. Personally, I run a more recent Ubuntu release ;-)
* https://s3-eu-west-1.amazonaws.com/backuppc4/Ubuntu1604/backuppc_4.1.5_amd64.deb
* https://s3-eu-west-1.amazonaws.com/backuppc4/Ubuntu1604/backuppc-xs_0.57_amd64.deb
* https://s3-eu-west-1.amazonaws.com/backuppc4/Ubuntu1604/rsync-bpc_3.0.9.11_amd64.deb

## Ubuntu 16.10
Outdated
* https://s3-eu-west-1.amazonaws.com/backuppc4/Ubuntu1610/backuppc_4.1.2_amd64.deb
* https://s3-eu-west-1.amazonaws.com/backuppc4/Ubuntu1610/backuppc-xs_0.53_amd64.deb
* https://s3-eu-west-1.amazonaws.com/backuppc4/Ubuntu1610/rsync-bpc_3.0.9.6_amd64.deb

## Ubuntu 17.04
Outdated
* https://s3-eu-west-1.amazonaws.com/backuppc4/Ubuntu1704/backuppc_4.1.3_amd64.deb
* https://s3-eu-west-1.amazonaws.com/backuppc4/Ubuntu1704/backuppc-xs_0.56_amd64.deb
* https://s3-eu-west-1.amazonaws.com/backuppc4/Ubuntu1704/rsync-bpc_3.0.9.8_amd64.deb

## Ubuntu 17.10
* https://s3-eu-west-1.amazonaws.com/backuppc4/Ubuntu1710/backuppc_4.1.5_amd64.deb
* https://s3-eu-west-1.amazonaws.com/backuppc4/Ubuntu1710/backuppc-xs_0.57_amd64.deb
* https://s3-eu-west-1.amazonaws.com/backuppc4/Ubuntu1710/rsync-bpc_3.0.9.11_amd64.deb