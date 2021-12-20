# Building Apache Solr

**ATTENTION: Please note that the verified version of this package is currently using an older version of log4j which has the security vulnerabilities. Please see [here](https://logging.apache.org/log4j/2.x/security.html) for more details.**

**General Notes:**      
* When following the steps below, please use a standard permission user unless otherwise specified.

* A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it.

Apache Solr binaries are available and can be downloaded from [here](https://solr.apache.org/downloads.html). To use these binaries, different Java flavors can be installed on mentioned distributions.

_**Note:** Apache Solr(v8.11.1) was verified at the time of creation of these instructions_

## Step 1: Install Dependencies
```bash
export SOURCE_ROOT=/<source_root>/
```
*   RHEL (7.8, 7.9, 8.2, 8.4, 8.5)
    ```shell
	sudo yum install -y git tar wget lsof
    ```

	*   With OpenJDK 11 
		```shell
		sudo yum install -y git java-11-openjdk
		```

	*   With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9)
          * Download and install IBM Semeru Runtime (Java 11) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).


	*   With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)
          * Download and install Eclipse Adoptium Temurin Runtime (Java 11) from [here](https://adoptium.net/releases.html?variant=openjdk11&jvmVariant=hotspot).

*   SLES (12 SP5, 15 SP2, 15 SP3)
    ```shell
	sudo zypper install -y git tar wget gzip gawk lsof
    ```

	*   With OpenJDK 11
	    ```shell
	    sudo zypper install -y --auto-agree-with-licenses java-11-openjdk
	    ```
	
	*   With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9)
          * Download and install IBM Semeru Runtime (Java 11) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).

	*   With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)
          * Download and install Eclipse Adoptium Temurin Runtime (Java 11) from [here](https://adoptium.net/releases.html?variant=openjdk11&jvmVariant=hotspot).  

*   Ubuntu (18.04, 20.04, 21.04, 21.10)
    ```shell
	sudo apt-get update
	sudo apt-get install -y ant git tar wget lsof
    ``` 

   *   With OpenJDK 11
       ```shell
	   sudo apt-get install -y openjdk-11-jdk
       ```

   *   With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9)
          * Download and install IBM Semeru Runtime (Java 11) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).

   *   With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)
          * Download and install Eclipse Adoptium Temurin Runtime (Java 11) from [here](https://adoptium.net/releases.html?variant=openjdk11&jvmVariant=hotspot).  

 _**Note:** At the time of creation of these build instructions, Apache Solr 8.11.1 was verified IBM Semeru Runtime Open Edition and Eclipse Adoptium Temurin Runtime version 11.0.12 (build 11.0.12+7) ._

  
## Step 2 : Set Environment Variables

*   Set JAVA_HOME and PATH

	```shell
  	export JAVA_HOME=<Path to Java>
  	export PATH=$JAVA_HOME/bin:$PATH
	```

## Step 3: Verification 

#### 3.1) Start Solr and create a core
Extract Apache Solr binary tar to `$SOURCE_ROOT` and follow steps given below. 

```shell
cd $SOURCE_ROOT/<Apache_Solr_binary_folder>/bin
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

- https://solr.apache.org/
