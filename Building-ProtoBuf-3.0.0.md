# Building Protobuf

Below versions of Protobuf are available in respective distributions at the time of creation of these build instructions:

*    RHEL (7.3, 7.4) has `2.5.0`
*    SLES 12 SP3 has `2.6.1`
*    Ubuntu 16.04 has `2.6.1`

The instructions provided below specify the steps to build Google Protobuf v3.0.0 on Linux on IBM Z  for

* RHEL (6.9, 7.3, 7.4)
* SLES (11 SP4, 12 SP3) 
* Ubuntu 16.04

_**General notes:**_ 

* When following the steps below please use a standard permission user unless otherwise specified.  
* A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it.

## Step 1: Building Protobuf  

#### 1.1) Install the build time dependencies

 * RHEL 6.9
   ```shell
   sudo yum install tar wget autoconf libtool automake gcc-c++ make git bzip2 curl unzip zlib zlib-devel bison binutils-devel patch
   ```
* RHEL (7.3, 7.4)
   ```shell
   sudo yum install tar wget autoconf libtool automake gcc-c++ make git bzip2 curl unzip zlib zlib-devel patch
   ```
   
 * SLES 11 SP4
   ```shell
   sudo zypper install awk tar wget-openssl1 curl-openssl1 autoconf libtool automake gcc-c++ make git bzip2 unzip zlib zlib-devel patch
   ```
* SLES 12 SP3
   ```shell
   sudo zypper install awk tar wget autoconf libtool automake gcc-c++ make git bzip2 curl unzip zlib zlib-devel patch
   ```
   
 * Ubuntu 16.04
   ```shell
   sudo apt-get install tar wget autoconf libtool automake g++ make git bzip2 curl unzip zlib1g-dev patch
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
  git checkout v3.0.0
  ```
#### 1.4) Apply below patch to file `/<source_root>/protobuf/autogen.sh`


  ```diff
--- a/autogen.sh
+++ b/autogen.sh
@@ -30,11 +30,16 @@ fi
 # Check that gmock is present.  Usually it is already there since the
 # directory is set up as an SVN external.
 if test ! -e gmock; then
-  echo "Google Mock not present.  Fetching gmock-1.7.0 from the web..."
-  curl $curlopts -O https://googlemock.googlecode.com/files/gmock-1.7.0.zip
-  unzip -q gmock-1.7.0.zip
-  rm gmock-1.7.0.zip
-  mv gmock-1.7.0 gmock
+ echo "Google Mock not present.  Fetching gmock-1.7.0 from the web..."
+ curl $curlopts -L -O https://github.com/google/googlemock/archive/release-1.7.0.zip
+ unzip -q release-1.7.0.zip
+ rm release-1.7.0.zip
+ mv googlemock-release-1.7.0 gmock
+
+ curl $curlopts -L -O https://github.com/google/googletest/archive/release-1.7.0.zip
+ unzip -q release-1.7.0.zip
+ rm release-1.7.0.zip
+ mv googletest-release-1.7.0 gmock/gtest
 fi

 set -ex 
  ``` 
#### 1.5) Generate and then run the configuration

  ```shell
  ./autogen.sh
  ./configure
  ```
#### 1.6) Apply below patch to file  `/<source_root>/protobuf/src/google/protobuf/stubs/atomicops_internals_generic_gcc.h`

  ```diff  
--- a/src/google/protobuf/stubs/atomicops_internals_generic_gcc.h
+++ b/src/google/protobuf/stubs/atomicops_internals_generic_gcc.h
@@ -127,7 +127,23 @@ inline Atomic64 NoBarrier_CompareAndSwap(volatile Atomic64* ptr,
                               __ATOMIC_RELAXED, __ATOMIC_RELAXED);
   return old_value;
 }
+inline Atomic64 NoBarrier_AtomicIncrement(volatile Atomic64* ptr,
+                                                    Atomic64 increment) {
+       return __atomic_add_fetch(ptr, increment, __ATOMIC_RELAXED);
+}
+
+inline void NoBarrier_Store(volatile Atomic64* ptr, Atomic64 value) {
+       __atomic_store_n(ptr, value, __ATOMIC_RELAXED);
+}

+inline Atomic64 NoBarrier_AtomicExchange(volatile Atomic64* ptr,
+                                                    Atomic64 new_value) {
+       return __atomic_exchange_n(ptr, new_value, __ATOMIC_RELAXED);
+}
+
+inline Atomic64 NoBarrier_Load(volatile const Atomic64* ptr) {
+       return __atomic_load_n(ptr, __ATOMIC_RELAXED);
+}
 #endif // defined(__LP64__)

 }  // namespace internal
  ```

#### 1.7) Build and test

  ```shell
  make
  make check
  ```
 
#### 1.8) Install Protobuf and verify the installation

  ```shell
  sudo make install
  export LD_LIBRARY_PATH=/usr/local/lib
  protoc --version
  ```
 

## References:
  https://developers.google.com/protocol-buffers/  
  https://github.com/google/protobuf/
