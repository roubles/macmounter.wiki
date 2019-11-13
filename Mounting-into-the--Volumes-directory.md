Taking inspiration from [this StackOverflow thread](https://apple.stackexchange.com/questions/282770/mounting-samba-shares-under-volumes-without-gui-fluff), here is a method that works for me to mount SMB shares in the /Volumes directory, without having to muck about with passwords and creating mount points. 

My Config File:

	[Multimedia]
	PING_CMD=/sbin/ping -q -c3 -o ServerName
	MOUNT_TEST_CMD=ls -l /Volumes/Multimedia & /sbin/mount | grep -q Multimedia
	MOUNT_CMD=osascript -e "try" -e "mount volume \"smb://username@ServerName/Multimedia\"" -e "end try"

To make this work, you must first run the `MOUNT_CMD` command from the command line, and go through the process of entering credentials, and make sure you select the "Save in keychain" option. From then on, you shouldn't be prompted to enter these credentials again. What I have found is that case matters: `servername` is not the same as `ServerName` which is not the same as `ServerName.local`.  
