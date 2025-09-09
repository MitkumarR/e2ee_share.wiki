### Requirement:
- Virtualbox/VM Ware
- Ubuntu 22.04


### 1. Prerequisites

Update your system:
```bash
sudo apt-get update
sudo apt-get upgrade
```

Install dependencies:
```bash
sudo apt-get install -y curl gcc git-core memcached python3-dev python3-pip python3-setuptools sqlite3 xfsprogs
```

Install Swift dependencies:

```Bash
sudo pip3 install -U pip
sudo pip3 install setuptools_rust
sudo pip3 install -U swift
```

###  2. Prepare the Storage Volume

Swift requires a dedicated block device for storage. In a virtual environment, you can create a virtual disk and attach it to your VM.

Create a loopback device (as a substitute for a real disk):

```Bash
sudo fallocate -l 4G /srv/swift-disk
sudo mkfs.xfs /srv/swift-disk
```

Create a mount point and mount the device:
```Bash
sudo mkdir -p /srv/node/sdb1
echo "/srv/swift-disk /srv/node/sdb1 xfs loop,noatime,nodiratime,nobarrier,logbufs=8 0 0" | sudo tee -a /etc/fstab
sudo mount /srv/node/sdb1
```

Create a directory for Swift and set permissions:
```Bash
sudo mkdir -p /etc/swift
sudo chown -R ${USER}:${USER} /etc/swift
```

### 3. Configure Swift
Now, you'll create the configuration files for the Swift services.

Create a swift.conf file:
```Bash
cat > /etc/swift/swift.conf << EOF
[swift-hash]
swift_hash_path_suffix = changeme
EOF
```
Note: Replace changeme with a random string.

Create configurations for the services:
You'll need configuration files for the proxy server and the object, container, and account services. For a SAIO setup, you can find sample configuration files in the Swift source code. It's recommended to start with the sample configs and modify them.

### 4. Create the Rings

The rings are a critical part of Swift, as they map the location of data on the storage nodes.

Go to the Swift configuration directory:

```Bash
cd /etc/swift
```

Create the account, container, and object rings:
```Bash
swift-ring-builder account.builder create 10 3 1
swift-ring-builder container.builder create 10 3 1
swift-ring-builder object.builder create 10 3 1
```

Add your storage device to the rings:
```Bash
swift-ring-builder account.builder add r1z1-127.0.0.1:6202/sdb1 100
swift-ring-builder container.builder add r1z1-127.0.0.1:6201/sdb1 100
swift-ring-builder object.builder add r1z1-127.0.0.1:6200/sdb1 100
```

Rebalance the rings:
```Bash
swift-ring-builder account.builder rebalance
swift-ring-builder container.builder rebalance
swift-ring-builder object.builder rebalance
```

### 5. Start the Swift Services
You are now ready to start all the Swift services.

Start the main Swift daemon:

```Bash
sudo swift-init all start
```

### 6. Using the Swift API
Once your Swift service is running, you can interact with it using the swift command-line tool or through direct API calls.

Check the status of your Swift cluster:

```Bash
swift stat
```

Create a container:
```Bash
swift post my-container
```

Upload a file:
```Bash
echo "This is a test file" > my-file.txt
swift upload my-container my-file.txt
```

List files in a container:
```Bash
swift list my-container
```

Download a file:
```Bash
swift download my-container my-file.txt
```

This guide provides a basic setup for a Swift all-in-one environment. For a production setup, you would use dedicated servers for the proxy and storage nodes, and you would need a more complex configuration.


