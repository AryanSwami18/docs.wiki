# Building Scala

Below versions of Scala are available in respective distributions  at the time of creation of these build instructions:

*    Ubuntu 16.04 has `2.11.6`
*    Ubuntu 17.04 has `2.11.8`

The instructions provided below specify the steps to build Scala version 2.12.4 on Linux on IBM Z Systems for following distributions:

* RHEL (6.9, 7.1, 7.2, 7.3, 7.4)
* SLES (11 SP4, 12, 12 SP1, 12 SP2, 12 SP3) 
* Ubuntu (16.04, 17.04) 

_**General Notes:**_ 	

* _When following the steps below please use a standard permission user unless otherwise specified._
	 
* _For convenience 'vi' has been used in the instructions below when editing files.  Replace with your desired editing program, if required._

* _A directory `/<source_root>/` will be referred to in these instructions.  This is a temporary writeable directory anywhere you'd like to place it._


## Step 1: Building and Installing Scala    
   The main dependency for `Scala` is java  `1.8` or greater. Check on the command line for both  `java -version` and `javac -version`, and if either is not available, or reports a version less than  `1.8` an upgrade/install will be needed.

#### 1.1) Install the dependencies

  * RHEL 6.9

    * With IBM SDK: 

        ```shell  
        sudo yum install -y wget tar
        ```
      * Download and install IBM Java 8 from [here](https://developer.ibm.com/javasdk/downloads/sdk8/).   

    * With AdoptOpenJDK 9: 

        ```shell  
        sudo yum install -y wget tar
        ```
      * Download and install AdoptOpenJDK 9 from [here](https://adoptopenjdk.net/releases.html?variant=openjdk9#s390x_linux).

  * RHEL (7.1, 7.2, 7.3, 7.4) 

    * With IBM SDK: 

        ```shell  
        sudo yum install -y wget tar
        ```
      * Download and install IBM Java 8 from [here](https://developer.ibm.com/javasdk/downloads/sdk8/).  

    * With OpenJDK: 

        ```shell  
        sudo yum install -y wget java-1.8.0-openjdk-devel
        ```
    * With AdoptOpenJDK 9: 

        ```shell  
        sudo yum install -y wget tar
        ```
      * Download and install AdoptOpenJDK 9 from [here](https://adoptopenjdk.net/releases.html?variant=openjdk9#s390x_linux).

  * SLES (11 SP4, 12 ) 

    * With IBM SDK: 
        ```shell  
        sudo zypper install -y wget tar wget-openssl1
        ```
      * Download and install IBM Java 8 from [here](https://developer.ibm.com/javasdk/downloads/sdk8/).  

    * With AdoptOpenJDK 9: 

        ```shell  
        sudo zypper install -y wget tar wget-openssl1
        ```
      * Download and install AdoptOpenJDK 9 from [here](https://adoptopenjdk.net/releases.html?variant=openjdk9#s390x_linux).
  
  * SLES (12 SP1, 12 SP2, 12 SP3) 

    * With IBM SDK: 

        ```shell  
        sudo zypper install -y wget tar
        ```
      * Download and install IBM Java 8 from [here](https://developer.ibm.com/javasdk/downloads/sdk8/).  
	
    * With OpenJDK:

        ```shell  
        sudo zypper install -y wget java-1_8_0-openjdk-devel	 
        ```  
    * With AdoptOpenJDK 9: 

        ```shell  
        sudo zypper install -y wget tar
        ```
      * Download and install AdoptOpenJDK 9 from [here](https://adoptopenjdk.net/releases.html?variant=openjdk9#s390x_linux).
 
  * Ubuntu (16.04, 17.04)

    * With IBM SDK: 

        ```shell
        sudo apt-get update  
        sudo apt-get install -y wget tar
        ```
      * Download and install IBM Java 8 from [here](https://developer.ibm.com/javasdk/downloads/sdk8/).  
  
    * With OpenJDK:

        ```shell  
        sudo apt-get update
        sudo apt-get install -y wget openjdk-8-jdk
        ```
    * With AdoptOpenJDK 9: 

        ```shell  
        sudo apt-get update
        sudo apt-get install -y wget tar
        ```
      * Download and install AdoptOpenJDK 9 from [here](https://adoptopenjdk.net/releases.html?variant=openjdk9#s390x_linux).

#### 1.2) Set Environment Variables
      
  ```shell  
    export JAVA_HOME=<path to java>
    export PATH=$JAVA_HOME/bin:$PATH
  ``` 

#### 1.3) Download and Install Scala  

* On RHEL & SLES 

     ```shell  
      mkdir /<source_root>/
      cd /<source_root>/
      wget http://www.scala-lang.org/files/archive/scala-2.12.4.rpm
      sudo rpm -ivh scala-2.12.4.rpm
     ```  

* On Ubuntu 
  
    ```shell  
     mkdir /<source_root>/
     cd /<source_root>/
     wget http://www.scala-lang.org/files/archive/scala-2.12.4.deb
     sudo dpkg -i scala-2.12.4.deb
    ```  

  Check scala version by using the following command
	```shell
	scala -version
	```

  The output of scala should be
	```shell
	Scala code runner version 2.12.4 -- Copyright 2002-2017, LAMP/EPFL and Lightbend, Inc.
	```

  Check scala compiler version by using following command
	```shell
	scalac -version
	```

  The output of scala compiler version should be 
	```shell
	Scala compiler version 2.12.4 -- Copyright 2002-2017, LAMP/EPFL and Lightbend, Inc.
	```  

## Step 2: [Optional] Testing Scala Sample Program
    
#### 2.1) Create a Test Program

  ```shell
    vi HelloWorld.scala
  ```

Add the following contents

  ```scala
    object HelloWorld
    {
        def main(args: Array[String]) {
            println("Hello, world!")
        }
    }
  ```
  _**Note:** this simple test has been condensed from the 
[Getting Started With Scala](http://www.scala-lang.org/documentation/getting-started.html) examples_

#### 2.2) Compile the Test Program

  ```shell
    scalac HelloWorld.scala
  ```
  _**Note:** this creates two compiled files: `HelloWorld$.class` and `HelloWorld.class`_
    
#### 2.3) Execute the test program

  ```shell
    scala HelloWorld
  ```
The output of the above test program should be

  ```shell
    Hello, world!
  ```

## References    
http://www.scala-lang.org/
