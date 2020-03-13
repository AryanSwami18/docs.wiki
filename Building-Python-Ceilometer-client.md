# Building Python Ceilometer Client

**Note:** These build instructions will not be maintained.

Python Ceilometer Client version 2.9.0 is the final release and will no longer be maintained.
For more details, [visit]( https://github.com/openstack/python-ceilometerclient).

Below versions of Python Ceilometer Client are available in respective distributions at the time of creation of these build instructions:

*    Ubuntu 16.04 has `2.4.0-2`   
*    Ubuntu 18.04 has `2.9.0-0`  
*    SLES 12 SP4 have `1.0.10-1.7`

The instructions provided below specify the steps to build Python Ceilometer Client version 2.9.0 on Linux on IBM Z for following distributions:


* RHEL (6.10, 7.4, 7.5, 7.6)
* SLES (12 SP4, 15)
* Ubuntu 16.04

**General Notes:**

* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `<source_root>` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

## Step 1: Building Python Ceilometer Client

#### 1.1) Install the build dependencies

*  For RHEL 6.10 
```shell 
     sudo yum install -y git python-setuptools python-setuptools-devel python-virtualenv findutils gcc openssl-devel xz curl wget tar libffi-devel openssl-devel libffi python-cffi
``` 
*  For RHEL (7.4, 7.5, 7.6)
```shell
     sudo yum install -y make git python-devel python-setuptools python-setuptools-devel python-virtualenv libffi-devel python-devel openssl-devel libffi python-cffi findutils gcc  libffi
```		          
*  For SLES 12 SP4
```shell 
     sudo zypper install -y git-core wget gcc python-devel zlib-devel xz openssl-devel curl tar findutils ncurses-devel libbz2-devel libffi-devel awk   
```
*  For SLES 15
```shell 
     sudo zypper install -y git-core wget gcc python-devel zlib-devel xz openssl-devel curl tar findutils ncurses-devel libbz2-devel libffi-devel awk python python-setuptools make  
```
*  For Ubuntu 16.04
```shell                
     sudo apt-get update
     sudo apt-get install git python-dev findutils gcc python-setuptools python-dev build-essential libssl-dev libffi-dev
```

**1.2) Python 2.7.15(for RHEL 6.10, SLES 12 SP4)**: Instructions for installing Python 2.7.15 can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Python-2.7.x)

_**Note:** Make sure /usr/local/bin is added to your PATH variable._

#### 1.3) Install Python modules dependencies

1.3.1) Install pip 
	
*  RHEL 6.10 
```shell 
     curl -o /tmp/ez_setup.py https://bootstrap.pypa.io/ez_setup.py
     sudo /usr/local/bin/python2.7 /tmp/ez_setup.py   
     sudo /usr/local/bin/easy_install pip  
     sudo rm -f /usr/bin/pip
     sudo ln -s /usr/local/bin/pip /usr/bin/pip		
```
*  RHEL (7.4, 7.5, 7.6), SLES 15 and Ubuntu 16.04
```shell		
     sudo easy_install pip
     sudo pip install --upgrade setuptools      # For RHEL (7.4, 7.5, 7.6) only
```
		         
*  SLES 12 SP4
```shell	
     curl -o /tmp/ez_setup.py https://bootstrap.pypa.io/ez_setup.py
     sudo /usr/local/bin/python2.7 /tmp/ez_setup.py
     sudo /usr/local/bin/easy_install pip
     sudo rm -f /usr/bin/pip
     sudo ln -s /usr/local/bin/pip /usr/bin/pip	
```			

1.3.2) Use pip to install other dependencies 
	  
* RHEL 6.10, RHEL (7.4, 7.5, 7.6) and Ubuntu 16.04
```shell		
     sudo pip install pbr virtualenv cryptography 
```			
* SLES (12 SP4, 15)  
```shell		
     sudo pip install funcsigs docutils jinja2 extras pyrsistent unittest2 testtools cryptography 
```			
	 
#### 1.4) Install Netifaces only for SLES 12 SP4
```shell
     cd /<source_root>/
     wget -O "netifaces-0.10.4.tar.gz" "https://pypi.python.org/packages/source/n/netifaces/netifaces-0.10.4.tar.gz#md5=36da76e2cfadd24cc7510c2c0012eb1e"
     tar xvzf netifaces-0.10.4.tar.gz
     cd netifaces-0.10.4 && sudo python setup.py install
```
#### 1.5) Download the version 2.9.0 of Python Ceilometer client
```shell
     cd /<source_root>/
     git clone git://github.com/openstack/python-ceilometerclient.git
     cd python-ceilometerclient
     git checkout 2.9.0
```
#### 1.6) Install the requirements
```shell        
     sudo pip install -r requirements.txt   
```		
      
## Step 2: Install test requirements and test(Optional) 	
* For all Platforms 
```shell		
     sudo pip install -r test-requirements.txt
```
_**Note:** Use `sudo pip install -r test-requirements.txt --ignore-installed <Package_name>` on RHEL (7.5, 7.6) to overcome error like Cannot uninstall `<Package_name>`._
* For all Platforms 
```shell		
     python setup.py test
```			

## Step 3: Install and verify

* RHEL 6.10 and SLES 12 SP4
```shell
     sudo /usr/local/bin/python2.7 setup.py install
```        
* RHEL (7.4, 7.5, 7.6), SLES 15 and Ubuntu 16.04
```shell       
     sudo python setup.py install
```        
* Verify using the below command	
```shell	
     ceilometer --help
```      
		   
### References:
https://github.com/openstack/python-ceilometerclient/
