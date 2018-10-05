### Building Apache Geode

The instructions provided below specify the steps to build Apache Geode 1.6.0 on Linux on IBM Z for following distributions:  
*	RHEL (7.3, 7.4, 7.5)  
*	SLES (12 SP3, 15)
*	Ubuntu (16.04, 18.04)  

The binary for Apache Geode version 1.6.0 can be downloaded from [here](http://geode.apache.org/releases/). Please note that, starting of server is the only verification performed on the binary.  

_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

#### 1) Install dependencies  

  * RHEL (7.3, 7.4, 7.5)
  
       ```shell		
        sudo yum install -y git which java-1.8.0-openjdk java-1.8.0-openjdk-devel
       ```

  * SLES 12 SP3
		
       ```shell		
        sudo zypper install -y git which java-1_8_0-openjdk-1.8.0.144-27.5.3.s390x java-1_8_0-openjdk-devel-1.8.0.144-27.5.3.s390x
       ```
  * SLES 15
		
       ```shell		
        sudo zypper install -y git which java-1_8_0-openjdk java-1_8_0-openjdk-devel
       ```
		
  * Ubuntu (16.04, 18.04)
  
       ```shell		
        sudo apt-get update
        sudo apt-get install -y git openjdk-8-jdk
       ```			
* #### Other dependencies  

  * ProtoBuf 

      Refer [Protobuf](https://github.com/linux-on-ibm-z/docs/wiki/Building-ProtoBuf-3.x) build instructions  

	  
#### 2) Set Environment Variables

  ```shell
  export JAVA_HOME=<path to java>
  export PATH=$JAVA_HOME/bin:$PATH
  export LANG="en_US.UTF-8"
  export JAVA_TOOL_OPTIONS="-Dfile.encoding=UTF8"
  export _JAVA_OPTIONS=-Xmx2048m
  export JVM_ARGS="-Xms2048m -Xmx2048m"
  ```  
 
#### 3) Get the source
  ```shell
  cd /<source_root>/
  git clone https://github.com/apache/incubator-geode.git
  cd /<source_root>/incubator-geode/
  git checkout rel/v1.6.0
  ```

#### 4) Replace the Protoc binary 

  ```shell
sed -i "s/3.5.1/3.6.1/g" /<source_root>/incubator-geode/gradle/dependency-versions.properties
mkdir -p /home/test/.gradle/caches/modules-2/files-2.1/com.google.protobuf/protoc/3.6.1
cp /usr/local/bin/protoc /home/test/.gradle/caches/modules-2/files-2.1/com.google.protobuf/protoc/3.6.1/protoc-3.6.1-linux-s390x_64.exe
  ```

#### 5) Edit the following file

*	Modify `/<source_root>/incubator-geode/geode-protobuf-messages/build.gradle`. 

     ```diff  
     @@ -34,7 +34,6 @@ dependencies {
      protobuf {
          protoc {
              // The artifact spec for the Protobuf Compiler
     -        artifact = 'com.google.protobuf:protoc:' + project.'protoc.version'
          }
          generatedFilesBaseDir = "$buildDir/generated-src/proto"
      }
     ```

#### 6) Build Apache Geode source without test cases  
  ```shell
  cd /<source_root>/incubator-geode/
  ./gradlew build installDist -x test 
  ```
  
_**Note:** If build fails with `java.lang.StackOverflowError` error, set -Xss flag in gradle.properties file as follows:_

```diff
@@ -41,6 +41,7 @@ productOrg = Apache Software Foundation (ASF)
 
 org.gradle.daemon = true
 org.gradle.jvmargs = -Xmx2048m
+org.gradle.jvmargs = -Xss1g
 
 minimumGradleVersion = 3.5.1
 # Set this on the command line with -P or in ~/.gradle/gradle.properties

```
	
#### 7) Run test cases(Optional)  
  ```
  cd /<source_root>/incubator-geode/
  ./gradlew test
  ```  

_**Notes:**_
  * _There are few test case failures related to `CompressedOOPsObjectSize` flag which can be ignored as the basic functionality is not impacted._
  * _Below test case failures are observed with OpenJDK:_ 
    * _org.apache.geode.internal.process.NativeProcessUtilsTest > isProcessAlive_livePid_returnsTrue_
    * _org.apache.geode.internal.process.NativeProcessUtilsTest > isProcessAlive_deadPid_returnsFalse_  

         _These failures are known issues. Click [here](https://issues.apache.org/jira/browse/GEODE-4654) for details_    
  * _Click [here](https://github.com/apache/geode/blob/rel/v1.6.0/README.md) to know more about how to start a locator and server. In case of "gfsh: command not found" error, set below path to PATH variable:_ 

     ```shell
     export PATH=$PATH:/<source_root>/incubator-geode/geode-assembly/build/install/apache-geode/bin
     ```

### References  
https://github.com/apache/incubator-geode

https://cwiki.apache.org/confluence/display/GEODE/Index

http://geode.incubator.apache.org/