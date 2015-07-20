Building on the examples in [[basic example]] and [[wakeup server before mounting]]

You may want to perform certain tasks on success, failure or losing mounts. One common example is sending emails when mounts succeed, or are lost.

For this you can use MOUNT_SUCCESS_CMD, MOUNT_FAILURE_CMD or LOST_MOUNT_CMD, respectively.

Note, that MOUNT_SUCCESS_CMD is only called the first time the mount succeeds. It is not re-called if the mount stays up on every subsequent re-poll.

Also, MOUNT_FAILURE_CMD is only called the first time the mount fails. It is not re-called if the mount stays down on every subsequent re-poll.

MOUNT_LOST_CMD is called everytime a mount goes from mounted to unmounted.

```
[example.com]
MOUNT_TEST_CMD=ls -l /Volumes/example && /sbin/mount | grep -q example
WAKE_CMD=/usr/local/bin/wakeonlan
WAKE_ATTEMPTS=5
PING_CMD=/sbin/ping -q -c3 -o example.com
PRE_MOUNT_CMD=/sbin/umount -f /Volumes/example || /bin/mkdir -p /Volumes/example
MOUNT_CMD=/sbin/mount -t smbfs //roubles@example.com/remotefolder /Volumes/example
MOUNT_SUCCESS_CMD=/bin/echo "" | /usr/bin/mail -s "mounted example.com!" roubles@github.com
MOUNT_FAILURE_CMD=/bin/echo "${REASON}" | /usr/bin/mail -s "unable to mount example.com!" roubles@github.com
LOST_MOUNT_CMD=/bin/echo "" | /usr/bin/mail -s "lost mount for example.com!" roubles@github.com
```

Note: For advanced users, the environment variable $REASON is set on failure. You can use that environment variable in your MOUNT_FAILURE_CMD