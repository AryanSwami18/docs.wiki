# Building Apache Kafka

The instructions provided below specify the steps to build Apache Kafka 1.1.0 on Linux on IBM Z for following distributions:

*	RHEL (6.9, 7.3, 7.4, 7.5)  
*	SLES (11 SP4, 12 SP3)  
*	Ubuntu (16.04, 18.04) 

The binary for Apache Kafka version 1.1.0 can be downloaded from [here](https://kafka.apache.org/downloads). Please note that we have not fully verified this binary. Starting of Kafka server as mentioned in Step 4 below is the only verification performed on the binary.

_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._


## Step 1: Building and installing Apache Kafka

#### 1.1) Install dependencies

  * RHEL 6.9

    With IBM SDK
		
        sudo yum install -y git wget unzip  java-1.8.0-ibm java-1.8.0-ibm-devel

    
	
  * RHEL (7.3, 7.4, 7.5)
	
     With IBM SDK
      
        sudo yum install git wget unzip java-1.8.0-ibm-devel.s390x java-1.8.0-ibm.s390x
      
	
     With OpenJDK 
      
        sudo yum install git wget unzip java-1.8.0-openjdk.s390x java-1.8.0-openjdk-devel.s390x  
		
	
     With AdoptOpenJDK (OpenJDK8 with Eclipse OpenJ9) 
      
        sudo yum install git wget unzip  
     	  
       * Download and install AdoptOpenJDK (OpenJDK8 with Eclipse OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk8-openj9#s390x_linux)       
    
  * SLES 11 SP4
    
     With IBM SDK
    
        sudo zypper install git wget unzip

        
	   * Download IBM Java 8 SDK binary from [IBM Java 8](https://developer.ibm.com/javasdk/downloads/sdk8/) and follow the instructions as per the given link.
   
         
  * SLES 12 SP3
    
     With IBM SDK
      
        sudo zypper install git wget unzip java-1_8_0-ibm-devel
     
	
     With OpenJDK 
      
        sudo zypper install git wget unzip java-1_8_0-openjdk-devel
		 
     
     With AdoptOpenJDK (OpenJDK8 with Eclipse OpenJ9) 
      
        sudo zypper install git wget unzip  
     
       * Download and install AdoptOpenJDK (OpenJDK8 with Eclipse OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk8-openj9#s390x_linux).  	 
      

  * Ubuntu (16.04, 18.04)
    
     With IBM SDK
	      
        sudo apt-get update
        sudo apt-get -y install git wget unzip
      
		 
	   * Download IBM Java 8 SDK binary from [IBM Java 8](https://developer.ibm.com/javasdk/downloads/sdk8/) and follow the instructions as per the given link.

     With OpenJDK
      
        sudo apt-get update
        sudo apt-get -y install git wget unzip openjdk-8-jdk
		
	
     With AdoptOpenJDK (OpenJDK8 with Eclipse OpenJ9) 
      
        sudo zypper install git wget unzip  
     
	* Download and install AdoptOpenJDK (OpenJDK8 with Eclipse OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk8-openj9#s390x_linux).  	 
      	
     

#### 1.2) Install Gradle

  
    cd /<source_root>/
    wget https://services.gradle.org/distributions/gradle-4.2-bin.zip
    unzip gradle-4.2-bin.zip
  

#### 1.3) Download the source code

    cd /<source_root>/ 
    git clone git://github.com/apache/kafka
    cd kafka
    git checkout 1.1.0
  
#### 1.4) Update build parameters

   
  * Update file `./build.gradle`

```diff    
   @@ -354,7 +354,7 @@ subprojects {

     configure(scalaCompileOptions.forkOptions) {
       memoryMaximumSize = '1g'
-      jvmArgs = ['-Xss2m'] + maxPermSizeArgs
+      jvmArgs = ['-Xss256m'] + maxPermSizeArgs
     }
   }

```
   
  * For OpenJDK only

    This change is required only for testing purpose.

```diff
@@ -378,6 +378,7 @@ subprojects {
     test.dependsOn('findbugsMain')

     tasks.withType(FindBugs) {
+    maxHeapSize = '4g'
       reports {
         xml.enabled(project.hasProperty('xmlFindBugsReport'))
         html.enabled(!project.hasProperty('xmlFindBugsReport'))

```
   
#### 1.5) Set environment variables

  ```bash
    export PATH=$PATH:/<source_root>/gradle-4.2/bin
    export JAVA_HOME=<path to java>
    export PATH=$JAVA_HOME/bin:$PATH
  ```
  
_**Note:** set `JAVA_TOOL_OPTIONS` environment variable to resolve error `javax.net.ssl.SSLException: Received fatal alert: protocol_version` observed with IBM SDK ._
  ```bash 
    export JAVA_TOOL_OPTIONS="-Dcom.ibm.jsse2.overrideDefaultTLS=true" 
  ```

#### 1.6) Setup Gradle and build the jar files

    gradle
    gradle jar
 
#### 1.7) Edit /<source_root>/kafka/checkstyle/checkstyle.xml file
This change is requires only for testing purpose.
```diff
@@ -25,7 +25,7 @@
 
   <!-- header -->
   <module name="Header">
-    <property name="headerFile" value="checkstyle/java.header" />
+    <property name="headerFile" value="/<source root>/kafka/checkstyle/java.header" />
   </module>
 
   <module name="TreeWalker">
@@ -131,6 +131,6 @@
   </module>
 
   <module name="SuppressionFilter">
-    <property name="file" value="checkstyle/suppressions.xml"/>
+    <property name="file" value="/<source root>/kafka/checkstyle/suppressions.xml"/>
   </module>
 </module>
```
## Step 2: Create rocksdbjni-5.7.3.jar for s390x
This step is requires only for testing purpose.


* Install the dependencies
  * RHEL 6.9
   
   ```bash
   sudo yum install -y snappy snappy-devel bzip2 bzip2-devel curl gcc-c++ make which
   ```

   Build GCC 4.8.2:
   ```bash
   cd /<source_root>/
   sudo yum install -y wget tar make gcc gcc-c++ binutils-devel bzip2
   wget http://ftp.gnu.org/gnu/gcc/gcc-4.8.2/gcc-4.8.2.tar.bz2
   bunzip2 gcc-4.8.2.tar.bz2
   tar xvf gcc-4.8.2.tar
   cd gcc-4.8.2/   
   ./contrib/download_prerequisites
   cd /<source_root>/
   mkdir gccbuild
   cd gccbuild/
   ../gcc-4.8.2/configure --prefix=$HOME/install/gcc-4.8.2 --enable-shared --disable-multilib --enable-threads=posix --with-system-zlib --enable-languages=c,c++
   make
   sudo make install
   export PATH=$HOME/install/gcc-4.8.2/bin:$PATH
   export LD_LIBRARY_PATH=$HOME/install/gcc-4.8.2/lib64:$LD_LIBRARY_PATH 
   ```

  * RHEL (7.3, 7.4, 7.5)
  ```bash
  sudo yum install -y snappy snappy-devel bzip2 bzip2-devel curl gcc-c++ make which
  ```

  * SLES 11 SP 4
  ```bash
  sudo zypper install -y bzip2 curl gcc-c++ make 
  sudo zypper install -y gcc5 gcc5-c++
  sudo rm -rf /usr/bin/gcc /usr/bin/g++ /usr/bin/cc
  sudo ln -s /usr/bin/gcc-5 /usr/bin/gcc
  sudo ln -s /usr/bin/g++-5 /usr/bin/g++
  sudo ln -s /usr/bin/gcc /usr/bin/cc
  ```
  Build Snappy 1.1.1:
  ```
  cd /<source_root>/
  git clone git://github.com/couchbasedeps/snappy.git
  cd snappy && git checkout 1.1.1
  ./configure --prefix=/usr/local --enable-shared --disable-static --disable-dependency-tracking --disable-gtest
  make && sudo make install
  export LD_LIBRARY_PATH=/usr/local/lib:$LD_LIBRARY_PATH
  sudo /sbin/ldconfig
  ```

  * SLES 12 SP3
  ```
  sudo zypper install -y snappy-devel libzip2 bzip2 curl gcc-c++ make which
  ```

  * Ubuntu (16.04, 18.04)
  ```bash
  sudo apt-get install -y libsnappy-dev libbz2-dev curl gcc g++ make
  ```

* Build and Create Rocksdb Jar
```
cd /<source_root>/
git clone git://github.com/facebook/rocksdb.git
cd rocksdb
git checkout v5.7.3
sed -i -e "s/-march=native/-march=z196/" build_tools/build_detect_platform
sed -i -e "s/-momit-leaf-frame-pointer/-DDUMBDUMMY/" Makefile
PORTABLE=1 make shared_lib
make rocksdbjava                 #Java should be installed and JAVA_HOME should be set properly
```
* Replace Rocksdbjni jar
```
cd /<source_root>/rocksdb/java/target/
cp rocksdbjni-5.7.3-linux64.jar rocksdbjni-5.7.3-linux64.jar.backup
jar -xf rocksdbjni-5.7.3-linux64.jar
cp librocksdbjni-linux64.so librocksdbjni-linux32.so
jar -ufv rocksdbjni-5.7.3-linux64.jar librocksdbjni-linux32.so
jar -tf rocksdbjni-5.7.3-linux64.jar
mv rocksdbjni-5.7.3-linux64.jar rocksdbjni-5.7.3.jar
cp -vf rocksdbjni-5.7.3.jar /<source_root>/kafka/streams/examples/build/dependant-libs-2.11.12/
cp -vf rocksdbjni-5.7.3.jar /<source_root>/kafka/streams/build/dependant-libs-2.11.12/
cp -vf rocksdbjni-5.7.3.jar $HOME/.gradle/caches/modules-2/files-2.1/org.rocksdb/rocksdbjni/5.7.3/421b44ad957a2b6cce5adedc204db551831b553d/
```
_**Note:** Please make sure that you have replaced all rocksdbjni-5.7.3.jar files with updated s390x rocksdbjni-5.7.3.jar files._

## Step 3: Testing (Optional)

    cd /<source_root>/kafka
    gradle test --continue
  

**Note:** 
1. Test failures due to timeout, can be resolved by increasing timeout or by re-running particular test.
2. Test kafka.utils.PasswordEncoderTest.testEncodeDecodeAlgorithms is failing with IBM SDK on s390x and Intel x86 , can be ignored.

## Step 4: Use the example scripts to run a single server (Optional)

Apache Kafka provides a quick-start guide, this has a simple example that is replicated below (with a small patch), head to [kafka.apache.org](https://kafka.apache.org/quickstart) for the guide.

#### 4.1) Update the following files
	
* With IBM SDK
     
  * Update `/<source_root>/kafka/bin/kafka-run-class.sh`
        
    ```diff
    @@ -252,7 +252,7 @@ if [ "x$GC_LOG_ENABLED" = "xtrue" ]; then
    if [[ "$JAVA_MAJOR_VERSION" -ge "9" ]] ; then
    KAFKA_GC_LOG_OPTS="-Xlog:gc*:file=$LOG_DIR/$GC_LOG_FILE_NAME:time,tags:filecount=10,filesize=102400"
    else
    -    KAFKA_GC_LOG_OPTS="-Xloggc:$LOG_DIR/$GC_LOG_FILE_NAME -verbose:gc -XX:+PrintGCDetails -XX:+PrintGCDateStamps -XX:+PrintGCTimeStamps -XX:+UseGCLogFileRotation -XX:NumberOfGCLogFiles=10 -XX:GCLogFileSize=100M"
    +    KAFKA_GC_LOG_OPTS="-Xverbosegclog:$LOG_DIR/$GC_LOG_FILE_NAME -verbose:gc -XX:+PrintGCDetails -XX:+PrintGCDateStamps -XX:+PrintGCTimeStamps -XX:+UseGCLogFileRotation -XX:NumberOfGCLogFiles=10 -XX:GCLogFileSize=100M"
     fi
    fi
    ```
      
  * Update `/<source_root>/kafka/bin/zookeeper-server-start.sh` (**Only** for Ubuntu)
		
    ```diff
    @@ -29,7 +29,7 @@ if [ "x$KAFKA_HEAP_OPTS" = "x" ]; then
         export KAFKA_HEAP_OPTS="-Xmx512M -Xms512M"
    fi

    -EXTRA_ARGS=${EXTRA_ARGS-'-name zookeeper -loggc'}
    +EXTRA_ARGS=${EXTRA_ARGS-'-name zookeeper '}

    COMMAND=$1
    case $COMMAND in
    ```
		
  * Update `/<source_root>/kafka/bin/kafka-server-start.sh` (**Only** for Ubuntu)
        
    ```diff
    @@ -29,7 +29,7 @@ if [ "x$KAFKA_HEAP_OPTS" = "x" ]; then
         export KAFKA_HEAP_OPTS="-Xmx1G -Xms1G"
    fi

    -EXTRA_ARGS=${EXTRA_ARGS-'-name kafkaServer -loggc'}
    +EXTRA_ARGS=${EXTRA_ARGS-'-name kafkaServer '}

    COMMAND=$1
    case $COMMAND in
    ```		
	
* With OpenJDK
	
  * Update `/<source_root>/kafka/bin/kafka-run-class.sh`
    
    ```diff
    @@ -213,7 +213,7 @@ fi

    # JVM performance options
    if [ -z "$KAFKA_JVM_PERFORMANCE_OPTS" ]; then
    -  KAFKA_JVM_PERFORMANCE_OPTS="-server -XX:+UseG1GC -XX:MaxGCPauseMillis=20 -XX:InitiatingHeapOccupancyPercent=35 -XX:+ExplicitGCInvokesConcurrent -Djava.awt.headless=true"
    +  KAFKA_JVM_PERFORMANCE_OPTS="-server  -XX:MaxGCPauseMillis=20 -XX:InitiatingHeapOccupancyPercent=35 -XX:+ExplicitGCInvokesConcurrent -Djava.awt.headless=true"
    fi


	```

#### 4.2) Now launch the two single node servers
				
  ```bash
  bin/zookeeper-server-start.sh config/zookeeper.properties &  
  bin/kafka-server-start.sh config/server.properties &  
  ```
		
_**Note:** Logs are available in `/<source_root>/kafka/logs/` for more information._   
  
		
#### 4.3) Now create and list a simple test topic and messages file

  ```bash
  bin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic test
  bin/kafka-topics.sh --list --zookeeper localhost:2181
  ```

  Create a quick messages file (you can also enter it on the console) then produce those messages onto the test topic created earlier

  ```bash
  echo -e "Congratulations\nThe build is working\n\nWelcome to Apache Kafka with Linux on z Systems" > /tmp/msg.log
  bin/kafka-console-producer.sh --broker-list localhost:9092 --topic test < /tmp/msg.log
  ```

#### 4.4) Run the consumer and check the results

  And finally run a consumer to pull these messages back off the node

  ```bash
  bin/kafka-console-consumer.sh --zookeeper localhost:2181 --topic test --from-beginning --max-messages 4
  ```

  You should see the following:

  ```bash
  Congratulations
  The build is working
			
  Welcome to Apache Kafka with Linux on z Systems
  Consumed 4 messages
  ```
		
_**Note:** If the producer is run to accept input from the console (without the `< /tmp/msg.log` part) and the consumer is run without `--max-messages 4` from two different terminals you can see response as you enter each line._  

## References:
http://kafka.apache.org/  
https://kafka.apache.org/quickstart
