# Building HBase
The instructions provided below specify the steps to build [HBase](https://hbase.apache.org/) version 2.5.2 on Linux on IBM Z for following distributions:

* RHEL (7.8, 7.9, 8.4, 8.6, 8.7, 9.0, 9.1)
* SLES (12 SP5, 15 SP4)
* Ubuntu (18.04, 20.04, 22.04, 22.10)

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Download and Install HBase

```bash
export SOURCE_ROOT=/<source_root>/
```
### 1.1) Install prerequisites

* RHEL (7.8, 7.9, 8.4, 8.6, 8.7, 9.0, 9.1)
```bash
sudo yum install -y git wget tar make gcc ant hostname curl java-1.8.0-openjdk-devel
```

* SLES (12 SP5, 15 SP4)
```bash
sudo zypper install -y git wget tar make gcc ant gawk gzip hostname curl java-1_8_0-openjdk-devel
```

* Ubuntu (18.04, 20.04, 22.04, 22.10)
```bash
sudo apt update
sudo apt-get install -y git wget tar make gcc libjffi-jni hostname curl
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/lib/s390x-linux-gnu/jni/
```


### 1.2) Install JRE
The community uses the HotSpot variant of the JVM and Java 11 is in preliminary support. Using Eclipse Adoptium Temurin Runtime 8 and Hadoop profile 2 is recommended! Read more about that [here](https://hbase.apache.org/book.html#basic.prerequisites). Some issues were observed during testing with IBM Semeru Runtime 8 and 11 and using it is not recommended.

* With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)
  * Download and install Eclipse Adoptium Temurin Runtime 8 from [here] (https://github.com/AdoptOpenJDK/openjdk8-binaries/releases).
  * Download and install Eclipse Adoptium Temurin Runtime 11 from [here] (https://adoptium.net/releases.html?variant=openjdk11&jvmVariant=hotspot).

* With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9)

  * Download and install IBM Semeru Runtime (Java 8 or 11) from [here] (https://developer.ibm.com/languages/java/semeru-runtimes/downloads).

* With OpenJDK
    * RHEL (7.8, 7.9, 8.4, 8.6, 8.7, 9.0, 9.1)
      * Java 8
      ```bash
      sudo yum install -y java-1.8.0-openjdk
      ```
      * Java 11
      ```bash
      sudo yum install -y java-11-openjdk
      ```

    * SLES (12 SP5, 15 SP4)
      * Java 8
      ```bash
      sudo zypper install -y java-1_8_0-openjdk
      ```
      * Java 11
      ```bash
      sudo zypper install -y java-11-openjdk
      ```

    * Ubuntu (18.04, 20.04, 22.04, 22.10)
      * Java 8
      ```bash
      sudo apt-get install -y openjdk-8-jre
      ```
      * Java 11
      ```bash
      sudo apt-get install -y openjdk-11-jre
      ```

### 1.3) Install libffi library (Only for Adoptium Temurin 8 Runtime)

Temurin 8 requires `libffi.so.6` library.
```bash
cd "$SOURCE_ROOT"
wget ftp://sourceware.org/pub/libffi/libffi-3.2.1.tar.gz
tar xvfz libffi-3.2.1.tar.gz
cd libffi-3.2.1
./configure --prefix=/usr/local
make
sudo make install
sudo ldconfig /usr/local/lib /usr/local/lib64
```
### 1.4) Build libjffi (Only on RHEL and SLES)

_**Note:** HBase needs a native library (libjffi-1.2.so: java foreign language interface). Build with java 8!_

```bash
cd $SOURCE_ROOT
wget https://github.com/jnr/jffi/archive/jffi-1.2.23.tar.gz
tar -xzvf jffi-1.2.23.tar.gz
cd jffi-jffi-1.2.23
ant
export LD_LIBRARY_PATH=${SOURCE_ROOT}/jffi-jffi-1.2.23/build/jni/${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
```
### 1.5) Download the HBase binary
```bash
cd $SOURCE_ROOT
wget https://dlcdn.apache.org/hbase/2.5.2/hbase-2.5.2-bin.tar.gz
tar xvf hbase-2.5.2-bin.tar.gz
export PATH=$SOURCE_ROOT/hbase-2.5.2/bin:$PATH
```
### 1.6) Set the environment
```bash
 export JAVA_HOME=<path to Java installation directory>
 export PATH=$JAVA_HOME/bin:$PATH
```
## Step 2: Verification (optional)

Use the following commands to run HBase server:

```bash
start-hbase.sh
```
The HBase Web UI could be accessed from `http://<IP or domain name of the host>:16010` after HBase server is successfully started.
Then use the following command to run `hbase shell`:

```bash
hbase shell
```
The output should contain logs similar to:
```bash
Version 2.5.2, r35310fcd6b11a1d04d75eb7db2e592dd34e4d5b6, Thu Oct 13 11:42:20 PDT 2022
```
In `hbase shell` console, type in the following commands:
```bash
hbase:001:0> create 'test', 'cf'
Created table test
Took 0.9315 seconds
=> Hbase::Table - test
hbase:002:0> list 'test'
TABLE
test
1 row(s)
Took 0.0197 seconds
=> ["test"]
hbase:003:0> put 'test', 'row1', 'cf:a', 'value1'
Took 0.0970 seconds
hbase:004:0> put 'test', 'row2', 'cf:b', 'value2'
Took 0.0035 seconds
hbase:005:0> put 'test', 'row3', 'cf:c', 'value3'
Took 0.0046 seconds
hbase:006:0> scan 'test'
ROW                         COLUMN+CELL
 row1                       column=cf:a, timestamp=2022-12-20T06:43:50.334, value=value1
 row2                       column=cf:b, timestamp=2022-12-20T06:43:56.064, value=value2
 row3                       column=cf:c, timestamp=2022-12-20T06:44:03.115, value=value3
3 row(s)
Took 0.0195 seconds
hbase:007:0> get 'test', 'row1'
COLUMN                      CELL
 cf:a                       timestamp=2022-12-20T06:43:50.334, value=value1
1 row(s)
Took 0.0180 seconds
hbase:008:0> exit

```
If your session looks similar to the above, congrats, your standalone HBase server is operational!

Use the following commands to stop HBase server:

```bash
stop-hbase.sh
```
## References

- https://hbase.apache.org/
- https://github.com/apache/hbase
- https://hbase.apache.org/book.html#quickstart
