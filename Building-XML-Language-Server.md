# Building XML Language Server

The instructions provided below specify the steps to build [XML Language Server](https://github.com/microclimate-devops/xml-language-server) (master branch) on Linux on IBM Z for following distributions:
* RHEL (7.8, 7.9, 8.6, 8.7, 9.0, 9.1)
* SLES (12 SP5, 15 SP4)
* Ubuntu (20.04, 22.04, 22.10)

_**General Notes**_
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Build and Install XML Language Server
#### 1.1) Install Build Dependencies

* RHEL (7.8, 7.9, 8.6, 8.7, 9.0, 9.1)
    ```bash
    sudo yum install git wget curl unzip
    ```

* SLES 12 SP5
    ```bash
    sudo zypper install git wget curl libnghttp2-devel unzip
    ```

* SLES 15 SP4
    ```bash
    sudo zypper install git wget curl unzip
    ```

* Ubuntu (20.04, 22.04, 22.10)
    ```bash
    sudo apt-get update
    sudo apt-get install git wget curl unzip
    ```

#### 1.2) Download and Install Java 17
 * With OpenJDK17 (_*Note:*_ Some older distros does not have OpenJDK17 in their repo. In that case user could consider building it from source or could consider using IBM Semeru/Eclipse Adoptium Temurin runtimes alternatives instead.)
    * RHEL (8.6, 8.7, 9.0, 9.1)
    ```bash
    sudo yum install java-17-openjdk
    ```
    * SLES (15 SP4)
    ```bash
    sudo zypper install java-17-openjdk
    ```
    * Ubuntu (20.04, 22.04, 22.10)
    ```bash
    sudo apt-get install openjdk-17-jdk
    ```
    
 * With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9)
    * Download and install IBM Semeru Runtime (Java 17) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads/).
    ```bash
    cd $SOURCE_ROOT
    curl -SL -o semeru.tar.gz https://github.com/ibmruntimes/semeru17-binaries/releases/download/jdk-17.0.6%2B10_openj9-0.36.0/ibm-semeru-open-jdk_s390x_linux_17.0.6_10_openj9-0.36.0.tar.gz
    sudo mkdir -p /opt/java-semeru
    sudo tar -zxvf  semeru.tar.gz -C /opt/java-semeru/ --strip-components 1
    rm -rf semeru.tar.gz
    ```
    
  * With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)
    * Download and install Eclipse Adoptium Temurin Runtime (Java 17) from [here](https://adoptium.net/temurin/releases/?version=17).
    ```bash
    cd $SOURCE_ROOT
    curl -SL -o adoptium_temurin.tar.gz https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.7%2B7/OpenJDK17U-jdk_s390x_linux_hotspot_17.0.7_7.tar.gz
    sudo mkdir -p /opt/java-temurin
    sudo tar -zxvf  adoptium_temurin.tar.gz -C /opt/java-temurin/ --strip-components 1
    rm -rf adoptium_temurin.tar.gz
    ```

#### 1.3) Set the environment variables
 * With OpenJDK17
   ```bash
   export JAVA_HOME=/<path to OpenJDK17 installation dir>/
   export PATH=$JAVA_HOME/bin:$PATH
   ```

 * With IBM Semeru Runtime
   ```bash
   export JAVA_HOME=/opt/java-semeru
   export PATH=$JAVA_HOME/bin:$PATH
   ```

 * With Eclipse Adoptium Temurin Runtime
   ```bash
   export JAVA_HOME=/opt/java-temurin
   export PATH=$JAVA_HOME/bin:$PATH
   ```

#### 1.4) Download XML Language Server source code
```bash
cd $SOURCE_ROOT
git clone https://github.com/microclimate-devops/xml-language-server.git
```
	
#### 1.5) Build the package
```bash
cd $SOURCE_ROOT/xml-language-server/server/xml-server
./mvnw clean package
```

## References:
- https://github.com/microclimate-devops/xml-language-server
