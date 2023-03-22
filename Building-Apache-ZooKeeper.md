# Building Apache ZooKeeper 

Below versions of Apache ZooKeeper are available in respective distributions at the time of creation of these instructions:

* Ubuntu 18.04 has `3.4.10`
* Ubuntu (20.04, 22.04) has `3.4.13`
* Ubuntu (22.10) has `3.8.0`

## _General Notes:_

* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory /<source_root>/ will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._  

Apache ZooKeeper binaries are available and can be downloaded from [here](https://zookeeper.apache.org/releases.html). To use these binaries, different Java flavors can be installed on mentioned distributions.

_**Note:** Apache ZooKeeper(v3.7.1) was verified at the time of creation of these instructions_

## 1. Install Java
* With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)
    * Download and install Eclipse Adoptium Temurin Runtime (Java 8, 11 or 17) from [here](https://adoptium.net/temurin/releases/).

* With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9)
    * Download and install IBM Semeru Runtimes (Java 8, 11 or 17) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads/)

* With OpenJDK 8

    * RHEL (7.8, 7.9, 8.4, 8.6, 8.7, 9.0, 9.1)

      ```bash
      sudo yum install -y java-1.8.0-openjdk
      ```

    * SLES (12 SP5, 15 SP4)

      ```bash
      sudo zypper install -y java-1_8_0-openjdk
      ```

    * Ubuntu (18.04, 20.04, 22.04, 22.10)

      ```bash
      sudo apt-get update
      sudo apt-get install -y openjdk-8-jdk
      ```

* With OpenJDK 11

    * RHEL (7.8, 7.9, 8.4, 8.6, 8.7)

      ```bash
      sudo yum install -y java-11-openjdk
      ```

    * SLES (12 SP5, 15 SP4)

      ```bash
      sudo zypper install -y java-11-openjdk-devel
      ```

    * Ubuntu (18.04, 20.04, 22.04, 22.10)

      ```bash
      sudo apt-get update
      sudo apt-get install -y openjdk-11-jre
      ```
      
* With OpenJDK 17

    * RHEL (8.4, 8.6, 8.7, 9.0, 9.1)

      ```bash
      sudo yum install -y java-17-openjdk
      ```

    * SLES 15 SP4

      ```bash
      sudo zypper install -y java-17-openjdk
      ```

    * Ubuntu (18.04, 20.04, 22.04, 22.10)

      ```bash
      sudo apt-get update
      sudo apt-get install -y openjdk-17-jdk
      ```
 
## Build libffi library for AdoptOpenJDK8

* Only for (ubuntu-20.04, ubuntu-22.04, ubuntu-22.10, sles-12.5, sles-15.4, rhel-9.0, rhel-9.1)

  ```bash
   wget ftp://sourceware.org/pub/libffi/libffi-3.2.1.tar.gz
   tar xvfz libffi-3.2.1.tar.gz
   cd libffi-3.2.1
   ./configure --prefix=/usr/local
   make
   sudo make install
   sudo ldconfig
   sudo ldconfig /usr/local/lib64
  ```

## 2. Set Environment Variables

```bash
export JAVA_HOME=<Path to Java>
export PATH=$JAVA_HOME/bin:$PATH
```

## 3. Start server

To start the server, extract binary tar to `/<source_root>/` and follow steps given below.

```bash
cd /<source_root>/<apache_zookeeper_binary_folder>/
mv conf/zoo_sample.cfg conf/zoo.cfg

bin/zkServer.sh start
bin/zkCli.sh
```
_**Note:**_ 
* _If encountering error message 'Starting zookeeper ... FAILED TO START', please check whether 'ps' command is enabled in bash._
* _User can rename existing sample config file or create their own zoo.cfg._

### References:

- <https://zookeeper.apache.org/>
