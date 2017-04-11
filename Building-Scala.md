# Building Scala

Below versions of Scala are available in respective distributions at the time of this recipe creation:

*    Ubuntu 16.04 has `2.11.6`
*    Ubuntu 16.10 has `2.11.8`

The instructions provided below specify the steps to build Scala version 2.12.1 on the IBM z Systems for
* RHEL (6.8,7.1,7.2,7.3)
* SLES (11 SP4, 12, 12 SP1, 12 SP2) 
* Ubuntu (16.04, 16.10) 

_**General Notes:**_ 	

* _When following the steps below please use a standard permission user unless otherwise specified._
	 
* _For convenience 'vi' has been used in the instructions below when editing files.  Replace with your desired editing program, if required._

* _A directory `/<source_root>/` will be referred to in these instructions.  This is a temporary writeable directory anywhere you'd like to place it._


## Step 1: Building and Installing Scala    
   The main dependency for `Scala` is java  `1.8` or greater. Check on the command line for both  `java -version` and `javac -version`, and if either is not available, or reports a version less than  `1.8` an upgrade/install will be needed.

#### 1.1) Install the dependencies

  * RHEL 6.8  

     ```shell  
     sudo yum install wget  
     ```  
     * With IBM JDK  
      Download IBM Java 8 sdk binary from [IBM Java 8](http://www.ibm.com/developerworks/java/jdk/linux/download.html) and follow the instructions as per given in the link.  


  * RHEL (7.1, 7.2, 7.3) 

     ```shell  
     sudo yum install wget  
     ```  
     * With IBM JDK  
      Download IBM Java 8 sdk binary from [IBM Java 8](http://www.ibm.com/developerworks/java/jdk/linux/download.html) and follow the instructions as per given in the link.  
     * With Open JDK  
      `sudo yum install java-1.8.0-openjdk-devel.s390x`
  

  * On SLES (11 SP4, 12) 

     ```shell  
     sudo zypper install wget  
     ```  
     * With IBM JDK  
      Download IBM Java 8 sdk binary from [IBM Java 8](http://www.ibm.com/developerworks/java/jdk/linux/download.html) and follow the instructions as per given in the link.  
    
* On SLES (12 SP1, 12 SP2) 

     ```shell  
     sudo zypper install wget  
     ```  
     * With IBM JDK  
      Download IBM Java 8 sdk binary from [IBM Java 8](http://www.ibm.com/developerworks/java/jdk/linux/download.html) and follow the instructions as per given in the link.  
     * With Open JDK  
      `sudo zypper install -y java-1_8_0-openjdk-devel`  

* On Ubuntu (16.04, 16.10)

     ```shell  
      sudo apt-get update
      sudo apt-get install wget
     ```  
     * With IBM JDK  
      Download IBM Java 8 sdk binary from [IBM Java 8](http://www.ibm.com/developerworks/java/jdk/linux/download.html) and follow the instructions as per given in the link.  
     * With Open JDK  
      `sudo apt-get install -y openjdk-8-jdk`  



#### 1.2) Download and Install Scala  

* On RHEL (6.8, 7.1, 7.2, 7.3) & SLES (11 SP4, 12, 12 SP1 12 SP2)

     ```shell  
      mkdir /<source_root>/
      cd /<source_root>/
      wget http://www.scala-lang.org/files/archive/scala-2.12.1.rpm
      sudo rpm -ivh scala-2.12.1.rpm
     ```  

* On Ubuntu (16.04, 16.10)
  
    ```shell  
     mkdir /<source_root>/
     cd /<source_root>/
     wget http://www.scala-lang.org/files/archive/scala-2.12.1.deb
     sudo dpkg -i scala-2.12.1.deb
    ```  

  Check scala version by using the following command
	```shell
	scala -version
	```
	The output of scala should be
	```shell
	Scala code runner version 2.12.1 -- Copyright 2002-2016, LAMP/EPFL
	```
	Check scala compiler version by using following command
	```shell
	scalac -version
	```
	The output of scala compiler version should be 
	```shell
	Scala compiler version 2.12.1 -- Copyright 2002-2016, LAMP/EPFL
	```  

## Step 2: [Optional] Testing Scala Sample Program
    
 1. Create a Test Program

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

 2. Compile the Test Program

    ```shell
    scalac HelloWorld.scala
    ```
    _**Note:** this creates two compiled files: `HelloWorld$.class` and `HelloWorld.class`_
    
 3. Execute the test program

    ```shell
    scala HelloWorld
    ```
    The output of the above test program should be
    ```shell
    Hello, world!
    ```

## References    
http://www.scala-lang.org/
