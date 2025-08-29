This method of backing up a Windows Server or PC is safer than using an Rsync daemon (`rsyncd`) because it encrypts data transmission and uses SSH keys for authentication instead of cleartext passwords.

> If you want to backup a PC with a **dynamic IP outside of your corporate network** (i.e.: the laptop of a remote worker), you can setup a small [tailscale VPN](https://tailscale.com/) between the BackupPC server and the laptop(s) and use the tailscale DNS name (`laptopworkerAB.tailacbdfef.ts.net`) in the BackupPC config. In that setup, I'd recommend to configure the Windows Firewall to only allow incoming traffic to port `22/tcp` (SSH) from the tailscale interface and configure the [tailscale ACL](https://tailscale.com/kb/1393/access-control) to only allow SSH from the backuppc server.

# Step 1: Enable SSH

## If using Windows Server, enable in Server Manager

Follow the instructions on this page to enable the native OpenSSH port on Window Server: [Get started with OpenSSH for Windows Server 2025](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_install_firstuse?tabs=gui&pivots=windows-server-2025)

## If using Windows 10 or 11, enable in the Windows Settings

Follow the instructions on this page to enable the native OpenSSH port on Window Server: [Get started with OpenSSH for Windows 11](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_install_firstuse?tabs=gui&pivots=windows-11)

# Step 2: Create a Backup User

Create a new user, e.g., backuppc, and grant it access to the directories you want to back up.

If the server is in a domain, you can create the user in Active Directory.

# Step 3: Download Rsync for Windows

Download the Rsync client compiled for Windows from:
[https://itefix.net/cwrsync/client/downloads](https://itefix.net/cwrsync/client/downloads)

On the Windows server, extract and copy the Rsync client to:

`C:\cwrsync_6.4.0_x64_free`

# Step 4: Configure SSH Key Authentication

Copy the BackupPC SSH public key to the Windows Server.

Refer to Microsoft's guide: [OpenSSH Key Management](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_keymanagement)

Run the following PowerShell commands:

```
$authorizedKey = Get-Content -Path $env:USERPROFILE\.ssh\id_ecdsa.pub
New-Item -Force -ItemType Directory -Path $env:USERPROFILE\.ssh
Add-Content -Force -Path $env:USERPROFILE\.ssh\authorized_keys -Value "$authorizedKey"
```

# Step 5: Test the Backup Connection

From the BackupPC server, test SSH access:

`ssh backuppc@windows-server`

If SSH works, test Rsync:

`rsync -avz -e "ssh" backuppc@windows-server:/cygdrive/c/inetpub /tmp/`

# Step 6: Configure BackupPC

Edit the BackupPC configuration file for your host and use the following example :

```
$Conf{RsyncShareName} = [
  '/cygdrive/c/inetpub'
];`
$Conf{XferMethod} = 'rsync';
$Conf{RsyncClientPath} = 'C:\\cwrsync_6.4.0_x64_free\\bin\\rsync.exe';
$Conf{RsyncSshArgs} = [
  '-e',
  '$sshPath -l "DOMAIN\\backuppc"'
];
```

Note: You need to add the `/cygdrive/` prefix to your `RsyncShareName` parameters and use slashes instead of backslashes.
