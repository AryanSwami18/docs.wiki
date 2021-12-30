# Building Apache JMeter

_**ATTENTION!!! This package uses Log4j. Please see details [here](https://logging.apache.org/log4j/2.x/security.html), for the updates on security vulnerabilities.**_

Below versions of Apache JMeter are available in respective distributions at the time of creation of these instructions:

*    Ubuntu 18.04 has `2.13-3`
*    Ubuntu (20.04, 21.04, 21.10) has `2.13-4`

#### _General Notes:_  
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory /<source_root>/ will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._   

Apache Jmeter binaries are available and can be downloaded from [here](https://archive.apache.org/dist/jmeter/binaries/). To use these binaries, Java needs to be installed on mentioned distributions.

_**Note:** Apache JMeter(v5.4.3) was verified at the time of creation of these instructions_

#### 1. Install Java   

* RHEL(7.8, 7.9, 8.2, 8.4, 8.5)
  * With OpenJDK 11
  ```shell
  sudo yum install -y java-11-openjdk java-11-openjdk-devel
  ```

  * With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9)
    * Download and install IBM Semeru Runtime (Java 11) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads)

  * With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)
    * Download and install Eclipse Adoptium Temurin Runtime (Java 11) from [here](https://adoptium.net/releases.html?variant=openjdk11&jvmVariant=hotspot)

* SLES(12 SP5, 15 SP2, 15 SP3)
  * With OpenJDK 11
  ```shell
  sudo zypper install -y java-11-openjdk java-11-openjdk-devel
  ```

  * With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9)
    * Download and install IBM Semeru Runtime (Java 11) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads)

  * With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)
    * Download and install Eclipse Adoptium Temurin Runtime (Java 11) from [here](https://adoptium.net/releases.html?variant=openjdk11&jvmVariant=hotspot)

* Ubuntu(18.04, 20.04, 21.04, 21.10)
  * With OpenJDK 11
  ```shell
  sudo apt-get update
  sudo apt-get install -y openjdk-11-jdk openjdk-11-jdk-headless
  ```

  * With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9)
    * Download and install IBM Semeru Runtime (Java 11) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads)

  * With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)
    * Download and install Eclipse Adoptium Temurin Runtime (Java 11) from [here](https://adoptium.net/releases.html?variant=openjdk11&jvmVariant=hotspot)

_**Note:** At the time of creation of these build instructions Apache JMeter was verified with Semeru and Temurin runtime version (build jdk-11.0.13+8)._

#### 2. Set environment variables   

   ```
   export JAVA_HOME=<path to java>
   export PATH=$JAVA_HOME/bin:$PATH
   ```  

#### 3. Apply required patch  
To run the jmeter, extract binary tar to `/<source_root>/` and comment out G1GC algorithm as it is unimplemented in OpenJDK zero variant
 * Edit `/<source_root>/<apache-jmeter-directory>/bin/jmeter`
 
  ```diff
  
@@ -182,7 +182,7 @@
 # Finally, some tracing to help in case things go astray:
 # You may want to add those settings:
 # -XX:+ParallelRefProcEnabled -XX:+PerfDisableSharedMem
-: "${GC_ALGO:="-XX:+UseG1GC -XX:MaxGCPauseMillis=100 -XX:G1ReservePercent=20"}"
+#: "${GC_ALGO:="-XX:+UseG1GC -XX:MaxGCPauseMillis=100 -XX:G1ReservePercent=20"}"


 # Always dump on OOM (does not cost anything unless triggered)
 ```

#### 4. Check installed jmeter version  

```
export PATH=/<source_root>/<apache-jmeter-directory>/bin:$PATH
jmeter --version
```

### References:
http://jmeter.apache.org/
