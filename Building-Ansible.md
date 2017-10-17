## Building Ansible

Below versions of Ansible are available in respective distributions at the time of creation of these build instructions:

*    Ubuntu (16.04, 16.10, 17.04) has ` 2.3.2.0`


Latest Ubuntu builds are available in a PPA [here](http://docs.ansible.com/ansible/intro_installation.html#latest-releases-via-apt-ubuntu).

_**Note:**_ Following the step `sudo apt-add-repository ppa:ansible/ansible`, make below changes on Ubuntu 16.10 in the file`/etc/apt/sources.list.d/ansible-ubuntu-ansible-yakkety.list`.    
            Replace    			
			 ```
			 deb http://ppa.launchpad.net/ansible/ansible/ubuntu yakkety main
			 ```     			 
		    with           			
			```
			deb http://ppa.launchpad.net/ansible/ansible/ubuntu xenial main
			```    
			Above change is required for Ansible ppa repository to use xenial as there is old version of Ansible available in yakkety.

The instructions provided below specify the steps to build [Ansible](http://www.ansible.com/) version 2.3.2.0 on Linux on IBM Z for the following distributions:
* RHEL (7.1, 7.2, 7.3)
* SLES (12, 12 SP1, 12 SP2)

_**General Notes:**_ 	 
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

## Step 1: Building and Installing Ansible

#### 1.1) Install dependencies  

* RHEL (7.1, 7.2, 7.3)

   ```shell
    sudo yum install -y git wget tar svn bzip2 unzip gcc python-devel make which autoconf net-tools ssh python-setuptools python-lxml python-ldap sqlite-devel openldap-devel libxslt-devel openssl-devel libffi-devel openssl systemd-devel python-memcached systemd ncurses-devel bzip2-devel  zlib zlib-devel systemd-devel patch systemd-python.s390x patch
   ```
* SLES (12, 12 SP1, 12 SP2)
   ```shell
    sudo zypper install -y git tar bzip2 unzip python-devel make which autoconf net-tools wget python-setuptools python-lxml python-ldap libxslt-devel gcc openssl libopenssl-devel libffi-devel python-xml docker patch ncurses ncurses-devel

   ```
*  For RHEL (7.1, 7.2, 7.3): To install Docker see instructions [here](http://www.ibm.com/developerworks/linux/linux390/docker.html)
		
#### 1.2) In order to install certain Python modules for Ansible later on, *pip* is required:
   
* RHEL (7.1, 7.2, 7.3)
   ```shell	
    wget https://bootstrap.pypa.io/get-pip.py
    sudo python get-pip.py 
   ```	        

* SLES (12, 12 SP1, 12 SP2)
   ```shell   
    wget https://pypi.python.org/packages/11/b6/abcb525026a4be042b486df43905d6893fb04f05aac21c32c638e939e447/pip-9.0.1.tar.gz
    tar zxvf pip-9.0.1.tar.gz
    cd pip-9.0.1
    sudo python setup.py install
   ```   
		
#### 1.3) Clone the latest stable Ansible 2.3.2.0 GitHub source tree:

 ```shell
       cd /<source_root>/
       git clone https://github.com/ansible/ansible.git
       cd /<source_root>/ansible
       git checkout v2.3.2.0-1
 ```
#### 1.4) Setup the environment and get Ansible modules:
 ```shell
       source ./hacking/env-setup
       git submodule update --init --recursive
       source ./hacking/env-setup -q
 ```
#### 1.5) Ansible uses the following Python modules which need to be installed:

* RHEL (7.1, 7.2, 7.3)
   ```shell
      sudo pip install paramiko PyYAML jinja2 httplib2 passlib nose mock mercurial six patch django call coverage coveralls funcsigs cryptography==2.0.3 pycrypto boto3 botocore readline  pytest-xdist pytest-mock boto redis
   ```
* On SLES (12, 12 SP1, 12 SP2)

   ```shell
      cd /<source_root>/
      wget https://pypi.python.org/packages/f7/83/377e3dd2e95f9020dbd0dfd3c47aaa7deebe3c68d3857a4e51917146ae8b/pyasn1-0.1.9.tar.gz#md5=f00a02a631d4016818659d1cc38d229a
      tar zxf pyasn1-0.1.9.tar.gz
      cd pyasn1-0.1.9/
      sudo python setup.py install
      cd /<source_root>/ansible
      sudo python -m pip install -U pip         ### For SLES 12 only
      sudo pip install paramiko PyYAML jinja2 httplib2 passlib nose mock  mercurial six patch django call coverage coveralls funcsigs cryptography==2.0.3 boto3 botocore boto redis readline  pytest-xdist pytest-mock python-memcached
   ```
    
## Step 2: Installation

#### 2.1) Run this command

 ```shell 
       sudo make install
 ```
## Step 3: Testing (Optional)

#### 3.1) Run the following command in ansible/ main directory

 ```shell                
       make tests 
 ```
**Note: Following failures are observed on RHEL (7.1, 7.2, 7.3) and SLES (12, 12 SP1, 12 SP2)**

* test/units/cli/test_galaxy.py::TestGalaxyInitDefault::test_role_dirs 
* test/units/cli/test_galaxy.py::TestGalaxyInitDefault::test_travis_yml 
* test/units/cli/test_galaxy.py::TestGalaxyInitContainerEnabled::test_role_dirs 
* test/units/cli/test_galaxy.py::TestGalaxyInitContainerEnabled::test_travis_yml

The above failures are also observed on Intel x86 and can be ignored.


## References
https://github.com/ansible/ansible
