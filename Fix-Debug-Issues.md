###  2. Prepare the Storage Volume

Issue: 

`sudo mount /srv/node/sdb1` 

Storage is not mounted.
 
Debug: 

Follow the steps, 
1. Check the fstab Configuration File

   The error can happen if there's a typo in the /etc/fstab file that defines how the disk should be mounted. Let's look at the exact line you have in that file.

    Execute this command to show the last few lines of the file:
    ```Bash
    tail -n 5 /etc/fstab
    ```
    The line for your swift disk should look exactly like this: 
    
     `/srv/swift-disk /srv/node/sdb1 xfs loop,noatime,nodiratime,nobarrier,logbufs=8,nofail 0 0`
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

### 5. Configurations

Issue:

`sudo swift-ring-builder account.builder rebalance`

Ring Builder file does not exist

Fix: 

This happens if the initial create and add commands were missed or didn't run correctly.

You'll need to create these files from scratch. The following commands will create the builder files, add your storage device, and then rebalance them, which also creates the .ring.gz files.

Run this entire block of commands. This will fix the current error and the replica count error you saw earlier.

```bash
# Make sure you are in the correct directory
cd /etc/swift

# Create the builder files with a replica count of 1
sudo swift-ring-builder account.builder create 10 1 1
sudo swift-ring-builder container.builder create 10 1 1
sudo swift-ring-builder object.builder create 10 1 1

# Add your single storage device to each ring
sudo swift-ring-builder account.builder add r1z1-127.0.0.1:6202/sdb1 100
sudo swift-ring-builder container.builder add r1z1-127.0.0.1:6201/sdb1 100
sudo swift-ring-builder object.builder add r1z1-127.0.0.1:6200/sdb1 100

# Rebalance the rings (this creates the .ring.gz files)
sudo swift-ring-builder account.builder rebalance
sudo swift-ring-builder container.builder rebalance
sudo swift-ring-builder object.builder rebalance

# Set the correct ownership
sudo chown -R mit:mit /etc/swift

```

Verification

After running the commands above, check the directory to make sure the files were created:

```Bash
ls -l /etc/swift
```
You should now see account.builder, container.builder, object.builder, AND the corresponding .ring.gz files in the list.

### 7. Using the Swift API

Issue:

`swift post my-container`

503 Service Unavailable

Solution:

Check Service Status: First, let's verify which services are actually running.

```Bash
sudo swift-init all status
```
Look at the output carefully. The most important lines are for `account-server`, `container-server`, and `object-server`. If any of them are not running, that is the source of the problem.

The Most Likely Fix: Configure and Start rsync

Swift uses a service called rsync to move data around, even on a single server. This service is often not configured by default, which is the most common cause of this 503 error.

a. Create the `rsync` configuration file:

```Bash
sudo nano /etc/rsyncd.conf
```

b. Paste this entire configuration block into the file: This tells rsync what directories Swift will use.

```
Ini, TOML

uid = mit
gid = mit
log file = /var/log/rsyncd.log
pid file = /var/run/rsyncd.pid
address = 127.0.0.1

[account]
max connections = 2
path = /srv/node/
read only = false
lock file = /var/lock/account.lock

[container]
max connections = 2
path = /srv/node/
read only = false
lock file = /var/lock/container.lock

[object]
max connections = 2
path = /srv/node/
read only = false
lock file = /var/lock/object.lock
```

c. Enable and start the rsync service:

```Bash
sudo systemctl enable rsync
sudo systemctl start rsync
```

Restart All Swift Services
Now that rsync is running, do a clean restart of all Swift services so they can connect to it properly.

Try Again
The 503 error should now be resolved. Try creating your container again:
