# Installing Docker

The instructions below are no longer maintained since Docker RPMS are now published for s390x. Please refer [here](https://www.ibm.com/community/z/open-source-software/) for latest information.

The instructions provided below specify the steps to install Docker on Linux on IBM Z for following distributions:
*   RHEL (7.8, 7.9, 8.1, 8.2, 8.3)
*   SLES (12 SP5, 15 SP2)
*   Ubuntu (18.04, 20.04, 20.10)

_**General Notes:**_ 	 
*   _When following the steps below please use a standard permission user unless otherwise specified._
*   _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Install Docker
#### 1.1) Install using repository

*   RHEL (7.8, 7.9)

Docker-ce can be installed on RHEL el7 using docker.repo provided by docker community [here](https://download.docker.com/linux/rhel/). Follow the steps mentioned below.
   ```bash
   sudo yum install -y yum-utils
   sudo yum-config-manager --add-repo https://download.docker.com/linux/rhel/docker-ce.repo
   sudo yum-config-manager --enable docker-ce-stable
   sudo yum install -y docker-ce
   ```

*   Ubuntu (18.04, 20.04, 20.10)
   ```   
   sudo apt-get install -y docker.io
   ```
   
*   SLES (12 SP5, 15 SP2)
   
   Docker for SLES can be installed directly from [here](https://scc.suse.com/packages?name=SUSE%20Linux%20Enterprise%20Server&version=15.2&arch=s390x&query=docker&package_id=19786042).

#### 1.2) Install using docker static binaries
 
*   RHEL (7.8, 7.9, 8.1, 8.2, 8.3)
   ```bash
   sudo yum install -y wget tar iptables 
   ```
    
  
*   SLES (12 SP5, 15 SP2)
   ```   
   sudo zypper install -y wget tar iptables 
   ```

*   Ubuntu (18.04, 20.04, 20.10)
   ```   
   sudo apt-get install -y wget tar iptables 
   ```

Download docker static binaries from [here](https://download.docker.com/linux/static/stable/s390x).

Installation steps for static binaries can be found [here](https://docs.docker.com/engine/install/binaries).

Refer to post installation steps from [here](https://docs.docker.com/engine/install/linux-postinstall/).

## Step 2: Test

```
docker run hello-world
```

You should see output as following:
```
Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (s390x)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.
```

## References
https://docs.docker.com/engine/install/
