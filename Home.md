macmounter is basically a mounting workflow engine. It doesn't really do any mounting per se, but relies on command line commands you specify to do the mounting.

For instance, for a samba (smbfs) mount, we would need to specify a config file with something like this:<br>
`PRE_MOUNT_CMD=/bin/mkdir -p /Volumes/example`<br>
`MOUNT_CMD=/sbin/mount -t smbfs //roubles@example.com/remotefolder /Volumes/example`

The important thing to realize is that macmounter, just orchestrates the PRE_MOUNT_CMD and MOUNT_CMD and does not know anything about samba.

All config files are stored in the ~/.macmounter folder

[[Workflow]]
