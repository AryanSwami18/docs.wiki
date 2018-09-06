# Building Mule ESB Standalone

The instructions provided below specify the steps to build Mule ESB Standalone version 3.9.1 on Linux on IBM Z for the following distributions:
* RHEL (7.3, 7.4, 7.5)
* SLES (12 SP3)
* Ubuntu (16.04, 18.04)

_**General Notes:**_

* When following the steps below, please use a standard permission user unless otherwise specified.
* A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it.

### 1. Install dependencies

* RHEL (7.3, 7.4, 7.5)

  * Using IBM SDK  
    ```bash
    sudo yum install wget tar unzip git make gcc java-1.8.0-ibm.s390x java-1.8.0-ibm-devel.s390x
    ```

  * Using OpenJDK
    ```bash
    sudo yum install wget tar unzip git make gcc java-1.8.0-openjdk.s390x java-1.8.0-openjdk-devel.s390x
    ```

* SLES (12 SP3)

  * Using IBM SDK
    ```bash
    sudo zypper install wget tar unzip git make gcc java-1.8.0-ibm.s390x java-1.8.0-ibm-devel.s390x
    ```

  * Using OpenJDK
    ```bash
    sudo zypper install wget tar unzip git make gcc java-1_8_0-openjdk java-1_8_0-openjdk-devel
    ```

* Ubuntu (16.04, 18.04)

  * Using IBM SDK
    ```bash
    sudo apt-get update
    sudo apt-get install wget tar unzip git make gcc maven
    ```

    Install IBM Java 8

    Download IBM Java 8 SDK binary from [IBM Java 8](https://developer.ibm.com/javasdk/downloads/sdk8/) and follow the instructions as per the given link.

  * Using OpenJDK
    ```bash
    sudo apt-get update
    sudo apt-get install wget tar unzip git openjdk-8-jdk openjdk-8-jre make gcc maven
    ```

### 2. Install Maven (RHEL , SLES)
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

### 4. Prepare the mule source
* Checkout the Mule ESB Standalone mule-3.9.1
 ```bash
    cd /<source_root>/
    git clone https://github.com/mulesoft/mule.git
    cd mule
    git checkout mule-3.9.1
```
    
* Modify `core/pom.xml`
  ```diff
  @@ -191,7 +191,7 @@
    <dependency>
             <groupId>org.mule.common</groupId>
             <artifactId>mule-common</artifactId>
  -            <version>3.9.1</version>
  +            <version>3.9.0</version>
             <exclusions>
                 <exclusion>
                     <groupId>com.fasterxml.jackson.core</groupId>
  ```
    
* Modify `distributions/standalone/assembly-whitelist.txt`
  ```diff
  @@ -111,7 +111,7 @@
    # /lib/mule
    #
     /mule-standalone-${productVersion}/lib/mule
  -  /mule-standalone-${productVersion}/lib/mule/mule-common-3.9.1.jar
  +  /mule-standalone-${productVersion}/lib/mule/mule-common-3.9.0.jar
     /mule-standalone-${productVersion}/lib/mule/mule-core-${productVersion}-tests.jar
     /mule-standalone-${productVersion}/lib/mule/mule-core-${productVersion}.jar
     /mule-standalone-${productVersion}/lib/mule/mule-extensions-annotations-1.0.0-alpha-1.jar
  ```
  
* Modify `distributions/standalone/src/main/resources/bin/mule`
  ```diff
  @@ -269,6 +269,9 @@ do
         '9000/800')
             DIST_ARCH="parisc"
             break;;
  +       's390x')
  +            DIST_ARCH="s390x"
  +            break;;
         *)
             echo "Your machine's hardware type (uname $UNAME_PROC_OPTION) was not recognized by the Service Wrapper as a supported platform."
             echo "Please report this message along with your machine's processor/architecture."

  ```

* Modify `modules/db/pom.xml`
  ```diff
  @@ -77,7 +77,7 @@
         <dependency>
             <groupId>org.mule.common</groupId>
             <artifactId>mule-common</artifactId>
  -            <version>3.9.1</version>
  +            <version>3.9.0</version>
         </dependency>

         <dependency>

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
* _On successfull build `mule-standalone-3.9.1.tar.gz` file will be created in the path `<source_root>/mule/distributions/standalone/target/`._
* _There are some intermittent test cases failutes, for timeout related testcases append `-Dmule.test.timeoutSecs=180` to increase timeout to 180 seconds._

### 8. Extract the mule-standalone-3.9.1 tar file and add to the path
  ```bash
    tar xzvf /<source_root>/mule/distributions/standalone/target/mule-standalone-3.9.1.tar.gz -C /<source_root>/
    export PATH=$PATH:/<source_root>/mule-standalone-3.9.1/bin
  ```

### 9. Mule requires Java Service Wrapper.

The Wrapper is available at http://wrapper.tanukisoftware.com/doc/english/download.jsp in standard and professional editions which require a [licence](https://wrapper.tanukisoftware.com/doc/english/licenseOverview.html)

Copy the wrapper binary to mule
  ```bash
    cd /<source_root>/
    wget http://wrapper.tanukisoftware.com/download/3.5.35/wrapper-linux-390-64-3.5.35-*.tar.gz
    tar -zxvf wrapper-linux-390-64-3.5.35-*.tar.gz
    cp /<source_root>/wrapper-linux-390-64-3.5.35-*/bin/wrapper /<source_root>/mule-standalone-3.9.1/lib/boot/exec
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
[How to deploy Mule Applications](https://docs.mulesoft.com/mule-fundamentals/v/3.9/deploying-mule-applications)