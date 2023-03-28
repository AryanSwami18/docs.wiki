# Building Apache Solr

**General Notes:**      
* When following the steps below, please use a standard permission user unless otherwise specified.

* A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it.

Apache Solr binaries are available and can be downloaded from [here](https://solr.apache.org/downloads.html). To use these binaries, different Java flavors can be installed on mentioned distributions.

_**Note:** Apache Solr (v9.1.1) was verified at the time of creation of these instructions_

## Step 1: Install Dependencies
```bash
export SOURCE_ROOT=/<source_root>/
```
*   RHEL (7.8, 7.9, 8.4, 8.6, 8.7, 9.0, 9.1)
    ```shell
	sudo yum install -y git tar wget lsof
    ```

	*   With OpenJDK 11
		```shell
		sudo yum install -y git java-11-openjdk
		```
	*   With OpenJDK 17 (Except RHEL 7.x)
		```shell
		sudo yum install -y git java-17-openjdk-devel
		```

	*   With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9)
         * Download and install IBM Semeru Runtime (Java 11 and Java 17) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).


	*   With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)
         * Download and install Eclipse Adoptium Temurin Runtime (Java 11 and Java 17) from [here](https://adoptium.net/temurin/releases/) .

*   SLES (12 SP5, 15 SP4)
    ```shell
	sudo zypper install -y git tar wget gzip gawk lsof
    ```

	*   With OpenJDK 11
	    ```shell
	    sudo zypper install -y --auto-agree-with-licenses java-11-openjdk
	    ```
	*   With OpenJDK 17 (Except SLES 12 SP5)
		```shell
		sudo zypper install -y --auto-agree-with-licenses java-17-openjdk java-17-openjdk-devel
		```

	*   With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9)
         * Download and install IBM Semeru Runtime (Java 11 and Java 17) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).

	*   With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)
         * Download and install Eclipse Adoptium Temurin Runtime (Java 11 and Java 17) from [here](https://adoptium.net/temurin/releases/) .

*   Ubuntu (18.04, 20.04, 22.04, 22.10)
    ```shell
	sudo apt-get update
	sudo apt-get install -y ant git tar wget lsof
    ```

	*   With OpenJDK 11
	       ```shell
		   sudo apt-get install -y openjdk-11-jdk
	       ```
	*   With OpenJDK 17
	       ```shell
		   sudo apt-get install -y openjdk-17-jdk
	       ```

	*   With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9)
         * Download and install IBM Semeru Runtime (Java 11 and Java 17) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).

	*   With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)
         * Download and install Eclipse Adoptium Temurin Runtime (Java 11 and Java 17) from [here](https://adoptium.net/temurin/releases/) .
  

 _**Note:** At the time of creation of these build instructions, Apache Solr 9.1.1 was verified IBM Semeru Runtime Open Edition and Eclipse Adoptium Temurin Runtime version 11.0.18.0 (build 11.0.18+10) and 17.0.6.0 (build 17.0.6+10)._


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
