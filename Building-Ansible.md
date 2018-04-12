## Building Ansible

Below versions of Ansible are available in respective distributions at the time of creation of these build instructions:

*    Ubuntu (16.04, 17.10) has ` 2.4.3.0`


Latest Ubuntu builds are available in a PPA [here](http://docs.ansible.com/ansible/intro_installation.html#latest-releases-via-apt-ubuntu).  

The instructions provided below specify the steps to build [Ansible](http://www.ansible.com/) version 2.4.3.0 on Linux on IBM Z for the following distributions:
* RHEL (6.9, 7.3, 7.4)
* SLES (11 SP4, 12 SP2, 12 SP3)

_**General Notes:**_ 	 
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

## Step 1: Building and Installing Ansible

#### 1.1) Install dependencies  

* RHEL (6.9)

   ```shell
    sudo yum install -y git wget tar svn bzip2 unzip gcc make which autoconf net-tools ssh python-setuptools sqlite-devel openldap-devel libxslt-devel openssl-devel libffi-devel openssl systemd-devel systemd ncurses-devel bzip2-devel  zlib zlib-devel systemd-devel patch xz

   ```

* RHEL (7.3, 7.4)

   ```shell
    sudo yum install -y git wget tar svn bzip2 unzip gcc python-devel make which autoconf net-tools ssh python-setuptools python-lxml python-ldap sqlite-devel openldap-devel libxslt-devel openssl-devel libffi-devel openssl systemd-devel python-memcached systemd ncurses-devel bzip2-devel  zlib zlib-devel systemd-devel patch systemd-python.s390x patch libxml2-python.s390x
   ```
   
* SLES (12 SP2, 12 SP3)
   ```shell
    sudo zypper install -y git tar bzip2 unzip python-devel make which autoconf net-tools wget python-setuptools python-lxml python-ldap libxslt-devel gcc openssl libopenssl-devel libffi-devel python-xml patch ncurses ncurses-devel
   ```

* SLES (11 SP4)
   ```shell
    sudo zypper install -y git tar bzip2 unzip make autoconf net-tools wget wget-openssl1 curl-openssl1 libxslt-devel gcc openssl libopenssl-devel libffi-devel patch ncurses ncurses-devel xz python-setuptools awk automake libtool
   ```
	*  Build OpenSSL
       ```bash	
		cd /source_root/
		git clone git://github.com/openssl/openssl.git
		cd openssl
		git checkout OpenSSL_1_0_2l	 
		./config --prefix=/usr --openssldir=/usr/local/openssl shared
		make
		sudo make install
         ```
    *  Build curl
       ```bash	
		cd /source_root/
		git clone git://github.com/curl/curl.git
		cd curl
		git checkout curl-7_52_1
		./buildconf 
		./configure --prefix=/usr/local --with-ssl --disable-shared
		make && sudo make install
		export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/lib64
		export PATH=/usr/local/bin:$PATH
         ```
    *  Generate ca-bundle.crt for curl
       ```bash	
		echo insecure >> $HOME/.curlrc
		wget https://raw.githubusercontent.com/curl/curl/curl-7_53_0/lib/mk-ca-bundle.pl
		perl mk-ca-bundle.pl -k
		export SSL_CERT_FILE=`pwd`/ca-bundle.crt
		rm  $HOME/.curlrc
         ```
  	*  Set the Environment variables
	   ```bash
	    export LDFLAGS="-L/usr/local/lib/"
        export LD_LIBRARY_PATH="/usr/local/lib/"
        export CPPFLAGS="-I/usr/local/include -I/usr/local/include/openssl"
		 ```
		 
*  Install Python 2.7.14 (Only for RHEL 6.9 and SLES 11 SP4)
   
    Python >2.6 is required for build and tests. But upgrading Python on RHEL breaks system tools like yum. So we will install Python 2.7.14 from source in `/usr/local`. Instructions for building Python can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Python-2.7.x).
    After installing Python in /usr/local, set the newly installed Python as default.
   
    ```
    export PATH=/usr/local/bin:$PATH
    sudo /usr/sbin/update-alternatives --install /usr/bin/python python /usr/local/bin/python 10
    sudo /usr/sbin/update-alternatives --display python
    python -V
    ``` 
	_**Note:** When sudo is used for RHEL 6.9, you may need to use `sudo env PATH=$PATH /<command>/` in order to use higher version Python 2.7.14_ 
	 		

#### 1.2) In order to install certain Python modules for Ansible later on, *pip* is required:
   
* RHEL 6.9 and SLES 11 SP4
   ```bash
    sudo python -m ensurepip
   ```  
   
* RHEL (7.3, 7.4)
   ```shell	
    wget https://bootstrap.pypa.io/get-pip.py
    sudo python get-pip.py 
   ```	        

* SLES (12 SP2, 12 SP3)
   ```shell   
    wget https://pypi.python.org/packages/11/b6/abcb525026a4be042b486df43905d6893fb04f05aac21c32c638e939e447/pip-9.0.1.tar.gz
    tar zxvf pip-9.0.1.tar.gz
    cd pip-9.0.1
    sudo python setup.py install
   ```   
		
#### 1.3) Clone the latest stable Ansible 2.4.3.0 GitHub source tree:

 ```shell
       cd /<source_root>/
       git clone git://github.com/ansible/ansible.git
       cd /<source_root>/ansible
       git checkout v2.4.3.0-1
 ```
#### 1.4) Setup the environment and get Ansible modules:
 ```shell
       source ./hacking/env-setup
       git submodule update --init --recursive
       source ./hacking/env-setup -q
 ```
#### 1.5) Ansible uses the following Python modules which need to be installed:

* RHEL (6.9)
   
   ```bash
      sudo python -m pip install paramiko PyYAML jinja2 httplib2 passlib nose mock mercurial six patch django==1.11.7 call coverage coveralls funcsigs cryptography==2.0.3 pycrypto boto3 botocore readline  pytest-xdist pytest-mock boto redis s3 placebo netaddr pyVmomi xmljson f5-sdk
   ```
 * RHEL (7.3, 7.4)

   ```shell
      sudo pip install paramiko PyYAML jinja2 httplib2 passlib nose mock mercurial six patch django==1.11.7 call coverage coveralls funcsigs cryptography==2.0.3 pycrypto boto3 botocore readline  pytest-xdist pytest-mock boto redis s3 placebo netaddr pyVmomi xmljson f5-sdk
   ```
*  SLES (11 SP4, 12 SP2, 12 SP3)

   ```shell
      cd /<source_root>/
      wget https://pypi.python.org/packages/f7/83/377e3dd2e95f9020dbd0dfd3c47aaa7deebe3c68d3857a4e51917146ae8b/pyasn1-0.1.9.tar.gz#md5=f00a02a631d4016818659d1cc38d229a
      tar zxf pyasn1-0.1.9.tar.gz
      cd pyasn1-0.1.9/
      sudo python setup.py install
      cd /<source_root>/ansible
      sudo pip install paramiko PyYAML jinja2 httplib2 passlib nose mock  mercurial six patch django==1.11.7 call coverage coveralls funcsigs cryptography==2.0.3 boto3 botocore boto redis readline  pytest-xdist pytest-mock python-memcached pycrypto s3 placebo netaddr pyVmomi f5-sdk # SLES (12 SP2, 12 SP3)
	  sudo pip install -U cffi>=1.7 # SLES 11 SP4
	  sudo python -m pip install paramiko PyYAML jinja2 httplib2 passlib nose mock mercurial six patch django==1.11.7 call coverage coveralls funcsigs cryptography==2.0.3 boto3 botocore boto redis readline  pytest-xdist pytest-mock python-memcached pycrypto s3 placebo netaddr pyVmomi f5-sdk  # SLES 11 SP4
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
_**Note:**  Following failures are observed on RHEL 7.x and SLES 12 distributions :_  

* test/units/cli/test_galaxy.py::TestGalaxyInitDefault::test_travis_yml 
* test/units/cli/test_galaxy.py::TestGalaxyInitContainerEnabled::test_travis_yml

The above failures are also observed on Intel x86 and can be ignored.


## References
https://github.com/ansible/ansible
