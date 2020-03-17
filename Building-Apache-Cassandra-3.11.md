# Building Apache Cassandra

The instructions provided below specify the steps to build [Apache Cassandra](http://cassandra.apache.org/) version 3.11.5  on Linux on IBM Z for the following distributions:  
*	RHEL (7.5, 7.6, 7.7, 8.0, 8.1)  
*	SLES (12 SP4, 15 SP1)
*	Ubuntu (16.04, 18.04, 19.10)  

The binary for Apache Cassandra version 3.11.5 can be downloaded from [here](http://cassandra.apache.org/download/). Binary works only after replacing snappy-java and jna jars as mentioned in Step 2 and updating java parameters in step 1.6).
Please note that, starting of server as mentioned in Step 4 below is the only verification performed on the binary.  

_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Building and installing Apache Cassandra

#### 1.1)  Build using script

If you want to build Cassandra using manual steps, go to STEP 1.2.

Use the following commands to build Cassandra using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/ApacheCassandra). Please make sure you have wget installed.
    
```
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/ApacheCassandra/3.11.5/build_cassandra.sh

# Build Cassandra
bash build_cassandra.sh   [Provide -t option for executing build with tests]

```		
If the build completes successfully, go to STEP 4. In case of error, check `logs` for more details or go to STEP 1.2 to follow manual build steps.

#### 1.2) Install dependencies
  ```bash
  export SOURCE_ROOT=/<source_root>/
  ```  
* RHEL (7.5, 7.6, 7.7)
     ```bash
     sudo yum install ant junit ant-junit git which gcc-c++ make automake autoconf libtool libstdc++-static tar wget patch words libXt-devel libX11-devel texinfo unzip python
     ```
    * With OpenJDK
         ```bash
	     sudo yum install java-1.8.0-openjdk-devel.s390x
         ```
    * With AdoptOpenJDK 8	 
         *   Install AdoptOpenJDK 8 (With Hotspot) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk8&jvmVariant=hotspot#s390x_linux).
     
* RHEL (8.0, 8.1)
     ```bash
     sudo yum install -y langpacks-en_GB.noarch curl git which gcc-c++ make automake autoconf libtool libstdc++-static tar wget patch words libXt-devel libX11-devel texinfo unzip python
     ```
   * With OpenJDK
     ```bash
	 sudo yum install java-1.8.0-openjdk-devel.s390x
     ```
   * With AdoptOpenJDK 8	 
     *   Install AdoptOpenJDK 8 (With Hotspot) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk8&jvmVariant=hotspot#s390x_linux).
	
* SLES 12 SP4
   * With OpenJDK
     ```bash
     sudo zypper install ant junit ant-junit git which make wget tar zip unzip words gcc-c++ patch libtool automake autoconf ccache java-1_8_0-openjdk-devel xorg-x11-proto-devel xorg-x11-devel alsa-devel cups-devel libffi48-devel libstdc++6-locale glibc-locale libstdc++-devel libXt-devel libX11-devel texinfo python
     ```
  
* SLES 15 SP1
   * With OpenJDK
     ```bash
     sudo zypper install ant junit ant-junit git which make wget tar zip unzip gcc-c++ patch libtool automake autoconf ccache java-1_8_0-openjdk-devel xorg-x11-proto-devel xorg-x11-devel alsa-devel cups-devel libffi-devel libstdc++6-locale glibc-locale libstdc++-devel libXt-devel libX11-devel texinfo python
     ```
  
* Ubuntu (16.04, 18.04, 19.10)
     ```bash
     sudo apt-get update
     sudo apt-get install ant ant-optional junit git tar g++ make automake autoconf libtool  wget patch libx11-dev libxt-dev pkg-config texinfo locales-all unzip python
     ```
   * With OpenJDK
     ```bash
	 sudo apt-get install openjdk-8-jre openjdk-8-jdk
	 ```
   * With AdoptOpenJDK 8	 
     *   Install AdoptOpenJDK 8 (With Hotspot) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk8&jvmVariant=hotspot#s390x_linux).

#### 1.3) Install Ant( Only for RHEL 8.0 and RHEL 8.1)
  ```bash
  cd $SOURCE_ROOT/
  export ANT_HOME=/opt/ant
  sudo mkdir -p "$ANT_HOME"
  curl -SL -o ant.tar.gz https://archive.apache.org/dist/ant/binaries/apache-ant-1.10.4-bin.tar.gz
  sudo tar -xvf ant.tar.gz -C "$ANT_HOME" --strip-components=1
  export PATH=$ANT_HOME/bin:$PATH
  ```

#### 1.4) Set environment variables
  ```bash
  export LANG="en_US.UTF-8"
  export JAVA_TOOL_OPTIONS="-Dfile.encoding=UTF8"
  export JAVA_HOME=<path to Java>
  export ANT_OPTS="-Xms4G -Xmx4G"
  export PATH=$JAVA_HOME/bin:$PATH
  ```

#### 1.5) Download source code
  ```bash
  cd $SOURCE_ROOT/
  git clone https://github.com/apache/cassandra.git
  cd cassandra
  git checkout cassandra-3.11.5
  ```
#### 1.6) Update build parameters to solve the "StackOverflow" error in execution
  ```bash
  sed  -i 's/Xss256k/Xss32m/g' build.xml conf/jvm.options
  ``` 
#### 1.7) Build Apache Cassandra:
  ```bash
  cd $SOURCE_ROOT/cassandra
  ant
  ```
  
## Step 2: Replace x86 specific jar files
* Replace Snappy-Java
  ```bash
  cd $SOURCE_ROOT/cassandra
  rm lib/snappy-java-1.1.1.7.jar
  wget -O lib/snappy-java-1.1.2.6.jar https://repo1.maven.org/maven2/org/xerial/snappy/snappy-java/1.1.2.6/snappy-java-1.1.2.6.jar
  ```        

* Build and replace JNA
  ```bash
  cd $SOURCE_ROOT/
  git clone https://github.com/java-native-access/jna.git
  cd jna
  git checkout 4.2.2
  ant
  rm $SOURCE_ROOT/cassandra/lib/jna-4.2.2.jar
  cp build/jna.jar $SOURCE_ROOT/cassandra/lib/jna-4.2.2.jar
  ```

* Copy cassandra to /usr/local/
  ```bash
  sudo cp -r "$SOURCE_ROOT/cassandra" "/usr/local/"
  export PATH=/usr/local/cassandra/bin:$PATH
  ```

## Step 3: Run test suite (Optional)
  ```bash
  cd $SOURCE_ROOT/cassandra/
  ant test
  ```        

* Below mentioned tests fail on s390x as they use testdata which is generated for Little Endian. Hence these failures can be ignored: 
  ```bash
  ClientModeSSTableTest
  ScrubTest
  TTLTest
  LegacyLayoutTest
  LegacySSTableTest
  SSTableExportTest
  SASIIndexTest
  ```
* Following test suite have intermittent failures
    ``` bash
    ClientWarningsTest
    IndexSummaryTest
    BatchlogManagerTest
    FBUtilitiesTest
    DateTieredCompactionStrategyTest
    ViewComplexTest
    ```


_**Note:** You may resolve other testcase failures by applying the following changes:_ 
* Increase timeout in `$SOURCE_ROOT/cassandra/build.xml` as shown below for timeout related testcase failure
  ```diff
  @@ -97,7 +97,7 @@
    <property name="maven-repository-url" value="https://repository.apache.org/content/repositories/snapshots"/>
    <property name="maven-repository-id" value="apache.snapshots.https"/>
  - <property name="test.timeout" value="240000" />
  + <property name="test.timeout" value="900000" />
    <property name="test.long.timeout" value="600000" />
    <property name="test.burn.timeout" value="600000" />
  ```
* Change the key cache size as per requirement in `$SOURCE_ROOT/cassandra/test/conf/cassandra.yaml`
   ```diff
  @@ -44,3 +44,4 @@ row_cache_class_name: org.apache.cassandra.cache.OHCProvider
    row_cache_size_in_mb: 16
    enable_user_defined_functions: true
    enable_scripted_user_defined_functions: true
  + key_cache_size_in_mb: 12
  ```

## Step 4: Start Cassandra Server(Optional)
```bash
cassandra -f
```
_**Note:** In case of an error `no permission to create directory /usr/local/cassandra/bin/../data/data`, Run below command._
```bash
   sudo chown -R "$USER" "/usr/local/cassandra"
```

Start an interactive client as follows in another session after the server is ready

    cqlsh
    Connected to Test Cluster at 127.0.0.1:9042.
    [cqlsh 5.0.1 | Cassandra 3.11.5-SNAPSHOT | CQL spec 3.4.4 | Native protocol v4]
    Use HELP for help.
    cqlsh>



Type in following commands:

    cqlsh> CREATE SCHEMA schema1
        WITH replication = { 'class' : 'SimpleStrategy', 'replication_factor' : 1 };
    cqlsh> USE schema1;
    cqlsh:schema1> CREATE TABLE users (
                         user_id varchar PRIMARY KEY,
                         first varchar,
                         last varchar,
                         age int
                   );
    cqlsh:schema1> INSERT INTO users (user_id, first, last, age)
                       VALUES ('jsmith', 'John', 'Smith', 42);
    cqlsh:schema1> SELECT * FROM users;

    user_id | age | first | last
    ---------+-----+-------+-------
    jsmith |  42 |  John | Smith

    (1 rows)
    cqlsh:schema1>

    
If your session looks similar to what's above, congrats, your single node cluster is operational!
## References:
http://cassandra.apache.org/
