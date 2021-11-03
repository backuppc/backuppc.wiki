Debian has a .deb espectific for use the cgi-bin of perl.. with this way you can use backuppc with setuid on one apache instalation.

I will provide the files to use a LSB executable

this is the file on the cgi-bin for 64 bits

root@servidor:/dominios/mydomain.com/cgi-bin/gestion/backuppc#file BackupPC_Admin

BackupPC_Admin: setuid ELF 64-bit LSB executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, for GNU/Linux 2.6.32, BuildID[sha1]=c445b2810ff96c39584d3a1f4d24a9b2566fe8c8, stripped

-r-sr-x--- 1 backuppc www-data 6128 Mar  9 22:26 BackupPC_Admin


The perl admin script is runing on:
the location is allways /usr/share/backuppc/lib/realindex.cgi

-r-xr-x--- 1 backuppc www-data 3971 Feb  6 09:57 /usr/share/backuppc/lib/realindex.cgi

the ELF file is here https://www.pk25.com/varios/BackupPC_Admin.7z or you can use yours from the .deb file form debian.


If you don't trust me for the file you can downlod the .deb file from the debian repo and extract the realindex.cgi file, remenber use the correct amd64 or i386 file.
