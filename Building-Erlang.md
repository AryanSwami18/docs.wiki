# Building Erlang

Below versions of Erlang are available in respective distributions at the time of creation of these build instructions:

*   RHEL(8.2, 8.4, 8.5) have `22.0.7`
*   Ubuntu 18.04 has `20.2.2`
*   Ubuntu 20.04 has `22.2.7`
*   Ubuntu 21.10 has `23.2.6`
*   Ubuntu 22.04 has `24.2.1`
*   SLES 15 SP3 has  `22.3-1.26`

The instructions provided below specify the steps to build [Erlang](https://www.erlang.org/) version 24.3.3 on Linux on IBM Z for following distributions:
*   RHEL (7.8, 7.9, 8.2, 8.4, 8.5)
*   SLES (12 SP5, 15 SP3)
*   Ubuntu (18.04, 20.04, 21.10, 22.04)

_**General Notes:**_
*   _When following the steps below please use a standard permission user unless otherwise specified._
*   _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Build and Install Erlang

#### 1.1) Build using script

If you want to build erlang using manual steps, go to STEP 1.2.

Use the following commands to build erlang using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Erlang). Please make sure you have wget installed.

```
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Erlang/24.3.3/build_erlang.sh

# Build erlang
bash build_erlang.sh   #[Provide -t option for executing build with tests and -j to specify java to be used from { IBM_Semeru_8, IBM_Semeru_11, Eclipse_Adoptium_Temurin_11, OpenJDK11 }]
```

If the build completes successfully, go to STEP 1.4. In case of error, check `logs` for more details or go to STEP 1.2 to follow manual build steps.

#### 1.2) Install the build dependencies
```
export SOURCE_ROOT=/<source_root>/
```

*   RHEL (7.8, 7.9, 8.2, 8.4, 8.5)

    *   With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9)
        ```
        sudo yum install -y autoconf flex gawk gcc gcc-c++ gzip libxml2-devel libxslt ncurses-devel openssl-devel make tar unixODBC-devel wget
        ```
        * Download and install IBM Semeru Runtime (Java 8 or 11) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).
	
    *   With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)
        ```
        sudo yum install -y autoconf flex gawk gcc gcc-c++ gzip libxml2-devel libxslt ncurses-devel openssl-devel make tar unixODBC-devel wget
        ```
        * Download and install Eclipse Adoptium Temurin Runtime (Java 11) from [here](https://adoptium.net/releases.html?variant=openjdk11&jvmVariant=hotspot).
	
    *   With OpenJDK11
        ```
        sudo yum install -y autoconf flex gawk gcc gcc-c++ gzip libxml2-devel libxslt ncurses-devel openssl-devel make tar unixODBC-devel wget java-11-openjdk-devel
        ```
  
*   SLES 12 SP5
    
    *   With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9)
        ```
        sudo zypper install -y autoconf flex gawk gcc gcc-c++ gzip libopenssl-devel libxml2-devel libxslt-tools ncurses-devel make tar unixODBC-devel wget xmlgraphics-fop
        ```
        * Download and install IBM Semeru Runtime (Java 8 or 11) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).
	
    *   With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)
        ```
        sudo zypper install -y autoconf flex gawk gcc gcc-c++ gzip libopenssl-devel libxml2-devel libxslt-tools ncurses-devel make tar unixODBC-devel wget xmlgraphics-fop
        ```
        * Download and install Eclipse Adoptium Temurin Runtime (Java 11) from [here](https://adoptium.net/releases.html?variant=openjdk11&jvmVariant=hotspot).
	
    *   With OpenJDK11
        ```bash
        sudo zypper install -y autoconf flex gawk gcc gcc-c++ gzip libopenssl-devel libxml2-devel libxslt-tools ncurses-devel make tar unixODBC-devel wget xmlgraphics-fop java-11-openjdk-devel
        ```
	  
*   SLES 15 SP3
    
    *   With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9)
        ```
        sudo zypper install -y wget tar make perl gcc gcc-c++ libopenssl-devel libssh-devel ncurses-devel unixODBC unixODBC-devel autoconf flex gawk libopenssl-1_1-devel libxml2-devel gzip libxslt-tools
        ```
        * Download and install IBM Semeru Runtime (Java 8 or 11) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).
	
    *   With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)
        ```
        sudo zypper install -y wget tar make perl gcc gcc-c++ libopenssl-devel libssh-devel ncurses-devel unixODBC unixODBC-devel autoconf flex gawk libopenssl-1_1-devel libxml2-devel gzip libxslt-tools
        ```
        * Download and install Eclipse Adoptium Temurin Runtime (Java 11) from [here](https://adoptium.net/releases.html?variant=openjdk11&jvmVariant=hotspot).
	
    *   With OpenJDK11
        ```bash
        sudo zypper install -y wget tar make perl gcc gcc-c++ libopenssl-devel libssh-devel ncurses-devel unixODBC unixODBC-devel autoconf flex gawk libopenssl-1_1-devel libxml2-devel gzip libxslt-tools java-11-openjdk-devel
        ```

*   Ubuntu (18.04, 20.04, 21.10, 22.04)
    
    *   With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9)
        ```
        sudo apt-get update
        sudo apt-get install -y  autoconf fop flex gawk gcc g++ gzip libncurses-dev libssl-dev libxml2-utils make tar unixodbc-dev wget xsltproc
        ```
        * Download and install IBM Semeru Runtime (Java 8 or 11) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).
	
    *   With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)
        ```
        sudo apt-get update
        sudo apt-get install -y  autoconf fop flex gawk gcc g++ gzip libncurses-dev libssl-dev libxml2-utils make tar unixodbc-dev wget xsltproc
        ```
        * Download and install Eclipse Adoptium Temurin Runtime (Java 11) from [here](https://adoptium.net/releases.html?variant=openjdk11&jvmVariant=hotspot).
	
    *   With OpenJDK11
        ```bash
        sudo apt-get update
        sudo apt-get install -y  autoconf fop flex gawk gcc g++ gzip libncurses-dev libssl-dev libxml2-utils make tar unixodbc-dev wget xsltproc openjdk-11-jdk
        ```

#### 1.3) Download, configure and install Erlang
 
```
cd $SOURCE_ROOT
wget https://github.com/erlang/otp/releases/download/OTP-24.3.3/otp_src_24.3.3.tar.gz
tar -xzf otp_src_24.3.3.tar.gz
cd otp_src_24.3.3
./configure --prefix=/usr
make
sudo make install
```

#### 1.4) To verify the build, start the Erlang shell

```
erl --version
```
You should see a shell shown below:
```
Erlang/OTP 24 [erts-12.3.1] [source] [64-bit] [smp:8:8] [ds:8:8:10] [async-threads:1]

Eshell V12.3.1  (abort with ^G)
1>
```
_**Note:**_ To exit from the shell type \<CTRL\>-G, and then once User switch command is displayed, type q to exit.

## Step 2: Testing
#### 2.1) Run the smoke tests

```
cd $SOURCE_ROOT/otp_src_24.3.3
export ERL_TOP=`pwd`
make release_tests
cd release/tests/test_server
$ERL_TOP/bin/erl -s ts install -s ts smoke_test batch -s init stop
```
 
## References:
- [https://github.com/erlang/otp/wiki/Running-tests](https://github.com/erlang/otp/wiki/Running-tests)
- [http://erlang.org/doc/installation_guide/INSTALL.html](http://erlang.org/doc/installation_guide/INSTALL.html)
