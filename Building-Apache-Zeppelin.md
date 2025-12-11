# Building Apache Zeppelin
​The instructions provided below specify the steps to build [Apache Zeppelin](https://github.com/apache/zeppelin) 0.12.0 on Linux on IBM Z for following distributions:

* RHEL (8.10, 9.4, 9.6, 10.0)
* SLES 15 SP7
* Ubuntu (22.04, 24.04, 25.04, 25.10)

_**General Notes:**_
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._
* _Apache Zeppelin (v0.12.0) was verified at the time of creation of these instructions._

[Apache Zeppelin](https://zeppelin.apache.org/) binaries are available and can be downloaded from [here](http://zeppelin.apache.org/download.html). To use these binaries, different Java flavors can be installed on mentioned distributions.
​
## 1. Install Dependencies

```shell
export SOURCE_ROOT=/<source_root>/
```
* RHEL (8.10, 9.4, 9.6, 10.0)
  ```shell
  sudo yum install -y install wget tar
  ``` 

* SLES 15 SP7
  ```shell
  sudo zypper install -y install wget tar
  ```

* Ubuntu (22.04, 24.04, 25.04, 25.10)
  ```shell
  sudo apt-get update
  sudo apt-get -y install wget tar
  ``` 

## 2. Install Java

* With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9).
  * Download and install IBM Semeru Runtime (Java 11, 17, 21) on all above mentioned distribution (except ub25.x) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).

* With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)
  * Download and install Eclipse Adoptium Temurin Runtime (Java 11, 17, 21) from [here](https://adoptium.net/releases.html?variant=openjdk11&jvmVariant=hotspot).

* With OpenJDK 11
  * RHEL (8.10, 9.4, 9.6)
    ```bash
    sudo yum install -y java-11-openjdk-devel 
    ```
  * SLES 15 SP7
    ```bash
    sudo zypper install -y --auto-agree-with-licenses java-11-openjdk java-11-openjdk-devel
    ```
  * Ubuntu (22.04, 24.04, 25.04, 25.10)
    ```bash
    sudo apt-get install -y openjdk-11-jdk
    ```

* With OpenJDK 17
  * RHEL (8.10, 9.4, 9.6)
    ```bash
    sudo yum install -y java-17-openjdk-devel 
    ```
  * SLES 15 SP7
    ```bash
    sudo zypper install -y --auto-agree-with-licenses java-17-openjdk java-17-openjdk-devel
    ```
  * Ubuntu (22.04, 24.04, 25.04, 25.10)
    ```bash
    sudo apt-get install -y openjdk-17-jdk
    ```

* With OpenJDK 21
  * RHEL (8.10, 9.4, 9.6, 10.0)
    ```bash
    sudo yum install -y java-21-openjdk-devel
    ```
  * SLES 15 SP7
    ```bash
    sudo zypper install -y --auto-agree-with-licenses java-21-openjdk java-21-openjdk-devel
    ```
  * Ubuntu (22.04, 24.04, 25.04, 25.10)
    ```bash
    sudo apt-get install -y openjdk-21-jdk
    ```
    
_**Note:** Versions (v11.0.29+7), (17.0.17+10), (21.0.9+10) of IBM Semeru Runtime and (v11.0.29+7), (17.0.17+10), (21.0.9+10) of Adoptium Temurin Runtime were used at the time of creation of these instructions_

## 3. Set Environment Variables

```bash
export JAVA_HOME=<Path to Java>
export PATH=$JAVA_HOME/bin:$PATH
```

## 4. Start Apache Zeppelin  

Extract Apache Zeppelin binary tar to $SOURCE_ROOT and follow steps given below.
```bash
cd $SOURCE_ROOT/<Apache Zeppelin_binary_folder>/
bin/zeppelin-daemon.sh start      # Start the server
bin/zeppelin-daemon.sh status     # Check status of server
bin/zeppelin-daemon.sh stop       # Stop the server
```

 Open ```http://<ip_address>:8080/``` in your browser to access Web UI.  
  
_**Note:** In order to access Zeppelin UI through web browser, you might need to change `ZEPPELIN_ADDR` to `0.0.0.0` by `export ZEPPELIN_ADDR="0.0.0.0"`._
​
## References
- https://zeppelin.apache.org/
