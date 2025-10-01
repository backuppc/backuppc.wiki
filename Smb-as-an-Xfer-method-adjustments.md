# BackupPC 4.4

Backing up using the smb method is tricky, as smbclient has a couple of quirks.

## Problem 1: 'r' flag
 
BackupPC is using smbclient's tar mode with the 'r' flag. Its purpose is to enable wildcards (`*`) in includes/excludes. Samba however has deprecated the flag, and it is very buggy. To make includes/excludes work, they need to meet these conditions:

- Must start with `//` or a wildcard
- Must not end with a trailing slash
- Must not end with a directory - except when the directory name *ends* with a wildcard!

So these work:

- `//luser/Downloads/*`
- `//luser/Downloads/linux-6.8.10.zip`
- `//luser/Down*/linux-6.8.10.zip`
- `//luser/Downloads/*.zip`
- `//luser/Downloads*`
- `//luser/Down*`
- `//luser/*loads/*`
- `//l*/Downloads/*`
- `//*/Downloads/*`
- `*user/Dowloads/*`
- `*/Downloads/*`

These do not work:

- `//luser/Downloads`
- `//luser/Downloads/`
- `//luser/*loads`
- `//luser/Down*/`
- `luser/Downloads/*`
- `l*/Downloads/*`

Notes:

- This was tested using smbclient Version 4.22.4-Debian-4.22.4+dfsg-1~deb13u1.
- smbclient accepts forwards and backslashes, but forward slashes are easier to handle
- Unlike shell globbing, `*` also consumes directory barriers -> `//foo/*.zip` will also cover `foo/bar/baz/test.zip`

For more information, see [issue 252](https://github.com/backuppc/backuppc/issues/252) or [Samba bug 15229](https://bugzilla.samba.org/show_bug.cgi?id=15229).

## Problem 2: Inaccessible paths lead to backup failures

smbclient will traverse paths that are explicitely excluded (which is a separate issue from problem 1). Thus there is no way to properly exclude inaccessbile junction links such as `C:\Users\Default User`, leading to `NT_STATUS_ACCESS_DENIED` errors. After finishing, smbclient exits with >0 and BackupPC will regard this as a backup failure (despite having dumped all accessible files).

To ensure backups work, change `SmbClientPath` to point to a script (on the BPC machine) with content:

```
#!/bin/sh
/usr/bin/smbclient "$@"
exit 0
```

Also disable `BackupZeroFilesIsFatal`. This way backups may finish successfully. Caveat: If something does terribly go wrong, BackupPC might not be able to catch it.

For more details, see [issue 546](https://github.com/backuppc/backuppc/issues/546) and [252](https://github.com/backuppc/backuppc/issues/252), or [Samba bug 15925](https://bugzilla.samba.org/show_bug.cgi?id=15925).