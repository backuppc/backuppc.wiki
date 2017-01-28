** NOTE: ** There is currently an installer bug that prevents this script from working.
* It should be possible to clone an older snapshot from git that still works.
* Bug: https://github.com/backuppc/backuppc/issues/45
* Feel free to remove this notice when the bug is closed.

Installing BackupPC 4 is a rather long process at the moment. To make it easy, you can use this script to install a dedicated BackupPC 4 server on a clean Ubuntu Xenial 16.04 LTS. Run this as root. The script will use a single password for both your web interface backuppc user and the local backuppc user. It also allows any client to connect, so make sure to tune security settings for a production environment.
```sh
#!/bin/bash
set -e
apt-get install -q -y apache2 apache2-utils libapache2-mod-perl2 glusterfs-client par2 perl smbclient rsync tar gcc zlib1g zlib1g-dev libapache2-mod-scgi rrdtool git make perl-doc libarchive-zip-perl libfile-listing-perl libxml-rss-perl libcgi-session-perl
echo -n "Give password or leave empty to generate one: "
read -s PASSWORD
echo
if [[ $PASSWORD == "" ]]; then
  apt-get -qq -y install pwgen
  PASSWORD=`pwgen -s -1 32`
  echo "Generated password: $PASSWORD"
else
  echo "Password given is: $PASSWORD"
fi
echo "$PASSWORD" > /root/password
chmod 600 /root/password
mkdir /srv/backuppc
ln -s /srv/backuppc/ /var/lib/backuppc
adduser --system --home /var/lib/backuppc --group --disabled-password --shell /bin/false backuppc
echo "backuppc:$PASSWORD" | sudo chpasswd backuppc
mkdir -p /var/lib/backuppc/.ssh
chown -R backuppc:backuppc /var/lib/backuppc/.ssh
echo -e "BatchMode yes\nStrictHostKeyChecking no" > /var/lib/backuppc/.ssh/config
git clone https://github.com/backuppc/backuppc.git
git clone https://github.com/backuppc/backuppc-xs.git
git clone https://github.com/backuppc/rsync-bpc.git
cd backuppc-xs
perl Makefile.PL
make
make test
make install
cd ../rsync-bpc
./configure
make
make install
cd ../backuppc
read -p "Choose no for dash"
dpkg-reconfigure dash
./makeDist --nosyntaxCheck --releasedate "`date -u "+%d %b %Y"`" --version 4.0.0git
tar -zxf dist/BackupPC-4.0.0git.tar.gz
cd BackupPC-4.0.0git
./configure.pl --batch --cgi-dir /var/www/cgi-bin/BackupPC --data-dir /var/lib/backuppc --hostname backuppc --html-dir /var/www/html/BackupPC --html-dir-url /BackupPC --install-dir /usr/local/BackupPC
cp httpd/BackupPC.conf /etc/apache2/conf-available/backuppc.conf
sed -i "/deny\ from\ all/d" /etc/apache2/conf-available/backuppc.conf
sed -i "/deny\,allow/d" /etc/apache2/conf-available/backuppc.conf
sed -i "/allow\ from/d" /etc/apache2/conf-available/backuppc.conf
sed -i "s/export APACHE_RUN_USER=www-data/export APACHE_RUN_USER=backuppc/" /etc/apache2/envvars
sed -i "s/export APACHE_RUN_GROUP=www-data/export APACHE_RUN_GROUP=backuppc/" /etc/apache2/envvars
a2enconf backuppc
a2enmod cgid
service apache2 restart
cp init.d/debian-backuppc /etc/init.d/backuppc
chmod 755 /etc/init.d/backuppc
sed -i '/test/a\ \nif [ ! -d /var/run/BackupPC ]; then\n  mkdir -p /var/run/BackupPC\n  chown backuppc:backuppc /var/run/BackupPC\n  chmod 0755 /var/run/BackupPC\nfi' /etc/init.d/backuppc
cp init.d/debian-backuppc /etc/init.d/backuppc
update-rc.d backuppc defaults
chmod u-s /var/www/cgi-bin/BackupPC/BackupPC_Admin
touch /etc/BackupPC/BackupPC.users
sed -i "s/$Conf{CgiAdminUserGroup}.*/$Conf{CgiAdminUserGroup} = 'backuppc';/" /etc/BackupPC/config.pl
sed -i "s/$Conf{CgiAdminUsers}.*/$Conf{CgiAdminUsers} = 'backuppc';/" /etc/BackupPC/config.pl
chown -R backuppc:backuppc /etc/BackupPC
echo $PASSWORD | htpasswd -i /etc/BackupPC/BackupPC.users backuppc
/etc/init.d/backuppc start
```
Access BackupPC on http://localhost/BackupPC_Admin with user backuppc and the password that was given or generated.

## Bugs related to this script:
https://github.com/backuppc/backuppc/issues/27 (init.d / Fix RunDir for tmpfs systems)
https://github.com/backuppc/backuppc/issues/28 (makeDist does not work with dash)
--nosyntaxCheck will likely be fixed nearing stable release