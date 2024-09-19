# Building Jenkins
The instructions provided below specify the steps to build [Jenkins](https://github.com/jenkinsci/jenkins) 2.462.2 on Linux on IBM Z for following distributions:

* RHEL (8.8, 8.10, 9.2, 9.4)
* SLES (12 SP5, 15 SP5, 15 SP6)
* Ubuntu (20.04, 22.04, 24.04)

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._

* _Latest installers for Ubuntu and RHEL are available [here](https://www.jenkins.io/doc/book/installing/linux/). Also .deb and .rpm available through [release page](https://github.com/jenkinsci/jenkins/releases/tag/jenkins-2.462.2)._

_**Note:** Jenkins(v2.462.2) was verified at the time of creation of these instructions_

Download binary(.war) for Jenkins latest version from [here](https://jenkins.io/download/).

### Install Dependencies

* RHEL (8.8, 8.10)
  ```shell
  sudo yum install -y tar wget curl fontconfig
  ```

* RHEL (9.2, 9.4)
  ```shell
  sudo yum install -y --allowerasing tar wget curl fontconfig
  ```

* SLES (12 SP5, 15 SP5, 15 SP6)
  ```shell
  sudo zypper install -y tar wget curl dejavu-fonts gawk fontconfig gzip  
  ```

* Ubuntu (20.04, 22.04, 24.04)
  ```shell
  sudo apt-get update
  sudo apt-get install -y tar wget curl libfontconfig1
  ``` 

### Install Java

* With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9).
  * Download and install IBM Semeru Runtime (Java 11, Java 17 or Java 21) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).

* With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)
  * Download and install Eclipse Adoptium Temurin Runtime (Java 11, Java 17 or Java 21) from [here](https://adoptium.net/releases.html?variant=openjdk11&jvmVariant=hotspot).

* With OpenJDK 11
  * RHEL (8.8, 8.10, 9.2, 9.4)
    ```bash
    sudo yum install -y java-11-openjdk
    ```
  * SLES (12 SP5, 15 SP5, 15 SP6)
    ```bash
    sudo zypper install -y java-11-openjdk
    ```
  * Ubuntu (20.04, 22.04, 24.04)
    ```bash
    sudo apt-get install -y openjdk-11-jre
    ```

* With OpenJDK 17
  * RHEL (8.8, 8.10, 9.2, 9.4)
    ```bash
    sudo yum install -y java-17-openjdk  
    ```
  * SLES (15 SP5, 15 SP6)
    ```bash
    sudo zypper install -y java-17-openjdk
    ```
  * Ubuntu (20.04, 22.04, 24.04)
    ```bash
    sudo apt-get install -y openjdk-17-jre
    ```

* With OpenJDK 21
  * RHEL (8.8, 8.10, 9.2, 9.4)
    ```bash
    sudo yum install -y java-21-openjdk
    ```
  * Ubuntu (20.04, 22.04, 24.04)
    ```bash
    sudo apt-get install -y openjdk-21-jre
    ```
  * SLES 15 SP6
    ```bash
    sudo zypper install -y java-21-openjdk 
    ```
_**Note:** Versions (v11.0.21, v17.0.9 and v21.0.1.0) of IBM Semeru Runtime and (v11.0.21, v17.0.9, 21.0.2) of Adoptium Temurin Runtime were used at the time of creation of these instructions_

### Set environment variables
```bash
export JAVA_HOME=<path to Java installation directory>
export PATH=$JAVA_HOME/bin:$PATH
```

### Start Jenkins server
```bash
java -jar jenkins.war
```

**_Note:_** _Open http://<ip_address>:8080 in your browser to access Web UI. Make sure firewall isn't blocking this port._

### References:
- https://github.com/jenkinsci/jenkins.git
- https://jenkins.io/doc/book/installing/#war-file
