## Building Ansible

Below versions of Ansible are available in respective distributions at the time creation of these build instructions:

*  RHEL (8.1, 8.2, 8.3) have `2.9.17`
* 	SLES 12 SP5 has `2.8.1-12.1`
*	Ubuntu 18.04 has `2.5.1`
*	Ubuntu 20.04 has `2.9.6`
*	Ubuntu 20.10 has `2.9.9`


The instructions provided below specify the steps to build [Ansible](http://www.ansible.com/) latest version on Linux on IBM Z for the following distributions:
* RHEL (7.8, 7.9, 8.1, 8.2, 8.3)
* SLES (12 SP5, 15 SP2)
* Ubuntu (18.04, 20.04, 20.10)

_**General Notes:**_ 	 
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Install dependencies

* RHEL (7.8, 7.9)
	
   ```shell
	sudo yum install -y gcc libffi-devel make wget
   ```

   * Python 3.9.x
   -- Instructions for building Python 3.9.x can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Python)

* RHEL (8.1, 8.2, 8.3)
	
   ```shell
	sudo yum install -y python3-devel python3-setuptools gcc libffi-devel make openssl-devel wget
   ```
   
* SLES 12 SP5
   ```shell
   sudo zypper install -y libffi48-devel gcc make tar wget
   ```

   * Python 3.9.x
   -- Instructions for building Python 3.9.x can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Python)
	
* SLES 15 SP2
   ```shell
   sudo zypper install -y python3-devel python3-setuptools python3-pip gcc libffi-devel make openssl-devel wget
   ```

* Ubuntu (18.04, 20.04, 20.10)
   ```shell
   sudo apt-get update -y
   sudo apt-get install -y python3-dev  python3-setuptools python3-pip gcc libffi-dev make libssl-dev wget
   ```

#### 1.2) Install/Upgrade *pip*
   		
   ```bash
   sudo -H pip3 install --upgrade pip
   ```	         
_**Note:**_ In case of an error `sudo: pip3: command not found`. Run above command as `sudo -H env PATH=$PATH pip3 install --upgrade pip`

#### 1.3) Install rustc
   		
   ```bash
   cd $SOURCE_ROOT
   wget -O rustup-init.sh https://sh.rustup.rs
   bash rustup-init.sh -y
   export PATH=$PATH:$HOME/.cargo/bin
   rustup toolchain install 1.49.0
   rustup default 1.49.0
   python3 -m pip install cryptography    # For RHEL7.x and SLES 
   ```	         

## Step 2: Install Ansible

   ```shell 
   pip3 install ansible
   export PATH=$SOURCE_ROOT/.local/bin:$PATH
   ```
_**Note:**_ In case of an error `sudo: pip3: command not found`. Run above command as `sudo env PATH=$PATH pip3 install ansible`
   
## References
https://github.com/ansible/ansible

https://pypi.org/project/ansible/
