
# Building Apache Spark



The instructions provided below specify the steps to build [Apache Spark](https://spark.apache.org/) version 3.3.1 in Standalone Mode on Linux on IBM Z for the following distributions:

* RHEL (7.8, 7.9, 8.4, 8.6, 8.7, 9.0, 9.1)
* SLES (12 SP5, 15 SP4)
* Ubuntu (18.04, 20.04, 22.04, 22.10)

Limitation: Hive and ORC do not currently fully support big-endian systems. The use of these components should be avoided if possible.

The binary for Apache Spark version 3.3.1 can be downloaded from [here](https://dlcdn.apache.org/spark/spark-3.3.1/spark-3.3.1-bin-hadoop3.tgz). It works after installing Java and building LevelDB JNI from source as mentioned in Step 2.2 and Step 2.4. Please note that steps in [Documentation](https://spark.apache.org/docs/latest/quick-start.html) are the only verification performed on the binary.

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

## Step 1. Build using script

If you want to build Spark using manual steps, go to STEP 2.

Use the following commands to build Spark using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/ApacheSpark). Please make sure you have wget installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/ApacheSpark/3.3.1/build_spark.sh

# Build Spark
bash build_spark.sh   [Provide -h option to print help menu]
```

If the build completes successfully, go to STEP 5. In case of error, check logs for more details or go to STEP 2 to follow manual build steps.

## Step 2. Build Prerequisites for Apache Spark

### 2.1) Install the dependencies

```bash
export SOURCE_ROOT=/<source_root>/
```

* RHEL (7.8, 7.9, 8.4, 8.6, 8.7)

  ```bash
  sudo yum groupinstall -y 'Development Tools'
  sudo yum install -y wget tar git libtool autoconf make curl python3
  ```
  
* RHEL (9.0. 9.1)

  ```bash
  sudo yum install -y rpmdevtools wget tar git libtool autoconf make curl python3 flex gcc redhat-rpm-config  rpm-build pkgconfig gettext automake gdb bison gcc-c++ binutils
  ```

* SLES (12 SP5)

  ```bash
  sudo zypper install -y wget tar git libtool autoconf curl gcc make gcc-c++ zip unzip gzip gawk python36
  sudo update-alternatives --install /usr/bin/python3 python3 /usr/bin/python3.6 40
  ```

* SLES (15 SP4)

  ```bash
  sudo zypper install -y wget tar git libtool autoconf curl gcc make gcc-c++ zip unzip gzip gawk python3
  ```

* Ubuntu (18.04, 20.04, 22.04, 22.10)

  ```bash
  sudo apt-get update
  sudo apt-get install -y wget tar git libtool autoconf build-essential curl apt-transport-https
  ```

### 2.2) Install Java

  Install Java 8 (required for building LevelDB JNI):

  ```bash
  cd "${SOURCE_ROOT}"
  curl -SL -o jdk8.tar.gz "https://github.com/ibmruntimes/semeru8-binaries/releases/download/jdk8u332-b09_openj9-0.32.0/ibm-semeru-open-jdk_s390x_linux_8u332b09_openj9-0.32.0.tar.gz"
  sudo mkdir -p /opt/openjdk/8/
  sudo tar -zxf jdk8.tar.gz -C /opt/openjdk/8/ --strip-components 1
  ```

  Install Java:
  * With OpenJDK
    * RHEL (7.8, 7.9, 8.4, 8.6, 8.7, 9.0, 9.1)
    ```bash
    sudo yum install -y java-11-openjdk java-11-openjdk-devel
    sudo yum install -y java-17-openjdk java-17-openjdk-devel (For RHEL8.x,9.x)
    ```
    * SLES (12 SP5, 15 SP4)
    ```bash
    sudo zypper install -y java-11-openjdk java-11-openjdk-devel
    sudo zypper install -y java-17-openjdk-17.0.4.0-150400.3.3.1 java-17-openjdk-devel-17.0.4.0-150400.3.3.1 (for SLES15-sp4 only)
    ```
    * Ubuntu (18.04, 20.04, 22.04, 22.10)
    ```bash
    sudo DEBIAN_FRONTEND=noninteractive apt-get install -y openjdk-11-jdk
    sudo DEBIAN_FRONTEND=noninteractive apt-get install -y openjdk-17-jdk 
    ```
 *   RHEL (7.8, 7.9, 8.4, 8.6, 8.7, 9.0, 9.1) , SLES (12 SP5, 15 SP4) and Ubuntu (18.04, 20.04, 22.04, 22.10)
     *   With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)
         * Download and install Eclipse Adoptium Temurin Runtime (Java 11, 17) from [here](https://adoptium.net/temurin/releases/).
 
 
 ```
  export JAVA_HOME=/<Path to OpenJDK>/
  export PATH="${JAVA_HOME}/bin:${PATH}"
 ```
 
 
  _**Note:** At the time of creation of these build instructions, Apache Spark version 3.3.1 was verified with OpenJDK 11,17 (latest distro provided version) and Eclipse Adoptium Temurin Runtime (`build 11.0.9.1+1, 17.0.6+10`) on all above distributions._

### 2.3) Install Maven

  ```bash
  wget -O apache-maven-3.8.6.tar.gz "https://www.apache.org/dyn/mirrors/mirrors.cgi?action=download&filename=maven/maven-3/3.8.6/binaries/apache-maven-3.8.6-bin.tar.gz"
  tar -xzf apache-maven-3.8.6.tar.gz
  export PATH="${PATH}:${SOURCE_ROOT}/apache-maven-3.8.6/bin"
  ```

### 2.4) Build LevelDB JNI

* Download and configure Snappy

  ```bash
  cd "${SOURCE_ROOT}"
  wget https://github.com/google/snappy/releases/download/1.1.3/snappy-1.1.3.tar.gz
  tar -zxvf snappy-1.1.3.tar.gz
  export SNAPPY_HOME="${SOURCE_ROOT}/snappy-1.1.3"
  cd "${SNAPPY_HOME}"
  ./configure --disable-shared --with-pic
  make
  sudo make install
  ```

* Download the source code for LevelDB and LevelDB JNI

  ```bash
  cd "${SOURCE_ROOT}"
  git clone -b s390x https://github.com/linux-on-ibm-z/leveldb.git
  git clone -b leveldbjni-1.8-s390x https://github.com/linux-on-ibm-z/leveldbjni.git
  ```

* Set the environment variables

  ```bash
  export LEVELDB_HOME="${SOURCE_ROOT}/leveldb"
  export LEVELDBJNI_HOME="${SOURCE_ROOT}/leveldbjni"
  export LIBRARY_PATH="${SNAPPY_HOME}"
  export C_INCLUDE_PATH="${LIBRARY_PATH}"
  export CPLUS_INCLUDE_PATH="${LIBRARY_PATH}"
  ```

* Apply the LevelDB patch

  ```bash
  cd "${LEVELDB_HOME}"
  git apply "${LEVELDBJNI_HOME}/leveldb.patch"
  make libleveldb.a
  ```

* Build the jar file

  ```bash
  cd "${LEVELDBJNI_HOME}"
  JAVA_HOME="/opt/openjdk/8/" PATH="/opt/openjdk/8/bin/:${PATH}" mvn clean install -P download -Plinux64-s390x -DskipTests
  JAVA_HOME="/opt/openjdk/8/" PATH="/opt/openjdk/8/bin/:${PATH}" jar -xvf "${LEVELDBJNI_HOME}/leveldbjni-linux64-s390x/target/leveldbjni-linux64-s390x-1.8.jar"
  export LD_LIBRARY_PATH="${LEVELDBJNI_HOME}/META-INF/native/linux64/s390x${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}"
  ```

### 2.5) Set Environment Variables

```bash
export MAVEN_OPTS="-Xss128m -Xmx3g -XX:ReservedCodeCacheSize=1g"
```

## Step 3. Build Apache Spark

### 3.1) Clone Spark Repository

```bash
cd "${SOURCE_ROOT}"
git clone -b v3.3.1 https://github.com/apache/spark.git
```

### 3.2) Apply Patches to Fix Known Issues

```bash
    cd spark
    wget -O - "https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/ApacheSpark/3.3.1/patch/spark.diff" | git apply
```

### 3.3) Disable Tests for Unsupported Components

The ORC component do not currently support big-endian systems. Run the following commands to disable their test suites:

```bash
cd "${SOURCE_ROOT}/spark"
for f in \
    sql/core/src/test/scala/org/apache/spark/sql/execution/datasources/orc/OrcColumnarBatchReaderSuite.scala \
    sql/core/src/test/scala/org/apache/spark/sql/execution/datasources/orc/OrcEncryptionSuite.scala \
    sql/core/src/test/scala/org/apache/spark/sql/execution/datasources/orc/OrcFilterSuite.scala \
    sql/core/src/test/scala/org/apache/spark/sql/execution/datasources/orc/OrcPartitionDiscoverySuite.scala \
    sql/core/src/test/scala/org/apache/spark/sql/execution/datasources/orc/OrcQuerySuite.scala \
    sql/core/src/test/scala/org/apache/spark/sql/execution/datasources/orc/OrcSourceSuite.scala \
    sql/core/src/test/scala/org/apache/spark/sql/execution/datasources/orc/OrcTest.scala \
    sql/core/src/test/scala/org/apache/spark/sql/execution/datasources/orc/OrcV1FilterSuite.scala \
    sql/core/src/test/scala/org/apache/spark/sql/execution/datasources/orc/OrcV1SchemaPruningSuite.scala \
    sql/core/src/test/scala/org/apache/spark/sql/execution/datasources/orc/OrcV2SchemaPruningSuite.scala \
    sql/hive/src/test/scala/org/apache/spark/sql/hive/orc/HiveOrcPartitionDiscoverySuite.scala \
    sql/hive/src/test/scala/org/apache/spark/sql/hive/orc/HiveOrcQuerySuite.scala \
    sql/hive/src/test/scala/org/apache/spark/sql/hive/orc/HiveOrcSourceSuite.scala \
    sql/hive/src/test/scala/org/apache/spark/sql/hive/orc/OrcHadoopFsRelationSuite.scala \
    sql/hive/src/test/scala/org/apache/spark/sql/hive/orc/OrcReadBenchmark.scala
do
    mv "${f}" "${f}.orig"
done
```


### 3.4) Build Spark

```bash
  cd "${SOURCE_ROOT}/spark"
  ./build/mvn -DskipTests clean package
  ```

## Step 4. Run the test cases (Optional)

* Run the Whole Java Test Suites

  ```bash
  cd "${SOURCE_ROOT}/spark"
  ./build/mvn test -fn -DwildcardSuites=none
  ```
* Run an Individual Java Test (For example `JavaAPISuite`)
  ```bash
  cd "${SOURCE_ROOT}/spark"
  ./build/mvn -DwildcardSuites=none -Dtest=org.apache.spark.streaming.JavaAPISuite test
  ```
* Run the Whole Scala Test Suites

  ```bash
  cd "${SOURCE_ROOT}/spark"
  ./build/mvn test -fn -Dtest=none -pl '!sql/hive'
  ```
* Run an Individual Scala Test (For example `DataFrameCallbackSuite`)
  ```bash
  cd "${SOURCE_ROOT}/spark"
  ./build/mvn -Dtest=none -DwildcardSuites=org.apache.spark.sql.util.DataFrameCallbackSuite test
  ```

_**Note:**_

1. Hive does not currently support big-endian systems and so its test suites are skipped.
2. Tests can also be run using [sbt](http://spark.apache.org/developer-tools.html#individual-tests).

_**Note:** Following scala test cases have been observed to fail intermittently. They should pass on rerun._
* `Spark Project Core`
  * `SparkContextSuite`
    * `SPARK-33084: Add jar support Ivy URI -- test param key case sensitive`
  * `DAGSchedulerSuite`
    * `Failures in different stages should not trigger an overall abort`
  * `ExecutorSuite`
    * `SPARK-33587: isFatalError`
* `Spark Project SQL`
  * `SQLAppStatusListenerSuite` 
    * `driver side SQL metrics`
  * `JDBCV2Suite`
    * `column name with non-ascii`
* `Spark Project Streaming`
  * `StreamingContextSuite`
    * `SPARK-18560 Receiver data should be deserialized properly.`
    * `stop gracefully`
* `Kafka 0.10+ Source for Structured Streaming`
  * `DirectKafkaStreamSuite`
    * `offset recovery`

_**Note:** Following RHEL 8.x, 9.x and SLES 15 SP4 scala test failures are observed on both s390x and amd64 when building Spark with OpenJDK11._
* `Spark Project Core`
  * `UISuite`
    * `http -> https redirect applies to all URIs`
## Step 5. Start Apache Spark Shell
```bash
cd "${SOURCE_ROOT}/spark"
./bin/spark-shell
  ```
## References

- <https://spark.apache.org/docs/3.3.1/building-spark.html>
- <https://spark.apache.org/docs/3.3.1/spark-standalone.html>
- <https://spark.apache.org/developer-tools.html#individual-tests>
- https://spark.apache.org/docs/latest/quick-start.html
