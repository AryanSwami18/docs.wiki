# Building Neo4j

The instructions provided below specify the usage of Neo4j pre built binaries, version 3.2.6 on Linux on IBM Z for following distributions:

* RHEL (6.9, 7.1, 7.2, 7.3, 7.4)
* SLES (11 SP4, 12, 12 SP1, 12 SP2)
* Ubuntu (16.04, 17.04)

_**General Notes:**_      
* _When following the steps below, please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

## Install the Build Dependencies

   * RHEL (6.9 7.1, 7.2, 7.3, 7.4)

      ```
	   sudo yum install -y wget tar 
      ```

      * With IBM SDK    
	 
	 Install IBM Java 8
	 Download IBM Java 8 sdk binary from [IBM Java 8](https://developer.ibm.com/javasdk/downloads/sdk8/) and follow the instructions as per given in the link
	 
     
      * With OpenJDK   
	 Install open JDK 9  from [Open JDK 9](https://github.com/linux-on-ibm-z/docs/wiki/Building-OpenJDK) and follow the instructions as per given in the link
   
      * With AdoptOpenjdk
      ```  
         cd /<source_root>/
         wget https://github.com/AdoptOpenJDK/openjdk9-releases/releases/download/jdk-9%2B181/OpenJDK9_s390x_Linux_jdk-9.181.tar.gz
         tar -xvzf OpenJDK9_s390x_Linux_jdk-9.181.tar.gz
     
      ```

*  SLES (11 SP4, 12, 12 SP1, 12 SP2)
   
      ```	 
	   sudo zypper install -y wget tar awk
      ```

      * With IBM SDK    
	 
	 Install IBM Java 8
	 Download IBM Java 8 sdk binary from [IBM Java 8](https://developer.ibm.com/javasdk/downloads/sdk8/) and follow the instructions as per given in the link
	 
     
      * With OpenJDK   
	 Install open JDK 9  from [Open JDK 9](https://github.com/linux-on-ibm-z/docs/wiki/Building-OpenJDK) and follow the instructions as per given in the link

      * With AdoptOpenjdk
      ```
         cd /<source_root>/
         wget https://github.com/AdoptOpenJDK/openjdk9-releases/releases/download/jdk-9%2B181/OpenJDK9_s390x_Linux_jdk-9.181.tar.gz
         tar -xvzf OpenJDK9_s390x_Linux_jdk-9.181.tar.gz
      ```
	
* Ubuntu (16.04, 17.04)
   ``` 
      sudo apt-get install -y wget tar 
   ```

   * With IBM SDK    

	 Install IBM Java 8
	 Download IBM Java 8 sdk binary from [IBM Java 8](https://developer.ibm.com/javasdk/downloads/sdk8/) and follow the instructions as per given in the link
	 
     
   * With OpenJDK   
	 Install open JDK 9  from [Open JDK 9](https://github.com/linux-on-ibm-z/docs/wiki/Building-OpenJDK) and follow the instructions as per given in the link

   * With AdoptOpenjdk
   ``` 
      cd /<source_root/
      wget https://github.com/AdoptOpenJDK/openjdk9-releases/releases/download/jdk-9%2B181/OpenJDK9_s390x_Linux_jdk-9.181.tar.gz
      tar -xvzf OpenJDK9_s390x_Linux_jdk-9.181.tar.gz
   ```  
## Set Environment variables

   ```
	 export JAVA_HOME=<path to installed java>
	 export PATH=$JAVA_HOME/bin:$PATH
   ```

## Download and unzip Neo4j pre build Binary

   ```
	 cd <source_root>
	 wget https://neo4j.com/artifact.php?name=neo4j-community-3.2.6-unix.tar.gz
	 tar -xvzf artifact.php?name=neo4j-community-3.2.6-unix.tar.gz
	 mv neo4j-community-3.2.6 neo4j
	 cd neo4j
   ```

## Running Neo4j

   ```
	cd <source_root>/neo4j/bin/
	./neo4j start | status | stop
   ```

**NOTE:** *Neo4j server will be running on `localhost:7474`.*