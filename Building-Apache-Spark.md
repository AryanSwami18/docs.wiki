
# Building Apache Spark

The instructions provided below specify the steps to build Apache Spark version 2.4.5 in Standalone Mode on Linux on IBM Z for the following distributions:

* RHEL (7.6, 7.7, 8.1)
* SLES (12 SP4, 12 SP5, 15 SP1)
* Ubuntu (16.04, 18.04)

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

## Step 1 : Build using script

If you want to build Spark using manual steps, go to STEP 2.

Use the following commands to build Spark using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/ApacheSpark). Please make sure you have wget installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/ApacheSpark/2.4.5/build_spark.sh

# Build Spark
bash build_spark.sh   [Provide -h option to print help menu, -j IBM to run with IBMSDK]
```

If the build completes successfully, go to STEP 4. In case of error, check logs for more details or go to STEP 2 to follow manual build steps.

## Step 2. Building Apache Spark

### 2.1) Install the dependencies

```bash
export SOURCE_ROOT=/<source_root>/
```

* RHEL (7.6, 7.7, 8.1)

  ```bash
  sudo yum groupinstall -y 'Development Tools'
  sudo yum install -y wget tar git libtool autoconf maven make
  ```
  
  * With AdoptOpenJDK 8
    * Download and install AdoptOpenJDK (OpenJDK8 with Eclipse OpenJ9) from [here](https://github.com/AdoptOpenJDK/openjdk8-binaries/releases/tag/jdk8u242-b08_openj9-0.18.1)
  * With IBM SDK
    * Download and Install IBM SDK from [here](https://developer.ibm.com/javasdk/downloads/sdk8/)

* SLES (12 SP4, 12 SP5, 15 SP1)

  ```bash
  sudo zypper install -y wget tar git libtool autoconf gcc make  gcc-c++ zip unzip gzip gawk
  ```

  * With AdoptOpenJDK 8
    * Download and install AdoptOpenJDK (OpenJDK8 with Eclipse OpenJ9) from [here](https://github.com/AdoptOpenJDK/openjdk8-binaries/releases/tag/jdk8u242-b08_openj9-0.18.1)
  * With IBM SDK
    * Download and Install IBM SDK from [here](https://developer.ibm.com/javasdk/downloads/sdk8/)

  * Install maven

    ```bash
    cd $SOURCE_ROOT
    wget http://mirrors.estointernet.in/apache/maven/maven-3/3.6.3/binaries/apache-maven-3.6.3-bin.tar.gz
    tar -xvf apache-maven-3.6.3-bin.tar.gz
    export PATH=$PATH:$SOURCE_ROOT/apache-maven-3.6.3/bin
    ```

* Ubuntu (16.04, 18.04)

  ```bash
  sudo apt-get install -y wget tar git libtool autoconf build-essential maven
  ```

  * With AdoptOpenJDK 8
    * Download and install AdoptOpenJDK (OpenJDK8 with Eclipse OpenJ9) from [here](https://github.com/AdoptOpenJDK/openjdk8-binaries/releases/tag/jdk8u242-b08_openj9-0.18.1)
  * With IBM SDK
    * Download and Install IBM SDK from [here](https://developer.ibm.com/javasdk/downloads/sdk8/)

### 2.2) Build LevelDB JNI

* Download and configure Snappy

  ```bash
  cd $SOURCE_ROOT
  wget https://github.com/google/snappy/releases/download/1.1.3/snappy-1.1.3.tar.gz
  tar -zxvf  snappy-1.1.3.tar.gz
  export SNAPPY_HOME=`pwd`/snappy-1.1.3
  cd ${SNAPPY_HOME}
  ./configure --disable-shared --with-pic
  make
  sudo make install
  ```

* Download the source code for LevelDB and LevelDB JNI

  ```bash
  cd $SOURCE_ROOT
  git clone -b s390x https://github.com/linux-on-ibm-z/leveldb.git
  git clone -b leveldbjni-1.8-s390x https://github.com/linux-on-ibm-z/leveldbjni.git
  ```

* Set the environment variables

  ```bash
  export JAVA_HOME=/<path to JDK>/
  export PATH=$JAVA_HOME/bin:$PATH
  export LEVELDB_HOME=`pwd`/leveldb
  export LEVELDBJNI_HOME=`pwd`/leveldbjni
  export LIBRARY_PATH=${SNAPPY_HOME}
  export C_INCLUDE_PATH=${LIBRARY_PATH}
  export CPLUS_INCLUDE_PATH=${LIBRARY_PATH}
  ```

* Apply the LevelDB patch

  ```bash
  cd ${LEVELDB_HOME}
  git apply ${LEVELDBJNI_HOME}/leveldb.patch
  make libleveldb.a
  ```

* Build the jar file

  ```bash
  cd ${LEVELDBJNI_HOME}
  mvn clean install -P download -Plinux64-s390x -DskipTests
  jar -xvf ${LEVELDBJNI_HOME}/leveldbjni-linux64-s390x/target/leveldbjni-linux64-s390x-1.8.jar
  export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$SOURCE_ROOT/leveldbjni/META-INF/native/linux64/s390x
  ```

### 2.3) Build ZSTD JNI

* RHEL (7.6, 7.7, 8.1)

  ```bash
  curl https://bintray.com/sbt/rpm/rpm | sudo tee /etc/yum.repos.d/bintray-sbt-rpm.repo
  sudo yum install -y sbt
  ```

* SLES (12 SP4, 12 SP5, 15 SP1)

  ```bash
  cd $SOURCE_ROOT
  wget https://piccolo.link/sbt-1.2.8.zip
  unzip sbt-1.2.8.zip
  export PATH=$PATH:$SOURCE_ROOT/sbt/bin/
  ```

* Ubuntu (16.04, 18.04)

  ```bash
  echo "deb https://dl.bintray.com/sbt/debian /" | sudo tee -a /etc/apt/sources.list.d/sbt.list
  sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 2EE0EA64E40A89B84B2DF73499E82A75642AC823
  sudo apt-get update
  sudo apt-get install sbt
  ```
  
  ```bash
  cd $SOURCE_ROOT
  git clone https://github.com/luben/zstd-jni.git
  cd zstd-jni
  git checkout v1.3.8-2
  sbt compile test package
  export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$SOURCE_ROOT/zstd-jni/target/classes/linux/s390x/
  ```

### 2.4) Set Environment Variables

```bash
export MAVEN_OPTS="-Xmx3g -XX:ReservedCodeCacheSize=1024m"
export HADOOP_USER_NAME="hadoop" ( IBM SDK only )
ulimit -s unlimited
ulimit -n 999999
```

## Step 3. Build Apache Spark

```bash
cd $SOURCE_ROOT
git clone https://github.com/apache/spark.git
cd spark
git checkout v2.4.5
```

* There are several test case failures listed below:
  * `Murmur3_x86_32Suite`
  * `metrics StatsD sink with Timer`
  * `UnsafeMapSuite`
  * `EventTimeWatermarkSuite`
  * `RecordBinaryComparator`

  These failures are fixed by applying the following patches:
  
  ```bash
  export PATCH_URL=https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/ApacheSpark/2.4.5/patch
  wget -O - $PATCH_URL/Murmur3_x86_32Suite.diff | git apply
  wget -O - $PATCH_URL/StatsdSinkSuite.diff | git apply
  wget -O - $PATCH_URL/UnsafeMapSuite.diff | git apply
  wget -O - $PATCH_URL/EventTimeWatermarkSuite.diff | git apply
  wget -O - $PATCH_URL/RecordBinaryComparator.diff | git apply
  ```

* Test cases from `HIVE` and `SQL` module fail with a known issue, To avoid running those tests move the related files using the commands given below.

  ```bash
  cd $SOURCE_ROOT/spark
  mv sql/core/src/test/scala/org/apache/spark/sql/execution/arrow/ArrowConvertersSuite.scala sql/core/src/test/scala/org/apache/spark/sql/execution/arrow/ArrowConvertersSuite.scala.orig
  mv sql/core/src/test/scala/org/apache/spark/sql/execution/vectorized/ColumnarBatchSuite.scala sql/core/src/test/scala/org/apache/spark/sql/execution/vectorized/ColumnarBatchSuite.scala.orig
  mv sql/core/src/test/scala/org/apache/spark/sql/execution/vectorized/ArrowColumnVectorSuite.scala sql/core/src/test/scala/org/apache/spark/sql/execution/vectorized/ArrowColumnVectorSuite.scala.orig
  mv sql/core/src/test/scala/org/apache/spark/sql/execution/arrow/ArrowWriterSuite.scala sql/core/src/test/scala/org/apache/spark/sql/execution/arrow/ArrowWriterSuite.scala.orig
  mv sql/core/src/test/scala/org/apache/spark/sql/execution/arrow/ArrowUtilsSuite.scala sql/core/src/test/scala/org/apache/spark/sql/execution/arrow/ArrowUtilsSuite.scala.orig
  mv sql/hive/src/test/scala/org/apache/spark/sql/hive/orc/HiveOrcFilterSuite.scala sql/hive/src/test/scala/org/apache/spark/sql/hive/orc/HiveOrcFilterSuite.scala.orig
  mv sql/hive/src/test/scala/org/apache/spark/sql/hive/orc/HiveOrcQuerySuite.scala sql/hive/src/test/scala/org/apache/spark/sql/hive/orc/HiveOrcQuerySuite.scala.orig
  mv sql/hive/src/test/scala/org/apache/spark/sql/hive/orc/OrcHadoopFsRelationSuite.scala sql/hive/src/test/scala/org/apache/spark/sql/hive/orc/OrcHadoopFsRelationSuite.scala.orig
  mv sql/hive/src/test/scala/org/apache/spark/sql/hive/orc/HiveOrcPartitionDiscoverySuite.scala sql/hive/src/test/scala/org/apache/spark/sql/hive/orc/HiveOrcPartitionDiscoverySuite.scala.orig
  mv sql/hive/src/test/scala/org/apache/spark/sql/hive/orc/HiveOrcSourceSuite.scala sql/hive/src/test/scala/org/apache/spark/sql/hive/orc/HiveOrcSourceSuite.scala.orig
  mv sql/hive/src/test/scala/org/apache/spark/sql/hive/orc/OrcReadBenchmark.scala sql/hive/src/test/scala/org/apache/spark/sql/hive/orc/OrcReadBenchmark.scala.orig
  mv sql/core/src/test/scala/org/apache/spark/sql/execution/python/ExtractPythonUDFsSuite.scala sql/core/src/test/scala/org/apache/spark/sql/execution/python/ExtractPythonUDFsSuite.scala.orig
  ```

  ```bash
  cd $SOURCE_ROOT/spark
  ./build/mvn -DskipTests clean package
  ```

_**Note:**_ At the time of creating these build instructions, Spark was verified with: `AdoptOpenJDK 1.8.0_242 OpenJ9 Normal Heap` (build jdk8u242-b08_openj9-0.18.1).

## Step 4. Run the test cases (Optional)

* Java Tests

  ```bash
  cd $SOURCE_ROOT/spark
  ./build/mvn test -DwildcardSuites=none
  ```

* Scala Tests

  ```bash
  cd $SOURCE_ROOT/spark
  ./build/mvn -Dtest=none test
  ```

_**Note:**_

1. `Safe getSimpleName` and `foreach with error not caused by ForeachWriter` test failures are also observed on x86
2. Test Failures related to HIVE, Kafka, Hadoop, ORC are not considered since this packages and their related test cases are not part of spark standalone build.
3. Tests can also be run using [sbt](http://spark.apache.org/developer-tools.html#individual-tests).

## Step 5. Apache Spark Shell

```bash
cd $SOURCE_ROOT/spark
./bin/spark-shell
```

## References

<http://spark.apache.org/docs/latest/building-spark.html>  
<http://spark.apache.org/developer-tools.html#individual-tests>  
<https://spark.apache.org/docs/latest/spark-standalone.html>  
<https://issues.apache.org/jira/browse/SPARK-20984>  
<https://issues.apache.org/jira/browse/ARROW-3476>  
