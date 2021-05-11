# Building Apache Camel

#### _General Notes:_
* _When following the steps below please use a standard permission user unless otherwise specified._

[Apache Camel](https://camel.apache.org/) binary releases are available [here](https://camel.apache.org/releases/release-3.9.0/). To use these binaries, different Java flavors can be installed on mentioned distributions.

#### 1. Install Java
	
* RHEL (7.7, 7.8, 7.9, 8.1, 8.2)

  * With Open JDK:
    ```
    sudo yum install -y java-11-openjdk java-11-openjdk-devel maven
    ```
  * With AdoptOpenJDK 11
    ```shell
    sudo yum install -y wget tar maven
	```
	* Download and install AdoptOpenJDK 11 (with HotSpot or OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk11).

* SLES (12 SP5, 15 SP2)

  * With Open JDK:
    ```
    sudo zypper install -y  java-11-openjdk java-11-openjdk-devel maven
    ```
  * With AdoptOpenJDK 11
    ```shell
    sudo zypper install -y wget tar maven
	```
	* Download and install AdoptOpenJDK 11 (with HotSpot or OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk11).


* Ubuntu (18.04, 20.04)

  * With Open JDK
    ```
    sudo apt-get update
    sudo apt-get install -y openjdk-11-jdk maven
    ```
	
  * With AdoptOpenJDK 11
    ```shell
    sudo apt-get -y install wget tar maven
	```
	* Download and install AdoptOpenJDK 11 (with HotSpot or OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk11).

#### 2. Set environment variables

  ```bash
  export JAVA_HOME=<path to java>
  export PATH=$JAVA_HOME/bin:$PATH
  ```

#### 3. Use required camel jars
To use the camel binary in your Apache Maven pom.xml, import the Camel Bill of Materials (BOM) and then include the camel-core and any other components needed as mentioned [here](https://camel.apache.org/releases/release-3.9.0/). There are also few [examples](https://github.com/apache/camel-examples/tree/main/examples#readme) available to refer.

_Note:_ Apache Component references provides various references that offers services for messaging, sending data, notifications and various other services that can not only resolve easy messaging and transferring data but also provide securing of data. However few components such as Deep Java Library, camel-kudu are not supported on s390x.

If you want to build camel from source, refer official [documentation](https://camel.apache.org/manual/latest/building.html)

## References:
http://camel.apache.org/
https://camel.apache.org/components/latest/
https://camel.apache.org/docs/
https://camel.apache.org/releases/release-3.9.0/
