# Building Apache Ignite

_**General Notes:**_
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

Apache Ignite binaries are available and can be downloaded from [here](https://ignite.apache.org/download.cgi#binaries). Following are the dependencies to be installed.

_**Note:** Apache Ignite(v2.15.0) was verified at the time of creation of these instructions_

###  1. Install Java

* With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)
  * Download and install Eclipse Adoptium Temurin Runtime 8 from [here](https://github.com/AdoptOpenJDK/openjdk8-binaries/releases).
  * Download and install Eclipse Adoptium Temurin Runtime 11 or 17 from [here](https://adoptium.net/releases.html).

* With IBM Semeru Runtime

  * Download and install IBM Semeru Runtime (Java 8, 11, or 17) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).

* With OpenJDK
    * RHEL (7.8, 7.9, 8.6, 8.7, 9.0, 9.1)
      * Java 8
      ```bash
      sudo yum install -y java-1.8.0-openjdk
      ```
      * Java 11
      ```bash
      sudo yum install -y java-11-openjdk
      ```
      * Java 17 (Only on RHEL 8.X and 9.X)
      ```bash
      sudo yum install -y java-17-openjdk
      ```

    * SLES (12 SP5, 15 SP4)
      * Java 8
      ```bash
      sudo zypper install -y java-1_8_0-openjdk
      ```
      * Java 11
      ```bash
      sudo zypper install -y java-11-openjdk
      ```
      * Java 17 (Only on SLES 15 SP4)
      ```bash
      sudo zypper install -y java-17-openjdk
      ```

    * Ubuntu (20.04, 22.04, 22.10, 23.04)
      * Java 8
      ```bash
      sudo apt-get install -y openjdk-8-jre
      ```
      * Java 11
      ```bash
      sudo apt-get install -y openjdk-11-jre
      ```
      * Java 17
      ```bash
      sudo apt-get install -y openjdk-17-jre
      ```

* Install libffi library (Only for Adoptium Temurin 8 Runtime)

Temurin 8 requires `libffi.so.6` library.
```bash
cd "$SOURCE_ROOT"
wget ftp://sourceware.org/pub/libffi/libffi-3.2.1.tar.gz
tar xvfz libffi-3.2.1.tar.gz
cd libffi-3.2.1
./configure --prefix=/usr/local
make
sudo make install
sudo ldconfig /usr/local/lib /usr/local/lib64
```

* Set the Java environment
```bash
export JAVA_HOME=<path to Java installation directory>
export PATH=$JAVA_HOME/bin:$PATH
```

_**Note:** At the time of creation of these build instructions Apache Ignite was verified with Semeru 1.8.0_362, Semeru 11.0.18, Semeru 17.0.6, Temurin 1.8.0_292, Temurin 11.0.19, Temurin 17.0.7 and OpenJDK version provided in the distro package._


### 2. Start a node
To start an Ignite node, unzip binary to `$SOURCE_ROOT` and follow the steps given below.
  ```bash
  export SOURCE_ROOT=/<source_root>/
  export IGNITE_HOME=$SOURCE_ROOT/<apache_ignite_binary_folder>
  cd $SOURCE_ROOT/<apache_ignite_binary_folder>
  bin/ignite.sh
  ```

### References:
- https://ignite.apache.org/
- https://github.com/apache/ignite
- https://apacheignite.readme.io/docs/getting-started
