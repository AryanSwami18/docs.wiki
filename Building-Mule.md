# Building Mule ESB Standalone

The instructions provided below specify the steps to build Mule ESB Standalone version 3.8.3-s390x on Linux on the IBM z Systems for
* RHEL (6.9, 7.1, 7.2, 7.3)
* SLES (11 SP4, 12, 12 SP1, 12 SP2)
* Ubuntu (16.04, 16.10)

_**General Notes:**_

* When following the steps below, please use a standard permission user unless otherwise specified.
* A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it.

### 1. Install dependencies

* RHEL 6.9
  ```bash
  sudo yum install wget tar unzip git make gcc java-1.7.1-ibm java-1.7.1-ibm-devel
  ```

* RHEL (7.1, 7.2, 7.3)

  * Using IBM SDK  
    ```bash
    sudo yum install wget tar unzip git make gcc java-1.8.0-ibm.s390x java-1.8.0-ibm-devel.s390x maven
    ```

  * Using OpenJDK
    ```bash
    sudo yum install wget tar unzip git make gcc java-1.8.0-openjdk.s390x java-1.8.0-openjdk-devel.s390x maven
    ```

* SLES 11 SP4
  ```bash
  sudo zypper install wget tar unzip git make gcc java-1_7_0-ibm-devel
  ```

* SLES 12

  * Using IBM SDK
    ```bash
    sudo zypper install wget tar unzip git make gcc java-1_7_1-ibm-devel
    ```

  * Using OpenJDK
    ```bash
	sudo zypper install wget tar unzip git make gcc java-1_7_0-openjdk-devel
	```

* SLES (12 SP1, 12 SP2)

  * Using IBM SDK
    ```bash
    sudo zypper install wget tar unzip git make gcc java-1.8.0-ibm.s390x java-1.8.0-ibm-devel.s390x
    ```

  * Using OpenJDK
    ```bash
    sudo zypper install wget tar unzip git make gcc java-1_8_0-openjdk java-1_8_0-openjdk-devel
    ```

* Ubuntu (16.04, 16.10)

  * Using IBM SDK
    ```bash
    sudo apt-get update
    sudo apt-get install wget tar unzip git make gcc maven
    ```

    Install IBM Java 8

    Download IBM Java 8 SDK binary from [IBM Java 8](http://www.ibm.com/developerworks/java/jdk/linux/download.html) and follow the instructions as per the given link.

  * Using OpenJDK
    ```bash
    sudo apt-get update
    sudo apt-get install wget tar unzip git openjdk-8-jdk openjdk-8-jre make gcc maven
    ```

### 2. Install Maven (RHEL 6.9, SLES (11 SP4, 12, 12 SP1, 12 SP2))
  ```bash
    cd /<source_root>/
    wget https://archive.apache.org/dist/maven/maven-3/3.3.9/binaries/apache-maven-3.3.9-bin.tar.gz
    tar -xvzf apache-maven-3.3.9-bin.tar.gz
    export PATH=/<source_root>/apache-maven-3.3.9/bin:$PATH
  ```

### 3. Set the environment variables

  ```bash
    export JAVA_HOME=<path to java installation directory>
    export PATH=$JAVA_HOME/bin:$PATH
  ```

### 4. Checkout the Mule ESB Standalone mule-3.8.3 for s390x source
  ```bash
    cd /<source_root>/
    git clone https://github.com/linux-on-ibm-z/mule
    cd mule
    git checkout mule-3.8.3-s390x
  ```

### 5. Add the location of tls-default.conf to PATH
  ```bash
    export PATH=$PATH:/<source_root>/mule/distributions/standalone/src/main/resources/conf
  ```

### 6. Generate SSL certificate
  ```bash
    cd /<source_root>/mule/transports/ssl
    keytool -selfcert -alias Test -genkey -keystore myStore.keystore -keyalg RSA -validity 1
  ```

_**Note:** The above command will prompt for keystore password of your choice and details such as name of your organizational unit etc_

### 7. Build the code
  ```bash
    cd /<source_root>/mule/
  ```

* To build individual jar files and execute test cases run the following command
  ```bash
    mvn clean install -Pdistributions -fn
  ```

* To build without running test cases execute the following
  ```bash
    mvn clean install -Pdistributions -DskipTests -fn
  ```

_**Note:**_ 
* _On successfull build `mule-standalone-3.8.3.tar.gz` file will be created in the path `<source_root>/mule/distributions/standalone/target/mule-standalone-3.8.3.tar.gz`._
* _There are some intermittent test cases failutes, for timeout related testcases append `-Dmule.test.timeoutSecs=180` to increase timeout to 180 seconds._

### 8. Extract the mule-standalone-3.8.3 tar file and add to the path
  ```bash
    tar xzvf /<source_root>/mule/distributions/standalone/target/mule-standalone-3.8.3.tar.gz -C /<source_root>/
    export PATH=$PATH:/<source_root>/mule-standalone-3.8.3/bin
  ```

### 9. Mule requires Java Service Wrapper.

The Wrapper is available at http://wrapper.tanukisoftware.com/doc/english/download.jsp in standard and professional editions which require a [licence](https://wrapper.tanukisoftware.com/doc/english/licenseOverview.html)

Copy the wrapper binary to mule
  ```bash
    cd /<source_root>/
    wget http://wrapper.tanukisoftware.com/download/3.5.30/wrapper-linux-390-64-3.5.30-*.tar.gz
    tar -zxvf wrapper-linux-390-64-3.5.30-*.tar.gz
    cp /<source_root>/wrapper-linux-390-64-3.5.30-*/bin/wrapper /<source_root>/mule-standalone-3.8.3/lib/boot/exec
  ```

_**Note:** The `*` in the above links refer to Standard/Professional editions of the Java Service Wrapper_

### 10. Start mule server
  ```bash
    mule
  ```

_**Note:** The server starts with the below output_
  ```bash
    INFO  2016-07-01 05:47:22,192 [WrapperListener_start_runner] org.mule.module.launcher.DeploymentDirectoryWatcher:
    ++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
    + Mule is up and kicking (every 5000ms)                    +
    ++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
  ```

## Reference:
[How to deploy Mule Applications](https://docs.mulesoft.com/mule-fundamentals/v/3.8/deploying-mule-applications)