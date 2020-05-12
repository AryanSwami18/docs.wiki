
# Building Docker Compose  
Below versions of [Docker Compose](https://docs.docker.com/compose/) are available in respective distributions at the time of creation of these build instructions:

*    Ubuntu 16.04  have `1.8.0`
*    Ubuntu 18.04  have `1.17.1`
*    Ubuntu 20.04  have `1.25.0`
*    SLES 12 SP5   have `1.2.0`

The instructions provided below specify the steps to build Docker Compose version 1.25.5 on Linux on IBM Z for following distributions:
*   RHEL (7.6, 7.7, 7.8, 8.1, 8.2)
*   SLES (12 SP4, 12 SP5, 15 SP1)
*   Ubuntu (16.04, 18.04, 20.04)  

_**General Notes:**_   
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Building and Installing Docker Compose    
#### 1.1) Install dependencies  

*	RHEL (7.6, 7.7, 7.8, 8.1, 8.2)
    ```
    sudo yum install -y python3-devel libffi-devel openssl-devel gcc make
    ```

*   SLES (12 SP4, 12 SP5)
    ```
    sudo zypper install -y libopenssl-devel libffi48-devel gcc make gawk
    ```
    *   Build Python 3.7.x	
	-- Instructions for building Python 3.7.x can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Python)

*	SLES 15 SP1
    ```
    sudo zypper install -y libopenssl-devel libffi-devel gcc make python3-devel python3-pip gawk
    ```

*	Ubuntu (16.04, 18.04, 20.04)
    ```
    sudo apt-get update
    sudo apt-get install -y python3-pip libffi-dev libssl-dev
    ```


#### 1.2) Upgrade/Install pip
*   RHEL and SLES 15 SP1
    ```bash
    sudo -H pip3 install --upgrade pip
    ```

#### 1.3) Install docker-compose
```bash
   sudo pip3 install docker-compose==1.25.5
```
_**Note:**_ In case of an error `TypeError: 'module' object is not callable with using pip3` on RHEL distro and `sudo: pip3: command not found` on SLES 12 SP4. Run above command as `sudo env PATH=$PATH pip3 install docker-compose==1.25.5`

#### 1.4) To verify the Docker Compose installation
```bash
   docker-compose version
```

## References:  
  https://github.com/docker/compose  
  https://docs.docker.com/compose/
