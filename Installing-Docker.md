# Installing Docker

_**Note:**_ These instructions are no longer maintained. Please refer [here](https://www.ibm.com/community/z/open-source-software/) for latest information on installation of Docker.

The instructions provided below specify the steps to install Docker on Linux on IBM Z for following distributions:
*   RHEL (7.8, 7.9, 8.2, 8.3, 8.4)
*   SLES (12 SP5, 15 SP2)
*   Ubuntu (18.04, 20.04, 21.04)

_**General Notes:**_ 	 
*   _When following the steps below please use a standard permission user unless otherwise specified._
*   _You may need to manage docker as a non-root user. See [here](https://docs.docker.com/install/linux/linux-postinstall/) for instructions if needed._

## Step 1: Install Docker

* Ubuntu (18.04, 20.04, 21.04)

  ```bash
  sudo apt-get update
  sudo apt-get install -y curl
  curl -fsSL https://get.docker.com -o get-docker.sh
  sudo sh get-docker.sh
  ```

* RHEL (7.8, 7.9)

  ```bash
  sudo yum install -y curl
  curl -fsSL https://get.docker.com -o get-docker.sh
  sudo sh get-docker.sh
  ```

* RHEL (8.2, 8.3, 8.4)
  
  Uninstall the conflicting dependencies(podman and runc) if they are installed already.
  ```bash
  sudo yum remove -y podman runc
  ```
  Install Docker-ce.
  ```bash
  sudo yum install -y curl
  curl -fsSL https://get.docker.com -o get-docker.sh
  sudo sh get-docker.sh
  ```

* SLES (12 SP5, 15 SP2)

  Docker for SLES can be installed directly from [here](https://scc.suse.com/packages?name=SUSE%20Linux%20Enterprise%20Server&version=15.2&arch=s390x&query=docker&package_id=19786042).

 
Refer to post installation steps from [here](https://docs.docker.com/engine/install/linux-postinstall/).

## Step 2: Test
Run the following command to verify the docker installation.

  ```bash
  docker run hello-world
  ```

You should see the ouput as following:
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
<https://docs.docker.com/engine/install/>
