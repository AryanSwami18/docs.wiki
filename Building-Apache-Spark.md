
# Building Apache Spark

The instructions provided below specify the steps to build Apache Spark version 3.0.1 in Standalone Mode on Linux on IBM Z for the following distributions:

* RHEL (7.6, 7.7, 7.8, 8.1, 8.2)
* SLES (12 SP5, 15 SP1, 15 SP2)
* Ubuntu (18.04, 20.04)

Limitation: Arrow, Hive and ORC do not currently fully support big-endian systems. The use of these components should be avoided if possible.

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

## Step 1 : Build using script

If you want to build Spark using manual steps, go to STEP 2.

Use the following commands to build Spark using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/ApacheSpark). Please make sure you have wget installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/ApacheSpark/3.0.1/build_spark.sh

# Build Spark
bash build_spark.sh   [Provide -h option to print help menu]
```

If the build completes successfully, go to STEP 4. In case of error, check logs for more details or go to STEP 2 to follow manual build steps.

## Step 2. Building Apache Spark

### 2.1) Install the dependencies

```bash
export SOURCE_ROOT=/<source_root>/
```

* RHEL (7.6, 7.7, 7.8, 8.1, 8.2)

  ```bash
  sudo yum groupinstall -y 'Development Tools'
  sudo yum install -y wget tar git libtool autoconf make
  ```

* SLES (12 SP5, 15 SP1, 15 SP2)

  ```bash
  sudo zypper install -y wget tar git libtool autoconf gcc make  gcc-c++ zip unzip gzip gawk
  ```

* Ubuntu (18.04, 20.04)

  ```bash
  sudo apt-get install -y wget tar git libtool autoconf build-essential
  ```

### 2.2) Install Java (AdoptOpenJDK 8 and 11)

  Install AdoptOpenJDK 8 (required for LevelDB JNI and Zstd JNI).

  ```bash
  curl -SL -o jdk8.tar.gz "https://github.com/AdoptOpenJDK/openjdk8-binaries/releases/download/jdk8u265-b01_openj9-0.21.0/OpenJDK8U-jdk_s390x_linux_openj9_linuxXL_8u265b01_openj9-0.21.0.tar.gz"
  sudo mkdir -p /opt/openjdk/8/
  sudo tar -zxvf jdk8.tar.gz -C /opt/openjdk/8/ --strip-components 1
  ```

  Install AdoptOpenJDK 11.

  ```bash
  sudo mkdir -p /opt/openjdk/11/
  curl -SL -o jdk11.tar.gz "https://github.com/AdoptOpenJDK/openjdk11-binaries/releases/download/jdk-11.0.8%2B10/OpenJDK11U-jdk_s390x_linux_hotspot_11.0.8_10.tar.gz"
  sudo tar -zxvf jdk11.tar.gz -C /opt/openjdk/11/ --strip-components 1
  export JAVA_HOME=/opt/openjdk/11/
  export PATH="${JAVA_HOME}/bin:${PATH}"
  ```

### 2.3) Install Maven

  ```bash
  wget -O apache-maven-3.6.3.tar.gz "https://www.apache.org/dyn/mirrors/mirrors.cgi?action=download&filename=maven/maven-3/3.6.3/binaries/apache-maven-3.6.3-bin.tar.gz"
  tar -xvf apache-maven-3.6.3.tar.gz

  export PATH="${PATH}:${SOURCE_ROOT}/apache-maven-3.6.3/bin"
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
  export LD_LIBRARY_PATH="${LD_LIBRARY_PATH}:${LEVELDBJNI_HOME}/META-INF/native/linux64/s390x"
  ```

### 2.5) Build Zstd-JNI

Install SBT (Scala build tool).

```bash
cd "${SOURCE_ROOT}"
wget -O sbt.tgz https://github.com/sbt/sbt/releases/download/v1.3.13/sbt-1.3.13.tgz
tar -zxvf sbt.tgz
export PATH="${PATH}:${SOURCE_ROOT}/sbt/bin/"
```

Build SBT-JNI 

```bash
cd "${SOURCE_ROOT}"
git clone https://github.com/joprice/sbt-jni.git
cd sbt-jni/ && git checkout v0.2.0
sbt compile package && sbt +publishLocal
```

Clone Zstd-JNI Source.

```bash
cd "${SOURCE_ROOT}"
git clone -b v1.4.5-4 https://github.com/luben/zstd-jni.git
cd zstd-jni
```

Apply patch use locally published sbt-jni plugin 
```bash
cd "${SOURCE_ROOT}"/zstd-jni
wget -O - "https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/ApacheSpark/3.0.1/patch/ZstdBuild.diff" | git apply
```

Build Zstd-JNI
```bash
cd "${SOURCE_ROOT}"/zstd-jni
JAVA_HOME="/opt/openjdk/8/" PATH="/opt/openjdk/8/bin/:${PATH}" sbt compile package
export LD_LIBRARY_PATH="${LD_LIBRARY_PATH}:${SOURCE_ROOT}/zstd-jni/target/classes/linux/s390x/"
```

### 2.6) Set Environment Variables

```bash
export MAVEN_OPTS="-Xmx3g -XX:ReservedCodeCacheSize=1024m"
```

## Step 3. Build Apache Spark

### 3.1) Clone Spark Repository

```bash
cd "${SOURCE_ROOT}"
git clone -b v3.0.1 https://github.com/apache/spark.git
cd spark
```

### 3.2) Apply Patches to Fix Known Issues

```bash
cd "${SOURCE_ROOT}/spark"
for f in \
    ColumnarBatchSuite \
    EventTimeWatermarkSuite \
    FileBasedDataSourceSuite \
    FileStreamSourceSuite \
    FlatMapGroupsWithStateSuite \
    Hashes \
    ReadSchemaSuite \
    RecordBinaryComparatorSuite \
    RowEncoderSuite \
    StatsdSinkSuite \
    StreamSuite \
    StreamingAggregationSuite \
    StreamingJoinSuite \
    SQLQuerySuite \
    SQLQuerySuite-Orc \
    UnsafeMapSuite
