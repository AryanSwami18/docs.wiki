# Building Neo4j

The instructions provided below specify the usage of Neo4j pre built binaries, version 3.3.3 on Linux on IBM Z for following distributions:

* RHEL (6.9, 7.3, 7.4)
* SLES (11 SP4, 12 SP2, 12 SP3)
* Ubuntu (16.04, 17.10, 18.04)

_**General Notes:**_      
* _When following the steps below, please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

##  Step 1: Install the Build Dependencies

* RHEL (6.9, 7.3, 7.4)

   * With IBM SDK    
     ```shell
     sudo yum install -y wget tar java-1.8.0-ibm java-1.8.0-ibm-devel 
     ```

   * With AdoptOpenJDK 9

     ```shell  
     sudo yum install -y wget tar
     ```
      * Download and install AdoptOpenJDK 9 from [here](https://adoptopenjdk.net/releases.html?variant=openjdk9#s390x_linux). 

*  SLES 11 SP4
   
   * With IBM SDK    
     ```shell
     sudo zypper install -y wget tar awk 
     ```
      * Download and install IBM Java 8 from [here](https://developer.ibm.com/javasdk/downloads/sdk8/). 

   * With AdoptOpenJDK 9

     ```shell  
     sudo zypper install -y wget tar awk wget-openssl1 curl-openssl1
     ```
      * Download and install AdoptOpenJDK 9 from [here](https://adoptopenjdk.net/releases.html?variant=openjdk9#s390x_linux). 

*  SLES (12 SP2, 12 SP3)
   
   * With IBM SDK    
     ```shell
     sudo zypper install -y wget tar awk java-1_8_0-ibm java-1_8_0-ibm-devel
     ```

   * With AdoptOpenJDK 9

     ```shell  
     sudo zypper install -y wget tar awk
     ```
      * Download and install AdoptOpenJDK 9 from [here](https://adoptopenjdk.net/releases.html?variant=openjdk9#s390x_linux). 
	
* Ubuntu (16.04, 17.10, 18.04)
   * With IBM SDK    
     ```shell
     sudo apt-get update
     sudo apt-get install -y wget tar 
     ```
      * Download and install IBM Java 8 from [here](https://developer.ibm.com/javasdk/downloads/sdk8/).

   * With AdoptOpenJDK 9

     ```shell  
     sudo apt-get update
     sudo apt-get install -y wget tar 
     ```
      * Download and install AdoptOpenJDK 9 from [here](https://adoptopenjdk.net/releases.html?variant=openjdk9#s390x_linux). 

## Step 2: Set Environment variables

   ```shell
	 export JAVA_HOME=<path to installed java>
	 export PATH=$JAVA_HOME/bin:$PATH
   ```

## Step 3: Download and unzip Neo4j pre build Binary

   ```shell
	 cd /<source_root>/
	 wget https://neo4j.com/artifact.php?name=neo4j-community-3.3.3-unix.tar.gz
	 tar -xvzf artifact.php?name=neo4j-community-3.3.3-unix.tar.gz
	 mv neo4j-community-3.3.3 neo4j
	 cd neo4j
   ```

## Step 4: Running Neo4j

   ```shell
	 cd /<source_root>/neo4j/bin/
	 ./neo4j start | status | stop
   ```

### References:
https://neo4j.com/