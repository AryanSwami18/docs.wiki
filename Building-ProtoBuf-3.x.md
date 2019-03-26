# Building Protobuf

Below versions of Protobuf are available in respective distributions at the time of creation of these build instructions:

*    RHEL (7.4, 7.5, 7.6) has `2.5.0`
*    SLES 12 SP3 has `2.6.1`
*    SLES 15 has `3.5.0`
*    Ubuntu 16.04 has `2.6.1`
*    Ubuntu 18.04 has `3.0.0`

The instructions provided below specify the steps to build Google Protobuf v3.7.0 on Linux on IBM Z for

* RHEL (6.10, 7.4, 7.5, 7.6)
* SLES (12 SP3, 15)
* Ubuntu (16.04, 18.04)

_**General notes:**_

* When following the steps below please use a standard permission user unless otherwise specified.  
* A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it


#### 1) Build using script

If you want to build Protobuf using manual steps, go to STEP 2.

Use the following commands to build Protobuf using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Protobuf). Please make sure you have wget installed.
    
```
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Protobuf/3.7.0/build_protobuf.sh

# Build Protobuf
bash build_protobuf.sh   [Provide -t option for executing build with tests]

```	
	
If the build completes successfully, go to STEP 8. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

#### 2) Install the build dependencies

  * RHEL 6.10
  ```shell
  sudo yum install tar wget gcc-c++ make git bzip2 curl unzip zlib zlib-devel bison binutils-devel autoconf automake libtool
  ```

  * RHEL (7.4, 7.5, 7.6)
  ```shell
  sudo yum install tar wget autoconf libtool automake gcc-c++ make git bzip2 curl unzip zlib zlib-devel
  ```

  * SLES (12 SP3, 15)
  ```shell
  sudo zypper install tar wget autoconf libtool automake gcc-c++ make git bzip2 curl unzip zlib zlib-devel
  ```

  * Ubuntu (16.04, 18.04)
  ```shell
  sudo apt-get install tar wget autoconf libtool automake g++ make git bzip2 curl unzip zlib1g-dev
  ```

#### 3) Build and Install GCC (RHEL 6.10, Ubuntu 16.04)
**Note:** The gcc version available on the RHEL 6.10 package repository is too low level. It needs late version, the gcc Ubuntu 16.04 has the issue when building the unit test, so build and install gcc v7.3.0 yourself by following these steps._

* GCC 

  * Download and extract gcc
  ```shell
  export SOURCE_ROOT=`/<source_root>/`
  cd $SOURCE_ROOT
  wget http://ftp.gnu.org/gnu/gcc/gcc-7.3.0/gcc-7.3.0.tar.gz
  tar xf gcc-7.3.0.tar.gz
  cd gcc-7.3.0/
  ```
  
  * Automatically download all missing prerequisites
  ```shell
  ./contrib/download_prerequisites
  ```
  
  * Create a build directory and configure gcc to build
  ```shell
  cd $SOURCE_ROOT
  mkdir gccbuild
  cd gccbuild/
  ../gcc-7.3.0/configure --prefix=$HOME/install/gcc-7.3.0 --enable-shared --disable-multilib --enable-threads=posix --with-system-zlib --enable-languages=c,c++
  ```
  _**Note:** You can change the `-prefix=$HOME/install/gcc-7.3.0` directory to be a different installation location if you prefer, however please note the path entry will need changing later._

  * Build and Install gcc
  ```shell
  make
  sudo make install
  ```
  
  * Update the path to match the new gcc version
  ```shell
  export PATH=$HOME/install/gcc-7.3.0/bin:$PATH
  ```
  _**Note:** If you changed the directory in `configure`, ensure it matches above._


#### 4) Clone the protobuf repository and checkout the correct version
  ```shell
  cd $SOURCE_ROOT
  git clone git://github.com/google/protobuf.git
  cd protobuf
  git checkout v3.7.0
  git config --global url."git://github.com/".insteadOf "https://github.com/" 
  git submodule update --init --recursive
  ```

#### 5) Generate and then run the configuration
  ```shell
  ./autogen.sh
  ./configure
  ```

#### 6) Build and test
  ```shell
  make
  make check
  ```

#### 7) Install Protobuf
  ```shell
  sudo make install
  sudo ldconfig 
  
  ```

#### 8) Verify Installation
  ```shell
  export LD_LIBRARY_PATH=/usr/local/lib
  protoc --version
  ```

  
## References:
  https://developers.google.com/protocol-buffers/  
  https://github.com/google/protobuf/  
  https://github.com/google/protobuf/blob/v3.7.0/src/README.md
