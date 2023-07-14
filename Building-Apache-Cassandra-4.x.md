# Building Apache Cassandra

The instructions provided below specify the steps to build [Apache Cassandra](http://cassandra.apache.org/) version 4.1.1 on Linux on IBM Z for the following distributions:

- RHEL (7.8, 7.9, 8.6, 8.7, 8.8, 9.0, 9.1, 9.2)
- SLES (12 SP5, 15 SP4)
- Ubuntu (20.04, 22.04, 22.10, 23.04)

The binary for Apache Cassandra version 4.1.1 can be downloaded from [here](http://cassandra.apache.org/download/). Binary works for basic operations however it might not work for some functionality like auditlogging as it uses chronicle packages which needs s390x support.
Please note that starting of server as mentioned in Step 3 below is the only verification performed on the binary.

_**General Notes:**_

- _When following the steps below please use a standard permission user unless otherwise specified._
- _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Build and Install Apache Cassandra

#### 1.1) Build using script

If you want to build Cassandra using manual steps, go to STEP 1.2.

Use the following commands to build Cassandra using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/ApacheCassandra). Please make sure you have wget installed.

```
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/ApacheCassandra/4.1.1/build_cassandra.sh

# Build Cassandra
bash build_cassandra.sh   [Provide -j for java to use [OpenJDK8, AdoptOpenJDK8, Temurin11, OpenJDK11], -t for executing build with tests]

```

If the build completes successfully, go to STEP 3. In case of error, check `logs` for more details or go to STEP 1.2 to follow manual build steps.

#### 1.2) Install dependencies

```shell
export SOURCE_ROOT=/<source_root>/
```

- RHEL (7.8, 7.9)
  ```shell
     sudo yum install -y curl git which gcc-c++ make automake autoconf libtool libstdc++-static tar wget patch words libXt-devel libX11-devel texinfo unzip python3-devel
  ```
- RHEL (8.6, 8.7, 8.8)

  ```shell
     sudo yum install -y curl git which gcc-c++ make automake autoconf libtool libstdc++ tar wget patch words libXt-devel libX11-devel unzip python39-devel procps gawk maven
  ```

- RHEL (9.0, 9.1, 9.2)
  ```shell
     sudo yum install -y curl ant junit ant-junit git which gcc-c++ make automake autoconf libtool libstdc++ tar wget patch words libXt-devel libX11-devel texinfo unzip python3-devel maven procps gawk
  ```
- SLES 12 SP5
  ```shell
     sudo zypper install -y curl git which make wget tar zip unzip words gcc7 gcc7-c++ patch libtool automake autoconf ccache xorg-x11-proto-devel xorg-x11-devel alsa-devel cups-devel libffi48-devel libstdc++6-locale glibc-locale libstdc++-devel libXt-devel libX11-devel texinfo gawk gdbm-devel libbz2-devel libdb-4_8-devel libopenssl-devel libuuid-devel readline-devel xz-devel zlib-devel libffi48-devel
     sudo ln -sf /usr/bin/gcc-7 /usr/bin/gcc
     sudo ln -sf /usr/bin/g++-7 /usr/bin/g++
     sudo ln -sf /usr/bin/gcc /usr/bin/cc
  ```
- SLES 15 SP4
  ```shell
     sudo zypper install -y gzip curl git which make wget tar zip unzip gcc-c++ patch libtool automake autoconf ccache xorg-x11-proto-devel xorg-x11-devel alsa-devel cups-devel libstdc++6-locale glibc-locale libstdc++-devel libXt-devel libX11-devel texinfo python3-devel maven
  ```
- Ubuntu (20.04, 22.04, 22.10, 23.04)
  ```shell
     sudo apt-get install -y curl ant ant-optional junit git tar g++ make automake autoconf libtool wget patch libx11-dev libxt-dev pkg-config texinfo locales-all unzip python3-dev maven
  ```

#### 1.3) Build `libffi` library (only needed for AdoptOpenJDK8 on Ubuntu, SLES and RHEL 9.x)

```shell
   cd $SOURCE_ROOT/
   wget ftp://sourceware.org/pub/libffi/libffi-3.2.1.tar.gz
   tar xvfz libffi-3.2.1.tar.gz
   cd libffi-3.2.1
   ./configure --prefix=/usr/local
   make
   sudo make install
   sudo ldconfig
   sudo ldconfig /usr/local/lib64
```

#### 1.4) Install netty-tcnative

```shell
   cd $SOURCE_ROOT/
   wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/ApacheCassandra/4.1.1/patch/build_netty.sh
   bash build_netty.sh -y  # Provide -j for java to use [OpenJDK8, AdoptOpenJDK8, Temurin11, OpenJDK11]
```

#### 1.5) Install Java

- With AdoptOpenJDK8 hotspot

  - Download and install AdoptOpenJDK8 from [here](https://github.com/AdoptOpenJDK/openjdk8-binaries/releases/download/jdk8u282-b08/OpenJDK8U-jdk_s390x_linux_hotspot_8u282b08.tar.gz).

- With OpenJDK8

  - RHEL
    ```bash
            sudo yum install -y java-1.8.0-openjdk-devel.s390x
            sudo update-alternatives --install "/usr/bin/java" "java" "/usr/lib/jvm/java-1.8.0-openjdk/bin/java" 20
            sudo update-alternatives --install "/usr/bin/javac" "javac" "/usr/lib/jvm/java-1.8.0-openjdk/bin/javac" 20
            sudo update-alternatives --set java "/usr/lib/jvm/java-1.8.0-openjdk/bin/java"
            sudo update-alternatives --set javac "/usr/lib/jvm/java-1.8.0-openjdk/bin/javac"
    ```
  - SLES
    ```bash
            sudo zypper install -y java-1_8_0-openjdk-devel
            sudo update-alternatives --install "/usr/bin/java" "java" "/usr/lib64/jvm/java-1.8.0-openjdk/bin/java" 20
            sudo update-alternatives --install "/usr/bin/javac" "javac" "/usr/lib64/jvm/java-1.8.0-openjdk/bin/javac" 20
            sudo update-alternatives --set java "/usr/lib64/jvm/java-1.8.0-openjdk/bin/java"
            sudo update-alternatives --set javac "/usr/lib64/jvm/java-1.8.0-openjdk/bin/javac"
    ```
  - Ubuntu
    ```bash
            sudo apt-get install -y openjdk-8-jre openjdk-8-jdk
            sudo update-alternatives --install "/usr/bin/java" "java" "/usr/lib/jvm/java-8-openjdk-s390x/bin/java" 20
            sudo update-alternatives --install "/usr/bin/javac" "javac" "/usr/lib/jvm/java-8-openjdk-s390x/bin/javac" 20
            sudo update-alternatives --set java "/usr/lib/jvm/java-8-openjdk-s390x/bin/java"
            sudo update-alternatives --set javac "/usr/lib/jvm/java-8-openjdk-s390x/bin/javac"
    ```

- With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)

  - Download and install Eclipse Adoptium Temurin Runtime (Java 11) from [here](https://adoptium.net/releases.html?variant=openjdk11&jvmVariant=hotspot).

- With OpenJDK 11
  - RHEL
    ```bash
    sudo yum install -y java-11-openjdk-devel
    ```
  - SLES
    ```bash
    sudo zypper install -y java-11-openjdk
    ```
  - Ubuntu
    ```bash
    sudo apt-get install -y openjdk-11-jdk
    ```

_**Note:**_ Version `jdk-11.0.14.1+1` was used for Eclipse Adoptium Temurin Runtime while verifying these instructions.

##### 1.6) Set JAVA_HOME

```shell
 export JAVA_HOME=/<path to java>/
 export PATH=$JAVA_HOME/bin:$PATH
```

#### 1.7) Install maven (Only for SLES 12.5 and RHEL 7.x)

```bash
cd $SOURCE_ROOT/
wget https://archive.apache.org/dist/maven/maven-3/3.6.3/binaries/apache-maven-3.6.3-bin.tar.gz
tar -xvzf apache-maven-3.6.3-bin.tar.gz
export PATH=$PATH:$SOURCE_ROOT/apache-maven-3.6.3/bin/
```

#### 1.8) Build netty

```bash
cd $SOURCE_ROOT/
git clone https://github.com/netty/netty.git
cd netty
git checkout netty-4.1.58.Final
curl -sSL https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/ApacheCassandra/4.1.1/patch/netty.patch | git apply
mvn install -DskipTests -Dmaven.javadoc.skip=true
```

#### 1.9) Build Chronicle-bytes

```bash
cd $SOURCE_ROOT/
git clone https://github.com/OpenHFT/Chronicle-Bytes
cd Chronicle-Bytes
git checkout chronicle-bytes-2.20.111
curl -sSL https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/ApacheCassandra/4.0.6/patch/bytes.patch | git apply
mvn install -DskipTests -Dmaven.javadoc.skip=true
```

#### 1.10) Install Ant (Only for RHEL 7.x/8.x, SLES)

```bash
cd $SOURCE_ROOT/
export ANT_HOME=/opt/ant
sudo mkdir -p "$ANT_HOME"
curl -SL -o ant.tar.gz https://archive.apache.org/dist/ant/binaries/apache-ant-1.10.4-bin.tar.gz
sudo tar -xvf ant.tar.gz -C "$ANT_HOME" --strip-components=1
export PATH=$ANT_HOME/bin:$PATH
```

#### 1.11) Install Python3.7 (Only for SLES 12.5)

```bash
cd $SOURCE_ROOT/
wget https://www.python.org/ftp/python/3.7.4/Python-3.7.4.tgz
tar -xzf Python-3.7.4.tgz
cd Python-3.7.4
./configure
make
sudo make install
```

#### 1.11) Set environment variables

```bash
export LANG="en_US.UTF-8"
export JAVA_TOOL_OPTIONS="-Dfile.encoding=UTF8"
export CASSANDRA_USE_JDK11=true # Use this for JDK11 only!!
export LD_LIBRARY_PATH=$SOURCE_ROOT/netty-tcnative/boringssl-static/target/native-jar-work/META-INF/native/:$SOURCE_ROOT/netty/transport-native-epoll/target/classes/META-INF/native/
```

Create the necessary links

```bash
sudo ldconfig
sudo ldconfig /usr/local/lib64
```

#### 1.12) Download Cassandra source code

```bash
cd $SOURCE_ROOT/
git clone https://github.com/apache/cassandra.git
cd cassandra
git checkout cassandra-4.1.1
curl -sSL https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/ApacheCassandra/4.1.1/patch/cassandra.patch | git apply
# Use JVM default for stack size (exisiting size is too small for OpenJDK8)
sed -i "/Xss/d" build.xml
sed -i "/Xss/d" conf/jvm-server.options
```

#### 1.13) Build

```bash
cd $SOURCE_ROOT/cassandra
ant
```

Copy cassandra to /usr/local/

```bash
sudo cp -r "$SOURCE_ROOT/cassandra" "/usr/local/"
export PATH=/usr/local/cassandra/bin:$PATH
```

## Step 2: Run test suite (Optional)

```bash
cd $SOURCE_ROOT/cassandra/
ant test
```

**Note:**  
1: If build fails with JavaHeap size issue then set `ANT_OPTS="-Xms4G -Xmx4G"`

2: In case `AuditLoggerTest` test fails , delete file `./audit/metadata.cq4t` and re-run the test.

3: `SASIIndexTest` test may fail on `OpenJDK8/AdoptOpenJDK8` due to similar issue listed [here](https://github.com/adoptium/aqa-tests/issues/1052).

4: Several timeout tests and related failures can be addressed by re-running tests after changing the `timeout` and `key_cache_size_in_mb` value as follows:

```bash
echo "key_cache_size_in_mb: 12" >> "${SOURCE_ROOT}/cassandra/test/conf/cassandra.yaml"
sed -i '/name="test.timeout"/ s/value.*/value="900000" \/>/' "${SOURCE_ROOT}/cassandra/build.xml"
```

5: Handful of tests such as `CQLUserAuditTest, CQLUserAuditTest, OperationFctsTest, MemtableSizeTest, CellSpecTest` test may fail on `OpenJDK8/AdoptOpenJDK8` due to JDK8 implementation on `s390x`. These tests may pass using [IBM Semeru JDK8](https://github.com/ibmruntimes/semeru8-binaries/releases/download/jdk8u352-b08_openj9-0.35.0/ibm-semeru-open-jdk_s390x_linux_8u352b08_openj9-0.35.0.tar.gz) distribution after upgrading `jamm` version to `v3.3.0` in `build.xml`.

6: To run individual test, use following command:

```bash
ant test -Dtest.name=xxx
```

For example, if org.apache.cassandra.io.sstable.IndexSummaryManagerTest fails, you can execute the individual test by:

```bash
ant test -Dtest.name=IndexSummaryManagerTest
```

## Step 3: Start Cassandra Server (Optional)

```bash
cassandra -f
```

_**Note:** In case of an error `no permission to create directory /usr/local/cassandra/bin/../data/data`, modify the ownership as follows:_

```bash
   sudo chown -R "$USER" "/usr/local/cassandra"
```

Start an interactive client as follows in another session after the server is ready

    cqlsh
    Connected to Test Cluster at 127.0.0.1:9042
    [cqlsh 6.1.0 | Cassandra 4.1.1-SNAPSHOT | CQL spec 3.4.6 | Native protocol v5]
    Use HELP for help.
    cqlsh>

Type in the following commands:

    cqlsh> SELECT cluster_name, listen_address FROM system.local;

    cluster_name | listen_address
    --------------+----------------
    Test Cluster |      127.0.0.1

    (1 rows)

    cqlsh> -- Create a keyspace
    cqlsh> CREATE KEYSPACE IF NOT EXISTS store WITH REPLICATION = { 'class' : 'SimpleStrategy', 'replication_factor' : '1' };

    cqlsh> -- Create a table
    cqlsh> CREATE TABLE IF NOT EXISTS store.shopping_cart (
        userid text PRIMARY KEY,
        item_count int,
        last_update_timestamp timestamp
        );

    cqlsh> -- Insert some data
    cqlsh> INSERT INTO store.shopping_cart
        (userid, item_count, last_update_timestamp)
        VALUES ('9876', 2, toTimeStamp(now()));
    cqlsh> INSERT INTO store.shopping_cart
        (userid, item_count, last_update_timestamp)
        VALUES ('1234', 5, toTimeStamp(now()));

    cqlsh>  SELECT * FROM store.shopping_cart;

    userid | item_count | last_update_timestamp
    --------+------------+---------------------------------
    1234 | 5 | 2023-06-06 07:42:29.899000+0000
    9876 | 2 | 2023-06-06 07:42:20.899000+0000

(2 rows)
cqlsh>

If your session looks similar to what's above, your single node cluster is operational!

## References:

- http://cassandra.apache.org/
- https://cassandra.apache.org/doc/latest/cassandra/getting_started/index.html
- https://cassandra.apache.org/doc/latest/cassandra/getting_started/querying.html
