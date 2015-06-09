Before we perform a mount, it is beneficial to quickly test if the remote folder is already mounted.

If the remote folder is already mounted, there is no need to do anything else.

For this reason, it is recommended to specify a MOUNT_TEST_CMD.

In this example, we are mounting a remote folder called 'remotefolder' from the remote server example.com on to the local folder /Volumes/example.

Notice, we specify a MOUNT_TEST_CMD. If the remote folder already exists, then macmounter will not re attempt the mount
```
[example.com]
MOUNT_TEST_CMD=cd /Volumes/example && /sbin/mount | grep -q example
PING_CMD=/sbin/ping -q -c3 -o example.com 
MOUNT_CMD=/sbin/mount -t smbfs //roubles@example.com/remotefolder /Volumes/example
```