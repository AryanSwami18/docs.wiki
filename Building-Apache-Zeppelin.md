# Building Apache Zeppelin
​The instructions provided below specify the steps to build [Apache Zeppelin](https://github.com/apache/zeppelin) 0.11.2 on Linux on IBM Z for following distributions:

* Ubuntu (20.04)

_**General Notes:**_
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._
* _Apache Zeppelin (v0.11.2) was verified at the time of creation of these instructions._

[Apache Zeppelin](https://zeppelin.apache.org/) binaries are available and can be downloaded from [here](http://zeppelin.apache.org/download.html). To use these binaries, different Java flavors can be installed on mentioned distributions.
​
## Build and Install Apache Zeppelin

### Install Dependencies

```shell
export SOURCE_ROOT=/<source_root>/
```
* Ubuntu (20.04)
  ```shell
  sudo apt-get update
  sudo apt-get -y install wget tar
  ``` 

### Install Java

* With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9).
  * Download and install IBM Semeru Runtime (Java 11, 17, 21) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).

* With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)
  * Download and install Eclipse Adoptium Temurin Runtime (Java 11, 17, 21) from [here](https://adoptium.net/releases.html?variant=openjdk11&jvmVariant=hotspot).

* With OpenJDK 11
    ```bash
    sudo apt-get install -y openjdk-11-jdk
    ```
* With OpenJDK 17
    ```bash
    sudo apt-get install -y openjdk-17-jdk
    ```
* With OpenJDK 21
    ```bash
    sudo apt-get install -y openjdk-21-jdk
    ```
_**Note:** Versions (v11.0.24+8), (17.0.12+7), (21.0.4+7) of IBM Semeru Runtime and (v11.0.24+8), (17.0.12+7), (21.0.4+7) of Adoptium Temurin Runtime were used at the time of creation of these instructions_

### Set environment variables

```bash
export JAVA_HOME=<Path to Java>
export PATH=$JAVA_HOME/bin:$PATH
```

### Start Apache Zeppelin  

Extract Apache Zeppelin binary tar to $SOURCE_ROOT and follow steps given below.
```bash
cd $SOURCE_ROOT/<Apache Zeppelin_binary_folder>/
bin/zeppelin-daemon.sh start      # Start the server
bin/zeppelin-daemon.sh status     # Check status of server
bin/zeppelin-daemon.sh stop       # Stop the server
```

 Open ```http://<ip_address>:8080/``` in your browser to access Web UI.  
  
_**Note:**_ In order to access Zeppelin UI through web browser, you might need to change `ZEPPELIN_ADDR` to `0.0.0.0` by `export ZEPPELIN_ADDR="0.0.0.0"`.
​
## References
- https://zeppelin.apache.org/
