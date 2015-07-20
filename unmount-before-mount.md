Building on the examples in [[basic example]] and [[wakeup server before mounting]]

Sometimes it is cleaner to unmount a drive before trying to mount it back. This is particularly true about sshfs mounts.

In this case, you can add an unmount to the PRE_MOUNT_CMD as follows:

```
PRE_MOUNT_CMD=/sbin/umount -f /Volumes/example || /bin/mkdir -p /Volumes/example
```

Note here that we want to use an OR (||) because in case the drive is not already mounted, the unmount will fail.

In context this looks like this:
```
[example.com]
MOUNT_TEST_CMD=ls -l /Volumes/example && /sbin/mount | grep -q example
WAKE_CMD=/usr/local/bin/wakeonlan
WAKE_ATTEMPTS=5
PING_CMD=/sbin/ping -q -c3 -o example.com
PRE_MOUNT_CMD=/sbin/umount -f /Volumes/example || /bin/mkdir -p /Volumes/example
MOUNT_CMD=/sbin/mount -t smbfs //roubles@example.com/remotefolder /Volumes/example
```