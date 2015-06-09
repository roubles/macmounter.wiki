The actual workflow is pretty simple:
`macmounter first runs MOUNT_TEST_CMD`<br>
    `if MOUNT_TEST_CMD returns 0: we do nothing.`<br>
    `if MOUNT_TEST_CMD returns 1: we see if the server is accessible. For this, macmounter runs PING_CMD`<br>
        `if PING_CMD returns 0: we start the mount process`<br>
            `we run PRE_MOUNT_CMD, we aren't really interested in the success or failure of this command`<br>
            `if MOUNT_CMD returns 0:`<br>
                `we will run MOUNT_SUCCESS_CMD and then POST_MOUNT_CMD and we back off for `<br>
                `RECHECK_INTERVAL_SECONDS_MOUNT_SUCCESS seconds`<br>
            `if MOUNT_CMD returns 1:`<br>
                `we will run POST_MOUNT_CMD, we aren't really interested in the success or failure of this <br>command`<br>
        `if PING_CMD returns 1: we check if there is a wake up command`<br>
            `if there is a wakeup command (WAKE_CMD) we try that and retry the PING_CMD`<br>
            `We will retry the wakeup command WAKE_ATTEMPTS times`<br>
            `Finally, after waking up, if ping still fails, we back off for `<br>
            `RECHECK_INTERVAL_SECONDS_PING_FAILURE seconds`<br>