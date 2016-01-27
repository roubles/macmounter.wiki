Mounting multiple folders from the same server is as simple as adding an extra config for the each extra folder. macmounter supports the [DEFAULT] config block so you can combine any common config under that block.

```
[DEFAULT]
MOUNT_TEST_CMD=/sbin/mount | grep -q example
PING_CMD=/sbin/ping -q -c3 -o example.com

[example.com-example]
PRE_MOUNT_CMD=/bin/mkdir -p /Volumes/example
MOUNT_CMD=/sbin/mount -t smbfs //roubles@example.com/remotefolder /Volumes/example

[example.com-somethingelse]
PRE_MOUNT_CMD=/bin/mkdir -p /Volumes/somethingelse
MOUNT_CMD=/sbin/mount -t smbfs //roubles@example.com/remotesomethingelse /Volumes/somethingelse
```