On some new glibc versions (like in Ubuntu 20.10, Fedora 33beta) and rsync V3.2.3 there is a bug, which prevents to set the correct owner, group and permissions of restored files. You will find many of the following entries in your clients /var/log/rsync.log : 

    rsync: [receiver] failed to set permissions on "/some_file": Operation not supported (95)
    rsync: [receiver] failed to set permissions on "/some_file2": Operation not supported (95)
    ...

Solution :
compile rsync Yourself on the backuppc clients, atm of this writing (2021-July-03) rsync version 3.2.4dev works fine.

You can find more information about that issue at https://github.com/WayneD/rsync/issues/109
