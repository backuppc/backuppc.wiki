provisioning a fresh Ubuntu 16.04 install using Salt https://saltstack.com
These state scripts seem to be working well, one fetches/updates, the other installs.

#trunk-fetch.sls
```
{# Ensure latest code #}

{% set GIT_ROOT = 'https://github.com/backuppc/' %}

{% for REPO in ['backuppc', 'backuppc-xs', 'rsync-bpc'] %}
{{ REPO }}:
 git.latest:
  - name: {{ GIT_ROOT }}/{{ REPO }}
  - target: /root/{{ REPO }}
{% endfor %}

prereqs-packages-backuppc:
 pkg.latest:
  - pkgs:
     - git
     - apache2 
     - apache2-utils 
     - libapache2-mod-perl2 
     - glusterfs-client 
     - par2
     - perl 
     - smbclient
     - rsync 
     - tar 
     - gcc 
     - autoconf
     - zlib1g 
     - zlib1g-dev 
     - libapache2-mod-scgi 
     - rrdtool 
     - git 
     - make 
     - perl-doc 
     - libarchive-zip-perl 
     - libfile-listing-perl 
     - libxml-rss-perl 
     - libcgi-session-perl
```

#trunk-install.sls
```
{% set PWD = pillar['backuppc']['password'] %}
{% set GIT_ROOT = 'https://github.com/backuppc/' %}

{% set GIT_VER = salt['cmd.run']('cd backuppc; git rev-parse HEAD')[:6] %}
{% set BPC_VER = 'git-' + GIT_VER %}

{# 
unable to get systemd working, no problem after running
this state, but fails after a reboot
{% set INIT_TYPE = 'systemd' %}
#}

{% set INIT_TYPE = 'init.d' %}

{% if INIT_TYPE == 'init.d' %}
backuppc-stopped:
 service.dead:
  - name: backuppc
  - onlyif: ls /etc/init.d/backuppc
  - order: 10

{% elif INIT_TYPE == 'systemd' %}
backuppc-stopped:
 cmd.run:
  - name: systemctl stop backuppc.service
  - onlyif: ls /lib/systemd/system/backuppc.service
  - order: 1
{% endif %}

adduser-backuppc:
 user.present:
  - name: backuppc
  - shell: /bin/false
  - home: /var/lib/backuppc 
  - system: True
  - password: {{ PWD }}
  - order: 30

backuppc-xs-trunk:
 git.latest:
  - name: {{ GIT_ROOT }}/backuppc-xs
  - target: /root/backuppc-xs
 cmd.run:
  - name: |
       cd /root/backuppc-xs
       perl Makefile.PL
       make
       make test
       make install
  - require:
     - git: backuppc-xs-trunk
  - order: 40

rsync-bpc-trunk:
 git.latest:
  - name: {{ GIT_ROOT }}/rsync-bpc
  - target: /root/rsync-bpc
 cmd.run:
  - name: |
       cd /root/rsync-bpc
       ./configure
       make
       make install
  - require:
     - git: rsync-bpc-trunk
  - order: 50

backuppc-trunk:
 git.latest:
  - name: {{ GIT_ROOT }}/backuppc
  - target: /root/backuppc
 cmd.run:
  - name: |
      cd /root/backuppc
      ./makeDist --nosyntaxCheck \
                 --releasedate "`date -u "+%d %b %Y"`" \
                 --version {{ BPC_VER }}
      tar -zxf dist/BackupPC-{{ BPC_VER }}.tar.gz
      cd BackupPC-{{ BPC_VER }}
      ./configure.pl --batch --cgi-dir /var/www/cgi-bin/BackupPC \
                     --data-dir /var/lib/backuppc \
                     --hostname backuppc \
                     --html-dir /var/www/html/BackupPC \
                     --html-dir-url /BackupPC \
                     --install-dir /usr/local/BackupPC
  - require:
     - git: backuppc-trunk
  - order: 60

config-apache:
 cmd.run:
  - name: |
      cd /root/backuppc/BackupPC-{{ BPC_VER }}
      cp httpd/BackupPC.conf /etc/apache2/conf-available/backuppc.conf
      sed -i "/deny\ from\ all/d" \
             /etc/apache2/conf-available/backuppc.conf
      sed -i "/deny\,allow/d" \
             /etc/apache2/conf-available/backuppc.conf
      sed -i "/allow\ from/d" \
             /etc/apache2/conf-available/backuppc.conf
      sed -i "s/export APACHE_RUN_USER=www-data/export APACHE_RUN_USER=backuppc/" \
             /etc/apache2/envvars
      sed -i "s/export APACHE_RUN_GROUP=www-data/export APACHE_RUN_GROUP=backuppc/" \
             /etc/apache2/envvars
      a2enconf backuppc
      a2enmod cgid
      service apache2 restart
  - order: 70


{% if INIT_TYPE == 'init.d' %}
config-init:
 cmd.run:
  - name: |
      cd /root/backuppc/BackupPC-{{ BPC_VER }}/systemd
      cp init.d/debian-backuppc /etc/init.d/backuppc
      chmod 755 /etc/init.d/backuppc
      cp init.d/debian-backuppc /etc/init.d/backuppc
      update-rc.d backuppc defaults
  - unless: ls /etc/init.d/backuppc
  - order: 80
{% endif %}

{#
Unable to get backuppc.service working
Creating the pid directory, setting perms: BackupPC starts
After reboot the directory is gone, service can't start
#}

{% if INIT_TYPE == 'systemd' %}
create-pid-dir:
 file.directory:
  - name: /var/run/BackupPC
  - user: backuppc
  - group: backuppc
  - order: 85

config-systemd:
 cmd.run:
  - name: |
     cd /root/backuppc/BackupPC-{{ BPC_VER }}
     cp systemd/backuppc.service /lib/systemd/system/
     systemctl daemon-reload
     systemctl enable backuppc.service
  - unless: ls /lib/systemd/system/backuppc.service
  - order: 80
{% endif %}

config-cgi:
 cmd.run:
  - name: |
      chmod u-s /var/www/cgi-bin/BackupPC/BackupPC_Admin
      touch /etc/BackupPC/BackupPC.users
      sed -i "s/$Conf{CgiAdminUserGroup}.*/$Conf{CgiAdminUserGroup} = \
             'backuppc';/" /etc/BackupPC/config.pl
      sed -i "s/$Conf{CgiAdminUsers}.*/$Conf{CgiAdminUsers} = \
             'backuppc';/" /etc/BackupPC/config.pl
      chown -R backuppc:backuppc /etc/BackupPC
      echo {{ PWD }} | htpasswd -i /etc/BackupPC/BackupPC.users backuppc
      #/etc/init.d/backuppc start
  - unless: ls /etc/BackupPC/BackupPC.users
  - order: 90

{# no longer required ... #}
turnoff-V3:
 file.replace:
  - name: /etc/BackupPC/config.pl
  - pattern: \$Conf{PoolV3Enabled} = 1;
  - repl: $Conf{PoolV3Enabled} = 0;
  - order: 100

{% if INIT_TYPE == 'init.d' %}
backuppc-started:
 service.running:
  - name: backuppc
  - order: 110

{% elif INIT_TYPE == 'systemd' %}

backuppc-started:
 cmd.run:
  - name: systemctl start backuppc.service 
  - order: 110
{% endif %} 
```
