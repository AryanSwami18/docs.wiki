# Building Apache Solr

**General Notes:**      
* When following the steps below, please use a standard permission user unless otherwise specified.

* A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it.

Apache Solr binaries are available and can be downloaded from [here](https://solr.apache.org/downloads.html). To use these binaries, different Java flavors can be installed on mentioned distributions.

_**Note:** Apache Solr (v9.7.0) was verified at the time of creation of these instructions_

## 1. Install Dependencies
```bash
export SOURCE_ROOT=/<source_root>/
```
*   RHEL (8.8, 8.10, 9.2, 9.4)
    ```shell
	sudo yum install -y git tar wget lsof procps-ng
    ```

	*   With OpenJDK 11
		```shell
		sudo yum install -y java-11-openjdk
		```
	*   With OpenJDK 17 
		```shell
		sudo yum install -y java-17-openjdk-devel
		```
	*   With OpenJDK 21 
		```shell
		sudo yum install -y java-21-openjdk-devel
		```

	*   With Eclipse Adoptium Temurin Runtime
         * Download and install Eclipse Adoptium Temurin Runtime (Java 11, Java 17 or Java 21) from [here](https://adoptium.net/temurin/releases/).

    *   With IBM Semeru Runtime 
         * Download and install IBM Semeru Runtime (Java 11, Java 17 or Java 21) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).

*   SLES (12 SP5, 15 SP5, 15 SP6)
    ```shell
	sudo zypper install -y git tar wget gzip gawk lsof
    ```

	*   With OpenJDK 11
	    ```shell
	    sudo zypper install -y --auto-agree-with-licenses java-11-openjdk
	    ```
	*   With OpenJDK 17 (Except SLES 12 SP5)
		```shell
		sudo zypper install -y --auto-agree-with-licenses java-17-openjdk-devel
		```
    *   With OpenJDK 21 (Only for SLES 15 SP6)
		```shell
		sudo zypper install -y --auto-agree-with-licenses java-21-openjdk-devel
		```

	*   With Eclipse Adoptium Temurin Runtime
         * Download and install Eclipse Adoptium Temurin Runtime (Java 11, Java 17 or Java 21) from [here](https://adoptium.net/temurin/releases/).

    *   With IBM Semeru Runtime 
         * Download and install IBM Semeru Runtime (Java 11, Java 17 or Java 21) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).

*   Ubuntu (20.04, 22.04, 24.04)
    ```shell
	sudo apt-get update
	sudo apt-get install -y git tar wget lsof
    ```

	*   With OpenJDK 11
	       ```shell
		   sudo apt-get install -y openjdk-11-jdk
	       ```
	*   With OpenJDK 17
	       ```shell
		   sudo apt-get install -y openjdk-17-jdk
	       ```
	*   With OpenJDK 21
	       ```shell
		   sudo apt-get install -y openjdk-21-jdk
	       ```

	*   With Eclipse Adoptium Temurin Runtime
         * Download and install Eclipse Adoptium Temurin Runtime (Java 11, Java 17 or Java 21) from [here](https://adoptium.net/temurin/releases/).

    *   With IBM Semeru Runtime 
         * Download and install IBM Semeru Runtime (Java 11, Java 17 or Java 21) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).
  

 _**Note:** At the time of creation of these build instructions, Apache Solr 9.7.0 was verified with Eclipse Adoptium Temurin Runtime version 11.0.24 (build 11.0.24+8), Eclipse Adoptium Temurin Runtime version 17.0.12 (build 17.0.12+7), Eclipse Adoptium Temurin Runtime version 21.0.4 (build 21.0.4+7), IBM Semeru Runtime version 11.0.24 (build 11.0.24+8), IBM Semeru Runtime version 17.0.9 (build 17.0.9+9) and IBM Semeru Runtime version 21.0.4 (build 21.0.4+7)._


## 2. Set Environment Variables

*   Set JAVA_HOME and PATH

	```shell
  	export JAVA_HOME=<Path to Java>
  	export PATH=$JAVA_HOME/bin:$PATH
	```

## 3. Verification

#### 3.1. Start Solr and create a core
Extract Apache Solr binary tar to `$SOURCE_ROOT` and follow steps given below.

```shell
cd $SOURCE_ROOT/<Apache_Solr_binary_folder>/bin
sudo chmod a+x solr
./solr start
./solr create -c sample
```
#### 3.2. Expected Output

The`./solr start` command will start the Solr server on port 8983. The `./solr create -c sample` command should create a core and output:
```
Created new core 'sample'
```
Access the Solr Admin Console at: `http://HOST_IP:8983/solr/`

### References:

- https://solr.apache.org/
