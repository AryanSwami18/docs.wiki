# Building Neo4j

_**General Notes:**_      
* _When following the steps below, please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

Neo4j binaries are available and can be downloaded from [here](https://neo4j.com/download/). To use these binaries, different Java flavors can be installed on mentioned distributions.

##  Step 1: Install Java

* RHEL 6.10

   * With IBM SDK    
     ```shell
     sudo yum install -y java-1.8.0-ibm java-1.8.0-ibm-devel 
     ```
   * With AdoptOpenJDK 11

      * Download and install AdoptOpenJDK 11 (With Hotspot) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk11&jvmVariant=hotspot#s390x_linux). 

* RHEL (7.4, 7.5, 7.6)

   * With IBM SDK    
     ```shell
     sudo yum install -y java-1.8.0-ibm java-1.8.0-ibm-devel 
     ```

   * With AdoptOpenJDK 8
      * Download and install AdoptOpenJDK 8 (With Hotspot or Eclipse OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk8&jvmVariant=hotspot#s390x_linux). 

   * With AdoptOpenJDK 11

      * Download and install AdoptOpenJDK 11 (With Hotspot or Eclipse OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk11&jvmVariant=hotspot#s390x_linux). 

*  SLES 12 SP4
   
   * With IBM SDK    
     ```shell
     sudo zypper install -y java-1_8_0-ibm java-1_8_0-ibm-devel
     ```
   * With AdoptOpenJDK 8

      * Download and install AdoptOpenJDK 8 (With Hotspot or Eclipse OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk8&jvmVariant=hotspot#s390x_linux). 

   * With AdoptOpenJDK 11

      * Download and install AdoptOpenJDK 11 (With Hotspot or Eclipse OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk11&jvmVariant=hotspot#s390x_linux). 

*  SLES 15 
   * With IBM SDK    
     ```shell
     sudo zypper install -y java-1_8_0-ibm java-1_8_0-ibm-devel
     ```
   * With AdoptOpenJDK 8

      * Download and install AdoptOpenJDK 8 (With Eclipse OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk8&jvmVariant=hotspot#s390x_linux). 

   * With AdoptOpenJDK 11

      * Download and install AdoptOpenJDK 11 (With Hotspot or Eclipse OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk11&jvmVariant=hotspot#s390x_linux).
	
* Ubuntu (16.04, 18.04)
   * With IBM SDK    
      * Download and install IBM Java 8 from [here](https://developer.ibm.com/javasdk/downloads/sdk8/).
   * With AdoptOpenJDK 8
      * Download and install AdoptOpenJDK 8 (With Hotspot or Eclipse OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk8&jvmVariant=hotspot#s390x_linux). 

   * With AdoptOpenJDK 11
      * Download and install AdoptOpenJDK 11 (With Hotspot or Eclipse OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk11&jvmVariant=hotspot#s390x_linux).

## Step 2: Set Environment variables

   ```shell
     export SOURCE_ROOT=/<source_root>/
	 export JAVA_HOME=<path to installed java>
	 export PATH=$JAVA_HOME/bin:$PATH
   ```

## Step 3: Start server
To start the server, extract binary tar to `$SOURCE_ROOT` and follow steps given below.

   ```shell
	 cd $SOURCE_ROOT/<Neo4j_binary_folder>/
	 bin/neo4j start | status | stop
   ```

### References:
https://neo4j.com/