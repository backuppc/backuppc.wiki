BackupPC failure, keychain, ssh passphrase: rsync and tar error 65280

Environment: <br>
* BackupPC 4.4 <br>
* keychain 2.8.5 installed and correctly configured for user 'backuppc' on the machine where the
     BackupPC daemon is to be executed.(See elsewhere). funtoo.org/Keychain <br>
* ssh key for user 'backuppc' created and /root/.ssh/authorized_keys on client machines
 allows backuppc to access the client machines. <br>
* Gnu/Linux Fedora (though should be adaptable to other environments <br>

Symptoms:
BackupPC does not work with ssh keys. Backups are not created. If tar is the transfer agent, error 65280 is produced. 

Possible solution:
Ensure the BackupPC daemon is started AFTER the user 'backuppc' ssh key passphrase (empty or otherwise) is entered/initialized. In place of your system's procedure to start BackupPC, manually first initialize/enter the user 'backuppc' ssh key passphrase, then start BackupPC.

-----
To test:
Disable the system's start of the BackupPC daemon (perhaps `systemctl disable backuppc.service`). Reboot the system. As user 'backuppc'  initialize/enter the ssh key passphrase. Start the BackupPC daemon. If BackupPC now works as expected, then disable the system start of BackupPC and automate the entry of ssh passphrase before starting the BackupPC daemon. 

-----
If you are running BackupPC in a server environment with no GUI, place the script snippet below in .bash_profile of user 'backuppc' home directory (/var/lib/BackupPC/.bash_profile) or adapt to your favorite shell environment. You may need to adjust program paths for your environment. Reboot and log in as user 'backuppc'. Keychain should prompt for the ssh passphrase if you use one. The BackupPC daemon will then be started. Log out of the 'backuppc' account.<br><br>

<code>
#Start-keychain+BackupPC
#from http://www.funtoo.org/Keychain
/usr/bin/keychain /var/lib/BackupPC/.ssh/id_rsa <br>
. $HOME/.keychain/$HOSTNAME-sh <br>
<br>
/usr/bin/ps -e | /usr/bin/grep BackupPC > /dev/null <br>
if [[ $? -ne 0 ]]; then <br>
 /usr/bin/echo 'BackupPC not running. Starting BackupPC' <br>
 /usr/share/BackupPC/bin/BackupPC & <br>
 /usr/bin/echo "Press [Enter] to end BackupPC init" <br>
 /usr/bin/ps -e | /usr/bin/grep BackupPC <br>
 read trash <br>
 exit <br>
fi <br>
#End Start-keychain+BackupPC <br>
</code>
<br>
-----

If the machine running the BackupPC daemon boots to a GUI/graphical environment and is used for tasks in addition to running the BackupPC daemon, add the following script snippet to the user's .bash_profile you normally log in as in addition to using the above script snippet in the user 'backuppc' .bash_profile.<br>

script snippet for login of an unprivileged user:<br>

<code>
#Below works in conjunction with /var/lib/BackupPC/.bash_profile
#to correctly start BackupPC (ssh key is init before BackupPC start)
#If no BackupPC process found, the test returns zero: execute `xterm`
/usr/bin/ps -e | /usr/bin/grep BackupPC > /dev/null 
if [[ $? -ne 0 ]]; then
#IMPORTANT: You MUST exit the xterm terminal if created below to continue init
 /usr/bin/xterm -geometry 80x10+100-100 -e "/usr/bin/su - backuppc -s /bin/bash"
fi 
</code><br>

Substitute above for your specific environment. If using Windows, Wayland or other instead of 'X Windows', one might desire to substitute another terminal emulator program for xterm. --royboy626