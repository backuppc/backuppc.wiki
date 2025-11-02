# gtar/tar version: 1.34, BackupPC 4.4

The '-c -f -' option is a unit and should not have any intervening options. Make '-v' the first option to tar. Edit config.pl as below:<br>
$Conf{TarClientCmd} = '$sshPath -q -x -n -l root $host env LC_ALL=C $tarPath -v -c -f - -C $shareName+ --totals';

# BusyBox tar, BackupPC 4.4

BusyBox tar, as used on many small or embedded devices, does not know about `--totals`, `--newer=` (`TarIncrArgs`) or `-p` and `--same-owner` (`TarClientRestoreCmd`). BackupPC expects a Totals summary at the end however. To backup these machines, a wrapper script is needed.

Set `TarClientPath` to a script (on the client machine) containing
```
#!/bin/sh
/bin/tar "$@"
echo "Total bytes written: 1000000 (10MiB, 10MiB/s)" >&2
```

then remove `--totals`, `--newer=`, `-p` and `--same-owner` from all Tar commands. Lastly, disable `BackupZeroFilesIsFatal`.

for more details see [Issue #508](https://github.com/backuppc/backuppc/issues/508) or [busybox tar problem?](https://backuppc-users.narkive.com/esfOvfoL/busybox-tar-problem).