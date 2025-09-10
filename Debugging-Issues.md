###  2. Prepare the Storage Volume

Issue: 

`sudo mount /srv/node/sdb1` 

Debug: 

Follow the steps, 
1. Check the fstab Configuration File

   The error can happen if there's a typo in the /etc/fstab file that defines how the disk should be mounted. Let's look at the exact line you have in that file.

    Execute this command to show the last few lines of the file:
    ```Bash
    tail -n 5 /etc/fstab
    ```
    The line for your swift disk should look exactly like this: 
    
     `/srv/swift-disk /srv/node/sdb1 xfs loop,noatime,nodiratime,nobarrier,logbufs=8 0 0`
2. Try a Manual Mount (Bypass fstab)

     This is the most important diagnostic step. We will try to mount the disk with a manual command, completely ignoring the /etc/fstab file.

     - If this command works, we know the problem is 100% a typo in your /etc/fstab file.
     - If this command fails, we know the problem is with the file itself or the XFS filesystem tools.

     Run this exact command:

     ```Bash
     sudo mount -t xfs -o loop /srv/swift-disk /srv/node/sdb1
     ```
3. Check Kernel Modules

     Finally, let's make sure your kernel has the required loop and xfs modules loaded.

     Run these two commands:

     ```Bash
     lsmod | grep loop
     lsmod | grep xfs
     ```
     Both of these should produce some output. If either one comes back blank, that's our problem.