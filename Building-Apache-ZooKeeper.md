# Building Apache ZooKeeper

Below versions of Apache ZooKeeper are available in respective distributions at the time of creation of these build instructions:

* Ubuntu 16.04 has `3.4.8`
* Ubuntu 18.04 has `3.4.10`

The instructions provided below specify the steps to build Apache ZooKeeper v3.4.13 on Linux on IBM Z for following distributions:
* RHEL (6.9, 7.3, 7.4, 7.5)
* SLES (11 SP4, 12 SP3)
* Ubuntu (16.04, 18.04)

## Step 1: Building and installing Apache ZooKeeper 3.4.13
#### 1.1) Install dependencies

* RHEL 6.9
  ```bash
  sudo yum install -y git tar wget ant hostname ant-junit cppunit-devel cppunit-doc hamcrest-javadoc hamcrest-demo hamcrest xz libtool make gcc-c++ automake autoconf java-1.8.0-ibm java-1.8.0-ibm-devel
  ```

* RHEL (7.3, 7.4, 7.5)
  ```bash
  sudo yum install -y git tar wget ant hostname ant-junit cppunit-devel cppunit-doc hamcrest-javadoc hamcrest-demo hamcrest xz libtool make java-1.8.0-openjdk-devel java-1.8.0-openjdk
  sudo yum groupinstall -y "Development tools"
  ```

* SLES 11 SP4
  ```bash
  sudo zypper install -y git gcc-c++ make tar wget-openssl1 java-1_7_1-ibm java-1_7_1-ibm-devel libcppunit-devel libtool xz awk automake autoconf ant ant-junit ant-apache-regexp m4
  ```

* SLES 12 SP3
  ```bash
  sudo zypper install -y git ant ant-junit gcc-c++ make autoconf libtool wget tar cppunit-devel-1.13.2  java-1_8_0-openjdk  java-1_8_0-openjdk-devel
  ```

* Ubuntu 16.04
   ```bash
   sudo apt-get update
   sudo apt-get install -y ant dh-autoreconf wget make git openjdk-8-jdk libcppunit-dev libcppunit-doc libtool
   ```

* Ubuntu 18.04
   ```bash
   sudo apt-get update
   sudo apt-get install -y ant dh-autoreconf wget make git openjdk-8-jdk libtool m4 automake autoconf
   ```   

#### 1.2) Install the following additional dependency

* Install cppunit 1.13.2 (**SLES 11 SP4 and Ubuntu 18.04**)
  ```bash
  cd /<source_root>/
  wget http://dev-www.libreoffice.org/src/cppunit-1.13.2.tar.gz
  tar -xzvf cppunit-1.13.2.tar.gz
  cd /<source_root>/cppunit-1.13.2
  ./configure && make && sudo make install
  ```

#### 1.3) Set environment variables  

* SLES 11 SP4  
  ```bash  
  export JAVA_TOOL_OPTIONS="-Dhttps.protocols=TLSv1.2"  
  ```  

* SLES 12 SP3
  ```bash
  export ANT_HOME=/usr/share/ant/
  export JAVA_HOME=<Java Path>
  ```
  
#### 1.4) Get the source
```bash
cd /<source_root>/
git clone git://github.com/apache/zookeeper
cd zookeeper
git checkout tags/release-3.4.13
```		

#### 1.5) Install requirements for the build
```bash
cd /<source_root>/zookeeper/
ant compile

cd /<source_root>/zookeeper/src/c
ACLOCAL="aclocal -I /usr/share/aclocal" autoreconf -if 
ACLOCAL="aclocal -I /usr/local/share/aclocal" autoreconf -if	#For SLES11 SP4 and Ubuntu 18.04 only

./configure && make && sudo make install
sudo make distclean
```
  
#### 1.6) Build and test ZooKeeper
```bash
cd /<source_root>/zookeeper/
ant jar
ant test    #[optional]
```

_**Note:** User can ignore intermittent test-case failures as it does not affect the functionality._

## References:

https://zookeeper.apache.org/