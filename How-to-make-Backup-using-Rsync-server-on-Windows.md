This guide is a start point to configure a rsync server for windows this solution enable configure backuppc as rsync

This guide use rsync as a server (with or without ssh) to enable rsync as a server on windows clients.

As rsync is a 32 bit service this software runs on 64 or 32 bits windows systems.

The best way to make a backup on windows (this procedure is tested on windows 10 64, windows 7, and windows XP (32)
Is use a rsync emulator called DeltaCopy

DeltaCopy, http://www.aboutmyip.com/AboutMyXApp/DeltaCopy.jsp

Deltacopy is a rsync wrapper you can use rsync as a server (on the windows machine).

If you need use some some UTF-8 characters you can use a modify version of cgywin to support UTF-8.

I have a version of Deltacopy to support UTF-8 to be download here. www.pk25.com/varios/DeltaCopy.7z

You can replace this version with the instalation and use to copy you UTF-8 folders on backuppc

Remeber enable rsyncd on you firewall configuration, and check you nmblookup in you backuppc to be able to resolve you windows machine.

The standard configuration will be on backuppc: rysncd

This is a example of rsync running  on windows machine on C:\DeltaCopy\deltacd.conf

    use chroot = false
    strict modes = false
    charset = utf-8
    uid = 0
    gid = 0
    
    [Trabajos]
        path = /cygdrive/c/Users/user/Documents
        comment = Directorio Trabajo
        read only = false
        auth users = ediaz
        secrets file = /cygdrive/c/DeltaCopy/secrets/Trabajos.secre
