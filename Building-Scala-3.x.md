# Building Scala

Below versions of Scala are available in respective distributions  at the time of creation of these build instructions:

*   Ubuntu (18.04, 20.04) has `2.11.12-4`
*   Ubuntu (22.04, 22.10) has `2.11.12-5`
*   RHEL (8.4, 8.6, 8.7) has `2.10.6`


The instructions provided below specify the steps to build [Scala](https://www.scala-lang.org/) version 3.2.2 on Linux on IBM Z Systems for following distributions:

*   RHEL (7.8, 7.9, 8.4, 8.6, 8.7, 9.0, 9.1)
*   SLES (12 SP5, 15 SP4) 
*   Ubuntu (18.04, 20.04, 22.04, 22.10) 

_**General Notes:**_ 	

*   _When following the steps below please use a standard permission user unless otherwise specified._
*   _A directory `/<source_root>/` will be referred to in these instructions. This is a temporary writable directory anywhere you'd like to place it._


## Step 1: Build and Install Scala

#### 1.1) Install the dependencies
```bash
export SOURCE_ROOT=/<source_root>/
```

*   RHEL (7.8, 7.9, 8.4, 8.6, 8.7, 9.0, 9.1) 


    *   With OpenJDK

        ```shell   
        sudo yum install -y java-11-openjdk-devel wget        # for JAVA 11
        sudo yum install -y java-1.8.0-openjdk-devel wget     # for JAVA 8
        ```  
        
    * With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9)
    
       ```shell  
       sudo yum install -y tar wget
       ```    
       * Download and install IBM Semeru Runtime (Java 8, 11) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads). 
       
       
    *   With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)

        ```shell  
        sudo yum install -y tar wget
        ```
        *   Download and install Eclipse Adoptium Temurin Runtime (Java 8, 11) from [here](https://adoptium.net/releases.html?variant=openjdk11&jvmVariant=hotspot).
        
    
        
*   SLES (12 SP5, 15 SP4) 

    *   With OpenJDK

        ```shell  
        sudo zypper install -y java-11-openjdk-devel wget          # JAVA 11
        sudo zypper install -y java-1_8_0-openjdk-devel wget       # JAVA 8
        ```

    *   With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9)

        ```shell
        sudo zypper install -y tar wget gzip
        ```
        *   Download and install IBM Semeru Runtime (Java 8, 11) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).
     
     
     *   With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)

         ```shell
         sudo zypper install -y tar wget gzip
         ```
         *   Download and install Eclipse Adoptium Temurin Runtime (Java 8, 11) from [here](https://adoptium.net/releases.html?variant=openjdk11&jvmVariant=hotspot).
         
        
        
*   Ubuntu (18.04, 20.04, 22.04, 22.10)
 
    *   With OpenJDK

        ```shell  
        sudo apt-get update
        sudo apt-get install -y wget openjdk-11-jdk    # for JAVA 11
        sudo apt-get install -y wget openjdk-8-jdk     # for JAVA 8
        ```  
    *   With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9)
    
        ```shell 
        sudo apt-get update
        sudo apt-get install -y wget tar gzip
        ```
        *   Download and install IBM Semeru Runtime (Java 8, 11) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).
        
    *  With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)
      
       ```shell 
       sudo apt-get update
       sudo apt-get install -y wget tar gzip
       ```
       *   Download and install Eclipse Adoptium Temurin Runtime (Java 8, 11) from [here](https://adoptium.net/releases.html?variant=openjdk11&jvmVariant=hotspot).
       

_**Note:** At the time of creation of these build instructions, Scala 3.2.2 was verified with `OpenJDK 11 (build 11.0.17-LTS, 1.8.0_241) `,  `Eclipse Adoptium Temurin Runtime-11.0.17+8 (build 11.0.17.8, jdk8u292-b10)` and `IBM Semeru Runtime Open Edition 11.0.17+8 (build 11.0.17+8, jdk8u352-b08)`._

#### 1.2) Set Environment Variables
      
```shell  
export JAVA_HOME=<Path to Java>
export PATH=$JAVA_HOME/bin:$PATH
``` 

#### 1.3) Download and Install Scala  

```shell
cd $SOURCE_ROOT
wget https://github.com/lampepfl/dotty/releases/download/3.2.2/scala3-3.2.2.tar.gz
tar -xvf scala3-3.2.2.tar.gz
export PATH=$SOURCE_ROOT/scala3-3.2.2/bin:$PATH
```  

Check Scala version by using the following command

```shell
scala -version
scalac -version
```
```
Scala code runner version 3.2.2 -- Copyright 2002-2023, LAMP/EPFL
Scala compiler version 3.2.2 -- Copyright 2002-2023, LAMP/EPFL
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
