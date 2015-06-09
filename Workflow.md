The actual workflow is pretty simple:
`macmounter first runs MOUNT_TEST_CMD`
    `if MOUNT_TEST_CMD returns 0: we do nothing.`
    `if MOUNT_TEST_CMD returns 1: we see if the server is accessible. For this, macmounter runs PING_CMD`
        `if PING_CMD returns 0: we start the mount process`
            `we run PRE_MOUNT_CMD, we aren't really interested in the success or failure of this command`
            `if MOUNT_CMD returns 0:`
                `we will run MOUNT_SUCCESS_CMD and then POST_MOUNT_CMD and we back off for `
                `RECHECK_INTERVAL_SECONDS_MOUNT_SUCCESS seconds`
            `if MOUNT_CMD returns 1:`
                `we will run POST_MOUNT_CMD, we aren't really interested in the success or failure of this command`
        `if PING_CMD returns 1: we check if there is a wake up command`
            `if there is a wakeup command (WAKE_CMD) we try that and retry the PING_CMD`
            `We will retry the wakeup command WAKE_ATTEMPTS times`
            `Finally, after waking up, if ping still fails, we back off for `
            `RECHECK_INTERVAL_SECONDS_PING_FAILURE seconds`