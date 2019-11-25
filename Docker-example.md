A docker installation that I use since V4 was released.
Dockerfile:
```
FROM ubuntu:16.04
MAINTAINER Dieter Fauth

###############################################################################
# prepare my extensions and settings
COPY image_root/ /
RUN chmod -R o+x+r /etc

###############################################################################

# Avoid ERROR: invoke-rc.d: policy-rc.d denied execution of start.
RUN echo "#!/bin/sh\nexit 0" > /usr/sbin/policy-rc.d

###############################################################################
RUN apt-get update && apt-get install -y apache2 apache2-utils libapache2-mod-perl2 \
	glusterfs-client par2 perl smbclient rsync tar gcc zlib1g zlib1g-dev \
	rrdtool git make perl-doc libarchive-zip-perl libfile-listing-perl libxml-rss-perl libcgi-session-perl python python-pip \
	debconf-utils sudo iputils-ping net-tools apt-utils htop nano\
	ssmtp \
  && apt-get -qq -y autoclean \
  && apt-get -qq -y autoremove \
  && apt-get -qq -y clean

# libapache2-mod-scgi avahi-daemon avahi-utils

###############################################################################
#RUN pip install --upgrade pip \
#  && pip install supervisor
# above failed, pip install seems broken or server is offline

RUN pip install supervisor

###############################################################################
RUN echo "postfix postfix/main_mailer_type select Local only" | debconf-set-selections
RUN echo "backuppc backuppc/configuration-note note" | debconf-set-selections
RUN echo "backuppc backuppc/restart-webserver boolean true" | debconf-set-selections
RUN echo "backuppc backuppc/reconfigure-webserver multiselect apache2" | debconf-set-selections

RUN addgroup --gid 402 backuppc && adduser --system --no-create-home --disabled-password --disabled-login --home=/var/lib/backuppc --gid 402 --uid 402 backuppc

###############################################################################
# prepare V4.x
ENV BPCVERSION=4.3.x_git
RUN mkdir -p /home/backuppc4/.ssh
RUN echo -e "BatchMode yes\nStrictHostKeyChecking no" > /home/backuppc4/.ssh/config

RUN cd /home/backuppc4 && git clone https://github.com/backuppc/backuppc.git
RUN cd /home/backuppc4 && git clone https://github.com/backuppc/backuppc-xs.git
RUN cd /home/backuppc4 && git clone https://github.com/backuppc/rsync-bpc.git
RUN cd /home/backuppc4/backuppc-xs && perl Makefile.PL && make && make test && make install
RUN cd /home/backuppc4/rsync-bpc && ./configure && make && make install
RUN cd /home/backuppc4/backuppc && ./makeDist --nosyntaxCheck --releasedate "`date -u "+%d %b %Y"`" --version $BPCVERSION
RUN cd /home/backuppc4/backuppc && tar -zxf dist/BackupPC-$BPCVERSION.tar.gz
RUN cd /home/backuppc4/backuppc/BackupPC-$BPCVERSION && ./configure.pl --batch --cgi-dir /var/www/cgi-bin/BackupPC --data-dir /var/lib/backuppc --config-dir /etc/backuppc --hostname backuppc --html-dir /var/www/html/BackupPC --html-dir-url /BackupPC --install-dir /usr/local/BackupPC

RUN sed -i "s/export APACHE_RUN_USER=www-data/export APACHE_RUN_USER=backuppc/" /etc/apache2/envvars
RUN sed -i "s/export APACHE_RUN_GROUP=www-data/export APACHE_RUN_GROUP=backuppc/" /etc/apache2/envvars

RUN chmod u-s /var/www/cgi-bin/BackupPC/BackupPC_Admin
RUN ln -s /etc/backuppc /etc/BackupPC
RUN ln -s /var/www/cgi-bin/BackupPC/BackupPC_Admin /var/www/cgi-bin/BackupPC/BackupPC_Admin.cgi
RUN ln -s /var/www/cgi-bin/BackupPC/BackupPC_Admin /var/www/cgi-bin/BackupPC/index.cgi

ENV PATH $PATH:/usr/local/BackupPC/bin
# end of V4.x
###############################################################################

CMD ["/run.sh"]

EXPOSE 80
###############################################################################
VOLUME ["/var/lib/backuppc", "/var/lib/archive", "/etc/backuppc"]
###############################################################################

###############################################################################
# prepare my extensions and settings (password files etc)
#COPY image_root_secrets/ /
RUN chmod o+x+r /etc

```
It uses a directory image_root that must have the same structure as the filesystem inside docker.
The bare minimum are these two files:
```
etc/supervisord.conf
run.sh
```
## With file contents
run.sh:
```
#!/bin/bash

ln -s /etc/backuppc/apache/apache.conf /etc/apache2/conf-available/backuppc.conf

# allow using a different port than 80
#cp /etc/backuppc/apache/000-default.conf /etc/apache2/sites-available/000-default.conf 
#cp /etc/backuppc/apache/ports.conf /etc/apache2/ports.conf 

stty columns 200
stty cols 200

a2enconf backuppc
a2enmod cgid
a2enmod authz_groupfile
rm /run/apache2/*

# Now as aliases
#ln -s /usr/local/BackupPC/bin/BackupPC_refCountUpdate /usr/bin/refc
#ln -s /usr/local/BackupPC/bin/BackupPC_zcat /usr/bin/zcat
#ln -s /usr/local/BackupPC/bin/BackupPC_poolCntPrint /usr/bin/pcp
#ln -s /usr/local/BackupPC/bin/BackupPC_attribPrint /usr/bin/aprint

exec /usr/local/bin/supervisord -c /etc/supervisord.conf
```
supervisord.conf:
```
[unix_http_server]
file=/tmp/supervisor.sock   ; (the path to the socket file)

[supervisord]
logfile=/var/log/supervisord.log ; (main log file;default $CWD/supervisord.log)
logfile_maxbytes=50MB        ; (max main logfile bytes b4 rotation;default 50MB)
logfile_backups=10           ; (num of main logfile rotation backups;default 10)
loglevel=debug                ; (log level;default info; others: debug,warn,trace)
pidfile=/tmp/supervisord.pid ; (supervisord pidfile;default supervisord.pid)
nodaemon=true                ; (start in foreground if true;default false)
minfds=1024                  ; (min. avail startup file descriptors;default 1024)
minprocs=200                 ; (min. avail process descriptors;default 200)

[rpcinterface:supervisor]
supervisor.rpcinterface_factory = supervisor.rpcinterface:make_main_rpcinterface

[supervisorctl]
serverurl=unix:///tmp/supervisor.sock ; use a unix:// URL  for a unix socket

[program:apache2]
command=bash -c "source /etc/apache2/envvars && exec /usr/sbin/apache2 -c 'ErrorLog /dev/stdout' -DFOREGROUND"
redirect_stderr=true
stopasgroup=true
killasgroup=true

[program:backuppc]
command=/usr/local/BackupPC/bin/BackupPC
redirect_stderr=true
user=backuppc
stopasgroup=true
killasgroup=true
```

