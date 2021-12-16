# Building Apache Ignite 

**ATTENTION: Please note that the verified version of this package is currently using an older version of log4j which has the security vulnerabilities. Please see [here](https://logging.apache.org/log4j/2.x/security.html) for more details.**

_**General Notes:**_   
* _When following the steps below please use a standard permission user unless otherwise specified._     
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

Apache Ignite binaries are available and can be downloaded from [here](https://ignite.apache.org/download.cgi#binaries). Following are the dependencies to be installed. 
 
_**Note:** Apache Ignite(v2.11.0) was verified at the time of creation of these instructions_

####  1. Install Java

* RHEL(7.8, 7.9, 8.2, 8.4)
  * With OpenJDK 11
  ```shell
  sudo yum install -y java-11-openjdk-devel
  ```

  * With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9)
    * Download and install IBM Semeru Runtime (Java 11) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads)

  * With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)
    * Download and install Eclipse Adoptium Temurin Runtime (Java 11) from [here](https://adoptium.net/releases.html?variant=openjdk11&jvmVariant=hotspot)

* SLES(12 SP5, 15 SP2, 15 SP3)
  * With OpenJDK 11
  ```shell
  sudo zypper install -y java-11-openjdk-devel
  ```

  * With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9)
    * Download and install IBM Semeru Runtime (Java 11) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads)

  * With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)
    * Download and install Eclipse Adoptium Temurin Runtime (Java 11) from [here](https://adoptium.net/releases.html?variant=openjdk11&jvmVariant=hotspot)

* Ubuntu(18.04, 20.04, 21.04)
  * With OpenJDK 11
  ```shell
  sudo apt-get update
  sudo apt-get install -y openjdk-11-jdk
  ```

  * With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9)
    * Download and install IBM Semeru Runtime (Java 11) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads)

  * With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)
    * Download and install Eclipse Adoptium Temurin Runtime (Java 11) from [here](https://adoptium.net/releases.html?variant=openjdk11&jvmVariant=hotspot)

_**Note:** At the time of creation of these build instructions Apache Ignite was verified with Semeru and Temurin runtime version (build jdk-11.0.12+7) ._


#### 2. Start a node
To start an Ignite node, unzip binary to `$SOURCE_ROOT` and follow the steps given below.   
  ```sh
  export SOURCE_ROOT=/<source_root>/
  export IGNITE_HOME=$SOURCE_ROOT/<apache_ignite_binary_folder>
  cd $SOURCE_ROOT/<apache_ignite_binary_folder>
  bin/ignite.sh  
  ```

#### References:
- https://ignite.apache.org/
- https://github.com/apache/ignite
- https://apacheignite.readme.io/docs/getting-started
