# Building Docker Compose  
Below versions of Docker Compose are available in respective distributions at the time of creation of these build instructions:   

*    Ubuntu 16.04  have `1.8.0`
*    Ubuntu 18.04  have `1.17.1`
*    Ubuntu 19.04  have `1.21.0`

The instructions provided below specify the steps to build Docker Compose version 1.24.0 on Linux on IBM Z for following distributions:
*   RHEL (7.4, 7.5, 7.6, 8.0) 
*   SLES (12 SP4, 15) 
*   Ubuntu (16.04, 18.04, 19.04)  

_**General Notes:**_   
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Building and Installing Docker Compose    
#### 1.1) Install dependencies  

*	RHEL (7.4, 7.5, 7.6)
    ```
    sudo yum install -y python-devel python-setuptools libffi-devel openssl-devel gcc make
    ```

*	RHEL 8.0
    ```
    sudo yum install -y python2-devel libffi-devel openssl-devel gcc make
    ```
	
*   SLES 12 SP4
    ```
    sudo zypper install -y python-pyOpenSSL curl libffi48-devel
    ```           

    *   **Python 2.7.15**: Instructions for installing Python 2.7.15 can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Python-2.7.x)

*	SLES 15
    ```
    sudo zypper install -y python-pyOpenSSL python-setuptools python-devel openssl-devel libffi-devel gcc make  
    ```
	
*	Ubuntu (16.04, 18.04) 
    ```
    sudo apt-get update
    sudo apt-get install -y python-pip libffi-dev libssl-dev
    ```
	
*	Ubuntu 19.04 
    ```
    sudo apt-get update
    sudo apt-get install -y python-pip libffi-dev libssl-dev python-backports.ssl-match-hostname
    ```
	
#### 1.2) Install pip
*   For RHEL (7.4, 7.5, 7.6) & SLES 15
    ```
    sudo easy_install pip
    ```

*   For SLES 12 SP4
    ```bash
    curl -o /tmp/ez_setup.py https://bootstrap.pypa.io/ez_setup.py
    sudo /usr/local/bin/python2.7 /tmp/ez_setup.py
    sudo /usr/local/bin/easy_install pip
	sudo rm -f /usr/bin/pip
	sudo ln -s /usr/local/bin/pip /usr/bin/pip
    ```
   
#### 1.3) Install docker-compose 
   ```bash
	sudo pip install docker-compose==1.24.0
	sudo pip2 install docker-compose==1.24.0   # Only for RHEL 8.0
   ``` 
		
#### 1.4) To verify the Docker Compose installation
   ```bash
	docker-compose version
   ```
       
## References:  
  https://github.com/docker/compose  
  https://docs.docker.com/compose/
