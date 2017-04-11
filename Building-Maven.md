# Building Maven

Below versions of Maven are available in respective distributions at the time of this recipe creation:

*    Ubuntu 16.04 has `3.3.9`

The instructions provided below specify the steps to build Maven version 3.3.9 on Linux on the IBM z Systems for RHEL 6.7/7.1/7.2, SLES 11 SP3/12/12 SP1.

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._
	 
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

### Obtain pre-built dependencies

1. Use the following commands to obtain dependencies

    For RHEL 7.1/7.2

    ```shell
    sudo yum install ant java-1.7.1-ibm-devel tar wget
    ```
	
    For RHEL 6.7

    ```shell
    sudo yum install java-1.7.1-ibm-devel tar wget
    ```
	
    For SLES 12/12-SP1

    ```shell
    sudo zypper install ant java-1_7_1-ibm-devel tar wget
    ```
	
    For SLES 11-SP3

    ```shell
    sudo zypper install java-1_7_0-ibm-devel tar wget
    ```

    Note: Ant is not listed for SLES 11-SP3 or RHEL 6.7 as they provide an older version of Ant than is required to build Maven. Hence for SLES 11-SP3 and RHEL 6.7, Ant is installed in a subsequent step below.
  
2. Create a temporary installation directory 

    ```shell
    mkdir /<source_root>
    cd /<source_root>/
    export WORK_DIR=`pwd`
    ```

3. For **SLES 11-SP3 and RHEL 6.7** install appropriate version of Ant 

    ```shell
    cd $WORK_DIR
    wget http://archive.apache.org/dist/ant/binaries/apache-ant-1.9.4-bin.tar.gz
    tar -zxvf apache-ant-1.9.4-bin.tar.gz
    export PATH=$WORK_DIR/apache-ant-1.9.4/bin:$PATH
    ```
	
### Product Build - Maven

1. Set environment variables and working directory

    For **RHEL 7.1/7.2 and RHEL 6.7**
  
    ```shell
    export JAVA_HOME=/usr/lib/jvm/java
    ```
  
    For **SLES 12/12-SP1 and SLES 11-SP3**
  
    ```shell
    export JAVA_HOME=/usr/lib64/jvm/java
    ```
  
    For **RHEL 7.1/7.2, RHEL 6.7, SLES 12/12-SP1 and SLES 11-SP3**
  
    ```shell
    export M2_HOME=$WORK_DIR/maven
    export PATH=$JAVA_HOME/bin:$PATH:$M2_HOME/bin
    ```
	
2. Download the required Maven source code

    ```shell
    cd $WORK_DIR
    wget http://apache.cs.utah.edu/maven/maven-3/3.3.9/source/apache-maven-3.3.9-src.tar.gz 
    tar -zxvf apache-maven-3.3.9-src.tar.gz
    ```
	
3. Build Maven (using Ant)

    ```shell
    cd $WORK_DIR/apache-maven-3.3.9
    ant
    ```
    On completion of a successful build, a "BUILD SUCCESSFUL" message is output by Ant.
  
    Tests are run as part of the build and should all pass. Test reports can be found under:    
    `$WORK_DIR/apache-maven-3.3.9/maven-compat/target/surefire-reports`


4. Verify the build

    The following commands should display the version of Maven that has been built and output usage information.

    ```shell
    mvn --version
    mvn --help
    ```

5. Install Maven

    The above build creates a Maven installation at $M2_HOME i.e. `$WORK_DIR/maven`. This may then be moved to an alternative location as desired.
  
    If the installation is moved then M2_HOME and PATH variables will need to be updated accordingly.

    The installation may be verified by running the same commands that were used to verify the build (in the previous step).
	

6. _[Optional]_ Clean up

    Once you have a copy of the Maven installation outside $WORK_DIR then $WORK_DIR may be deleted.
  
#### Known Issues:
* Based on speed of your processor build time may vary. By default *timeout* is set to "600000"ms in build.xml. Due to this you may face timeout issue. You can solve it by editing timeout to required value.

* If you get an OutofMemoryError during bootstrap, try setting environment variable ANT_OPTS to provide more memory, e.g.

  ```shell
  export ANT_OPTS="-Xmx1024m -Xms1024m"
  ```


### References:

http://maven.apache.org/ - The Maven website

http://maven.apache.org/guides/development/guide-building-maven.html - Further information on building ANTLR using Maven
