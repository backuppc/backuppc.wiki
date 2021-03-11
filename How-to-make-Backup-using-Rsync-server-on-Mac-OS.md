To set up an rsync server on a Mac can be quite tricky.

the main goal is enable rsync on you mac and enable the start stop service on mac.

Thus you need to use launchd and launchdctl to load your XML described process file.

Create a file named rsync.plist on /Library/LaunchDaemon

`<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple Computer//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
        <key>Disabled</key>
        <false/>
        <key>Label</key>
        <string>org.samba.rsync</string>
        <key>Program</key>
        <string>/opt/local/bin/rsync</string>
        <key>ProgramArguments</key>
        <array>
                <string>/opt/local/bin/rsync</string>
                <string>--daemon</string>
                <string>--config=/usr/local/etc/rsyncd/rsyncd.conf</string>
        </array>
        <key>inetdCompatibility</key>
        <dict>
                <key>Wait</ke
                <false/>
        </dict>
                <key>Sockets</key>
                <dict>
                        <key>Listeners</key>
                        <dict>
                                <key>SockServiceName</key>
                                <string>rsync</string>
                                <key>SockType</key>
                                <string>stream</string>
                        </dict>
                </dict>
</dict>
</plist>`


Remember config the location of rsync.comf and other info on the plink


Create the conf file here is a example.
/usr/local/etc/rsyncd.conf

`# rsyncd.conf - Example file, see rsyncd.conf(5)
#
#

# Set this if you want to stop rsync daemon with rc.d scripts
pid file = /var/run/rsyncd.pid

# Remember that rsync will supposedly reread this file before each new client connection
# so you should not need to HUP the daemon ever.

motd=/usr/local/etc/rsyncd/rsyncd.motd
uid = nobody
gid = nobody
use chroot = no
max connections = 4
syslog facility = local5

[mk]
        path = /Volumes/Data/home/mikel/stuff
        comment = Mikel King Repository
                uid = www
                gid = www
        list = yes
                read only = no
        auth users = mking
        secrets file = /usr/local/etc/rsyncd/mking.secrets`

please make sure that the .secrets file is owned by root with 600 permissions.

the format is user:passwrod

Now launch the process

launchctl load org.samba.rsync.plist


