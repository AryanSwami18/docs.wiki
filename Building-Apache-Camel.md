# Building Apache Camel

**ATTENTION: Please note that the verified version of this package is currently using an older version of log4j which has the security vulnerabilities. Please see [here](https://logging.apache.org/log4j/2.x/security.html) for more details.**

#### _General Notes:_
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

[Apache Camel](https://camel.apache.org/) binary releases are available [here](https://camel.apache.org/releases/). To use these binaries, different Java flavours can be installed on the mentioned distributions.

_**Note:** Apache Camel (v3.11.0) was verified at the time of creation of these instructions_

#### 1. Install Java

```bash
   export SOURCE_ROOT=/<source_root>/
```

* RHEL (7.8, 7.9, 8.2, 8.4)

  * With OpenJDK:
    ```
    sudo yum install -y java-11-openjdk java-11-openjdk-devel
    ```
  * With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9):
    ```shell
    sudo yum install -y wget tar
    ```
    * Download and install IBM Semeru Runtime (Java 11) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads/).

  * With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)
    ```shell
    sudo yum install -y wget tar
    ```
    * Download and install Eclipse Adoptium Temurin Runtime (Java 11) from [here](https://adoptium.net/releases.html?variant=openjdk11&jvmVariant=hotspot).

* SLES (12 SP5, 15 SP2, 15 SP3)

  * With OpenJDK:
    ```
    sudo zypper install -y wget tar gzip java-11-openjdk java-11-openjdk-devel
    ```
  * With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9):
    ```shell
    sudo zypper install -y wget tar gzip
    ```
    * Download and install IBM Semeru Runtime (Java 11) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads/).

  * With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)
    ```shell
    sudo zypper install -y wget tar gzip
    ```
    * Download and install Eclipse Adoptium Temurin Runtime (Java 11) from [here](https://adoptium.net/releases.html?variant=openjdk11&jvmVariant=hotspot).

* Ubuntu (18.04, 20.04, 21.04)

  * With OpenJDK
    ```
    sudo apt-get update
    sudo apt-get install -y openjdk-11-jdk maven
    ```
  * With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9):
    ```shell
    sudo apt-get -y install wget tar maven
    ```
    * Download and install IBM Semeru Runtime (Java 11) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads/).

  * With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)
    ```shell
    sudo apt-get -y install wget tar maven
    ```
    * Download and install Eclipse Adoptium Temurin Runtime (Java 11) from [here](https://adoptium.net/releases.html?variant=openjdk11&jvmVariant=hotspot).

#### 2. Install Maven (for RHEL and SLES)

  ```bash
     cd $SOURCE_ROOT
     wget https://repo.maven.apache.org/maven2/org/apache/maven/apache-maven/3.8.1/apache-maven-3.8.1-bin.tar.gz
     tar -xvzf apache-maven-3.8.1-bin.tar.gz
     export M2_HOME=$SOURCE_ROOT/apache-maven-3.8.1
     export PATH=$M2_HOME/bin:$PATH
  ```

#### 3. Set environment variables

  ```bash
  export JAVA_HOME=<path to java>
  export PATH=$JAVA_HOME/bin:$PATH
  ```

#### 4. Use required camel jars
To use the camel binary in your Apache Maven pom.xml, import the Camel Bill of Materials (BOM) and then include the camel-core and any other components needed as mentioned [here](https://camel.apache.org/releases/release-3.11.0/). There are also few [examples](https://github.com/apache/camel-examples/tree/main/examples#readme) available for reference.

_Note:_ Apache Component references provides various references that offers services for messaging, sending data, notifications and various other services that can not only resolve easy messaging and transferring data but also provide securing of data. However few components such as Deep Java Library, kudu, hadoop, infinispan and OAI-PMH are not supported on s390x.  Java Flight Recorder is not available in IBM Semeru Runtime (OpenJ9).

If you want to build Camel from source, refer official [documentation](https://camel.apache.org/manual/latest/building.html). In this documentation `mvn clean install` runs all the unit tests. Few components tests requires docker images which are currently not available for s390x and will fail.

## References:
- http://camel.apache.org/
- https://camel.apache.org/components/latest/
- https://camel.apache.org/docs/
- https://camel.apache.org/releases/release-3.11.0/
