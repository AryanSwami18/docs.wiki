# Building Apache Solr

**General Notes:**      
* When following the steps below, please use a standard permission user unless otherwise specified.

* A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it.

Apache Solr binaries are available and can be downloaded from [here](https://lucene.apache.org/solr/downloads.html). To use these binaries, different Java flavors can be installed on mentioned distributions.

#### Step 1: Install Dependencies
```bash
export SOURCE_ROOT=/<source_root>/
```
*   RHEL (7.6, 7.7, 7.8, 8.1, 8.2)

	*   With IBM SDK
		```shell
		sudo yum install -y git java-1.8.0-ibm-devel tar wget lsof
		```

	*   With AdoptOpenJDK 8
        ```shell
        sudo yum install -y git tar wget lsof
        ```
        *   Download and install AdoptOpenJDK 8 (with OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk8&jvmVariant=openj9).
	  
	*   With AdoptOpenJDK 11
        ```shell
        sudo yum install -y git tar wget lsof
        ```
        *   Download and install AdoptOpenJDK 11 (with HotSpot or OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk11).

*   SLES (12 SP5, 15 SP1, 15 SP2)
	
	*   With IBM SDK
		```shell
		sudo zypper install -y --auto-agree-with-licenses git java-1_8_0-ibm-devel tar wget gzip gawk lsof
		```
	
	*   With AdoptOpenJDK 8
        ```shell
        sudo zypper install -y git tar wget gzip gawk lsof
        ```
        *   Download and install AdoptOpenJDK 8 (with OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk8&jvmVariant=openj9).
	  
	*   With AdoptOpenJDK 11
        ```shell
        sudo zypper install -y git tar wget gzip gawk lsof
        ```
        *   Download and install AdoptOpenJDK 11 (with HotSpot or OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk11).  

*   Ubuntu (18.04, 20.04)

	*   With IBM SDK
        ```shell
        sudo apt-get update	
        sudo apt-get -y install ant git tar wget lsof
        ```
        *   Download and install IBM Java 8 from [here](https://developer.ibm.com/javasdk/downloads/sdk8/). 


	*   With AdoptOpenJDK 8
        ```shell
        sudo apt-get update
        sudo apt-get install -y ant git tar wget lsof
        ```
        *   Download and install AdoptOpenJDK 8 (with OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk8&jvmVariant=openj9).	
		
	*   With AdoptOpenJDK 11
        ```shell
        sudo apt-get update
        sudo apt-get install -y ant git tar wget lsof
        ```
        *   Download and install AdoptOpenJDK 11 (with HotSpot or OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk11).

 _**Note:** At the time of creation of these build instructions, Apache Solr was verified with `IBM JDK 8(build 8.0.6.11)`, `AdoptOpenJDK 8 with OpenJ9 (build 1.8.0_262-b10)`, 
`AdoptOpenJDK 11 with HotSpot (build 11.0.8+10)` and `AdoptOpenJDK 11 with OpenJ9 (build 11.0.8+10)`._

  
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
