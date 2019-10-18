
# Building netty-tcnative

The instructions provided below specify the steps to build netty-tcnative v2.0.25.Final on Linux on IBM Z for following distributions:

*    RHEL (7.5, 7.6, 8.0)
*    SLES (12 SP4, 15)
*    Ubuntu (16.04, 18.04, 19.04)

_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified_

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it_

#### Step 1: Build using script

If you want to build netty-tcnative using manual steps, go to STEP 2.

Use the following commands to build netty-tcnative using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/netty-tcnative). Please make sure you have wget installed.

```
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/netty-tcnative/2.0.25/build_netty.sh

# Build netty-tcnative
bash build_netty.sh    
```

If the build completes successfully, go to STEP 5. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

### Step 2: Install dependencies
```shell
export SOURCE_ROOT=/<source_root>/
```

* RHEL (7.5, 7.6)
    ```shell
    sudo yum install -y perl gcc gcc-c++ openssl-devel apr-devel autoconf automake libtool make tar git java-1.8.0-openjdk-devel wget bzip2 zlib zlib-devel golang patch
    ```

* RHEL (8.0)
    ```shell
    sudo yum install -y cmake perl gcc gcc-c++ openssl-devel apr-devel autoconf automake libtool make tar git java-1.8.0-openjdk-devel wget python2 bzip2 zlib zlib-devel git xz diffutils ninja-build maven golang patch
    ```
	
* SLES (12 SP4)
    ```shell
    sudo zypper install -y cmake perl  libopenssl-devel libapr1-devel autoconf automake libtool make tar git java-1_8_0-openjdk-devel gcc-c++ wget  which patch
    ```
* SLES (15)
    ```shell
    sudo zypper install -y ninja cmake perl  libopenssl-devel autoconf automake libtool make tar git java-1_8_0-openjdk-devel wget apr-devel zlib-devel gcc gcc-c++ patch
	sudo ln -sf /usr/bin/gcc /usr/bin/s390x-linux-gnu-gcc
    ```
* Ubuntu (16.04, 18.04, 19.04)
    ```shell
    sudo apt-get update
    sudo apt-get install -y ninja-build cmake perl golang libssl-dev libapr1-dev autoconf automake libtool make tar git openjdk-8-jdk maven patch 
	```
	
##### 2.1) Set JAVA_HOME
```shell
 export JAVA_HOME=/<path to java>/
 export JAVA_HOME=/usr/lib64/jvm/jre-1.8.0-openjdk  #(Only for SLES 12-SP4)
 export PATH=$JAVA_HOME/bin:$PATH
```
	
##### 2.2) Install `ninja` (Only for SLES 12-SP4, RHEL 7.5 and RHEL 7.6)

```shell
 cd $SOURCE_ROOT
 git clone https://github.com/ninja-build/ninja
 cd ninja
 git checkout v1.8.2
 ./configure.py --bootstrap
 export PATH=$SOURCE_ROOT/ninja:$PATH
```
	
##### 2.3) Install `maven` (Only for SLES, RHEL 7.5 and RHEL 7.6)
```shell
 cd $SOURCE_ROOT
 wget http://www.eu.apache.org/dist/maven/maven-3/3.6.1/binaries/apache-maven-3.6.1-bin.tar.gz
 tar -xvzf apache-maven-3.6.1-bin.tar.gz
 export PATH=$PATH:$SOURCE_ROOT/apache-maven-3.6.1/bin/
```
	
##### 2.4) Install Go (Only for SLES)
```shell
 cd $SOURCE_ROOT
 wget https://storage.googleapis.com/golang/go1.13.1.linux-s390x.tar.gz
 tar -xzf go1.13.1.linux-s390x.tar.gz
 export PATH=$SOURCE_ROOT/go/bin:$PATH
 export GOROOT=$SOURCE_ROOT/go
 export GOPATH=$SOURCE_ROOT/go/bin
```
	
##### 2.5) Install Cmake 3.7.2 (Only for RHEL 7.5, 7.6)
```shell
 cd $SOURCE_ROOT
 wget https://cmake.org/files/v3.7/cmake-3.7.2.tar.gz
 tar xzf cmake-3.7.2.tar.gz
 cd cmake-3.7.2
 ./configure --prefix=/usr/local
 make && sudo make install
```
	
