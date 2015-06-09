macmounter is basically a mounting workflow engine. It doesn't really do any mounting per se, but relies on command line commands you specify to do the mounting.

For instance, for a samba (smbfs) mount, you can do:
`PRE_MOUNT_CMD=/bin/mkdir -p /Volumes/example`
`MOUNT_CMD=/sbin/mount -t smbfs //roubles:whatmeworry@example.com/remotefolder /Volumes/example`

