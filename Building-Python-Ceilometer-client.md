# Building Python Ceilometer Client

Below versions of Python Ceilometer Client are available in respective distributions at the time of creation of these build instructions:

*    Ubuntu 16.04 has `2.4.0-2`   
*    Ubuntu (17.10, 18.04) has `2.9.0-0`  
*    SLES (12 SP2, 12 SP3) have `1.0.10-1.7`  

The instructions provided below specify the steps to build Python Ceilometer Client version 2.9.0 on Linux on IBM Z for following distributions:


* RHEL (6.9, 7.3, 7.4)
* SLES (11 SP4, 12 SP2, 12 SP3)
* Ubuntu 16.04

**General Notes:**

* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `<source_root>` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

## Step 1: Building Python Ceilometer Client

#### 1.1) Install the build dependencies

*  For RHEL 6.9 
```shell 
     sudo yum install -y git python-devel python-setuptools python-setuptools-devel python-virtualenv findutils gcc openssl-devel xz curl wget tar libffi-devel python-devel openssl-devel libffi python-cffi
``` 
*  For RHEL (7.3, 7.4)
```shell
     sudo yum install -y make git python-devel python-setuptools python-setuptools-devel python-virtualenv libffi-devel python-devel openssl-devel libffi python-cffi findutils gcc  libffi
```		          
*  For SLES 11 SP4
```shell 
     sudo zypper install -y awk git-core wget-openssl1 gcc zlib-devel xz tar findutils ncurses-devel libbz2-devel libffi-devel make network-autoconfig sysconfig libtool autoconf automake bzip2 cyrus-sasl-devel flex freetype2-devel gcc-c++ gdbm-devel gmp-devel groff libdb-4_5-devel libjpeg-devel libpng-devel libxml2-devel libxslt-devel pkg-config pcre-devel readline-devel unixODBC-devel vim xorg-x11-libXpm-devel
```
*  For SLES (12 SP2, 12 SP3)
```shell 
     sudo zypper install -y git-core wget gcc python-devel zlib-devel xz openssl-devel curl tar findutils ncurses-devel libbz2-devel libffi-devel awk   
```
*  For Ubuntu 16.04
```shell                
     sudo apt-get update
     sudo apt-get install git python-dev findutils gcc python-setuptools python-dev build-essential libssl-dev libffi-dev
```

* Install OpenSSL version 1.1.0 using following steps (For SLES 11 SP4 only)
```shell
     cd /<source_root>/
     git clone git://github.com/openssl/openssl.git
     cd openssl
     git checkout OpenSSL_1_1_0
     ./config --prefix=/usr --openssldir=/usr/local/openssl shared
     make
     sudo make install
```

**1.2) Python 2.7.14(for RHEL 6.9, SLES (11 SP4, 12 SP2, 12 SP3)**: Instructions for installing Python 2.7.14 can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Python-2.7.x)

_**Note:** Make sure /usr/local/bin is added to your PATH variable._

#### 1.3) Install Python modules dependencies

1.3.1) Install pip 
	
*  RHEL 6.9 
```shell 
     curl -o /tmp/ez_setup.py https://bootstrap.pypa.io/ez_setup.py
     sudo /usr/local/bin/python2.7 /tmp/ez_setup.py   
     sudo /usr/local/bin/easy_install pip  
     sudo rm -f /usr/bin/pip
     sudo ln -s /usr/local/bin/pip /usr/bin/pip		
```
*  RHEL (7.3, 7.4) and Ubuntu 16.04
```shell		
     sudo easy_install pip
```
		
* SLES 11 SP4
```shell			
     wget https://bootstrap.pypa.io/get-pip.py
     sudo /usr/local/bin/python2.7 get-pip.py
```         
*  SLES (12 SP2, 12 SP3)
```shell	
     curl -o /tmp/ez_setup.py https://bootstrap.pypa.io/ez_setup.py
     sudo /usr/local/bin/python2.7 /tmp/ez_setup.py
     sudo /usr/local/bin/easy_install pip==9.0.1
     sudo rm -f /usr/bin/pip
     sudo ln -s /usr/local/bin/pip /usr/bin/pip	
```			

1.3.2) Use pip to install other dependencies 
	  
* RHEL 6.9, RHEL (7.3, 7.4) and Ubuntu 16.04
```shell		
     sudo pip install pbr virtualenv cryptography 
```			
* SLES (12 SP2, 12 SP3)  
```shell		
     sudo pip install funcsigs docutils jinja2 extras pyrsistent unittest2 testtools cryptography 
```			
* SLES 11 SP4    
```shell		
     sudo pip install funcsigs docutils jinja2 pytz extras pyrsistent unittest2 testtools imagesize babel coverage  mock oslosphinx reno python-subunit sphinx testrepository
```		 
#### 1.4) Install Netifaces only for SLES (11 SP4, 12 SP2, 12 SP3)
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
_**Note:** Use `sudo pip install --trusted-host pypi.python.org -r requirements.txt` on SLES 11 SP4 to overcome SSL related issue._		
      
## Step 2: Install test requirements and test(Optional) 

* SLES 11 SP4 Only 
```shell		
     sudo pip install linecache2 unittest2
```
     
_**Note:** pip 1.2.1 install on SLES 11 SP4 sometimes has issues - if one of these fails to install, simply run the install a second time and it will complete._
		
	
* For all Platforms (except SLES 11 SP4)
```shell		
     sudo pip install -r test-requirements.txt
```
* For all Platforms 
```shell		
     python setup.py test
```			

## Step 3: Install and verify

* RHEL 6.9 and SLES (11 SP4, 12 SP2, 12 SP3)
```shell
     sudo /usr/local/bin/python2.7 setup.py install
```        
* RHEL (7.3, 7.4) and Ubuntu 16.04
```shell       
     sudo python setup.py install
```        
* Verify using the below command	
```shell	
     ceilometer --help
```      
		   
### References:
https://github.com/openstack/python-ceilometerclient/