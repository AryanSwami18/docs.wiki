# Building Apache Solr

**General Notes:**_      
* _When following the steps below, please use a standard permission user unless otherwise specified.

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it.

Apache Solr binaries are available and can be downloaded from [here](https://www.apache.org/dyn/closer.lua/lucene/solr/8.2.0/solr-8.2.0.tgz). To use these binaries, different Java flavors can be installed on mentioned distributions.

#### Step 1: Install Dependencies
```
export SOURCE_ROOT=/<source_root>/
```

*   RHEL 6.10

	*   With IBM SDK
		```shell
		sudo yum install -y git java-1.8.0-ibm-devel tar wget
		```
		
*   RHEL (7.5, 7.6, 7.7)

	*   With IBM SDK
		```shell
		sudo yum install -y git java-1.8.0-ibm-devel tar wget
		```

	*   With AdoptOpenJDK 8
        ```shell
        sudo yum install -y git tar wget
        ```
        *   Download and install AdoptOpenJDK 8 (with OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk8).
	  
	*   With AdoptOpenJDK 11
        ```shell
        sudo yum install -y git tar wget
        ```
        *   Download and install AdoptOpenJDK 11 (with HotSpot or OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk11).
		
*   RHEL 8.0

	*   With IBM SDK
		```shell
		sudo yum install -y git tar wget
		```
		
		* Download IBM Java 8 SDK binary from [IBM Java 8](https://developer.ibm.com/javasdk/downloads/sdk8/) and follow the instructions as per the given link.

    *   With AdoptOpenJDK 8
        ```shell
        sudo yum install -y git wget tar
        ```
		
        *   Download and install AdoptOpenJDK 8 (with OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk8&jvmVariant=openj9#s390x_linux).
		
	*   With AdoptOpenJDK 11
        ```shell
        sudo yum install -y git tar wget
        ```
		
        *   Download and install AdoptOpenJDK 11 (with HotSpot or OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk11).

*   SLES (12 SP4, 15, 15 SP1)
	
	*   With IBM SDK
		```shell
		sudo zypper install -y --auto-agree-with-licenses git java-1_8_0-ibm-devel tar wget gzip awk
		```
	
	*   With AdoptOpenJDK 8
        ```shell
        sudo zypper install -y git tar wget gzip awk
        ```
        *   Download and install AdoptOpenJDK 8 (with OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk8&jvmVariant=openj9#s390x_linux).
	  
	*   With AdoptOpenJDK 11
        ```shell
        sudo zypper install -y git tar wget gzip awk
        ```
        *   Download and install AdoptOpenJDK 11 (with HotSpot or OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk11).

	*   With OpenJDK 11
        ```shell
        sudo zypper install -y git tar wget gzip awk java-11-openjdk java-11-openjdk-devel
        ```
*   Ubuntu (16.04, 18.04, 19.04)

	*   With IBM SDK
        ```shell
        sudo apt-get update	
        sudo apt-get -y install ant git tar wget
        ```
        *   Download and install IBM Java 8 from [here](https://developer.ibm.com/javasdk/downloads/sdk8/). 


	*   With AdoptOpenJDK 8
        ```shell
        sudo apt-get update
        sudo apt-get install -y ant git tar wget
        ```
        *   Download and install AdoptOpenJDK 8 (with OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk8).	
		
	*   With AdoptOpenJDK 11
        ```shell
        sudo apt-get update
        sudo apt-get install -y ant git tar wget
        ```
        *   Download and install AdoptOpenJDK 11 (with HotSpot or OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk11).

 _**Note:** At the time of creation of these build instructions, Apache Solr was verified with `IBM JDK 8(build 8.0.5.36)`, `AdoptOpenJDK 8 with OpenJ9 ( 1.8.0_222-b10)`, 
`AdoptOpenJDK 11 with HotSpot (build  11.0.4+11)` and `AdoptOpenJDK 11 with OpenJ9 (build  11.0.4+11)`._

  
#### Step 2 : Set Environment Variables

*   Set JAVA_HOME and PATH

	```shell
  	export JAVA_HOME=<Path to Java>
  	export PATH=$JAVA_HOME/bin:$PATH
	```

## Step 3: Verification 

#### 3.1) Start Solr and create a core
Extract Apache Solr binary tar to `$SOURCE_ROOT` and follow steps given below.
  
```shell
cd $SOURCE_ROOT/<Apache_Solr_binary_folder>/solr/bin
sudo chmod a+x solr
./solr start
./solr create -c sample
```

#### 3.2) Expected Output 

The`./solr start` command will start the Solr server on port 8983. The `./solr create -c sample` command should create a core and output:
```
Created new core 'sample'
```
Access the Solr Admin Console at: `http://HOST_IP:8983/solr/` 

### References:

[Apache Solr Homepage](http://lucene.apache.org/solr) - Details of Apache Solr can be found here.
