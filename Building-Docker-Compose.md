_**Note:**_ These instructions are no longer maintained. Please refer [here](https://www.ibm.com/community/z/open-source-software/) for latest information.

# Building Docker Compose
Below versions of [Docker Compose](https://docs.docker.com/compose/) are available in respective distributions at the time of creation of these build instructions:

*    Ubuntu 18.04  has `1.17.1`
*    Ubuntu (20.04, 21.04)  have `1.25.0`
*    SLES 12 SP5   has `1.2.0`
*    SLES 15 SP2   has `1.17.0`

The instructions provided below specify the steps to build Docker Compose version 1.29.2 on Linux on IBM Z for following distributions:
*   RHEL (7.8, 7.9, 8.2, 8.3, 8.4)
*   SLES (12 SP5, 15 SP2)
*   Ubuntu (18.04, 20.04, 21.04)

_**General Notes:**_
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Build and Install Docker Compose
#### 1.1) Install dependencies

* RHEL (7.8, 7.9)
  ```bash
  sudo yum install -y libffi-devel gcc make
  ```
  * Build Python 3.9.x
	-- Instructions for building Python 3.9.x can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Python)

* RHEL (8.2, 8.3, 8.4)
  ```bash
  sudo yum install -y python3-devel libffi-devel openssl-devel gcc make
  ```

* SLES 12 SP5
  ```bash
  sudo zypper install -y libffi48-devel gcc make gawk gzip
  ```
  * Build Python 3.9.x
	-- Instructions for building Python 3.9.x can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Python)

* SLES 15 SP2
  ```bash
  sudo zypper install -y libopenssl-devel libffi-devel gcc make python3-devel python3-pip gawk
  ```

* Ubuntu (18.04, 20.04, 21.04)
  ```bash
  sudo apt-get update
  sudo apt-get install -y python3-pip libffi-dev libssl-dev
  ```

#### 1.2) Install docker-compose
```bash
    sudo pip3 install cryptography==3.3.2
    sudo pip3 install docker-compose==1.29.2
```
_**Note:**_ In case of an error `sudo: pip3: command not found` on RHEL 7.x or SLES 12 SP5, run above command as `sudo -H env PATH=$PATH pip3 install` instead of `sudo pip3 install`.

#### 1.3) To verify the Docker Compose installation
```bash
   docker-compose version
```

## References:
* https://github.com/docker/compose
* https://docs.docker.com/compose/
