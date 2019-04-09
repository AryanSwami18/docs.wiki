# Building WildFly

The instructions provided below specify the steps to build WildFly version 16.0.0 on Linux on IBM Z for following distributions:
*	RHEL (7.4, 7.5, 7.6)  
*	Ubuntu (16.04, 18.04)  

_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Building and installing WildFly
#### 1.1) Install dependencies  

* RHEL (7.4, 7.5, 7.6)
  
  * With IBM SDK
    ```bash
    sudo yum install git wget tar java-1.8.0-ibm-devel java-1.8.0-ibm
    ```

  * With OpenJDK
    ```bash
    sudo yum install git wget tar java-1.8.0-openjdk-devel
    ```

  * With AdoptOpenJDK 8 or 11
    ```shell  
    sudo yum install git wget tar
    ```
      * Download and install AdoptOpenJDK 8 or 11 (Hotspot or Eclipse OpenJ9) from [here](https://adoptopenjdk.net/installation.html#s390x_linux-jdk). Update `JAVA_HOME` accordingly. 
  
* Ubuntu (16.04, 18.04)
 
  * With IBM SDK
    ```bash
    sudo apt-get update
    sudo apt-get install git wget tar maven
    ```
      * Download and install IBM Java 8 from [here](https://developer.ibm.com/javasdk/downloads/sdk8/). Update `JAVA_HOME` and `PATH` accordingly.

  * With OpenJDK
    ```bash
    sudo apt-get update
    sudo apt-get install git wget tar maven openjdk-8-jdk 
	```

  * With AdoptOpenJDK 8 or 11
    ```shell  
    sudo apt-get update
    sudo apt-get install git wget tar maven
    ```
    * Download and install AdoptOpenJDK 8 or 11 (Hotspot or Eclipse OpenJ9) from [here](https://adoptopenjdk.net/installation.html#s390x_linux-jdk). Update `JAVA_HOME` accordingly.  

    _**Note:**_ _At the time of creating these build instructions, WildFly was verified with: `AdoptOpenJDK 8 Hotspot (build 1.8.0_192)`, `AdoptOpenJDK 8 OpenJ9 (build 1.8.0_192-201811280429)`, `AdoptOpenJDK 11 Hotspot (build 11+28)` and `AdoptOpenJDK 11 OpenJ9 (build 11.0.1+13)`._
	
#### 1.2) Install Maven (RHEL only)
```bash
cd /<source_root>/
wget https://archive.apache.org/dist/maven/maven-3/3.3.9/binaries/apache-maven-3.3.9-bin.tar.gz
tar -xvzf apache-maven-3.3.9-bin.tar.gz
export M2_HOME=/<source_root>/apache-maven-3.3.9
export PATH=/<source_root>/apache-maven-3.3.9/bin:$PATH
```

#### 1.3) Clone the source from Git
```bash
cd /<source_root>/
git clone https://github.com/wildfly/wildfly.git
cd wildfly
git checkout 16.0.0.Final
```

#### 1.4) Set Environment Variables 
```bash
export JAVA_HOME=/usr/lib/jvm/java-1.8.0-ibm			# Only for RHEL with IBM JDK
export JAVA_HOME=/usr/lib/jvm/java-1.8.0			# Only for RHEL with OpenJDK
export JAVA_HOME=/usr/lib/jvm/java-1.8.0-openjdk-s390x		# Only for Ubuntu with OpenJDK
export JBOSS_HOME=/<source_root>/wildfly/build/target/wildfly-16.0.0.Final
export PATH=$JAVA_HOME/bin:$JBOSS_HOME/bin:$PATH
```

#### 1.5) Build the WildFly source
```bash
cd /<source_dir>/wildfly
mvn install -DskipTests
```
_**Notes:**_ 
* _Make sure that the maximum number of open files is at least 4096 (check `ulimit -n`) or more._
* _Use `mvn test` for basic smoke tests and use `mvn install -DallTests` to run all of the tests._
* _Test failures are observed with AdoptOpenJDK8 with OpenJ9. This Java build has an error regarding, `SSL Connection fails in handshake with javax.net.ssl.SSLException`. For more information, please check this [issue](https://github.com/ibmruntimes/openj9-openjdk-jdk8/pull/213)._ 

## Step 2: Run the server (Optional)

Since WildFly server cannot be directly accessed with the default configuration, the local host binding needs to be changed from `127.0.0.1` to `0.0.0.0` using the commands below:
	
* Standalone Mode
  ```bash
  sh ./dist/target/wildfly-16.0.0.Final/bin/standalone.sh -b 0.0.0.0 -bmanagement 0.0.0.0
  ```

* Domain Mode
  ```bash
  sh ./dist/target/wildfly-16.0.0.Final/bin/domain.sh -b 0.0.0.0 -bmanagement 0.0.0.0
  ```
After starting WildFly, direct your web browser to the WildFly Console at: `http://<HOST_IP>:8080` and the welcome screen should display `Welcome to WildFly`.

## References:
https://wildfly.org

