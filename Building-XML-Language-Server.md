# Building XML Language Server

The instructions provided below specify the steps to build [XML Language Server](https://github.com/microclimate-devops/xml-language-server) (master branch) on Linux on IBM Z for following distributions:
* RHEL (7.8, 7.9, 8.4, 8.5, 8.6)
* SLES (12 SP5, 15 SP3)
* Ubuntu (18.04, 20.04, 21.10, 22.04)

_**General Notes**_
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Build and Install XML Language Server
#### 1.1) Install Build Dependencies

* RHEL (7.8, 7.9)

  * With IBM SDK
    ```bash
    sudo yum install git java-1_8_0-ibm java-1.8.0-ibm-devel.s390x 
    ```
  
  * With OpenJDK
    ```bash
    sudo yum install git java-1.8.0-openjdk-devel
    ```
* RHEL (8.4, 8.5, 8.6)

  * With IBM SDK
    ```bash
    sudo yum install git wget
	```
    Download IBM Java 8 sdk binary from [IBM Java 8](https://developer.ibm.com/javasdk/downloads/sdk8/) and follow the instructions as per given in the link. Update JAVA_HOME and PATH accordingly.
  
  * With OpenJDK
    ```bash
    sudo yum install git java-1.8.0-openjdk-devel
    ```
	
* SLES (12 SP5, 15 SP3)

  * With IBM SDK
    ```bash
    sudo zypper install git java-1_8_0-ibm java-1_8_0-ibm-devel which
    ```
 
  * With OpenJDK
    ```bash
    sudo zypper install git java-1_8_0-openjdk-devel which
    ```
	
* Ubuntu (18.04, 20.04, 21.10, 22.04)

  * With IBM SDK
    ```bash
    sudo apt-get update
    sudo apt-get install git
    ```

    Download IBM Java 8 sdk binary from [IBM Java 8](https://developer.ibm.com/javasdk/downloads/sdk8/) and follow the instructions as per given in the link. Update JAVA_HOME and PATH accordingly.

  * With OpenJDK
    ```bash
    sudo apt-get update
    sudo apt-get install git openjdk-8-jdk
    ```
	
#### 1.2) Set the environment variables
```bash
  export SOURCE_ROOT=/<source_root>/
  export JAVA_HOME=/<path to Java>/   
  export PATH=$JAVA_HOME/bin:$PATH
```

#### 1.3) Download XML Language Server source code
```bash
cd $SOURCE_ROOT
git clone git://github.com/microclimate-devops/xml-language-server.git
cd xml-language-server
```
	
#### 1.4) Build the package
```bash
cd $SOURCE_ROOT/xml-language-server/server/xml-server
./mvnw clean package
```

## References:
- https://github.com/microclimate-devops/xml-language-server
