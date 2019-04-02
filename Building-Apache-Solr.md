# Building Apache Solr

Below versions of Apache Solr are available in respective distributions at the time of creation of these build instructions:
* Ubuntu (16.04, 18.04) - `3.6.2`

The instructions provided below specify the steps to build Apache Solr version 8.0.0 on Linux on IBM Z for following distributions:
* RHEL (6.10, 7.4, 7.5, 7.6)
* SLES (12 SP4, 15) 
* Ubuntu (16.04, 18.04) 

_**General Notes:**_ 	

* _When following the steps below please use a standard permission user unless otherwise specified._
	 
* _A directory `/<source_root>/` will be referred to in these instructions. This is a temporary writable directory anywhere you'd like to place it._

## Step 1: Building and Installing Apache Solr

#### 1.1) Install dependencies
```
export SOURCE_ROOT=/<source_root>/
```

*   RHEL 6.10

	*   With IBM SDK
		```shell
		sudo yum install -y git java-1.8.0-ibm-devel tar wget
		```

    *   With AdoptOpenJDK 11
        ```shell
        sudo yum install -y git wget tar
        ```
        *   Download and install AdoptOpenJDK 11 (with HotSpot) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk11).

*   RHEL (7.4, 7.5, 7.6)

	*   With IBM SDK
		```shell
		sudo yum install -y git java-1.8.0-ibm-devel tar wget
		```

	*   With OpenJDK
		```shell
		sudo yum install -y git java-1.8.0-openjdk-devel tar wget
		```

	*   With AdoptOpenJDK 8
        ```shell
        sudo yum install -y git tar wget
        ```
        *   Download and install AdoptOpenJDK 8 (with HotSpot or OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk8).
	  
	*   With AdoptOpenJDK 11
        ```shell
        sudo yum install -y git tar wget
        ```
        *   Download and install AdoptOpenJDK 11 (with HotSpot or OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk11).

*   SLES (12 SP4, 15)
	
	*   With IBM SDK
		```shell
		sudo zypper install -y --auto-agree-with-licenses git java-1_8_0-ibm-devel tar wget
		```
	
	*   With OpenJDK
		```shell
		sudo zypper install -y git java-1_8_0-openjdk-devel tar wget
		```
	
	*   With AdoptOpenJDK 8
        ```shell
        sudo zypper install -y git tar wget
        ```
        *   Download and install AdoptOpenJDK 8 (with OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk8&jvmVariant=openj9#s390x_linux).
	  
	*   With AdoptOpenJDK 11
        ```shell
        sudo zypper install -y git tar wget
        ```
        *   Download and install AdoptOpenJDK 11 (with HotSpot or OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk11).

*   Ubuntu (16.04, 18.04)

	*   With IBM SDK
        ```shell
        sudo apt-get update	
        sudo apt-get -y install ant git tar wget
        ```
        *   Download and install IBM Java 8 from [here](https://developer.ibm.com/javasdk/downloads/sdk8/). 

	*   With OpenJDK	
		```shell
		sudo apt-get update	
		sudo apt-get install -y ant git openjdk-8-jdk tar wget
		```

	*   With AdoptOpenJDK 8
        ```shell
        sudo apt-get update
        sudo apt-get install -y ant git tar wget
        ```
        *   Download and install AdoptOpenJDK 8 (with HotSpot or OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk8).	
		
	*   With AdoptOpenJDK 11
        ```shell
        sudo apt-get update
        sudo apt-get install -y ant git tar wget
        ```
        *   Download and install AdoptOpenJDK 11 (with HotSpot or OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk11).

 _**Note:** At the time of creation of these build instructions, Apache Solr was verified with `IBM JDK 8(build 8.0.5.30 - pxz6480sr5fp30-20190207_01(SR5 FP30))`, `AdoptOpenJDK 8 with HotSpot (build 1.8.0_202-b08)`, `AdoptOpenJDK 8 with OpenJ9 (build 1.8.0_202-b08)`, 
`AdoptOpenJDK 11 with HotSpot (build 11.0.2+9)` and `AdoptOpenJDK 11 with OpenJ9 (build 11.0.2+9)`._


#### 1.2) Download and Install Ant 1.9.6

 *  For RHEL and SLES

    ```shell
    cd $SOURCE_ROOT
    wget http://archive.apache.org/dist/ant/binaries/apache-ant-1.9.6-bin.tar.gz
    tar zxvf apache-ant-1.9.6-bin.tar.gz
    export PATH=$SOURCE_ROOT/apache-ant-1.9.6/bin:$PATH
    ```    

#### 1.3) Download Apache Solr 8.0.0 source code

```shell
cd $SOURCE_ROOT
wget http://archive.apache.org/dist/lucene/solr/8.0.0/solr-8.0.0-src.tgz
tar zxvf solr-8.0.0-src.tgz
```
  
#### 1.4) Set Environment Variables

*   Set JAVA_HOME and PATH

	```shell
  	export JAVA_HOME=<Path to Java>
  	export PATH=$JAVA_HOME/bin:$PATH
	```

*   Set ANT_OPTS (Only for OpenJDK)

    ```shell
	export ANT_OPTS="-Xmx1024m -Xss1g"
	```
    
#### 1.5) Configure and make
  
```shell
cd $SOURCE_ROOT/solr-8.0.0
ant ivy-bootstrap
cd $SOURCE_ROOT/solr-8.0.0/solr
ant compile
ant server
```

## Step 2: Verification 

#### 2.1) Start Solr and create a core
  
```shell
cd $SOURCE_ROOT/solr-8.0.0/solr/bin
sudo chmod a+x solr
./solr start
./solr create -c sample
```

#### 2.2) Expected Output 
	
The`./solr start` command will start the Solr server on port 8983. The `./solr create -c sample` command should create a core and output:
```
Created new core 'sample'
```
Access the Solr Admin Console at: `http://HOST_IP:8983/solr/` 

### References:

[Apache Solr Homepage](http://lucene.apache.org/solr) - Details of Apache Solr can be found here.
