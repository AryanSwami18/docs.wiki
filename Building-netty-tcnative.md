
# Building netty-tcnative

Below versions of netty-tcnative are available in respective distributions at the time of creation of these build instructions:
*    SLES 15 SP5 has `2.0.62`

The instructions provided below specify the steps to build [netty-tcnative](https://netty.io/wiki/forked-tomcat-native.html) v2.0.65 on Linux on IBM Z for following distributions:

*    RHEL (7.8, 7.9, 8.6, 8.8, 8.9, 9.0, 9.2, 9.3)
*    SLES (12 SP5, 15 SP5)
*    Ubuntu (20.04, 22.04, 23.10)

_**General Notes:**_
* _When following the steps below please use a standard permission user unless otherwise specified_

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it_

### Step 1: Build using script

If you want to build netty-tcnative using manual steps, go to STEP 2.

Use the following commands to build netty-tcnative using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/netty-tcnative). Please make sure you have wget installed.

```
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/netty-tcnative/2.0.65/build_netty.sh

# Build netty-tcnative
bash build_netty.sh [Provide -h to see a list of supported Java JDK variant]
```

If the build completes successfully, go to STEP 5. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

### Step 2: Install dependencies
```shell
export SOURCE_ROOT=/<source_root>/
```

* RHEL (7.8, 7.9)
    ```shell
    sudo subscription-manager repos --enable=rhel-7-server-for-system-z-rhscl-rpms
    sudo yum install -y perl devtoolset-7-gcc-c++ devtoolset-7-gcc openssl-devel apr-devel autoconf automake libtool make tar git wget curl golang xz-devel gzip libcryptui-devel python3-devel patch perl-IPC-Cmd libaio-devel
    ```

* RHEL (8.6, 8.8, 8.9, 9.0, 9.2, 9.3)
    ```shell
    sudo yum install -y ninja-build cmake perl gcc gcc-c++ libarchive openssl-devel apr-devel autoconf automake libtool make tar git wget maven golang curl libstdc++-static.s390x xz-devel gzip libcryptui-devel python3-devel patch
    ```

* SLES 12 SP5
    ```shell
    sudo zypper install -y perl libopenssl-devel libapr1-devel autoconf automake libtool make tar git wget curl gcc7 gcc7-c++ gmake xz-devel gzip python3-devel patch
    sudo ln -sf /usr/bin/gcc-7 /usr/bin/gcc
    sudo ln -sf /usr/bin/g++-7 /usr/bin/g++
    sudo ln -sf /usr/bin/gcc /usr/bin/cc
    ```
    
* SLES 15 SP5
    ```shell
    sudo zypper install -y awk ninja cmake perl libopenssl-devel apr-devel autoconf automake libtool make tar git wget gcc gcc-c++ gzip python3-devel patch
    ```
    
* Ubuntu (20.04, 22.04, 23.10)
    ```shell
    sudo apt-get update
    sudo apt-get install -y ninja-build cmake perl golang libssl-dev libapr1-dev autoconf automake libtool make tar git wget maven curl libtool-bin xz-utils gzip python3
    ```

##### 2.1) Install Java

* With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9). 
    * Download and install IBM Semeru Runtime (Java 8, 11 or 17) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).
		
