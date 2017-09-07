# Building Apache Camel

The instructions provided below specify the steps to build Apache Camel version 2.19.2 on Linux on IBM Z for the following distributions:
*	RHEL (7.1, 7.2, 7.3)
*	SLES (12 SP1, 12 SP2)
*	Ubuntu (16.04, 16.10, 17.04)

### **_General Notes:_**

* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory /<source_root>/ will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Building and Installing Apache Camel

#### 1.1) Install the Dependencies

* RHEL (7.1, 7.2, 7.3)

  ```
  sudo yum install java-1.8.0-openjdk-devel.s390x tar wget 
  ```

* SLES (12 SP1, 12 SP2)

  ```
  sudo zypper install java-1_8_0-openjdk-devel tar wget 
  ```

* Ubuntu (16.04, 16.10, 17.04)

  ```
  sudo apt-get update
  sudo apt-get install maven tar wget openjdk-8-jdk
  ```

#### 1.2) Install Maven 3.3.9 for RHEL and SLES
  ```
  cd /<source_root>/
  wget https://repo.maven.apache.org/maven2/org/apache/maven/apache-maven/3.3.9/apache-maven-3.3.9-bin.tar.gz
  tar -xvzf apache-maven-3.3.9-bin.tar.gz
  export M2_HOME=/<source_root>/apache-maven-3.3.9
  export PATH=$M2_HOME/bin:$PATH
  ```

#### 1.3) Set JAVA_HOME

* RHEL (7.1, 7.2, 7.3)

  ```
  export JAVA_HOME=/usr/lib/jvm/java
  ```
* SLES (12 SP1, 12 SP2)
  ```
  export JAVA_HOME=/usr/lib64/jvm/java-openjdk
  ```

* Ubuntu (16.04, 16.10, 17.04)
  ```
  export JAVA_HOME=/usr/lib/jvm/java-1.8.0-openjdk-s390x
  ```
  
#### 1.4) Set environment variables
  ```
  cd /<source_root>/
  export MAVEN_OPTS="-Xms1024m"
  export PATH=$JAVA_HOME/bin:$PATH
  ```
  
#### 1.5) Build and install Apache Camel 2.19.2

  ```
  cd /<source_root>/
  wget https://github.com/apache/camel/archive/camel-2.19.2.tar.gz
  tar -xvzf camel-2.19.2.tar.gz
  mv camel-camel-2.19.2 camel
  cd camel/apache-camel
  mvn clean install -fn
  ```
  
On Successful build `"apache-camel-2.19.2.tar.gz"` will be created in  `/<source_root>/camel/apache-camel/target/` folder.
Extract the package to use Apache Camel framework. Refer to examples in `/apache-camel-2.19.2/examples/` folder. Each example has a README which explains steps to execute.

   
## References:
http://camel.apache.org/
