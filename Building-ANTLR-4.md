# Building ANTLR v4
Below versions of ANTLR (ANother Tool for Language Recognition) v4 are available in respective distributions at the time of creation of these build instructions:
* Ubuntu 16.04 has `4.5.1`
* Ubuntu 17.04 have `4.5.3`

The instructions provided below specify the steps to build ANTLR v4 version 4.7 on Linux on IBM Z for the following distributions:
* RHEL (6.9, 7.1, 7.2, 7.3, 7.4)
* SLES (11 SP4, 12, 12 SP1, 12 SP2, 12 SP3)
* Ubuntu (16.04, 17.04, 17.10)

_**General Notes:**_
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

## Step 1: Obtain dependencies 
#### 1.1) Install the dependencies

* RHEL 6.9
  ```bash
  sudo yum install tar python wget git java-1.8.0-ibm-devel ant
  ```

* RHEL (7.1, 7.2, 7.3, 7.4)
  * With IBM-SDK
    ```bash
    sudo yum install tar python wget git java-1.8.0-ibm-devel ant
    ```

  * With OpenJDK
    ```bash
	sudo yum install tar python wget git java-1.8.0-openjdk-devel ant
	```

* SLES 11 SP4
  ```bash
  sudo zypper install tar python wget git java-1_7_1-ibm-devel ant wget-openssl1
  ```

* SLES 12
  * With IBM-SDK
    ```bash
	sudo zypper install tar python wget git java-1_7_1-ibm-devel ant
	```

  * With OpenJDK
    ```bash
	sudo zypper install tar python wget git java-1_7_0-openjdk-devel ant
	```

* SLES (12 SP1, 12 SP2, 12 SP3)
  * With IBM-SDK
    ```bash
    sudo zypper install tar python wget git java-1_8_0-ibm-devel ant
    ```

  * With OpenJDK
    ```bash
    sudo zypper install tar python wget git java-1_8_0-openjdk-devel ant
    ```

