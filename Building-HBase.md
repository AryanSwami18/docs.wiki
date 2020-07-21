# Building HBase

The instructions provided below specify the steps to build HBase version 2.2.4 on Linux on IBM Z for following distributions:

* RHEL (7.6, 7.7, 7.8, 8.1, 8.2)
* SLES (12 SP4, 12 SP5, 15 SP1)
* Ubuntu (16.04, 18.04, 20.04)

_**General Notes:**_  

* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Building and Installing HBase

```bash
export SOURCE_ROOT=/<source_root>/
```

### 1.1) Install dependencies

* RHEL (7.6, 7.7, 7.8)
  * With OpenJDK

    ```bash
    sudo yum install -y git wget tar make gcc java-1.8.0-openjdk.s390x java-1.8.0-openjdk-devel.s390x ant ant-junit.noarch unzip hostname gcc-c++
    ```
  * With AdoptOpenJDK

    ```bash
    sudo yum install -y git wget tar make gcc unzip hostname gcc-c++
    ```
    * Download and install AdoptOpenJDK 8 with OpenJ9 from [here](https://adoptopenjdk.net/releases.html?variant=openjdk8&jvmVariant=openj9#s390x_linux).

* RHEL (8.1, 8.2)
  * With OpenJDK

    ```bash
    sudo yum install -y git wget tar make gcc maven java-1.8.0-openjdk.s390x java-1.8.0-openjdk-devel.s390x ant unzip hostname diffutils gcc-c++
    ```
  * With AdoptOpenJDK

    ```bash
    sudo yum install -y git wget tar make gcc maven ant unzip hostname diffutils gcc-c++
    ```
    * Download and install AdoptOpenJDK 8 with OpenJ9 from [here](https://adoptopenjdk.net/releases.html?variant=openjdk8&jvmVariant=openj9#s390x_linux).

* SLES (12 SP4, 12 SP5, 15 SP1)
  * With OpenJDK

    ```bash
    sudo zypper install git wget tar make gcc java-1_8_0-openjdk java-1_8_0-openjdk-devel ant ant-junit ant-nodeps net-tools gcc-c++ unzip awk gzip curl
    ```
  * With AdoptOpenJDK

    ```bash
    sudo zypper install git wget tar make gcc ant ant-junit ant-nodeps net-tools gcc-c++ unzip awk gzip curl
    ```
    * Download and install AdoptOpenJDK 8 with OpenJ9 from [here](https://adoptopenjdk.net/releases.html?variant=openjdk8&jvmVariant=openj9#s390x_linux).

* Ubuntu (16.04, 18.04, 20.04)
  * With OpenJDK

    ```bash
    sudo apt-get update
    sudo apt-get install -y git openjdk-8-jdk wget maven tar make gcc g++ ant curl unzip
    ```
  * With AdoptOpenJDK

    ```bash
    sudo apt-get update
    sudo apt-get install -y git wget maven tar make gcc g++ ant curl unzip
    ```
    * Download and install AdoptOpenJDK 8 with OpenJ9 from [here](https://adoptopenjdk.net/releases.html?variant=openjdk8&jvmVariant=openj9#s390x_linux).

### 1.2) Download and install maven (for SLES and RHEL 7.x)

```bash
cd $SOURCE_ROOT
wget https://archive.apache.org/dist/maven/maven-3/3.3.9/binaries/apache-maven-3.3.9-bin.tar.gz
tar zxf apache-maven-3.3.9-bin.tar.gz
```

### 1.3) Set environment variable

```bash
export JAVA_HOME=<path to java>
export PATH=$JAVA_HOME/bin:$PATH
export MAVEN_OPTS="-Xms1024m -Xmx1024m -XX:MaxPermSize=1024m"
export PATH=$SOURCE_ROOT/apache-maven-3.3.9/bin:$PATH #(for SLES and RHEL 7.x)
```

### 1.4) Get the HBase source

```bash
cd $SOURCE_ROOT
git clone git://github.com/apache/hbase.git
cd hbase
git checkout rel/2.2.4
```
  
### 1.5) Build Protobuf [2.5.0](https://github.com/linux-on-ibm-z/docs/wiki/Building-Google-Protobuf-2.5.0) till step no.5 and install the Maven artifacts as follows

```bash
mvn install:install-file -DgroupId=com.google.protobuf -DartifactId=protoc -Dversion=2.5.0 -Dclassifier=linux-s390_64 -Dpackaging=exe -Dfile=/<v2.5.0 build location>protobuf/src/.libs/protoc
```

### 1.6) Build Protobuf 3.5.1

For installing dependencies please follow Step 2: Install the build dependencies from [Building 3.x Protobuf](https://github.com/linux-on-ibm-z/docs/wiki/Building-ProtoBuf-3.x)
  
```bash
cd $SOURCE_ROOT
git clone https://github.com/protocolbuffers/protobuf.git
cd protobuf
git checkout v3.5.1
git submodule update --init --recursive
```

Edit following file:

```diff
--- a/src/google/protobuf/stubs/atomicops_internals_generic_gcc.h
+++ b/src/google/protobuf/stubs/atomicops_internals_generic_gcc.h
@@ -146,6 +146,14 @@ inline Atomic64 NoBarrier_Load(volatile const Atomic64* ptr) {
   return __atomic_load_n(ptr, __ATOMIC_RELAXED);
 }

+inline Atomic64 Release_CompareAndSwap(volatile Atomic64* ptr,
+                                       Atomic64 old_value,
+                                       Atomic64 new_value) {
+  __atomic_compare_exchange_n(ptr, &old_value, new_value, false,
+                              __ATOMIC_RELEASE, __ATOMIC_ACQUIRE);
+  return old_value;
+}
+
 #endif // defined(__LP64__)

 }  // namespace internal
```

```bash
./autogen.sh
./configure
make
mvn install:install-file -DgroupId=com.google.protobuf -DartifactId=protoc -Dversion=3.5.1-1 -Dclassifier=linux-s390_64 -Dpackaging=exe -Dfile=/<SOURCE_ROOT>/protobuf/src/.libs/protoc
```

### 1.7) Build HBase

```bash
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:<v3.5.1_source_path>/src/.libs:<v2.5.0_source_path>/src/.libs
cd $SOURCE_ROOT/hbase
mvn package -DskipTests
```

### 1.8) Run test cases(Optional)  

```bash
mvn test -fn
```

_**Note:** Following test failures are observed on s390x_
  
* Tests which are failing with OpenJDK or AdoptOpenJDK consistently
  * `org.apache.hadoop.hbase.filter.TestFuzzyRowFilter`: This test fails because function `java.nio.Bits.unaligned()` doesn't return true on s390x. This issue is been tracked [here](http://mail.openjdk.java.net/pipermail/jdk8u-dev/2017-February/006396.html).  
  * `org.apache.hadoop.hbase.procedure2.store.TestProcedureStoreTracker`: This test fails due to time out. Increasing `surefire.timeout` value in pom.xml to around 9000, resolves this test case.

    ```diff
    --- a/pom.xml
    +++ b/pom.xml
    @@ -1254,7 +1254,7 @@
           <test.output.tofile>true</test.output.tofile>
    -  <surefire.timeout>900</surefire.timeout>
    +  <surefire.timeout>9000</surefire.timeout>
           <test.exclude.pattern></test.exclude.pattern>
    ```

* Tests which fails with the error `SUREFIRE-859: JVMDUMP013I Processed dump event "systhrow", detail java/lang/OutOfMemoryError"` can be resolved by increasing the stack size using `ulimit -s 9999999`
  Maven heap can also be increased to address OutOfMemoryError
  `export MAVEN_OPTS="-Xmx4000m"`  
  
* Tests which are failing intermittently
  _**Note:** The following is a list of tests which are passed after either increasing the timeout value or rerunning individual test._
   
  * `org.apache.hadoop.hbase.TestChoreService`
  * `org.apache.hadoop.hbase.util.TestWeakObjectPool`  
  * `org.apache.hadoop.hbase.master.snapshot.TestSnapshotManager`
  * `org.apache.hadoop.hbase.coprocessor.example.TestValueReplacingCompaction`
  * `org.apache.hadoop.hbase.filter.TestMultipleColumnPrefixFilter`
  * `org.apache.hadoop.hbase.coprocessor.TestSecureExport`
  * `org.apache.hadoop.hbase.regionserver.TestStripeStoreFileManager`

Some stubborn test cases timeout despite increasing values suggested above. These are:

* `org.apache.hadoop.hbase.types.TestCopyOnWriteMaps`
* `org.apache.hadoop.hbase.procedure2.store.TestProcedureStoreTracker`
* `org.apache.hadoop.hbase.snapshot.TestExportSnapshotWithTemporaryDirectory`
* `org.apache.hadoop.hbase.regionserver.TestMemStoreLAB`
* `org.apache.hadoop.hbase.util.TestAvlUtil`
* `org.apache.hadoop.hbase.regionserver.TestMetricsTableAggregate`
* `org.apache.hadoop.hbase.snapshot.TestSnapshotManifest`

Such test cases can be modified to run as `IntegrationTests` to allow for more resources. As an example,

```diff
--- a/hbase-common/src/test/java/org/apache/hadoop/hbase/types/TestCopyOnWriteMaps.java
+++ b/hbase-common/src/test/java/org/apache/hadoop/hbase/types/TestCopyOnWriteMaps.java
@@ -30,12 +30,13 @@ import java.util.concurrent.ThreadLocalRandom;
 import org.apache.hadoop.hbase.HBaseClassTestRule;
 import org.apache.hadoop.hbase.testclassification.MiscTests;
 import org.apache.hadoop.hbase.testclassification.SmallTests;
+import org.apache.hadoop.hbase.testclassification.IntegrationTests;
 import org.junit.Before;
 import org.junit.ClassRule;
 import org.junit.Test;
 import org.junit.experimental.categories.Category;
 
-@Category({ MiscTests.class, SmallTests.class })
+@Category({ MiscTests.class, IntegrationTests.class })
 public class TestCopyOnWriteMaps {
   @ClassRule
   public static final HBaseClassTestRule CLASS_RULE =
```

* Tests which are failing with AdoptOpenJDK consistently (which are also observed on x86)
  * `org.apache.hadoop.hbase.snapshot.TestExportSnapshotNoCluster`
  * `org.apache.hadoop.hbase.io.TestHeapSize`
  * `org.apache.hadoop.hbase.tool.coprocessor.CoprocessorValidatorTest`
  * `org.apache.hadoop.hbase.util.TestJSONMetricUtil`

* Tests which are failing with OpenJDK consistently (which are also observed on x86)
  * `org.apache.hadoop.hbase.snapshot.TestExportSnapshotNoCluster`
  * `org.apache.hadoop.hbase.io.TestHeapSize` fails due to the `Zero` variant of OpenJDK 8 that is supported on s390x. It is also observed on x86 when `Zero` variant is enabled.

## Step 2: Start HBase shell

### 2.1) Get `jffi` source code

_**Note:** HBase needs a native library (libjffi-1.2.so: java foreign language interface)_

```bash
cd $SOURCE_ROOT
wget https://github.com/jnr/jffi/archive/1.2.0.tar.gz
tar -xvf 1.2.0.tar.gz
cd jffi-1.2.0/
```

### 2.2) Edit following files

* `$SOURCE_ROOT/jffi-1.2.0/jni/GNUmakefile`

  ```diff
  --- a/jni/GNUmakefile
  +++ b/jni/GNUmakefile
  @@ -68,7 +68,7 @@ WERROR = -Werror
   ifneq ($(OS),darwin)
     WFLAGS += -Wundef $(WERROR)
   endif
  -WFLAGS += -W -Wall -Wno-unused -Wno-parentheses
  +WFLAGS += -W -Wall -Wno-unused -Wno-parentheses -Wno-unused-parameter
   PICFLAGS = -fPIC
   SOFLAGS = # Filled in for each OS specifically
   FFI_MMAP_EXEC = -DFFI_MMAP_EXEC_WRIT
  @@ -183,7 +183,7 @@ ifeq ($(OS), darwin)
   endif
  
   ifeq ($(OS), linux)
  -  SOFLAGS = -shared -mimpure-text -static-libgcc -Wl,-soname,$(@F) -Wl,-O1
  +  SOFLAGS = -shared -static-libgcc -Wl,-soname,$(@F) -Wl,-O1
     CFLAGS += -pthread
   endif
  
  ```

* `$SOURCE_ROOT/jffi-1.2.0/libtest/GNUmakefile`

  ```diff
  --- a/libtest/GNUmakefile
  +++ b/libtest/GNUmakefile
  @@ -45,9 +45,9 @@ TEST_OBJS := $(patsubst $(SRC_DIR)/%.c, $(TEST_BUILD_DIR)/%.o, $(TEST_SRCS))
   #   http://weblogs.java.net/blog/kellyohair/archive/2006/01/compilation_of_1.html
   JFLAGS = -fno-omit-frame-pointer -fno-strict-aliasing
   OFLAGS = -O2 $(JFLAGS)
  -WFLAGS = -W -Werror -Wall -Wno-unused -Wno-parentheses
  +WFLAGS = -W -Werror -Wall -Wno-unused -Wno-parentheses -Wno-unused-parameter
   PICFLAGS = -fPIC
  -SOFLAGS = -shared -mimpure-text -Wl,-O1
  +SOFLAGS = -shared -Wl,-O1
   LDFLAGS += $(SOFLAGS)
  
   IFLAGS = -I"$(BUILD_DIR)"
  ```

### 2.3) Build with ant

```bash
ant jar
```

_**Note:** There are some test case failures. The library file is created in `/<source_root>/jffi-1.2.0/build/jni/libjffi-1.2.so`_

### 2.4) Add `libjffi-1.2.so` to `jruby-complete-9.1.13.0.jar` for s390x

```bash
mkdir $SOURCE_ROOT/jar_tmp
cp ~/.m2/repository/org/jruby/jruby-complete/9.1.13.0/jruby-complete-9.1.13.0.jar $SOURCE_ROOT/jar_tmp
cd $SOURCE_ROOT/jar_tmp
jar xf jruby-complete-9.1.13.0.jar
mkdir jni/s390x-Linux
cp $SOURCE_ROOT/jffi-1.2.0/build/jni/libjffi-1.2.so jni/s390x-Linux
jar uf jruby-complete-9.1.13.0.jar jni/s390x-Linux/libjffi-1.2.so
mv jruby-complete-9.1.13.0.jar ~/.m2/repository/org/jruby/jruby-complete/9.1.13.0/jruby-complete-9.1.13.0.jar
```

### 2.5) Start HBase shell

```bash
cd $SOURCE_ROOT/hbase
bin/start-hbase.sh
bin/hbase shell
```

_**Note:** On SLES you may get following messages during `shell` startup_

```plaintext
[INFO] Unable to bind key for unsupported operation: up-history
[INFO] Unable to bind key for unsupported operation: down-history
```

Modify `/etc/inputrc` and replace `up-history` by `previous-history` and `down-history` by `next-history` to avoid such messages.

## References

<https://hbase.apache.org/>  
<https://github.com/apache/hbase>
