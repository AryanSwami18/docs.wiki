## Building Ansible

Below versions of Ansible are available in respective distributions at the time creation of these build instructions:

* 	SLES 12 SP5 has `2.8.1-12.1`
*	Ubuntu 16.04 has `2.0.0.2`
*	Ubuntu 18.04 has `2.5.1`
*	Ubuntu 20.04 has `2.9.6`

Latest Ubuntu(16.04, 18.04) builds are available [here](http://docs.ansible.com/ansible/intro_installation.html#latest-releases-via-apt-ubuntu).  

The instructions provided below specify the steps to build [Ansible](http://www.ansible.com/) latest version on Linux on IBM Z for the following distributions:
* RHEL (7.6, 7.7, 7.8, 8.1, 8.2)
* SLES (12 SP4, 12 SP5, 15 SP1)
* Ubuntu (20.04)

_**General Notes:**_ 	 
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Building and Installing Ansible

#### 1.1) Install dependencies  


* RHEL (7.6, 7.7, 7.8, 8.1, 8.2)
	
   ```shell
	sudo yum install -y python3-devel python3-setuptools gcc libffi-devel make openssl-devel
   ```
   
* SLES (12 SP4, 12 SP5)
   ```shell
    sudo zypper install -y libffi48-devel gcc make openssl-devel
   ```
    *   Build Python 3.8.x	
	-- Instructions for building Python 3.8.x can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Python)
	
* SLES 15 SP1
   ```shell
    sudo zypper install -y python3-devel python3-setuptools python3-pip gcc libffi-devel make openssl-devel
   ```

* Ubuntu 20.04
   ```shell
    sudo apt-get update -y
    sudo apt-get install -y python3-dev  python3-setuptools python3-pip gcc libffi-dev make libssl-dev
   ```

#### 1.2) Install/Upgrade *pip*
   		
* RHEL / SLES 15 SP1

   ```bash
    sudo -H pip3 install --upgrade pip
   ```	         
   		
## Step 2: Installation

#### 2.1) Run this command
  
   ```shell 
    sudo pip3 install ansible
   ```
_**Note:**_ In case of an error `sudo: pip3: command not found`. Run above command as `sudo env PATH=$PATH pip3 install ansible`
   
## References
https://github.com/ansible/ansible

https://pypi.org/project/ansible/
