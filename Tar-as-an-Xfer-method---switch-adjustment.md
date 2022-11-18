gtar/tar version: 1.34
BackupPC 4.4

The '-c -f -' option is a unit and should not have any intervening options. Make '-v' the first option to tar. Edit config.pl as below:<br>
$Conf{TarClientCmd} = '$sshPath -q -x -n -l root $host env LC_ALL=C $tarPath -v -c -f - -C $shareName+ --totals';
