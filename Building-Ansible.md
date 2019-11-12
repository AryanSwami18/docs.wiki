## Building Ansible

Latest Ubuntu(18.04, 19.04, 19.10) builds are available in a PPA [here](http://docs.ansible.com/ansible/intro_installation.html#latest-releases-via-apt-ubuntu).  

Below versions of Ansible is available in respective distribution at the time of creation of these build instructions:
* Ubuntu 16.04 has `2.0.0.2`

The instructions provided below specify the steps to build [Ansible](http://www.ansible.com/) latest version on Linux on IBM Z for the following distributions:
* RHEL (6.10, 7.5, 7.6, 7.7, 8.0)
* SLES (12 SP4, 15, 15 SP1)
* Ubuntu (16.04)

_**General Notes:**_ 	 
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Building and Installing Ansible

#### 1.1) Install dependencies  

* RHEL (6.10)

   ```shell
    sudo yum install -y python-setuptools gcc libffi-devel make openssl-devel
   ```

* RHEL (7.5, 7.6, 7.7)
	
   ```shell
    sudo yum install -y python-devel python-setuptools gcc libffi-devel make openssl-devel
   ```
   
 * RHEL (8.0)
	
   ```shell
    sudo yum install -y python3-devel python3-setuptools gcc libffi-devel make openssl-devel
   ```
   
* SLES (12 SP4, 15, 15 SP1)
   ```shell
    sudo zypper install -y python-devel python-setuptools gcc libffi-devel make openssl-devel
   ```

* Ubuntu (16.04)
	
   ```shell
    sudo apt-get install -y python-dev python-setuptools gcc libffi-dev make libssl-dev
   ```
 
*  Install Python: Only for RHEL 6.10 
   
   Instructions for building Python can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Python-2.7.x).
   Set the newly installed Python as default.
   
    ```
    export PATH=/usr/local/bin:$PATH
    sudo /usr/sbin/update-alternatives --install /usr/bin/python python /usr/local/bin/python 10
    sudo /usr/sbin/update-alternatives --display python
    python -V
    ``` 
	

#### 1.2) Install *pip*:
   
* RHEL 6.10
    
   ```
    sudo env PATH=$PATH python -m ensurepip
   ``` 
		
* RHEL (7.5, 7.6, 7.7) / SLES (12 SP4, 15, 15 SP1) / Ubuntu (16.04)

   ```bash
    sudo easy_install pip
   ```	        
* RHEL 8.0
    
   ```
    sudo env PATH=$PATH python3 -m ensurepip
   ``` 
   		
## Step 2: Installation

#### 2.1) Run this command

* RHEL 6.10
   
   ```
    sudo env PATH=$PATH pip install ansible
   ```
   
* RHEL (7.5, 7.6, 7.7) / SLES (12 SP4, 15, 15 SP1) / Ubuntu (16.04)

   ```shell 
    sudo pip install ansible
   ```
   
* RHEL 8.0
   
   ```
    sudo env PATH=$PATH pip3 install ansible
   ```
## References
https://github.com/ansible/ansible

https://pypi.org/project/ansible/
