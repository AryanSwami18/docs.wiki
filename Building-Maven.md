# Building Maven

Below versions of Maven are available in respective distributions at the time of this recipe creation:

*    Ubuntu 16.04 has `3.3.9`
*    Ubuntu 16.10 has `3.3.9`

The instructions provided below specify the steps to build Maven version 3.5.0 on Linux on the IBM z Systems for following distributions:
*	RHEL (6.9, 7.1, 7.2, 7.3)
*	SLES (11 SP4, 12, 12 SP1, 12 SP2)
*	Ubuntu (16.04, 16.10)

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._
	 
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

### Obtain pre-built dependencies

1. Use the following commands to obtain dependencies

    * RHEL (6.9, 7.1, 7.2, 7.3)     

    ```shell
    sudo yum install java-1.7.1-ibm-devel tar wget
    ```
	
    * SLES (11 SP4, 12, 12 SP1, 12 SP2)       
    
    ```shell
    sudo zypper install java-1_7_1-ibm-devel tar wget
    ```
    
    * Ubuntu (16.04, 16.10)     
        
    ```shell
    sudo apt-get update
    sudo apt-get install tar wget maven
    ```

2. Install IBM Java 8 **( For Ubuntu 16.04/16.10 Only )**

    Download IBM Java 8 sdk binary from [IBM Java 8](https://developer.ibm.com/javasdk/downloads/sdk8/) and follow the instructions as per given in the link.
  
3. Create a temporary installation directory 

    ```shell
    mkdir /<source_root>
    cd /<source_root>/
    export WORK_DIR=`pwd`
    ```

4. Maven 3.0.5 or later is required to build Maven 3.5.0.**(For RHEL and SLES Only)**
    
    ```shell
    cd /<source_root>/
	wget http://www.eu.apache.org/dist/maven/maven-3/3.3.9/binaries/apache-maven-3.3.9-bin.tar.gz
	tar -xvzf apache-maven-3.3.9-bin.tar.gz
	export PATH=$PATH:/<source_root>/apache-maven-3.3.9/bin/
    ```
	
### Product Build - Maven

1. Set environment variables and working directory

    * RHEL (6.9, 7.1, 7.2, 7.3)
  
    ```shell
    export JAVA_HOME=/usr/lib/jvm/java
    ```
  
    * SLES (11 SP4, 12, 12 SP1, 12 SP2)
  
    ```shell
    export JAVA_HOME=/usr/lib64/jvm/java
    ```
    
    * Ubuntu (16.04, 16.10)
    
    ```shell
    export JAVA_HOME=<path-to-java-installation-directory>    
    ```     
  
    ```shell
    export M3_HOME=$WORK_DIR/maven
    export PATH=$JAVA_HOME/bin:$PATH
    ```
	
2. Download the required Maven source code

    ```shell
    cd $WORK_DIR
    wget https://archive.apache.org/dist/maven/maven-3/3.5.0/source/apache-maven-3.5.0-src.tar.gz
    tar -zxvf apache-maven-3.5.0-src.tar.gz
    ```
	
3. Build Maven (Using existing maven)

    ```shell
    cd $WORK_DIR/apache-maven-3.5.0
    mvn -DdistributionTargetDir="$M3_HOME" clean install
    ```
    On completion of a successful build, a "BUILD SUCCESS" message is shown.
  
    Tests are run as part of the build and should all pass. Test reports can be found under:    
    `$WORK_DIR/apache-maven-3.5.0/<module>/target/surefire-reports`

4. Set PATH to newly installed maven

    ```shell
    export PATH=$M3_HOME/bin:$PATH
    ```

5. Verify the build

    The following commands should display the version of Maven that has been built and output usage information.

    ```shell    
    mvn --version
    mvn --help
    ```

6. Install Maven

    The above build creates a Maven installation at $M3_HOME i.e. `$WORK_DIR/maven`. This may then be moved to an alternative location as desired.
  
    If the installation is moved then M3_HOME and PATH variables will need to be updated accordingly.

    The installation may be verified by running the same commands that were used to verify the build (in the previous step).
	

7. _[Optional]_ Clean up

    Once you have a copy of the Maven installation outside $WORK_DIR then $WORK_DIR may be deleted.
  


### References:

http://maven.apache.org/

http://maven.apache.org/guides/development/guide-building-maven.html