* Ubuntu (16.04, 17.04, 17.10)
  * With IBM-SDK
    ```bash
    sudo apt-get update
    sudo apt-get install tar python python3 nodejs golang maven wget git ant patch
    ```

    To install IBM Java 8, download IBM Java 8 SDK binary from [IBM Java 8](https://developer.ibm.com/javasdk/downloads/sdk8/) and follow the instructions as per given in the link.

  * With OpenJDK
    ```bash
    sudo apt-get update
    sudo apt-get install tar python python3 nodejs golang maven wget git ant patch openjdk-8-jdk
    ```

  Create a symbolic link to `nodejs`
  ```bash
  sudo ln -s `which nodejs` /usr/local/bin/node
  ```

#### 1.2) Build Mono 4.8.0
* Install dependencies
  * RHEL 6.9
    ```bash
    sudo yum install autoconf automake libtool which gcc-c++ make ncurses patch xz
    ```
  * RHEL (7.1, 7.2, 7.3, 7.4)
    ```bash
    sudo yum install autoconf automake libtool which gcc-c++ make ncurses patch
	```

  * SLES 11 SP4
    ```bash
    sudo zypper install autoconf automake libtool gcc48-c++ make libncurses5 patch timezone zlib-devel awk xz
	```

    Create symbolic links to gcc and cpp 4.8
	```bash
    sudo ln -sf /usr/bin/gcc-4.8 /usr/bin/gcc
    sudo ln -sf /usr/bin/gcc-4.8 /usr/bin/cc
    sudo ln -sf /usr/bin/g++-4.8 /usr/bin/c++
    sudo ln -sf /usr/bin/g++-4.8 /usr/bin/g++
    sudo ln -sf /usr/bin/cpp-4.8 /usr/bin/cpp
    ```

  * SLES (12, 12 SP1, 12 SP2, 12 SP3)
    ```bash
    sudo zypper install autoconf automake libtool which gcc-c++ make ncurses patch timezone
	```
	
  * Ubuntu (16.04, 17.04, 17.10)
    ```bash
    sudo apt-get install autoconf automake libtool make libncurses-dev tzdata
    ```
    _**Note:** There is issue with the available GCC version on Ubuntu, to build clean mono you need to build GCC 6.3.0 from source._
  
    Following are the instructions to build GCC from source
	
	* Install dependencies
	  ```bash
      sudo apt-get install make flex gcc g++ binutils-dev bzip2 libc6-dev-s390 gcc-multilib g++-multilib libc6-dev libgmp3-dev libmpfr-dev libmpc-dev libz-dev
      ```
	* Download and configure source
	  ```bash
      git clone https://github.com/gcc-mirror/gcc
      cd gcc
      git checkout gcc-6_3_0-release
      mkdir -p ../gccbuild
      cd ../gccbuild
      echo $LIBRARY_PATH
      ../gcc/configure \
      --prefix="/opt/gcc" \
      --enable-shared --with-system-zlib --enable-threads=posix \
      --enable-__cxa_atexit --enable-checking --enable-gnu-indirect-function \
      --enable-languages="c,c++" --disable-bootstrap
      ```
    * Build and install GCC 6.3.0
      ```bash
      make all
      sudo make install
      export PATH=/opt/gcc/bin:$PATH
      export LD_LIBRARY_PATH='/opt/gcc/$LIB'
	  ```

* Download source and build Mono 4.8.0
  ```bash
  cd /<source_root>/
  git clone git://github.com/mono/mono
  cd mono
  git checkout mono-4.8.0.524
  ./autogen.sh --disable-nls
  make get-monolite-latest
  make 
  sudo make install
  ```

#### 1.4) Install Maven 3.3.9 (RHEL and SLES only)
```bash
cd /<source_root>/
wget https://archive.apache.org/dist/maven/maven-3/3.3.9/binaries/apache-maven-3.3.9-bin.tar.gz
tar -xvzf apache-maven-3.3.9-bin.tar.gz
export PATH=/<source_root>/apache-maven-3.3.9/bin::$PATH
```

#### 1.5) Install Node.js (RHEL and SLES only)

Download the latest version of Node.js for **Linux on System z** from their [official website](https://nodejs.org/en/download/) and install to your system. Alternatively you can install [IBM SDK for Node.js](https://developer.ibm.com/node/sdk/).

Node.js requires GCC 4.8 or later on RHEL 6.9. RHEL 6.9 ships older version of GCC, so it is necessary to build and install a newer GCC. Refer the "Building and Installing GCC" part of the [GCCGO](https://github.com/linux-on-ibm-z/docs/wiki/Building-gccgo) recipe and then install Node.js.

#### 1.6) Build Python 2.7 and 3.5 (RHEL and SLES only)

Python 2.7 and 3.5 are required. Necessary instructions to build Python 2.7.x and 3.6.x can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Python). To intall Python 3.5.3 follow Python 3.6.x recipe and replace the version to `3.5.3`.

#### 1.7) Install Go (RHEL and SLES only)

Instructions to install Go can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go).

## Step 2: Build and install ANTLR v4
#### 2.1) Set environment variable
```bash
export JAVA_HOME=<path_to_java>
```

#### 2.2) Download ANTLR4 source code
```bash
git clone git://github.com/antlr/antlr4.git
cd antlr4
git checkout 4.7
export MAVEN_OPTS="-Xmx1G"
```

#### 2.3) Make the following changes to the source
```diff
--- a/runtime/CSharp/runtime/CSharp/Antlr4.Runtime/Atn/ATNDeserializer.cs
+++ b/runtime/CSharp/runtime/CSharp/Antlr4.Runtime/Atn/ATNDeserializer.cs
@@ -1092,6 +1092,7 @@ nextTransition_continue: ;
         protected internal Guid ReadUUID()
         {
                        byte[] d = BitConverter.GetBytes (ReadLong ());
+                       if(BitConverter.IsLittleEndian)
                            Array.Reverse(d);
                        short c = (short)ReadInt();
                        short b = (short)ReadInt();
```

#### 2.4) Build and test ANTLR4
```bash
mvn install
```

_**Note:** Some tests may fail due to timeout, (e.g. `org.antlr.v4.test.tool.TestPerformance`) in-case increase the timeout in the respective test class and re-run the build._

### References:
http://www.antlr.org