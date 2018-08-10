# Building Protobuf

Below versions of Protobuf are available in respective distributions at the time of creation of these build instructions:

*    RHEL (7.3, 7.4, 7.5) has `2.5.0`
*    SLES 12 SP3 has `2.6.1`
*    Ubuntu 16.04 has `2.6.1`
*    Ubuntu 18.04 has `3.0.0`

The instructions provided below specify the steps to build Google Protobuf v3.6.0 on Linux on IBM Z for

* RHEL (6.9, 7.3, 7.4, 7.5)
* SLES (11 SP4, 12 SP3)
* Ubuntu (16.04, 18.04)

_**General notes:**_

* When following the steps below please use a standard permission user unless otherwise specified.  
* A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it

## Step 1: Building Protobuf  

#### 1.1) Install the build time dependencies


 * RHEL 6.9
  ```shell
   sudo yum install tar wget gcc-c++ make git bzip2 curl unzip zlib zlib-devel bison binutils-devel
  ```

  * RHEL (7.3, 7.4, 7.5)
  ```shell
  sudo yum install tar wget autoconf libtool automake gcc-c++ make git bzip2 curl unzip zlib zlib-devel
  ```

  * SLES 11 SP4
  ```shell
  sudo zypper install tar wget wget-openssl1 curl-openssl1 autoconf automake gcc-c++ make git bzip2 curl unzip zlib zlib-devel gawk
  ```

  * SLES 12 SP3
  ```shell
  sudo zypper install tar wget autoconf libtool automake gcc-c++ make git bzip2 curl unzip zlib zlib-devel
  ```

  * Ubuntu (16.04, 18.04)
  ```shell
  sudo apt-get install tar wget autoconf libtool automake g++ make git bzip2 curl unzip zlib1g-dev
  ```

#### 1.2) Build and Install other dependencies (RHEL 6.9 and SLES 11 SP4)

_**Note:** The gcc version available on the RHEL 6.9 and SLES 11 SP4 package repositories is too low level. It needs to be at least at version 4.8, so build and install gcc yourself by following these steps._

* GCC 

  * Download and extract gcc
  ```shell
     cd /<source_root>/
     wget http://ftp.gnu.org/gnu/gcc/gcc-4.8.2/gcc-4.8.2.tar.bz2
     bunzip2 gcc-4.8.2.tar.bz2
     tar xf gcc-4.8.2.tar
     cd gcc-4.8.2/
  ```
  
  * Automatically download all missing prerequisites
  ```shell
     ./contrib/download_prerequisites
  ```
  
  * Create a build directory and configure gcc to build
  ```shell
     cd /<source_root>/
     mkdir gccbuild
     cd gccbuild/
     ../gcc-4.8.2/configure --prefix=$HOME/install/gcc-4.8.2 --enable-shared --disable-multilib --enable-threads=posix --with-system-zlib --enable-languages=c,c++
  ```
  _**Note:** You can change the `-prefix=$HOME/install/gcc-4.8.2` directory to be a different installation location if you prefer, however please note the path entry will need changing later._

  * Build and Install gcc
  ```shell
     make
     sudo make install
  ```
  
  * Update the path to match the new gcc version
  ```shell
     export PATH=$HOME/install/gcc-4.8.2/bin:$PATH
  ```
  _**Note:** If you changed the directory in `configure`, ensure it matches above._

* Autoconf
  ```shell
  cd /<source_root>/
  wget http://ftp.gnu.org/gnu/autoconf/autoconf-2.69.tar.gz
  tar xvf autoconf-2.69.tar.gz
  cd autoconf-2.69
  ./configure
  make && sudo make install
  ```
  
* Automake
  ```shell
  cd /<source_root>/
  wget https://ftp.gnu.org/gnu/automake/automake-1.16.1.tar.gz
  tar xvzf automake-1.16.1.tar.gz
  cd automake-1.16.1
  ./configure
  make && sudo make install
  ```
  
* libtool
  ```shell
  cd /<source_root>/
  wget ftp://ftp.gnu.org/gnu/libtool/libtool-2.4.6.tar.gz
  tar xvf libtool-2.4.6.tar.gz
  cd libtool-2.4.6
  ./configure
  make && sudo make install
  ```

#### 1.3) Clone the protobuf repository and checkout the correct version

  ```shell
  cd /<source_root>/
  git clone git://github.com/google/protobuf.git
  cd protobuf
  git checkout v3.6.0
  git config --global url."git://github.com/".insteadOf "https://github.com/" 
  git submodule update --init --recursive
  ```

#### 1.4) Generate and then run the configuration

  ```shell
  ./autogen.sh
  ./configure
  ```

#### 1.5) Build and test

  ```shell
  make
  make check
  ```

#### 1.6) Install Protobuf and verify the installation

  ```shell
  sudo make install
  sudo ldconfig 
  export LD_LIBRARY_PATH=/usr/local/lib
  protoc --version
  ```
  
## References:
  https://developers.google.com/protocol-buffers/  
  https://github.com/google/protobuf/
  https://github.com/google/protobuf/blob/v3.6.0/src/README.md
