Anyone interested to try out BackupPC v4.x on Gentoo could use the ebuilds maintained in the (unofficial) sigmoid Gentoo overlay, available at: https://github.com/sigmoidal/gentoo-overlay

To use this overlay, install layman first:
```
emerge -av app-portage/layman
```

Then add the sigmoid overlay to your Gentoo:
```
layman -f -o https://raw.githubusercontent.com/sigmoidal/gentoo-overlay/master/overlay.xml -a sigmoid
```

You can then emerge BPC:
```
emerge -Dva app-backup/backuppc
```

This will also emerge the required dependencies, including rsync-bpc and BackupPC::XS.

The BackupPC versioned ebuilds (e.g. backuppc-4.1.0) will install specific releases, while app-backup/backuppc-9999 will pull and install the latest BackupPC from git master.

For any issues, bugs, or improvements with the ebuilds in the overlay, please use the issue tracker here: https://github.com/sigmoidal/gentoo-overlay/issues

(don't post issues to the BPC issue tracker as the ebuilds are not maintained by the BPC developers)


