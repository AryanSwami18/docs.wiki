# Building Apache ActiveMQ

Below versions of Apache ActiveMQ are available in respective distributions at the time of creation of these build instructions: 
* 	Ubuntu 16.04 has `5.13.2`
* 	Ubuntu 17.04 has `5.14.3` 
* 	Ubuntu 17.10 has `5.14.5`

The instructions provided below specify the steps to build Apache ActiveMQ version 5.15.2 on Linux on IBM Z for following distributions:
*	RHEL (7.1, 7.2, 7.3, 7.4)
*	SLES (12 SP1, 12 SP2, 12 SP3)
*	Ubuntu (16.04, 17.04, 17.10)

### **_General Notes:_**

* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory /<source_root>/ will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Building and Installing Apache ActiveMQ

#### 1.1) Install the Dependencies

* RHEL (7.1, 7.2, 7.3, 7.4)

  ```
  sudo yum install java-1.8.0-openjdk-devel.s390x tar wget git 
  ```

* SLES (12 SP1, 12 SP2, 12 SP3)

  ```
  sudo zypper install java-1_8_0-openjdk-devel tar wget git
  ```

* Ubuntu (16.04, 17.04, 17.10)

  ```
  sudo apt-get update
  sudo apt-get install maven git openjdk-8-jdk
  ```

#### 1.2) Install Maven 3.5.0 for RHEL and SLES
  ```
  cd /<source_root>/
  wget https://archive.apache.org/dist/maven/maven-3/3.5.0/binaries/apache-maven-3.5.0-bin.tar.gz
  tar -xvzf apache-maven-3.5.0-bin.tar.gz
  export M2_HOME=/<source_root>/apache-maven-3.5.0
  export PATH=$M2_HOME/bin:$PATH
  ```

#### 1.3) Set JAVA_HOME

* RHEL (7.1, 7.2, 7.3, 7.4)

  ```
  export JAVA_HOME=/usr/lib/jvm/java
  ```
* SLES (12 SP1, 12 SP2, 12 SP3)
  ```
  export JAVA_HOME=/usr/lib64/jvm/java-openjdk
  ```

* Ubuntu (16.04, 17.04, 17.10)
  ```
  export JAVA_HOME=/usr/lib/jvm/java-1.8.0-openjdk-s390x
  ```
  
#### 1.4) Set environment variables and working directory
  ```
  cd /<source_root>/
  export WORK_DIR=`pwd`
  export MAVEN_OPTS="-Xms512m -Xmx1024m"
  export PATH=$JAVA_HOME/bin:$PATH
  ```
  
#### 1.5) Build and install Apache ActiveMQ 5.15.2

  ```
  cd /<source_root>/
  git clone -b activemq-5.15.2 https://github.com/apache/activemq.git
  cd activemq
  mvn clean install -Dmaven.test.skip=true
  ```
_**Note:** This step creates apache-activemq-5.15.2-bin.tar.gz tar file in a local repository which is set to ~/.m2 by default._

#### 1.6) Retrieve Apache ActiveMQ from repository

  ```
  cd /<source_root>/
  tar -xzf ~/.m2/repository/org/apache/activemq/apache-activemq/5.15.2/apache-activemq-5.15.2-bin.tar.gz
  ```
  The binary activemq will be available at `/<source_root>/apache-activemq-5.15.2/bin`

## Step 2: Testing

#### 2.1) Smoke Test (Optional)
```
cd /<source_root>/activemq
mvn -Dactivemq.tests=smoke test
```

_**Note:** Few test cases are observed failing due to timeout. Those can be solved by increasing timeout of each failing test case. Few are also observed passing when run individually._

#### 2.2) Verify Apache ActiveMQ is starting correctly
* Start ApacheMQ
    ```
     cd /<source_root>/apache-activemq-5.15.2/bin
    ./activemq start
    ```
  
* The log file at ` /<source_root>/apache-activemq-5.15.2/data/activemq.log ` should have a line like below, confirming ApacheMQ has started successfully

    ```
    2017-03-30 14:23:19,236 | INFO  | Apache ActiveMQ 5.15.2 (localhost, ID:b1dcef9794be-36715-1490883798459-0:1) started | org.apache.activemq.broker.BrokerService | main
    ```
   
* Get more ApacheMQ status

    ```
    ./activemq bstat
    ```
  
* Stop ApacheMQ

    ```
    ./activemq stop
    ```

## References:
http://activemq.apache.org/
