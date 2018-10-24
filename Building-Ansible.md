## Building Ansible

Latest Ubuntu(16.04, 18.04) builds are available in a PPA [here](http://docs.ansible.com/ansible/intro_installation.html#latest-releases-via-apt-ubuntu).  

The instructions provided below specify the steps to build [Ansible](http://www.ansible.com/) latest version on Linux on IBM Z for the following distributions:
* RHEL (6.10, 7.3, 7.4, 7.5)
* SLES (12 SP3, 15)

_**General Notes:**_ 	 
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

## Step 1: Building and Installing Ansible

#### 1.1) Install dependencies  

* RHEL 6.10

   ```shell
    sudo yum install -y git svn bzip2 unzip gcc autoconf net-tools ssh python-setuptools sqlite-devel openldap-devel libxslt-devel libffi-devel openssl systemd-devel systemd zlib systemd-devel patch
   ```

* RHEL (7.3, 7.4, 7.5)

   ```shell
    sudo yum install -y git svn bzip2 unzip python-devel autoconf net-tools ssh python-setuptools python-lxml python-ldap openldap-devel libxslt-devel libffi-devel openssl systemd-devel python-memcached systemd bzip2-devel  zlib zlib-devel systemd-devel systemd-python.s390x patch libxml2-python.s390x
   ```
   
* SLES 12 SP3
   ```shell
    sudo zypper install -y git bzip2 unzip python-devel autoconf net-tools wget python-setuptools python-lxml python-ldap libxslt-devel gcc openssl libopenssl-devel libffi-devel python-xml patch
   ```

* SLES 15
   ```shell
    sudo zypper install -y git bzip2 unzip python-devel autoconf net-tools wget python-setuptools python-lxml libxslt-devel gcc openssl libopenssl-devel libffi-devel python-xml patch make
   ```

		 
*  Install Python: RHEL and SLES 12 SP3
   
    Python >2.6 is required for build and tests. But upgrading Python on RHEL breaks system tools like yum. So we will install Python from source in `/usr/local`. Instructions for building Python can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Python-2.7.x).
    After installing Python in /usr/local, set the newly installed Python as default.
   
    ```
    export PATH=/usr/local/bin:$PATH
    sudo /usr/sbin/update-alternatives --install /usr/bin/python python /usr/local/bin/python 10
    sudo /usr/sbin/update-alternatives --display python
    python -V
    ``` 
	

#### 1.2) Install *pip*:
   
* RHEL 
   ```bash
    sudo env PATH=$PATH python -m ensurepip
    sudo env PATH=$PATH pip install --upgrade pip
   ```	        

* SLES 
   ```shell   
    sudo python -m ensurepip
    sudo python -m pip install --upgrade pip
   ```   
		
## Step 2: Installation

#### 2.1) Run this command

* RHEL 

   ```shell 
      sudo env PATH=$PATH pip install ansible
   ```
   
* SLES 

   ```shell 
      sudo python -m pip install ansible
   ```   


## References
https://github.com/ansible/ansible

https://pypi.org/project/ansible/