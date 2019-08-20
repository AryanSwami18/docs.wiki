# Building Apache Camel

#### _General Notes:_  
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

Apache Camel binaries are available and can be downloaded from [here](https://repository.apache.org/content/repositories/releases/org/apache/camel/apache-camel). To use these binaries, different Java flavors can be installed on mentioned distributions.  

#### 1. Install Java  

* RHEL (7.5, 7.6, 7.7)
  
  * With IBM SDK:
    ```
    sudo yum install java-1.8.0-ibm 
    ```
  
  * With Open JDK:
    ```
    sudo yum install java-1.8.0-openjdk
    ```

* RHEL (8.0)
  
  * With IBM SDK:
    ```
    sudo yum install maven
    ```
  Download and install IBM Java 8 from [here](https://developer.ibm.com/javasdk/downloads/sdk8/)
  
  * With Open JDK:
    ```
    sudo yum install maven java-1.8.0-openjdk 
    ```
	
* SLES (12 SP4, 15, 15 SP1)
   
  * With IBM SDK:
    ```
    sudo zypper install java-1_8_0-ibm 
    ```
  * With Open JDK:
    ```
    sudo zypper install java-1_8_0-openjdk
    ```

* Ubuntu (16.04, 18.04, 19.04)
  
  * With IBM SDK:
    ```
    sudo apt-get update
    sudo apt-get install maven 
    ```
    Download and install IBM Java 8 from [here](https://developer.ibm.com/javasdk/downloads/sdk8/)
	
  * With Open JDK
    ```
    sudo apt-get update
    sudo apt-get install maven openjdk-8-jdk
    ```

#### 2.  Install Maven   

To execute Apache camel use cases, maven v3.3.9 or above need to be installed. Follow below mentioned steps for RHEL(7.5, 7.6, 7.7) and SLES.
  ```bash
  cd /<source_root>/
  wget https://repo.maven.apache.org/maven2/org/apache/maven/apache-maven/3.3.9/apache-maven-3.3.9-bin.tar.gz
  tar -xvzf apache-maven-3.3.9-bin.tar.gz
  export M2_HOME=/<source_root>/apache-maven-3.3.9
  export PATH=$M2_HOME/bin:$PATH
  ```

#### 3. Set environment variables

  ```bash
  export JAVA_HOME=<path to java>
  export MAVEN_OPTS="-Xms1024m"        #Only for Open JDK
  export MAVEN_OPTS="-Xmx1024m"        #Only for IBM SDK
  export PATH=$JAVA_HOME/bin:$PATH
  ```
    
## References:
http://camel.apache.org/
