# Building WildFly

The instructions provided below specify the steps to build WildFly version 10.1 on IBM z Systems for following distributions:
*	RHEL (6.9, 7.1, 7.2, 7.3)  
*	SLES (11 SP4, 12, 12 SP1, 12 SP2)  
*	Ubuntu (16.04, 16.10)  

_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Building and installing WildFly
#### 1.1) Install dependencies  

* RHEL 6.9
  ```bash
  sudo yum install git wget tar java-1.8.0-ibm-devel.s390x java-1.8.0-ibm.s390x
  ```

* RHEL (7.1, 7.2, 7.3)
  
  * With IBM SDK
    ```bash
    sudo yum install git wget tar java-1.8.0-ibm-devel.s390x java-1.8.0-ibm.s390x
    ```

  * With OpenJDK
    ```bash
    sudo yum install git wget tar java-1.8.0-openjdk-devel
    ```
  
* SLES 11 SP4
  ```bash
  sudo zypper install git wget tar 
  ```

  Download IBM Java 8 SDK binary from [IBM Java 8](http://www.ibm.com/developerworks/java/jdk/linux/download.html) and follow the instructions as per given in the link.
	
  _**Note:** Set JAVA_HOME to your defined java path. Also set JAVA_HOME/bin to PATH variable properly._
	
* SLES 12
  ```bash
  sudo zypper install git wget tar
  ```

  Download IBM Java 8 SDK binary from [IBM Java 8](http://www.ibm.com/developerworks/java/jdk/linux/download.html) and follow the instructions as per given in the link.

  _**Note:** Set JAVA_HOME to your defined java path. Also set JAVA_HOME/bin to PATH variable properly._
  
* SLES (12 SP1, 12 SP2)
  
  * With IBM SDK
    ```bash
    sudo zypper install git wget tar java-1_8_0-ibm java-1_8_0-ibm-devel 
    ```

  * With OpenJDK
    ```bash
    sudo zypper install git wget tar java-1_8_0-openjdk java-1_8_0-openjdk-devel
    ```

* Ubuntu (16.04, 16.10)
 
  * With IBM SDK
    ```bash
    sudo apt-get update
    sudo apt-get install git wget tar
    ```

    Download IBM Java 8 SDK binary from [IBM Java 8](http://www.ibm.com/developerworks/java/jdk/linux/download.html) and follow the instructions as per given in the link.

    _**Note:** Set JAVA_HOME to your defined java path. Also set JAVA_HOME/bin to PATH variable properly._

  * With OpenJDK
    ```bash
    sudo apt-get update
    sudo apt-get install git wget tar maven openjdk-8-jdk 
	```
	
#### 1.2) Install Maven 
```bash
cd /<source_root>/
wget https://archive.apache.org/dist/maven/maven-3/3.3.9/binaries/apache-maven-3.3.9-bin.tar.gz
tar -xvzf apache-maven-3.3.9-bin.tar.gz
```

#### 1.3) Clone the source from Git
```bash
cd /<source_root>/
git clone https://github.com/wildfly/wildfly.git
cd wildfly
git checkout 10.1.0.Final
```

#### 1.4) Set Environment Variables 
```bash
export M2_HOME=<path to apache maven>                      
export JAVA_HOME=<path to java>
export MAVEN_OPTS="-Xmx512m -XX:MaxPermSize=1024m"  	   # with IBM SDK
export MAVEN_OPTS="-Xmx1024m"                              # with OpenJDK
export JBOSS_HOME=/<source_dir>/wildfly/build/target/wildfly-10.1.0.Final/
export PATH=$M2_HOME/bin:$JAVA_HOME/bin:$JBOSS_HOME/bin:$PATH                             
```

#### 1.5) Edit file `/<source_root>/wildfly/pom.xml` (for IBM SDK only)
   
```diff
@@ -2260,6 +2260,10 @@
                         <groupId>org.springframework</groupId>
                         <artifactId>spring-core</artifactId>
                     </exclusion>
+                   <exclusion>
+                        <groupId>xalan</groupId>
+                        <artifactId>xalan</artifactId>
+                   </exclusion>
                 </exclusions>
             </dependency>
```	

#### 1.6) Build the WildFly source
```bash
cd /<source_dir>/wildfly
mvn install	
```

_**Note:** To skip the test case execution use `mvn install -DskipTests`.  Alternatively use `mvn test` for basic smoke tests, to run all the tests use `mvn install -DallTests`._

_**Note:** Test `org.jboss.as.test.smoke.messaging.client.jms.JmsClientTestCase` fails with OpenJDK, which is expected to get resolved in the later versions._

## Step 2: Run the server (Optional)

Since WildFly server cannot be directly accessed with the default configuration, the local host binding needs to be changed from `127.0.0.1` to `0.0.0.0` using the commands below:
	
* Standalone Mode
  ```bash
  sh ./dist/target/wildfly-10.1.0.Final/bin/standalone.sh -b 0.0.0.0 -bmanagement 0.0.0.0
  ```

* Domain Mode
  ```bash
  sh ./dist/target/wildfly-10.1.0.Final/bin/domain.sh -b 0.0.0.0 -bmanagement 0.0.0.0
  ```

After starting WildFly, direct your Web browser to the WildFly Console at: `http://<HOST_IP>:8080`

## References:
https://wildfly.org
