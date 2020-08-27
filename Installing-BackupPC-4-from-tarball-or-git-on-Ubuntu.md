The following page outlines how to install BackupPC 4 from the latest official release tarballs or from git. For instructions on building packages, see [[Build Your Own Packages]].

These instructions are tested on Ubuntu Xenial 16.04 LTS, Ubuntu Bionic 18.04 LTS, Ubuntu Focal 20.04 LTS and Debian 10 Buster. The script will likely work on other versions and on most other Debian-derived distributions as well.

Installing BackupPC 4 from the latest git sources is a rather long process at the moment. To make it easy, you can use the following script to install a dedicated BackupPC 4 server. The script is tested on a clean installation, so beware of any conflicting web sites if you are not installing on a dedicated server.

The script will use a single password for both your web interface backuppc user and the local backuppc user. Make sure to tune security settings for a production environment.

The installer is located here:
[https://gitlab.molnix.com/molnix-open-source/backuppc-ubuntu-installer/-/raw/master/backuppc-ubuntu-installer](https://gitlab.molnix.com/molnix-open-source/backuppc-ubuntu-installer/-/raw/master/backuppc-ubuntu-installer)

Edit: Run the command as root below(first command). A user with sudo privileges causes the installer to stop with this error: chmod: cannot access '/root/password': No such file or directory.
In Ubuntu server, type `sudo su` to switch to the root user.

You can run it directly:

`wget -q -O - https://gitlab.molnix.com/molnix-open-source/backuppc-ubuntu-installer/-/raw/master/backuppc-ubuntu-installer | sudo bash`

Or save it as a file (required when upgrading or to use git):

`wget https://gitlab.molnix.com/molnix-open-source/backuppc-ubuntu-installer/-/raw/master/backuppc-ubuntu-installer`
`sudo bash backuppc-ubuntu-installer upgrade`

After installation, you can access BackupPC on http://localhost/BackupPC_Admin (case sensitive) with user backuppc and the password that was given or generated.
