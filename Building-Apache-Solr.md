# Building Apache Solr

The instructions provided below specify the steps to build Apache Solr version 7.3.1 on Linux on IBM Z for following distributions:
* RHEL (6.9, 7.3, 7.4, 7.5)
* SLES (11 SP4, 12 SP3) 
* Ubuntu (16.04, 18.04) 

_**General Notes:**_ 	

* _When following the steps below please use a standard permission user unless otherwise specified._
	 
* _A directory `/<source_root>/` will be referred to in these instructions. This is a temporary writable directory anywhere you'd like to place it._

## Step 1: Building and Installing Apache Solr

#### 1.1) Install dependencies  

* RHEL 6.9

	* With IBM SDK
		```shell
		sudo yum install -y wget tar java-1.8.0-ibm-devel.s390x
		```

	* With AdoptOpenJDK 9

        ```shell  
        sudo yum install -y wget tar
        ```
      * Download and install AdoptOpenJDK 9 (With Hotspot) from [here](https://adoptopenjdk.net/nightly.html).

* RHEL (7.3, 7.4, 7.5)

	* With IBM SDK
		```shell
		sudo yum install -y wget tar java-1.8.0-ibm-devel.s390x
		```

	* With Open JDK
		```shell
		sudo yum install -y wget tar java-1.8.0-openjdk-devel.s390x
		```

	* With AdoptOpenJDK 8

        ```shell  
        sudo yum install -y wget tar
        ```
      * Download and install AdoptOpenJDK (OpenJDK8 with Eclipse OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk8-openj9#s390x_linux).
	  
	* With AdoptOpenJDK 9

        ```shell  
        sudo yum install -y wget tar
        ```
      * Download and install AdoptOpenJDK 9 (With Hotspot or with Eclipse OpenJ9) from [here](https://adoptopenjdk.net/nightly.html).

* SLES 11 SP4
	
	* With IBM SDK
	
	   Install IBM Java 8 :
      * Download and install IBM Java 8 from [here](https://developer.ibm.com/javasdk/downloads/sdk8/). 
	   
	   ```shell
	   sudo zypper install -y wget tar awk wget-openssl1
	   ```

	* With AdoptOpenJDK 9

        ```shell  
        sudo zypper install -y wget tar awk wget-openssl1
        ```
      * Download and install AdoptOpenJDK 9 (With Hotspot) from [here](https://adoptopenjdk.net/nightly.html).

* SLES 12 SP3
	
	* With IBM SDK
		```shell
		sudo zypper install -y wget tar java-1_8_0-ibm-devel
		```
	
	* With Open JDK
		```shell    
		sudo zypper install -y wget tar java-1_8_0-openjdk-devel
		```
	
	* With AdoptOpenJDK 8

        ```shell  
        sudo zypper install -y wget tar
        ```
      * Download and install AdoptOpenJDK (OpenJDK8 with Eclipse OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk8-openj9#s390x_linux).
	  
	* With AdoptOpenJDK 9

        ```shell  
        sudo zypper install -y wget tar
        ```
      * Download and install AdoptOpenJDK 9 (With Hotspot or with Eclipse OpenJ9) from [here](https://adoptopenjdk.net/nightly.html).
 
* Ubuntu (16.04, 18.04)
	
	* With IBM SDK
	 
	   Install IBM Java 8 :
      * Download and install IBM Java 8 from [here](https://developer.ibm.com/javasdk/downloads/sdk8/). 

	   ```shell    
	   sudo apt-get update	
	   sudo apt-get -y install wget ant tar
	   ```
		
	* With Open JDK	
		```shell
		sudo apt-get update	
		sudo apt-get install -y wget tar openjdk-8-jdk ant
		```

	* With AdoptOpenJDK 8

        ```shell  
        sudo apt-get update
        sudo apt-get install -y wget tar ant
        ```
      * Download and install AdoptOpenJDK (OpenJDK8 with Eclipse OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk8-openj9#s390x_linux).	
		
	* With AdoptOpenJDK 9

        ```shell  
        sudo apt-get update
        sudo apt-get install -y wget tar ant
        ```
      * Download and install AdoptOpenJDK 9 (With Hotspot or with Eclipse OpenJ9) from [here](https://adoptopenjdk.net/nightly.html).

#### 1.2) Download and Install ant 1.9.6

 * RHEL (6.9, 7.3, 7.4, 7.5) and SLES (11 SP4, 12 SP3)
 
    ```shell
     wget http://archive.apache.org/dist/ant/binaries/apache-ant-1.9.6-bin.tar.gz
     tar zxvf apache-ant-1.9.6-bin.tar.gz
     export PATH=/<source_root>/apache-ant-1.9.6/bin:$PATH
    ```
	
  _**Note:** ant version available in yum and zypper is very low version. It needs to be at least at version 1.9.6._  

#### 1.3) Download Apache Solr 7.3.1 source code

```shell
     cd /<source_root>/
     wget http://archive.apache.org/dist/lucene/solr/7.3.1/solr-7.3.1-src.tgz
     tar zxvf solr-7.3.1-src.tgz
```
  
#### 1.4) Set Environment Variables

* Set JAVA_HOME and PATH

	```shell
  	export JAVA_HOME=<path to Java installation directory>
  	export PATH=$JAVA_HOME/bin:$PATH
	```
* Set ANT Options (Only for OpenJDK)

    ```shell
	 export ANT_OPTS="-Xmx1024m -Xss1g"
	```
    
#### 1.5) Configure and make
  
  ```shell
  cd /<source_root>/solr-7.3.1/solr
  ant ivy-bootstrap
  ant compile
  ant server
  ```

## Step 2: Verification 

#### 2.1) Start Solr and create a core
  
   ```shell
   cd /<source_root>/solr-7.3.1/solr/bin
   sudo chmod a+x solr
   ./solr start
   ./solr create -c samp
   ```

#### 2.2) Expected Output 
	
   The solr start command will start the solr server on port 8983. `./solr create -c samp` command would create the samp as
  
   ```
   Created new core 'samp'
   ```

  _**Note:** If the solr create command fails due to any reason, please stop and start the solr server and then rerun the command._ 

* After starting Solr, direct your Web browser to the Solr Admin Console at: `http://HOST_IP:8983/solr/` 

### References:

http://lucene.apache.org/solr - Details of Apache Solr can be found here.
