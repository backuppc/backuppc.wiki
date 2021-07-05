On some new glibc versions (like in Ubuntu 20.10, Fedora 33beta) and rsync V3.2.3 there is a bug, which prevents to set the correct owner, group and permissions of restored files. You will find many of the following entries in your clients /var/log/rsync.log : 

    rsync: [receiver] failed to set permissions on "/some_file": Operation not supported (95)
    rsync: [receiver] failed to set permissions on "/some_file2": Operation not supported (95)
    ...

If You experience such errors, upgrade from rsync 3.2.3 to (atm of this writing 2021-July-03) at least 3.2.4dev, see https://github.com/WayneD/rsync/blob/master/INSTALL.md

You can find more information about that issue at https://github.com/WayneD/rsync/issues/109

