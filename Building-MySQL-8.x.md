## Building MySQL 8.x

Below versions of MySQL are available in respective distributions at the time creation of these build instructions:

*   RHEL 6.10 has `5.1.73`
*	Ubuntu (16.04, 18.04, 19.04) has `5.7.26` 

The instructions provided below specify the steps to build MySQL version 8.0.16 on Linux on IBM Z for the following distributions:
*	RHEL (6.10, 7.5, 7.6)
*	SLES (12 SP4, 15)
*	Ubuntu (16.04, 18.04, 19.04)

More information on MySQL is available at https://www.mysql.com and the source code can be downloaded from https://github.com/mysql/mysql-server.git.

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Building MySQL

### Obtain pre-built dependencies

* RHEL 6.10
  ```shell
  sudo yum install git gcc gcc-c++ make cmake bison ncurses-devel util-linux tar zip wget zlib-devel bzip2 libtool
  ```

* RHEL (7.5, 7.6)
  ```shell
  sudo yum install git gcc gcc-c++ make cmake bison ncurses-devel perl-Data-Dumper curl wget hostname openssl-devel openssl bzip2 diffutils.s390x
  ```

* SLES (12 SP4)
  ```shell
  sudo zypper install git gcc gcc5 gcc-c++ gcc5-c++ make cmake bison ncurses-devel wget tar net-tools openssl openssl-devel
  sudo ln -sf /usr/bin/gcc-5 /usr/bin/gcc
  sudo ln -sf /usr/bin/g++-5 /usr/bin/g++
  sudo ln -sf /usr/bin/gcc /usr/bin/cc
  sudo ln -sf /usr/bin/g++-5 /usr/bin/c++
  ```
  
* SLES 15  
  ```  
  sudo zypper install -y git gcc gcc-c++ make cmake bison ncurses-devel wget tar net-tools openssl openssl-devel
  ```  

* Ubuntu (16.04, 18.04, 19.04)
  ```shell
  sudo apt-get install -y git make cmake gcc g++ libncurses5-dev bison openssl libssl-dev pkg-config
  ```  
  

### Dependency Build

#### GCC 5.4.0 (For RHEL only).

* Download the GCC source code, then extract it.
  ```shell
  cd /<source_root>/
  wget http://ftp.gnu.org/gnu/gcc/gcc-5.4.0/gcc-5.4.0.tar.bz2
  tar -xvjf gcc-5.4.0.tar.bz2
  ```

* Download the prerequisites needed for GCC.
    ```shell
    cd gcc-5.4.0/
    ./contrib/download_prerequisites
    mkdir build
    cd build
    ```

* Configure the Makefile. Then Make and Install the utility.
  ```shell
  ../configure --disable-multilib --disable-checking --enable-languages=c,c++ --enable-multiarch --enable-shared --enable-threads=posix --without-included-gettext --with-system-zlib --prefix=/opt/gcc5.4
  make
  sudo make install
  sudo cp /opt/gcc5.4/lib64/libstdc++.so.6 /usr/lib64/
  ```

* Set the environment variable.
  ```shell
  export PATH=/opt/gcc5.4/bin:$PATH
  export LD_LIBRARY_PATH=/opt/gcc5.4/lib64/
  ```

* Confirm the version of `GCC`
  ```shell
  gcc --version
  ```

#### Build cmake 3.5.2 (For RHEL only).
  ```shell
  cd /source_root/
  wget https://cmake.org/files/v3.5/cmake-3.5.2.tar.gz
  tar -xzf cmake-3.5.2.tar.gz
  cd cmake-3.5.2
  ./configure --prefix=/usr/local
  make && sudo make install
  ```
  
####  Build OpenSSL (For RHEL 6.10 only)
  ```shell
  cd /source_root/
  git clone git://github.com/openssl/openssl.git
  cd openssl
  git checkout OpenSSL_1_0_2l
  ./config --prefix=/usr --openssldir=/usr/local/openssl shared
  make
  sudo make install
  ```

### Product Build - MySQL

#### 1. Download the MySQL source code from Github
```shell
cd /<source_root>/
git clone git://github.com/mysql/mysql-server.git
```

#### 2. Move into the ` mysql-server` sub-directory, and checkout `8.0.16`
```shell
cd mysql-server
git branch
git checkout tags/mysql-8.0.16
```

#### 3. Configure and Build the MySQL

* RHEL (6.10, 7.5, 7.6)
  ```shell
  cmake -DCMAKE_C_COMPILER=/opt/gcc5.4/bin/gcc -DCMAKE_CXX_COMPILER=/opt/gcc5.4/bin/g++ -DFORCE_INSOURCE_BUILD=1 -DDOWNLOAD_BOOST=1 -DWITH_BOOST=.
  gmake
  ```

* SLES (12 SP4, 15)
  ```shell
  cmake . -DDOWNLOAD_BOOST=1 -DWITH_BOOST=. -DFORCE_INSOURCE_BUILD=1
  gmake
  ```
  
* Ubuntu (16.04, 18.04, 19.04)
  ```shell
  cmake . -DDOWNLOAD_BOOST=1 -DWITH_BOOST=. -DFORCE_INSOURCE_BUILD=1
  make 
  ```  
  
#### 4. _[Optional]_ Run unit tests

The testing should take only a few seconds.

* RHEL (6.10, 7.5, 7.6) and SLES (12 SP4, 15)
  ```shell
  gmake test
  ```

* Ubuntu (16.04, 18.04, 19.04)
  ```shell
  make test
  ```
  
#### 5. Install MySQL into the standard location

* RHEL (6.10, 7.5, 7.6)
  ```shell
  sudo gmake install -e LD_LIBRARY_PATH=/opt/gcc5.4/lib64/
  ```

* SLES (12 SP4, 15)
  ```shell
  sudo gmake install
  ```

* Ubuntu (16.04, 18.04, 19.04)
  ```shell
  sudo make install
  ```  
  
###  Post installation Setup and Testing (Optional)

  Refer http://dev.mysql.com/doc/refman/8.0/en/postinstallation.html for the post installation Setup and Testing steps.


### References:

http://www.mysql.com - MySQL Homepage with definitive Information and Documentation and configuration for non-test environments.
