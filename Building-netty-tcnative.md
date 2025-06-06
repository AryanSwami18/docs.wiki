
# Building netty-tcnative

Below versions of netty-tcnative are available in respective distributions at the time of creation of these build instructions:
*    SLES 15 SP6 has `2.0.70`

The instructions provided below specify the steps to build [netty-tcnative](https://netty.io/wiki/forked-tomcat-native.html) v2.0.71 on Linux on IBM Z for following distributions:

*    RHEL (8.10, 9.4, 9.5)
*    SLES 15 SP6
*    Ubuntu (22.04, 24.04, 24.10, 25.04)

_**General Notes:**_
* _When following the steps below please use a standard permission user unless otherwise specified_

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it_

#### 1. Build using script

If you want to build netty-tcnative using manual steps, go to STEP 2.

Use the following commands to build netty-tcnative using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/netty-tcnative). Please make sure you have wget installed.

```
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/netty-tcnative/2.0.71/build_netty.sh

# Build netty-tcnative
bash build_netty.sh [Provide -h to see a list of supported Java JDK variant]
```

If the build completes successfully, go to STEP 6. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

#### 2. Install dependencies
```shell
export SOURCE_ROOT=/<source_root>/
```

* RHEL (8.10, 9.4, 9.5)
    ```shell
    sudo yum install -y ninja-build cmake perl gcc gcc-c++ libarchive openssl-devel apr-devel autoconf automake libtool make tar git wget golang curl libstdc++-static.s390x xz-devel gzip libcryptui-devel python3-devel patch
    ```

* SLES 15 SP6
    ```shell
    sudo zypper install -y gawk ninja cmake perl libopenssl-devel apr-devel autoconf automake libtool make tar git wget gcc gcc-c++ gzip maven go curl xz python3
    ```
    
* Ubuntu (22.04, 24.04, 24.10, 25.04)
    ```shell
    sudo apt-get update
    sudo apt-get install -y ninja-build cmake perl golang libssl-dev libapr1-dev autoconf automake libtool make tar git wget curl libtool-bin xz-utils gzip python3
    ```
#### 2.1 Build `libffi` library (For AdoptOpenJDK8 hostpot on Ubuntu, Sles and Rhel 9.x)

```shell
cd $SOURCE_ROOT/
wget ftp://sourceware.org/pub/libffi/libffi-3.2.1.tar.gz
tar xvfz libffi-3.2.1.tar.gz
cd libffi-3.2.1
./configure --prefix=/usr/local
make
sudo make install
sudo ldconfig
sudo ldconfig /usr/local/lib64
``` 
#### 2.2 Install Java

* With IBM Semeru Runtime
    * Download and install IBM Semeru Runtime (Java 8, 11 or 17) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads) (only for Ubuntu 22.04, 24.04, 24.10, Rhel and Sles).
		
