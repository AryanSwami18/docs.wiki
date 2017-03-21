<!---PACKAGE:Kibana--->
<!---DISTRO:RHEL 7.x:5.2.x--->
<!---DISTRO:SLES 12.x:5.2.x--->
<!---DISTRO:Ubuntu 16.x:5.2.x--->

[Kibana](https://www.elastic.co/downloads/kibana) is an open source([Apache Licensed](https://github.com/elastic/kibana/blob/master/LICENSE.md)) analytics and visualization platform designed to work with Elasticsearch. It can easily perform advanced data analysis and visualize the data in a variety of charts, tables, and maps by searching, viewing, and interacting with data stored in Elasticsearch indices.

The instructions provided below specify the steps to build Kibana (5.2.1) on Linux on the IBM z Systems for 
* RHEL (6.8, 7.1, 7.2, 7.3)
* SLES (11 SP4, 12, 12 SP1, 12 SP2) 
* Ubuntu (16.04, 16.10)

_**General Notes:**_ 	

* _When following the steps below please use a standard permission user unless otherwise specified._
	 
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

### Dependencies:
   - IBM SDK for Node.js 
   - Elasticsearch (5.2.1 or later). Refer [this](https://github.com/linux-on-ibm-z/docs/wiki/Building-Elasticsearch) for Elasticsearch
   - Java 


### Building Kibana

1. Use the following commands to obtain dependencies

   For RHEL 6.8

	```shell
	sudo yum install -y wget tar java-1.8.0-ibm-devel  make flex zip unzip git vim gcc gcc-c++ libstdc++-* binutils-devel bzip2 which java-1.8.0-openjdk-devel.s390x automake autoconf libtool zlib  pkgconfig zlib-devel curl bison glibc* python-setuptools python-setuptools-devel python-devel swig numpy libcurl-devel scipy make
	```

    For RHEL (7.1, 7.2, 7.3)
	
	* With IBM JDK
	
		```shell
		sudo yum install -y wget tar java-1.8.0-ibm-devel java-1.8.0-ibm
		```
	* With Open JDK

		```shell
		sudo yum install -y wget tar java-1.8.0-openjdk.s390x  java-1.8.0-openjdk-devel.s390x
		```	
	
    For SLES 12

	* With IBM JDK
    
		```shell
		sudo zypper install -y wget tar java-1_7_1-ibm-devel java-1_7_1-ibm

		```		
	* With Open JDK
    
		```shell
		sudo zypper install -y wget tar java-1_7_0-openjdk-demo java-1_7_0-openjdk-devel

		```

    For SLES (12 SP1, 12 SP2)
		
	* With IBM JDK
    
		```shell
		sudo zypper install -y wget tar java-1_8_0-ibm java-1_8_0-ibm-devel

		```
	* With Open JDK
    
		```shell
		sudo zypper install -y wget tar java-1_8_0-openjdk java-1_8_0-openjdk-devel

		```		
	For SLES 11 SP4

	```shell
	sudo zypper install -y awk wget tar java-1_7_0-ibm-devel java-1_7_0-ibm
	```

    For Ubuntu (16.04, 16.10)

	* With Open JDK
		
		```shell
		sudo apt-get update
		sudo apt-get install -y wget tar openjdk-8-jdk
		```
		
	* With IBM JDK 

        Install IBM Java 8
	 Download IBM Java 8 sdk binary from [IBM Java 8](http://www.ibm.com/developerworks/java/jdk/linux/download.html) and follow the instructions as per given in the link

		```shell
		sudo apt-get update
		sudo apt-get install -y wget tar 
		```	 
	 
2. Build GCC 6.1.0 ( For RHEL 6.8 only)

		$ cd /<source_root>/
		$ wget ftp://gcc.gnu.org/pub/gcc/releases/gcc-6.1.0/gcc-6.1.0.tar.gz
		$ tar -xvzf gcc-6.1.0.tar.gz
		$ cd gcc-6.1.0
		$ ./contrib/download_prerequisites
		$ cd /<source_root>/
		$ mkdir gccbuild
		$ cd gccbuild/ 
		$ ../gcc-6.1.0/configure --prefix="/opt/gcc" --enable-shared --with-system-zlib --enable-threads=posix --enable-__cxa_atexit --enable-checking --enable-gnu-indirect-function --enable-languages="c,c++" --disable-bootstrap --disable-multilib
		$ make && sudo make install
		$ export PATH=/opt/gcc/bin:$PATH  
		$ cd /opt/gcc/lib64
		$ sudo cp /opt/gcc/lib64/libstdc++.so.6 /usr/lib64/libstdc++.so.6
                

3. If IBM SDK for Node.js is already installed, go to step 4; otherwise go to http://public.dhe.ibm.com/ibmdl/export/pub/systems/cloud/runtimes/nodejs/, and `Download Version 6.9.1`, follow the instruction to download IBM SDK for Node.js 64-bit version and move to Linux system.

4. On Linux, install `Node.js`

		$ chmod +x ibm-6.9.1.0-node-v6.9.1-linux-s390x.bin
        $ ./ibm-6.9.1.0-node-v6.9.1-linux-s390x.bin

     Follow screen instruction to install `Node.js` to a folder (for example, `IBM_NODE_HOME`).

 

5. Get Kibana release package and extract

        $ wget https://artifacts.elastic.co/downloads/kibana/kibana-5.2.1-linux-x86_64.tar.gz
        $ tar xvf kibana-5.2.1-linux-x86_64.tar.gz
  
6. Replace `Node.js` in the package with the installed IBM SDK for Node.js.

        $ cd kibana-5.2.1-linux-x86_64
        $ mv node node_old         # rename the node
        $ ln -s <IBM_NODE_HOME>/ibm/node  node

   This creates a new folder `node` that links to installed IBM `Node.js`


7. Now Kibana is ready to execute, make sure an Elasticsearch instance is running, and update the Kibana configuration file `config/kibana.yml`  to set `elasticsearch.url` to the Elasticsearch host.

        $ bin/kibana     # start Kibana
    Open your browser and go to http://yourhost.com:5601 to make sure Kibana works.

# References
  * [Kibana](https://www.elastic.co/downloads/kibana)
