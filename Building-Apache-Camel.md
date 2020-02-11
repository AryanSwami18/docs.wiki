# Building Apache Camel

#### _General Notes:_  
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

[Apache Camel](https://camel.apache.org/) binaries are available and can be downloaded from [here](https://repository.apache.org/content/repositories/releases/org/apache/camel/apache-camel). To use these binaries, different Java flavors can be installed on mentioned distributions.

#### 1. Install Java  
```bash
 export SOURCE_ROOT=/<source_root>/
```
	
* RHEL (7.5, 7.6, 7.7, 8.0, 8.1)

  * With Open JDK:
    ```
    sudo yum install -y wget tar java-11-openjdk java-11-openjdk-devel
    ```
  * With AdoptOpenJDK (OpenJDK11 with Eclipse OpenJ9 , OpenJDK11 with Hotspot)  
    ```shell
    sudo apt-get -y install wget tar
	```
	* Download and install AdoptOpenJDK (OpenJDK11 with Eclipse OpenJ9 , OpenJDK11 with Hotspot)  from [here](https://adoptopenjdk.net/releases.html?variant=OpenJDK11-openj9#s390x_linux).	

* SLES 12 SP4

  * With AdoptOpenJDK (OpenJDK11 with Eclipse OpenJ9 , OpenJDK11 with Hotspot)  
    ```shell
    sudo zypper install -y wget tar gzip which
	```
	* Download and install AdoptOpenJDK (OpenJDK11 with Eclipse OpenJ9 , OpenJDK11 with Hotspot)  from [here](https://adoptopenjdk.net/releases.html?variant=OpenJDK11-openj9#s390x_linux).
		
	
* SLES 15 SP1

  * With Open JDK:
    ```
    sudo zypper install -y wget tar gzip which java-11-openjdk
    ```
  * With AdoptOpenJDK (OpenJDK11 with Eclipse OpenJ9 , OpenJDK11 with Hotspot)  
    ```shell
    sudo zypper install -y wget tar gzip which
	```
	* Download and install AdoptOpenJDK (OpenJDK11 with Eclipse OpenJ9 , OpenJDK11 with Hotspot)  from [here](https://adoptopenjdk.net/releases.html?variant=OpenJDK11-openj9#s390x_linux).
		
	
* Ubuntu 16.04

  * With AdoptOpenJDK (OpenJDK11 with Eclipse OpenJ9 , OpenJDK11 with Hotspot)  
    ```shell
    sudo apt-get -y install wget tar
	```
	* Download and install AdoptOpenJDK (OpenJDK11 with Eclipse OpenJ9 , OpenJDK11 with Hotspot)  from [here](https://adoptopenjdk.net/releases.html?variant=OpenJDK11-openj9#s390x_linux).
		
* Ubuntu (18.04, 19.10)

  * With Open JDK
    ```
    sudo apt-get update
    sudo apt-get install -y wget tar maven openjdk-11-jdk
    ```
	
  * With AdoptOpenJDK (OpenJDK11 with Eclipse OpenJ9 , OpenJDK11 with Hotspot)  
    ```shell
    sudo apt-get -y install wget tar maven
	```
	* Download and install AdoptOpenJDK (OpenJDK11 with Eclipse OpenJ9 , OpenJDK11 with Hotspot)  from [here](https://adoptopenjdk.net/releases.html?variant=OpenJDK11-openj9#s390x_linux).
		
#### 2.  Install Maven   

To execute Apache camel use cases, Maven 3.6.x or above need to be installed. Follow below mentioned steps for Ubuntu 16.04, RHEL and SLES.
  ```bash
  cd $SOURCE_ROOT
  wget https://repo.maven.apache.org/maven2/org/apache/maven/apache-maven/3.6.3/apache-maven-3.6.3-bin.tar.gz
  tar -xvzf apache-maven-3.6.3-bin.tar.gz
  export M2_HOME=$SOURCE_ROOT/apache-maven-3.6.3				
  export PATH=$M2_HOME/bin:$PATH	
  ```

#### 3. Set environment variables

  ```bash
  export JAVA_HOME=<path to java>
  export MAVEN_OPTS="-Xms2048m -Xmx3584m"
  export PATH=$JAVA_HOME/bin:$PATH
  ```

## References:
http://camel.apache.org/
