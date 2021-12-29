# Building Apache Tomcat

_**ATTENTION!!! This package uses Log4j. Please see details [here](https://blogs.apache.org/security/entry/cve-2021-44228), for the updates on security vulnerabilities.**_

Below versions of Apache Tomcat are available in respective distributions at the time of creation of these build instructions:

*    RHEL (7.8, 7.9) have `7.0.76`
*    SLES 12 SP5 has `9.0.36`
*    SLES (15 SP2, 15 SP3) have `9.0.36`
*    Ubuntu 18.04 has `9.0.16`
*    Ubuntu 20.04 has `9.0.31-1`
*    Ubuntu 21.04 has `9.0.43-1`
*    Ubuntu 21.10 has `9.0.43-3`

#### _General Notes:_
*   _When following the steps below please use a standard permission user unless otherwise specified._
*   _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

Apache Tomcat binaries are available and can be downloaded from [here](http://tomcat.apache.org/). To use these binaries, different Java flavors can be installed on mentioned distributions.

_**Note:** Apache Tomcat(v10.0.14) was verified at the time of creation of these instructions_

#### 1. Install Java
```
   export SOURCE_ROOT=/<source_root>/
```

*   RHEL (7.8, 7.9, 8.2, 8.4, 8.5)

    *   With OpenJDK11:
        ```shell
        sudo yum install -y java-11-openjdk-devel
        ```

    *   With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9)

        * Download and install IBM Semeru Runtime (Java 11) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).
     
    *   With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)

        * Download and install Eclipse Adoptium Temurin Runtime (Java 11) from [here](https://adoptium.net/releases.html?variant=openjdk11&jvmVariant=hotspot).

*   SLES (12 SP5, 15 SP2, 15 SP3)

    *   With OpenJDK11:
        ```shell
        sudo zypper install -y java-11-openjdk-devel
        ```

    *   With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9)

        * Download and install IBM Semeru Runtime (Java 11) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).
     
    *   With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)

        * Download and install Eclipse Adoptium Temurin Runtime (Java 11) from [here](https://adoptium.net/releases.html?variant=openjdk11&jvmVariant=hotspot).


*   Ubuntu (18.04, 20.04, 21.04 ,21.10)

    *	With OpenJDK11:
        ```shell
        sudo apt-get update
        sudo apt-get install -y openjdk-11-jdk
        ```

    *   With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9)

        * Download and install IBM Semeru Runtime (Java 11) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).
     
    *   With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)

        * Download and install Eclipse Adoptium Temurin Runtime (Java 11) from [here](https://adoptium.net/releases.html?variant=openjdk11&jvmVariant=hotspot).


_**Note:** At the time of creation of these build instructions, Apache Tomcat 10.0.13 was verified with `OpenJDK 11 (build 11.0.13+8-LTS) `,  `Eclipse Adoptium Temurin Runtime-11.0.13+8 (build 11.0.13+8)` and `IBM Semeru Runtime Open Edition 11.0.13.0 (build 11.0.13+8)`._

#### 2. Set environment variables

```shell
export JAVA_HOME=<Path to Java>
export PATH=$JAVA_HOME/bin:$PATH
```

#### 3. Start server

To start the server, extract the binary tar to `/<source_root>/` and follow steps given below:
```shell
cd $SOURCE_ROOT/<apache_tomcat_binary_folder>/
bin/startup.sh
```

Open ```http://<ip_address>:8080/``` in your browser to access Web UI.

#### References:
- [http://tomcat.apache.org/](http://tomcat.apache.org/)
