# Building Protobuf

Below versions of Protobuf are available in respective distributions at the time of creation of these build instructions:

*    RHEL (7.3, 7.4) has `2.5.0`
*    SLES (12 SP2, 12 SP3) has `2.6.1`
*    Ubuntu 16.04 has `2.6.1`
*    Ubuntu (17.10, 18.04) has `3.0.0`

The instructions provided below specify the steps to build Google Protobuf v3.5.1 on Linux on IBM Z  for

* RHEL (6.9, 7.3, 7.4)
* SLES (11 SP4, 12 SP2, 12 SP3) 
* Ubuntu (16.04, 17.10, 18.04) 

_**General notes:**_ 

* When following the steps below please use a standard permission user unless otherwise specified.  
* A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it

## Step 1: Building Protobuf  

#### 1.1) Install the build time dependencies


 * RHEL 6.9
  ```shell
   sudo yum install tar wget autoconf libtool automake gcc-c++ make git bzip2 curl unzip zlib zlib-devel bison binutils-devel
  ```

  * RHEL (7.3, 7.4)
  ```shell
  sudo yum install tar wget autoconf libtool automake gcc-c++ make git bzip2 curl unzip zlib zlib-devel 
  ```

  * SLES 11 SP4 
  ```shell
  sudo zypper install tar wget-openssl1 curl-openssl1 autoconf libtool automake gcc-c++ make git bzip2 curl unzip zlib zlib-devel
  ```
  
  * SLES (12 SP2, 12 SP3) 
  ```shell
  sudo zypper install tar wget autoconf libtool automake gcc-c++ make git bzip2 curl unzip zlib zlib-devel
  ```
  
  * Ubuntu (16.04, 17.10, 18.04)
  ```shell
  sudo apt-get install tar wget autoconf libtool automake g++ make git bzip2 curl unzip zlib1g-dev
  ```

#### 1.2) For RHEL 6.9 and SLES 11 SP4 you will need to build Gcc 4.8+ directly

  _**Note:** The gcc version available on the RHEL 6.9 and SLES 11 SP4 package repositories is too low level. It needs to be at least at version 4.8, so build and install gcc yourself by following these steps._
	  
* Download and extract gcc
		
  ```shell
  cd /<source_root>/
  wget http://ftp.gnu.org/gnu/gcc/gcc-4.8.2/gcc-4.8.2.tar.bz2
  bunzip2 gcc-4.8.2.tar.bz2
  tar xvf gcc-4.8.2.tar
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
 _**Note:** You can change the `-prefix=$HOME/install/gcc-4.8.2` directory to be a different installation location if you prefer, however please note the path entry will need changing later_

* Build and install gcc

  ```shell
  make
  make install
  ```
* Update the path to match the new gcc version

  ```shell
  export PATH=$HOME/install/gcc-4.8.2/bin:$PATH
  ```
 _**Note:** If you changed the directory in `configure`, ensure it matches above._

#### 1.3) Clone the protobuf repository and checkout the correct version

  ```shell
  cd /<source_root>/
  git clone git://github.com/google/protobuf.git
  cd protobuf
  git checkout v3.5.1
  ```

#### 1.4) Apply below patch to file  `/<source_root>/protobuf/src/google/protobuf/stubs/atomicops_internals_generic_gcc.h`

  ```diff  
--- a/src/google/protobuf/stubs/atomicops_internals_generic_gcc.h
+++ b/src/google/protobuf/stubs/atomicops_internals_generic_gcc.h
@@ -146,6 +146,15 @@ inline Atomic64 NoBarrier_Load(volatile const Atomic64* ptr) {
   return __atomic_load_n(ptr, __ATOMIC_RELAXED);
 }

+inline Atomic64 Release_CompareAndSwap(volatile Atomic64* ptr,
+                                       Atomic64 old_value,
+                                       Atomic64 new_value) {
+  __atomic_compare_exchange_n(ptr, &old_value, new_value, false,
+                              __ATOMIC_RELEASE, __ATOMIC_ACQUIRE);
+  return old_value;
+}
+
+
 #endif // defined(__LP64__)


 }  // namespace internal
  ```
  
#### 1.5) Generate and then run the configuration

  ```shell
  ./autogen.sh
  ./configure
  ```
  
#### 1.6) Build and test

  ```shell
  make
  make check
  ```
 
#### 1.7) Install Protobuf and verify the installation

  ```shell
  sudo make install
  export LD_LIBRARY_PATH=/usr/local/lib
  protoc --version
  ```
 

## References:
  https://developers.google.com/protocol-buffers/  
  https://github.com/google/protobuf/
