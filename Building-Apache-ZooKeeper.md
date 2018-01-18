# Building Apache ZooKeeper

Below versions of Apache ZooKeeper are available in respective distributions at the time of creation of these build instructions:

* Ubuntu 16.04 has `3.4.8`
* Ubuntu 16.10 has `3.4.9`

The instructions provided below specify the steps to build Apache ZooKeeper v3.4.10 on IBM z Systems for following distributions:
* RHEL (6.9, 7.1, 7.2, 7.3)
* SLES (11 SP4, 12, 12 SP1, 12 SP2)
* Ubuntu (16.04, 16.10)

## Step 1: Building and installing Apache ZooKeeper 3.4.10
#### 1.1) Install dependencies

* RHEL 6.9
  ```bash
  sudo yum install git tar wget ant hostname ant-junit cppunit-devel cppunit-doc hamcrest-javadoc hamcrest-demo hamcrest patch xz libtool make gcc-c++
  ```

* RHEL (7.1, 7.2, 7.3)
  ```bash
  sudo yum install git tar wget ant hostname ant-junit cppunit-devel cppunit-doc hamcrest-javadoc hamcrest-demo hamcrest patch xz libtool make
  sudo yum groupinstall "Development tools"
  ```

* SLES 11 SP4
  ```bash
  sudo zypper install git gcc-c++ make tar wget java-1_7_0-ibm java-1_7_0-ibm-devel libcppunit-devel libtool patch xz awk
  ```

* SLES (12, 12 SP1, 12 SP2)
  ```bash
  sudo zypper install git ant ant-junit cppunit-devel cppunit-devel-doc gcc-c++ make autoconf libtool patch wget tar
  ```

* Ubuntu (16.04, 16.10)
   ```bash
   sudo apt-get update
   sudo apt-get install ant dh-autoreconf wget make git openjdk-8-jdk libcppunit-dev libcppunit-doc libtool patch
   ```

#### 1.2) Install the following additional dependencies for RHEL 6.9 and SLES 11 SP4

* RHEL 6.9 and SLES 11 SP4
  ```bash
  cd /<source_root>/
  wget http://ftp.gnu.org/gnu/autoconf/autoconf-2.69.tar.xz
  tar xf autoconf-2.69.tar.xz
  cd /<source_root>/autoconf-2.69
  ./configure && make && sudo make install

  cd /<source_root>/
  wget http://ftp.gnu.org/gnu/automake/automake-1.12.tar.xz
  tar xf automake-1.12.tar.xz
  cd /<source_root>/automake-1.12
  ./configure && make && sudo make install && sudo cp automake /usr/bin/
  ```

* SLES 11 SP4
  ```bash
  cd /<source_root>/
  wget http://ftp.gnu.org/gnu/m4/m4-1.4.17.tar.xz && tar xf m4-1.4.17.tar.xz
  cd /<source_root>/m4-1.4.17 && ./configure &&  make && sudo make install

  cd /<source_root>/
  wget http://archive.apache.org/dist/ant/binaries/apache-ant-1.9.4-bin.tar.gz
  tar zxf apache-ant-1.9.4-bin.tar.gz    
  export ANT_HOME=/<source_root>/apache-ant-1.9.4
  export PATH=$PATH:$ANT_HOME/bin
  
  cd /<source_root>/
  git clone https://github.com/openssl/openssl.git
  cd openssl && git checkout OpenSSL_1_0_2l	 
  ./config --prefix=/usr --openssldir=/usr/local/openssl shared
  make && sudo make install

  cd /<source_root>/
  git clone https://github.com/curl/curl.git
  cd curl && git checkout curl-7_52_1
  ./buildconf 
  ./configure --prefix=/usr/local --with-ssl --disable-shared
  make && sudo make install
  export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/lib64
  export PATH=/usr/local/bin:$PATH

  echo insecure >> $HOME/.curlrc
  wget https://raw.githubusercontent.com/curl/curl/curl-7_53_0/lib/mk-ca-bundle.pl
  perl mk-ca-bundle.pl -k
  export SSL_CERT_FILE=`pwd`/ca-bundle.crt
  rm  $HOME/.curlrc

  ```

#### 1.3) Set environment variables

* SLES (12, 12 SP1, 12 SP2)
  ```bash
  export ANT_HOME=/usr/share/ant/
  ```
  
#### 1.4) Get the source
```bash
cd /<source_root>/
git clone https://github.com/apache/zookeeper
cd zookeeper
git checkout tags/release-3.4.10
```		

#### 1.5) Install requirements for Build
```bash
cd /<source_root>/zookeeper/
ant compile_jute

cd /<source_root>/zookeeper/src/c
ACLOCAL="aclocal -I /usr/share/aclocal" autoreconf -if

wget https://issues.apache.org/jira/secure/attachment/12570030/mt_adaptor.c.patch #For distributions other than SLES 11 SP4
curl -o mt_adaptor.c.patch https://issues.apache.org/jira/secure/attachment/12570030/mt_adaptor.c.patch #SLES 11 SP4 Only 
patch src/mt_adaptor.c mt_adaptor.c.patch 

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