##### 2.6) Build GCC 7.4.0 (Only for RHEL 7.5, 7.6)	
```shell
 cd $SOURCE_ROOT
 mkdir gcc
 cd gcc
 wget https://ftpmirror.gnu.org/gcc/gcc-7.4.0/gcc-7.4.0.tar.xz
 tar -xf gcc-7.4.0.tar.xz
 cd gcc-7.4.0
 ./contrib/download_prerequisites
 mkdir objdir
 cd objdir
 ../configure --prefix=/opt/gcc --enable-languages=c,c++ --with-arch=zEC12 --with-long-double-128 \
    --build=s390x-linux-gnu --host=s390x-linux-gnu --target=s390x-linux-gnu                  \
    --enable-threads=posix --with-system-zlib --disable-multilib
 make -j 8
 sudo make install
 sudo ln -sf /opt/gcc/bin/gcc /usr/bin/gcc
 sudo ln -sf /opt/gcc/bin/g++ /usr/bin/g++
 sudo ln -sf /opt/gcc/bin/g++ /usr/bin/c++
 export PATH=/opt/gcc/bin:"$PATH"
 export LD_LIBRARY_PATH=/opt/gcc/lib64:"$LD_LIBRARY_PATH"
 export C_INCLUDE_PATH=/opt/gcc/lib/gcc/s390x-linux-gnu/7.4.0/include
 export CPLUS_INCLUDE_PATH=/opt/gcc/lib/gcc/s390x-linux-gnu/7.4.0/include
 sudo ln -sf /opt/gcc/lib64/libstdc++.so.6.0.24 /lib64/libstdc++.so.6
```

### Step 3: Download source code	
```shell 
 cd $SOURCE_ROOT
 git clone https://github.com/netty/netty-tcnative.git
 cd netty-tcnative
 git checkout netty-tcnative-parent-2.0.25.Final
```  

### Step 4: Build netty-tcnative

##### 4.1) Create a file `pom.diff` with following contents:

```diff
--- pom.xml.ori	2019-10-16 07:46:00.868832961 +0000
+++ pom.xml	2019-10-16 07:46:24.098832961 +0000
@@ -55,7 +55,7 @@
     <nativeJarWorkdir>${project.build.directory}/native-jar-work</nativeJarWorkdir>
     <aprVersion>1.6.5</aprVersion>
     <aprSha256>70dcf9102066a2ff2ffc47e93c289c8e54c95d8dda23b503f9e61bb0cbd2d105</aprSha256>
-    <boringsslBranch>chromium-stable</boringsslBranch>
+    <boringsslBranch>patch-s390x-Aug2019</boringsslBranch>
     <libresslVersion>2.8.3</libresslVersion>
     <!--
       See https://ftp.openbsd.org/pub/OpenBSD/LibreSSL/SHA256 for the SHA256 signature
```  

Apply patch using commands mentioned below:
```shell
patch $SOURCE_ROOT/netty-tcnative/pom.xml < pom.diff
```  

##### 4.2) Create a file `boringssl_pom.diff` with following contents:

```diff
--- boringssl-static/pom.xml.ori	2019-10-16 07:49:42.778801831 +0000
+++ boringssl-static/pom.xml	2019-10-16 07:50:11.438801831 +0000
@@ -79,7 +79,7 @@
                 <configuration>
                   <checkoutDirectory>${boringsslCheckoutDir}</checkoutDirectory>
                   <connectionType>developerConnection</connectionType>
-                  <developerConnectionUrl>scm:git:https://boringssl.googlesource.com/boringssl</developerConnectionUrl>
+                  <developerConnectionUrl>scm:git:https://github.com/linux-on-ibm-z/boringssl</developerConnectionUrl>
                   <scmVersion>${boringsslBranch}</scmVersion>
                   <scmVersionType>branch</scmVersionType>
                   <skipCheckoutIfExists>true</skipCheckoutIfExists>
```  

Apply patch using commands mentioned below:
```shell
patch $SOURCE_ROOT/netty-tcnative/boringssl-static/pom.xml < boringssl_pom.diff
```  

##### 4.3) Build netty-tcnative:
```shell
 cd $SOURCE_ROOT/netty-tcnative
 mvn install
``` 

### Step 5: Set LD_LIBRARY_PATH	
```shell
export LD_LIBRARY_PATH=$SOURCE_ROOT/netty-tcnative/openssl-dynamic/target/native-build/.libs/:$LD_LIBRARY_PATH
```  

		   
### References:
http://netty.io/wiki/forked-tomcat-native.html  
https://github.com/netty/netty-tcnative  