* With Eclipse Adoptium Temurin Runtime
	* Download and install Eclipse Adoptium Temurin Runtime (Java 11 or 17) from [here](https://adoptium.net/temurin/releases/).
   
* Download and install AdoptOpenJDK Hotspot (Java 8) from [here](https://github.com/AdoptOpenJDK/openjdk8-binaries/releases/download/jdk8u282-b08/OpenJDK8U-jdk_s390x_linux_hotspot_8u282b08.tar.gz
) .
  
* With OpenJDK 17
  * RHEL (8.10, 9.4, 9.5)
    ```bash
    sudo yum install -y java-17-openjdk java-17-openjdk-devel
    ```

  * SLES 15 SP6
    ```bash
    sudo zypper install -y java-17-openjdk-devel
    ```

  * Ubuntu (22.04, 24.04, 24.10, 25.04)
    ```bash
    sudo apt-get install -y openjdk-17-jdk
    ```

* With OpenJDK 11
  * RHEL (8.10, 9.4, 9.5)
    ```bash
    sudo yum install -y java-11-openjdk-devel
    ```

  * SLES 15 SP6
    ```bash
    sudo zypper install -y java-11-openjdk-devel
    ```
 
  * Ubuntu (22.04, 24.04, 24.10, 25.04)
    ```bash
    sudo apt-get install -y openjdk-11-jdk
    ```
    
* With OpenJDK 8
  * RHEL (8.10, 9.4, 9.5)
    ```bash
    sudo yum install -y java-1.8.0-openjdk-devel.s390x
    ```
  * SLES 15 SP6
    ```bash
    sudo zypper install -y java-1_8_0-openjdk-devel
    ```
  * Ubuntu (22.04, 24.04, 24.10, 25.04)
    ```bash
    sudo apt-get install -y openjdk-8-jre openjdk-8-jdk

    ```
#### 3. Set JAVA_HOME

```shell
 export JAVA_HOME=/<path to java>/
 export PATH=$JAVA_HOME/bin:$PATH
```

_**Note:** At the time of creation of these build instructions, netty-tcnative was verified with Eclipse Adoptium Temurin Runtime (Java 11 build 11.0.24_8, Java 17 build 17.0.12_7), OpenJDK Runtime Environment (AdoptOpenJDK Java 8)(build 1.8.0_8u282b08), OpenJDK 8, 17 and 21._

#### 4. Download source code
```shell
 cd $SOURCE_ROOT
 git clone -b netty-tcnative-parent-2.0.71.Final https://github.com/netty/netty-tcnative.git
 cd netty-tcnative
```

#### 5. Build netty-tcnative
```shell
 cd $SOURCE_ROOT/netty-tcnative
 #Replace boringssl source code link to the one supported on s390x.
 sed -i '88,88 s/master/patch-s390x-Jan2021/g' pom.xml
 sed -i '92,92 s/b8c97f5b4bc5d4758612a0430e5c2792d0f9ca7f/d83fd4af80af244ac623b99d8152c2e53287b9ad/g' pom.xml
 sed -i '87,87 s/boringssl.googlesource.com/github.com\/linux-on-ibm-z/g' boringssl-static/pom.xml
 sed -i '88,88 s/chromium-stable/patch-s390x-Jan2021/g' boringssl-static/pom.xml

 sed -i '91,91 s/{boringsslHome}/{boringsslHome}\/ssl;${boringsslHome}\/crypto/g' boringssl-static/pom.xml
 sed -i '95,95 s/{boringsslHome}/{boringsslHome}\/ssl -L${boringsslHome}\/crypto/g' boringssl-static/pom.xml
 sed -i '124,124 s/{boringsslBuildDir}/{boringsslBuildDir}\/ssl;${boringsslBuildDir}\/crypto;${boringsslBuildDir}\/decrepit/g' boringssl-static/pom.xml
 sed -i '125,125 s/ssl.lib;crypto.lib/ssl.lib;crypto.lib;decrepit.lib/g' boringssl-static/pom.xml
 sed -i '379,379 s/{boringsslBuildDir}/{boringsslBuildDir}\/ssl -L${boringsslBuildDir}\/crypto -L${boringsslBuildDir}\/decrepit -ldecrepit/g' boringssl-static/pom.xml
 sed -i '582,582 s/{boringsslHome}/{boringsslHome}\/ssl -L${boringsslHome}\/crypto/g' boringssl-static/pom.xml
 sed -i '705,705 s/{boringsslHome}/{boringsslHome}\/ssl;${boringsslHome}\/crypto/g' boringssl-static/pom.xml
 sed -i '1017,1017 s/{boringsslHome}/{boringsslHome}\/ssl -L${boringsslHome}\/crypto/g' boringssl-static/pom.xml
 sed -i '1475,1475 s/{boringsslHome}/{boringsslHome}\/ssl -L${boringsslHome}\/crypto/g' boringssl-static/pom.xml
```
 
 * Add GCC patch (Only for Sles, Ubuntu 22.x, 24.x, 25.x and RHEL 9.x)
 ```shell
 curl -o gcc_patch.diff https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/BoringSSL/Jan2021/patch/gcc_patch.diff 
 cp gcc_patch.diff /tmp/gcc_patch.diff

 sed -i "492i <exec executable=\"git\" failonerror=\"true\" dir=\"\${boringsslSourceDir}\" resolveexecutable=\"true\">"  boringssl-static/pom.xml
 sed -i "493i      <arg value=\"apply\" /> "  boringssl-static/pom.xml
 sed -i "494i   <arg value=\"/tmp/gcc_patch.diff\" />"  boringssl-static/pom.xml
 sed -i "495i   </exec>"  boringssl-static/pom.xml
```

 * Build netty-tcnative
 ```shell
 ./mvnw clean install
```


#### 6. Set LD_LIBRARY_PATH
```shell
export LD_LIBRARY_PATH=$SOURCE_ROOT/netty-tcnative/openssl-dynamic/target/native-build/.libs/:$LD_LIBRARY_PATH
```


#### References:
- http://netty.io/wiki/forked-tomcat-native.html
- https://github.com/netty/netty-tcnative
