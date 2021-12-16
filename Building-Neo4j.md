# Building Neo4j

**ATTENTION: Please note that the verified version of this package is currently using an older version of log4j which has the security vulnerabilities. Please see [here](https://logging.apache.org/log4j/2.x/security.html) for more details.**

_**General Notes:**_      
* _When following the steps below, please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

Neo4j binaries are available and can be downloaded from [here](https://neo4j.com/download/). To use these binaries, different Java flavors can be installed on mentioned distributions.

_**Note:** Neo4j(v4.3.3) was verified at the time of creation of these instructions_

##  Step 1: Install Java

* RHEL (7.8, 7.9, 8.2, 8.3, 8.4)

   * With AdoptOpenJDK 11
      * Download and install AdoptOpenJDK 11 (Eclipse HotSpot) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk11#s390x_linux).
  
* Ubuntu (18.04, 20.04, 21.04)

   * With AdoptOpenJDK 11
      * Download and install AdoptOpenJDK 11 (Eclipse HotSpot) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk11#s390x_linux).  
	  
* SLES (12 SP5, 15 SP2, 15 SP3)

   * With AdoptOpenJDK 11
      * Download and install AdoptOpenJDK 11 (Eclipse HotSpot) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk11#s390x_linux).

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
	 bin/neo4j start
	 bin/neo4j status 
	 bin/neo4j stop
   ```

### References:
- https://neo4j.com/
