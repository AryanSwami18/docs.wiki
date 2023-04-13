# Building Neo4j

_**General Notes:**_      
* _When following the steps below, please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

Neo4j binaries are available and can be downloaded from [here](https://neo4j.com/download-center/). To use these binaries, different Java flavors can be installed on mentioned distributions.

_**Note:** Neo4j(v5.6.0) was verified at the time of creation of these instructions_

##  Step 1: Install Java

* RHEL (7.8, 7.9, 8.4, 8.6, 8.7, 9.0, 9.1)

   * With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)
      * Download and install Eclipse Adoptium Temurin Runtime (Java 17) from [here](https://adoptium.net/releases.html?variant=openjdk17&jvmVariant=hotspot).
    
   * With OpenJDK17(8.4, 8.6, 8.7, 9.0, 9.1)
   ```
        sudo yum install -y java-17-openjdk-devel
   ```
  
* Ubuntu (18.04, 20.04, 22.04, 22.10)

   * With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)
      * Download and install Eclipse Adoptium Temurin Runtime (Java 17) from [here](https://adoptium.net/releases.html?variant=openjdk17&jvmVariant=hotspot).
    
   * With OpenJDK17
   ```
        sudo apt-get update
        sudo apt-get install -y openjdk-17-jdk
   ```  
	  
* SLES (12 SP5, 15 SP4)

   * With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)
      * Download and install Eclipse Adoptium Temurin Runtime (Java 17) from [here](https://adoptium.net/releases.html?variant=openjdk17&jvmVariant=hotspot).
    
   * With OpenJDK17(15 SP4 only)
   ```
        sudo zypper install -y java-17-openjdk-devel
   ```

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
