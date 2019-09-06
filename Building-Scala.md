# Building Scala

Below versions of Scala are available in respective distributions  at the time of creation of these build instructions:

*   Ubuntu 16.04 has `2.11.6`
*   Ubuntu (18.04, 19.04) has `2.11.12`
*   RHEL 8.0 has `2.10.6`

The instructions provided below specify the steps to build Scala version 2.13.0 on Linux on IBM Z Systems for following distributions:

*   RHEL (6.10, 7.5, 7.6, 7.7, 8.0)
*   SLES (12 SP4, 15, 15 SP1) 
*   Ubuntu (16.04, 18.04, 19.04) 

_**General Notes:**_ 	

*   _When following the steps below please use a standard permission user unless otherwise specified._
*   _A directory `/<source_root>/` will be referred to in these instructions. This is a temporary writable directory anywhere you'd like to place it._


## Step 1: Building and Installing Scala

The main dependency for `Scala` requires `Java 1.8` or above.

#### 1.1) Install the dependencies
```
export SOURCE_ROOT=/<source_root>/
```

*   RHEL 6.10

    *   With IBM SDK:

        ```shell  
        sudo yum install -y java-1.8.0-ibm wget
        ```

*   RHEL (7.5, 7.6, 7.7) 


    *   With OpenJDK:

        ```shell  
        sudo yum install -y java-1.8.0-openjdk wget
        ```

    *   With IBM SDK:

        ```shell  
        sudo yum install -y java-1.8.0-ibm wget
        ```  
              
    *   With AdoptOpenJDK:

        ```shell  
        sudo yum install -y tar wget
        ```
        *   Download and install AdoptOpenJDK 11 (with HotSpot or with OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk11#s390x_linux).
        
*   RHEL 8.0  


    *   With OpenJDK:

        ```shell  
        sudo yum install -y java-1.8.0-openjdk wget diffstat diffutils
        ```

    *   With IBM SDK:

        ```shell  
        sudo yum install -y tar wget diffstat diffutils
        ```  
         *  Download and install IBM Java 8 from [here](https://developer.ibm.com/javasdk/downloads/sdk8/).
       
    *   With AdoptOpenJDK:

        ```shell  
        sudo yum install -y tar wget diffstat diffutils
        ```
        *   Download and install AdoptOpenJDK 11 (with HotSpot or with OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk11#s390x_linux).  
        
        
*   SLES (12 SP4, 15, 15 SP1) 

    *   With OpenJDK:

        ```shell  
        sudo zypper install -y java-1_8_0-openjdk wget
        ```

    *   With IBM SDK:

        ```shell  
        sudo zypper install -y --auto-agree-with-licenses java-1_8_0-ibm wget tar 
        ```
           
    *   With AdoptOpenJDK:

        ```shell
        sudo zypper install -y tar wget gzip
        ```
        *   Download and install AdoptOpenJDK 11 (with HotSpot or with OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk11#s390x_linux).
 
*   Ubuntu (16.04, 18.04, 19.04)
 
    *   With OpenJDK:

        ```shell  
        sudo apt-get update
        sudo apt-get install -y wget openjdk-8-jdk
        ```

    *   With IBM SDK:

        ```shell  
        sudo zypper install -y wget
        ```
        *   Download and install IBM Java 8 from [here](https://developer.ibm.com/javasdk/downloads/sdk8/).

    *   With AdoptOpenJDK:

        ```shell  
        sudo zypper install -y tar wget
        ```
        *   Download and install AdoptOpenJDK 11 (with HotSpot or with OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk11#s390x_linux).


#### 1.2) Set Environment Variables
      
```shell  
export JAVA_HOME=<Path to Java>
export PATH=$JAVA_HOME/bin:$PATH
``` 

#### 1.3) Download and Install Scala  

*   For RHEL and SLES

    ```shell
    cd $SOURCE_ROOT
    wget http://www.scala-lang.org/files/archive/scala-2.13.0.rpm
    sudo rpm -ivh scala-2.13.0.rpm
    ```  

*   For Ubuntu

    ```shell
    cd $SOURCE_ROOT
    wget http://www.scala-lang.org/files/archive/scala-2.13.0.deb
    sudo dpkg -i scala-2.13.0.deb
    ```  

Check Scala version by using the following command

```shell
scala -version
scalac -version
```
```
Scala code runner version 2.13.0 -- Copyright 2002-2019, LAMP/EPFL and Lightbend, Inc.
Scala compiler version 2.13.0 -- Copyright 2002-2019, LAMP/EPFL and Lightbend, Inc.
```

## Step 2: [Optional] Testing Scala Sample Program
    
#### 2.1) Create at test program

Create a test file called `HelloWorld.scala`:

```scala
object HelloWorld
{
    def main(args: Array[String]): Unit = {
        println("Hello, world!")
    }
}
```

#### 2.2) Compile the test program

```shell
scalac HelloWorld.scala
```
_**Note:** This will create two compiled files: `HelloWorld$.class` and `HelloWorld.class`._
    
#### 2.3) Execute the test program

```shell
scala HelloWorld
```

The output of the above test program should be:

```shell
Hello, world!
```
_**Note:** For addition information on Getting Started with Scala, visit [here](https://docs.scala-lang.org/getting-started.html)._


## References    
[http://www.scala-lang.org/](http://www.scala-lang.org/)