do
    wget -O - "https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/ApacheSpark/3.0.1/patch/${f}.diff" | git apply
done
```

### 3.3) Disable Tests for Unsupported Components

The Arrow and ORC components do not currently support big-endian systems. Run the following commands to disable their test suites:

```bash
cd "${SOURCE_ROOT}/spark"
for f in \
    sql/core/src/test/scala/org/apache/spark/sql/execution/arrow/ArrowConvertersSuite.scala \
    sql/core/src/test/scala/org/apache/spark/sql/execution/vectorized/ArrowColumnVectorSuite.scala \
    sql/core/src/test/scala/org/apache/spark/sql/execution/arrow/ArrowWriterSuite.scala \
    sql/core/src/test/scala/org/apache/spark/sql/execution/python/ExtractPythonUDFsSuite.scala \
    sql/catalyst/src/test/scala/org/apache/spark/sql/util/ArrowUtilsSuite.scala \
    sql/core/src/test/scala/org/apache/spark/sql/execution/datasources/orc/OrcV1FilterSuite.scala \
    sql/core/src/test/scala/org/apache/spark/sql/execution/datasources/orc/OrcPartitionDiscoverySuite.scala \
    sql/core/v2.3/src/test/scala/org/apache/spark/sql/execution/datasources/orc/OrcFilterSuite.scala \
    sql/core/v1.2/src/test/scala/org/apache/spark/sql/execution/datasources/orc/OrcFilterSuite.scala \
    sql/core/src/test/scala/org/apache/spark/sql/execution/datasources/orc/OrcV1SchemaPruningSuite.scala \
    sql/core/src/test/scala/org/apache/spark/sql/execution/datasources/orc/OrcSourceSuite.scala \
    sql/core/src/test/scala/org/apache/spark/sql/execution/datasources/orc/OrcV2SchemaPruningSuite.scala \
    sql/core/src/test/scala/org/apache/spark/sql/execution/datasources/orc/OrcQuerySuite.scala \
    sql/hive/src/test/scala/org/apache/spark/sql/hive/orc/HiveOrcFilterSuite.scala \
    sql/hive/src/test/scala/org/apache/spark/sql/hive/orc/HiveOrcQuerySuite.scala  \
    sql/hive/src/test/scala/org/apache/spark/sql/hive/orc/OrcHadoopFsRelationSuite.scala \
    sql/hive/src/test/scala/org/apache/spark/sql/hive/orc/HiveOrcPartitionDiscoverySuite.scala \
    sql/hive/src/test/scala/org/apache/spark/sql/hive/orc/HiveOrcSourceSuite.scala \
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

* Java Tests

  ```bash
  cd "${SOURCE_ROOT}/spark"
  ./build/mvn test -fn -DwildcardSuites=none
  ```

* Scala Tests

  ```bash
  cd "${SOURCE_ROOT}/spark"
  ./build/mvn test -fn -Dtest=none -pl '!sql/hive'
  ```

_**Note:**_

1. Hive does not currently support big-endian systems and so its test suites are skipped.
2. Tests can also be run using [sbt](http://spark.apache.org/developer-tools.html#individual-tests).

## Step 5. Apache Spark Shell

```bash
cd "${SOURCE_ROOT}/spark"
./bin/spark-shell
```

## References

<https://spark.apache.org/3.0.1/latest/building-spark.html>
<https://spark.apache.org/3.0.1/latest/spark-standalone.html>
<https://spark.apache.org/developer-tools.html#individual-tests>
