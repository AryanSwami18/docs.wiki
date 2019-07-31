
# Building netty-tcnative

The instructions provided below specify the steps to build netty-tcnative v2.0.25.Final on Linux on IBM Z for following distributions:

*    RHEL (7.5, 7.6, 8.0)
*    SLES (12 SP4, 15)
*    Ubuntu (16.04, 18.04, 19.04)

_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified_

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it_


### Step 1: Install dependencies
```shell
   export SOURCE_ROOT=/<source_root>/
```

* RHEL (7.5, 7.6)
    ```shell
    sudo yum install cmake perl gcc-c++ openssl-devel apr-devel autoconf automake libtool make tar git java-1.8.0-openjdk-devel wget patch
    ```

* RHEL (8.0)
    ```shell
    sudo yum install cmake perl gcc-c++ openssl-devel apr-devel autoconf automake libtool make tar git java-1.8.0-openjdk-devel wget patch python2
    ```
	
* SLES (12 SP4)
    ```shell
    sudo zypper install cmake perl  libopenssl-devel libapr1-devel autoconf automake libtool make tar git java-1_8_0-openjdk-devel gcc-c++ wget  which patch
    ```
* SLES (15)
    ```shell
    sudo zypper install ninja cmake perl  libopenssl-devel autoconf automake libtool make tar git java-1_8_0-openjdk-devel gcc wget apr-devel patch
    ```
* Ubuntu (16.04, 18.04, 19.04)
    ```shell
    sudo apt-get update
    sudo apt-get install ninja-build cmake perl golang libssl-dev libapr1-dev autoconf automake libtool make tar git openjdk-8-jdk maven patch
	```
	
##### 1.1) Set JAVA_HOME
```shell
   export JAVA_HOME=/<path to java>/
   export PATH=$JAVA_HOME/bin:$PATH
```
##### 1.2) Install `ninja` (for SLES 12 SP4 and RHEL only)
```shell
    cd $SOURCE_ROOT
    git clone https://github.com/ninja-build/ninja
    cd ninja
    git checkout v1.8.0
	sudo ln -s /usr/bin/python2 /usr/bin/python  #(Only for RHEL 8.0)
    ./configure.py --bootstrap
    export PATH=$SOURCE_ROOT/ninja:$PATH
```
##### 1.3) Install `maven` (for SLES and RHEL only)
```shell
    cd $SOURCE_ROOT
    wget http://www.eu.apache.org/dist/maven/maven-3/3.3.9/binaries/apache-maven-3.3.9-bin.tar.gz
    tar -xvzf apache-maven-3.3.9-bin.tar.gz
    export PATH=$PATH:$SOURCE_ROOT/apache-maven-3.3.9/bin/
```

### Step 2: Download source code

```shell 
 cd $SOURCE_ROOT
 git clone https://github.com/netty/netty-tcnative.git
 cd netty-tcnative
 git checkout netty-tcnative-parent-2.0.25.Final
```  

### Step 3: Build netty-tcnative

##### 3.1) Build netty-tcnative:
```shell
   cd $SOURCE_ROOT/netty-tcnative
   mvn install
```  

_**Note:** While building, if build fails with an error related to Cmake (`CMake Error at CMakeLists.txt` or `Unknown processor` or `CMAKE MAKE PROGRAM is not set` ) or with error like `Unknown target CPU` , apply below patches and rebuild ._
* Patch 1: Create a file `cmakelist.diff` with following contents: 

```diff
--- boringssl-static/target/boringssl-chromium-stable/CMakeLists.txt.old        2019-07-15 09:40:37.358680204 +0000
+++ boringssl-static/target/boringssl-chromium-stable/CMakeLists.txt    2019-07-15 09:40:54.849260137 +0000
@@ -463,6 +463,8 @@
 # Apple A12 Bionic chipset which is added in iPhone XS/XS Max/XR uses arm64e architecture.
 elseif(${CMAKE_SYSTEM_PROCESSOR} STREQUAL "arm64e")
   set(ARCH "aarch64")
+elseif (${CMAKE_SYSTEM_PROCESSOR} STREQUAL "s390x")
+  set(ARCH "s390x")
 elseif(${CMAKE_SYSTEM_PROCESSOR} MATCHES "^arm*")
   set(ARCH "arm")
 elseif(${CMAKE_SYSTEM_PROCESSOR} STREQUAL "mips")
```  

Apply patch using command mentioned below:
```shell
patch $SOURCE_ROOT/netty-tcnative/boringssl-static/target/boringssl-chromium-stable/CMakeLists.txt < cmakelist.diff
```  

* Patch 2: Create a file `base.diff` with following contents:

```diff               
--- boringssl-static/target/boringssl-chromium-stable/include/openssl/base.h.old        2019-07-15 09:39:23.056240566 +0000
+++ boringssl-static/target/boringssl-chromium-stable/include/openssl/base.h    2019-07-15 09:39:40.816820494 +0000
@@ -114,6 +114,8 @@
 #define OPENSSL_32_BIT
 #elif defined(__myriad2__)
 #define OPENSSL_32_BIT
+#elif defined(__s390x__)
+#define OPENSSL_64_BIT
 #else
 // Note BoringSSL only supports standard 32-bit and 64-bit two's-complement,
 // little-endian architectures. Functions will not produce the correct answer
```

Apply patch using command mentioned below:
```shell
patch $SOURCE_ROOT/netty-tcnative/boringssl-static/target/boringssl-chromium-stable/include/openssl/base.h < base.diff
``` 

* Rebuild :
	```shell
	mvn install 
	```

##### 3.2) Build will fail with error `C compiler cannot create executables`, run following commands and continue to build:
```shell
   cd $SOURCE_ROOT/netty-tcnative/boringssl-static/target/native-build
   ./configure
   make
   cd $SOURCE_ROOT/netty-tcnative
   ln boringssl-static/target/native-build/.libs/libnetty_tcnative-@VERSION@.so $SOURCE_ROOT/netty-tcnative/boringssl-static/target/native-build/target/lib/libnetty_tcnative.so

   sudo env "PATH=$PATH" "JAVA_HOME=$JAVA_HOME" mvn install 
```

### Step 4: Set LD_LIBRARY_PATH
```shell
  export LD_LIBRARY_PATH=$SOURCE_ROOT/netty-tcnative/openssl-dynamic/target/native-build/.libs/:$LD_LIBRARY_PATH
```  

		   
### References:
http://netty.io/wiki/forked-tomcat-native.html  
https://github.com/netty/netty-tcnative  