* With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)
	* Download and install Eclipse Adoptium Temurin Runtime (Java 11 or 17) from [here](https://adoptium.net/releases.html?variant=openjdk11&jvmVariant=hotspot).

* With OpenJDK 17
  * RHEL (8.6, 8.8, 8.9, 9.0, 9.2, 9.3)
    ```bash
    sudo yum install -y java-17-openjdk-devel
    ```
    
  * SLES 15 SP5
    ```bash
    sudo zypper install -y java-17-openjdk  java-17-openjdk-devel
    ```
    
  * Ubuntu (20.04, 22.04, 23.10)
    ```bash
    sudo apt-get install -y openjdk-17-jdk
    ```

* With OpenJDK 11
  * RHEL (7.8, 7.9, 8.6, 8.8, 8.9, 9.0, 9.2, 9.3)
    ```bash
    sudo yum install -y java-11-openjdk-devel
    ```
  * SLES (12 SP5, 15 SP5)
    ```bash
    sudo zypper install -y java-11-openjdk java-11-openjdk-devel
    ```
  * Ubuntu (20.04, 22.04, 23.10)
    ```bash
    sudo apt-get install -y openjdk-11-jdk
    ```
    
 * With OpenJDK 8
  * RHEL (7.8, 7.9, 8.6, 8.8, 8.9, 9.0, 9.2, 9.3)
    ```bash
    sudo yum install -y java-1.8.0-openjdk-devel.s390x
    ```
  * SLES (12 SP5, 15 SP5)
    ```bash
    sudo zypper install -y java-1_8_0-openjdk-devel
    
    ```
  * Ubuntu (20.04, 22.04, 23.10)
    ```bash
    sudo apt-get install -y openjdk-8-jre openjdk-8-jdk

    ```

##### 2.2) Set JAVA_HOME

```shell
 export JAVA_HOME=/<path to java>/
 export PATH=$JAVA_HOME/bin:$PATH
```

##### 2.3) Enable Software Collections: (Only for RHEL 7.x)

netty requires GCC 7. It is available on RHEL 7.x via the 'Software Collections' packaging system. You can find out more about Software Collections here: https://www.softwarecollections.org/en/.

Following command will enable GCC 7. The changes are not persistent and these commands will need to be re-run every time a new terminal session is started.

```
scl enable devtoolset-7 bash
```

##### 2.4) Install `ninja` (Only for SLES 12-SP5 and RHEL 7.x)

```shell
 cd $SOURCE_ROOT
 git clone https://github.com/ninja-build/ninja
 cd ninja
 git checkout v1.8.2
 ./configure.py --bootstrap
 export PATH=$SOURCE_ROOT/ninja:$PATH
```

##### 2.5) Install `maven` (Only for SLES and RHEL 7.x)
```shell
 cd $SOURCE_ROOT
 wget https://archive.apache.org/dist/maven/maven-3/3.9.3/binaries/apache-maven-3.9.3-bin.tar.gz
 tar -xvzf apache-maven-3.9.3-bin.tar.gz
 export PATH=$PATH:$SOURCE_ROOT/apache-maven-3.9.3/bin/
```

##### 2.6) Install Go (Only for SLES)
```shell
 cd $SOURCE_ROOT
 wget https://storage.googleapis.com/golang/go1.18.linux-s390x.tar.gz
 sudo tar -C /usr/local -xzf go1.18.linux-s390x.tar.gz
 export PATH=/usr/local/go/bin:$PATH
 export GOROOT=/usr/local/go
 export GOPATH=/usr/local/go/bin
```

##### 2.7) Install CMake 3.7.2 (Only for RHEL 7.x and SLES 12 SP5)
```shell
 cd $SOURCE_ROOT
 wget https://cmake.org/files/v3.7/cmake-3.7.2.tar.gz
 tar xzf cmake-3.7.2.tar.gz
 cd cmake-3.7.2
```
 * For distro SLES 12-SP5
```shell
    ./bootstrap --prefix=/usr
    gmake && sudo gmake install
```
 * For distro RHEL 7.x
```shell
    ./configure --prefix=/usr/local
    make && sudo make install
```

### Step 3: Download source code
```shell
 cd $SOURCE_ROOT
 git clone https://github.com/netty/netty-tcnative.git
 cd netty-tcnative
 git checkout netty-tcnative-parent-2.0.65.Final
```

### Step 4: Build netty-tcnative
```shell
 cd $SOURCE_ROOT/netty-tcnative
 #Replace boringssl source code link to the one supported on s390x.
 sed -i '87,87 s/chromium-stable/patch-s390x-Jan2021/g' pom.xml
 sed -i '91,91 s/1b7fdbd9101dedc3e0aa3fcf4ff74eacddb34ecc/d83fd4af80af244ac623b99d8152c2e53287b9ad/g' pom.xml
 sed -i '54,54 s/boringssl.googlesource.com/github.com\/linux-on-ibm-z/g' boringssl-static/pom.xml
 sed -i '55,55 s/chromium-stable/patch-s390x-Jan2021/g' boringssl-static/pom.xml
```
 
 * Add GCC patch (Only for Ubuntu 22.x, 23.x and RHEL 9.x)
 ```shell
 curl -o gcc_patch.diff https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/BoringSSL/Jan2021/patch/gcc_patch.diff 
 cp gcc_patch.diff /tmp/gcc_patch.diff

 sed -i "456i <exec executable=\"git\" failonerror=\"true\" dir=\"\${boringsslSourceDir}\" resolveexecutable=\"true\">"  boringssl-static/pom.xml
 sed -i "457i      <arg value=\"apply\" /> "  boringssl-static/pom.xml
 sed -i "458i   <arg value=\"/tmp/gcc_patch.diff\" />"  boringssl-static/pom.xml
 sed -i "459i   </exec>"  boringssl-static/pom.xml
```

 * Build netty-tcnative
 ```shell
 ./mvnw clean install
```


### Step 5: Set LD_LIBRARY_PATH
```shell
export LD_LIBRARY_PATH=$SOURCE_ROOT/netty-tcnative/openssl-dynamic/target/native-build/.libs/:$LD_LIBRARY_PATH
```


### References:
- http://netty.io/wiki/forked-tomcat-native.html
- https://github.com/netty/netty-tcnative
