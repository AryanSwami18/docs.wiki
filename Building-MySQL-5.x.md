## Building MySQL 5.x

Below versions of MySQL are available in respective distributions at the time creation of these build instructions:

*   RHEL 6.10 has `5.1.73`
*	Ubuntu (16.04, 18.04) has `5.7.23` 

The instructions provided below specify the steps to build MySQL version 5.7.23 on Linux on IBM Z for the following distributions:
*	RHEL (6.10, 7.3, 7.4, 7.5)
*	SLES (12 SP3, 15)

More information on MySQL is available at https://www.mysql.com and the source code can be downloaded from https://github.com/mysql/mysql-server.git.

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

## Building MySQL

### Obtain pre-built dependencies

* RHEL 6.10
  ```shell
  sudo yum install git gcc gcc-c++ make cmake bison ncurses-devel util-linux tar zip wget zlib-devel bzip2.s390x libtool.s390x
  ```

* RHEL (7.3, 7.4, 7.5)
  ```shell
  sudo yum install git gcc gcc-c++ make cmake bison ncurses-devel perl-Data-Dumper curl wget hostname
  ```

* SLES (12 SP3, 15)
  ```shell
  sudo zypper install git gcc gcc-c++ make cmake bison ncurses-devel wget tar net-tools
  ```

### Dependency Build - GCC 4.8.2 and OpenSSL (RHEL 6.10 only) 

#### Install GCC 4.8.2 by building from source. 

* Download the GCC source code, then extract it.
  ```shell
  cd /<source_root>/
  wget http://ftp.gnu.org/gnu/gcc/gcc-4.8.2/gcc-4.8.2.tar.bz2
  bunzip2  gcc-4.8.2.tar.bz2
  tar xvf gcc-4.8.2.tar
  ```

* Download the prerequisites needed for GCC.
    ```shell
    cd gcc-4.8.2/
    ./contrib/download_prerequisites
    mkdir build
    cd build
    ```

* Configure the Makefile. Then Make and Install the utility.
  ```shell
  ../configure --disable-multilib --disable-checking --enable-languages=c,c++ --enable-multiarch --enable-shared --enable-threads=posix --without-included-gettext --with-system-zlib --prefix=/opt/gcc4.8
  make
  sudo make install
  ```

* Set the environment variable.

  ```shell
  export PATH=/opt/gcc4.8/bin:$PATH
  export LD_LIBRARY_PATH=/opt/gcc4.8/lib64/
  ```

* Confirm the version of `GCC`
  ```shell
  gcc --version
  ```
  
####  Build OpenSSL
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

#### 2. Move into the ` mysql-server` sub-directory, and checkout 5.7.23

```shell
cd mysql-server
git branch
git checkout tags/mysql-5.7.23
```

#### 3. Configure and Build the MySQL

* RHEL 6.10

  ```shell
  cmake -DCMAKE_C_COMPILER=/opt/gcc4.8/bin/gcc -DCMAKE_CXX_COMPILER=/opt/gcc4.8/bin/g++ -DDOWNLOAD_BOOST=1 -DWITH_BOOST=.
  gmake
  ```

* RHEL (7.3, 7.4, 7.5) and SLES (12 SP3, 15)
  ```shell
  cmake . -DDOWNLOAD_BOOST=1 -DWITH_BOOST=.
  gmake
  ```

#### 4. _[Optional]_ Run unit tests

The testing should take only a few seconds.

* RHEL (6.10, 7.3, 7.4, 7.5) and SLES (12 SP3, 15)
  ```shell
  gmake test
  ```

#### 5. Install MySQL into the standard location

* RHEL 6.10
  ```shell
  sudo gmake install -e LD_LIBRARY_PATH=/opt/gcc4.8/lib64/
  ```

* RHEL (7.3, 7.4, 7.5) and SLES (12 SP3, 15)
  ```shell
  sudo gmake install
  ```


### _[Optional]_ Post installation Setup and Testing

  Refer http://dev.mysql.com/doc/refman/5.7/en/postinstallation.html for the post installation Setup and Testing steps.

### _[Optional]_ Clean up

Remove the ` /<source_root>/` directory to tidy up.
```shell
cd /<source_root>/
cd ..
sudo rm -rf /<source_root>/
```

### References:

http://www.mysql.com - MySQL Homepage with definitive Information and Documentation and configuration for non-test environments.
