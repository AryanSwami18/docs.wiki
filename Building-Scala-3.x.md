# Building Scala

Below versions of Scala are available in respective distributions  at the time of creation of these build instructions:

*   Ubuntu 20.04 has `2.11.12-4`
*   Ubuntu (22.04, 22.10, 23.04) has `2.11.12-5`
*   RHEL (8.6, 8.7, 8.8) has `2.10.6`


The instructions provided below specify the steps to build [Scala](https://www.scala-lang.org/) version 3.3.0 on Linux on IBM Z Systems for following distributions:

*   RHEL (7.8, 7.9, 8.6, 8.7, 8.8, 9.0, 9.1, 9.2)
*   SLES (12 SP5, 15 SP4) 
*   Ubuntu (20.04, 22.04, 22.10, 23.04) 

_**General Notes:**_ 	

*   _When following the steps below please use a standard permission user unless otherwise specified._
*   _A directory `/<source_root>/` will be referred to in these instructions. This is a temporary writable directory anywhere you'd like to place it._


## Step 1: Build and Install Scala

#### 1.1) Install the dependencies
```bash
export SOURCE_ROOT=/<source_root>/
```

*   RHEL (7.8, 7.9, 8.6, 8.7, 8.8, 9.0, 9.1, 9.2) 

    *   With OpenJDK

        ```shell   
        sudo yum install -y java-17-openjdk-devel wget        # for JAVA 17 (Except RHEL 7.x)
        sudo yum install -y java-11-openjdk-devel wget        # for JAVA 11
        sudo yum install -y java-1.8.0-openjdk-devel wget     # for JAVA 8
        ```     
          
    *  With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9)
    
       ```shell  
       sudo yum install -y tar wget
       ```    
       * Download and install IBM Semeru Runtime (Java 8, 11, 17) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads). 
       
    *  With AdoptOpenJDK8 hotspot
    
       ```shell  
        sudo yum install -y tar wget
        sudo yum install -y gcc make   # for RHEL 9.x
       ``` 
       * Download and install AdoptOpenJDK8 from [here](https://github.com/AdoptOpenJDK/openjdk8-binaries/releases/download/jdk8u282-b08/OpenJDK8U-jdk_s390x_linux_hotspot_8u282b08.tar.gz)
         
    *  With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)

       ```shell  
       sudo yum install -y tar wget
       ```
       * Download and install Eclipse Adoptium Temurin Runtime (Java 11, 17) from [here](https://adoptium.net/releases.html?variant=openjdk11&jvmVariant=hotspot).       
    
        
*   SLES (12 SP5, 15 SP4) 

    *  With OpenJDK

       ```shell  
       sudo zypper install -y java-17-openjdk-devel wget          # JAVA 17 (Except SLES 12 SP5)
       sudo zypper install -y java-11-openjdk-devel wget          # JAVA 11
       sudo zypper install -y java-1_8_0-openjdk-devel wget       # JAVA 8
       ```

    *  With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9)

       ```shell
       sudo zypper install -y tar wget gzip
       ```
       * Download and install IBM Semeru Runtime (Java 8, 11, 17) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).
     
    *  With AdoptOpenJDK8 hotspot
    
       ```shell  
       sudo yum install -y tar wget gcc make
       ``` 
       * Download and install AdoptOpenJDK8 from [here](https://github.com/AdoptOpenJDK/openjdk8-binaries/releases/download/jdk8u282-b08/OpenJDK8U-jdk_s390x_linux_hotspot_8u282b08.tar.gz)
     
    *  With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)

       ```shell
       sudo zypper install -y tar wget gzip
       ```
       * Download and install Eclipse Adoptium Temurin Runtime (Java 11, 17) from [here](https://adoptium.net/releases.html?variant=openjdk11&jvmVariant=hotspot).         
        
        
*   Ubuntu (20.04, 22.04, 22.10, 23.04)
 
    *  With OpenJDK

       ```shell  
       sudo apt-get update
       sudo apt-get install -y openjdk-17-jdk wget   # for JAVA 17
       sudo apt-get install -y openjdk-11-jdk wget   # for JAVA 11
       sudo apt-get install -y openjdk-8-jdk wget    # for JAVA 8
       ```  
    *  With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9)
    
       ```shell 
       sudo apt-get update
       sudo apt-get install -y wget tar gzip
       ```
       * Download and install IBM Semeru Runtime (Java 8, 11, 17) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).
        
    *  With AdoptOpenJDK8 hotspot
    
       ```shell  
       sudo yum install -y tar wget gcc make
       ``` 
       * Download and install AdoptOpenJDK8 from [here](https://github.com/AdoptOpenJDK/openjdk8-binaries/releases/download/jdk8u282-b08/OpenJDK8U-jdk_s390x_linux_hotspot_8u282b08.tar.gz)
       
    *  With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)
      
       ```shell 
       sudo apt-get update
       sudo apt-get install -y wget tar gzip
       ```
       * Download and install Eclipse Adoptium Temurin Runtime (Java 11, 17) from [here](https://adoptium.net/releases.html?variant=openjdk11&jvmVariant=hotspot).
       

_**Note:** At the time of creation of these build instructions, Scala 3.3.0 was verified with_  
               _`OpenJDK 1.8.0, 11.0.19, 17.0.7`_  
               _`IBM Semeru Runtime Open Edition 1.8.0_372-b07, 11.0.19.0 and 17.0.7.0`_  
               _`OpenJDK Runtime Environment (AdoptOpenJDK)(build 1.8.0_282-b08)`_  
               _`Eclipse Adoptium Temurin-11.0.19+7, Temurin-17.0.7+7`_  
          
         
#### 1.2) Build `libffi` library (For AdoptOpenJDK8 on Ubuntu, SLES and RHEL 9.x)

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

#### 1.3) Set Environment Variables
      
```shell  
export JAVA_HOME=<Path to Java>
export PATH=$JAVA_HOME/bin:$PATH
``` 

#### 1.4) Download and Install Scala  

```shell
cd $SOURCE_ROOT
wget https://github.com/lampepfl/dotty/releases/download/3.3.0/scala3-3.3.0.tar.gz
tar -xvf scala3-3.3.0.tar.gz
export PATH=$SOURCE_ROOT/scala3-3.3.0/bin:$PATH
```  

Check Scala version by using the following command

```shell
scala -version
scalac -version
```
```
Scala code runner version 3.3.0 -- Copyright 2002-2023, LAMP/EPFL
Scala compiler version 3.3.0 -- Copyright 2002-2023, LAMP/EPFL
```

## Step 2: [Optional] Testing Scala Sample Program
    
#### 2.1) Create a test program

Create a test file called `Hello.scala` using below command:

```shell
echo '@main def hello = println("Hello, world!")' > Hello.scala
```

#### 2.2) Compile the test program

```shell
scalac Hello.scala
```
_**Note:** This will create several files:_
```bash
Hello$package$.class
Hello$package.class
Hello$package.tasty
Hello.scala
hello.class
hello.tasty
```
    
#### 2.3) Execute the test program

```shell
scala hello
```

The output of the above test program should be:

```shell
Hello, world!
```
**Note:** For addition information on Getting Started with Scala, visit [here](https://docs.scala-lang.org/scala3/getting-started.html)


## References    
- http://www.scala-lang.org/
- https://docs.scala-lang.org/scala3/book/taste-hello-world.html
