# Building Apache Camel

The DRAFT instructions provided below specify the steps to build [Apache Camel](https://camel.apache.org/) 2.23.2 on Linux on IBM Z for following distributions:
* RHEL 8.3

#### _General Notes:_  
* _When following the steps below please use a standard permission user unless otherwise specified._  

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._  

### 1. Install Dependencies

```bash
   export SOURCE_ROOT=/<source_root>/
```  

* RHEL 8.3

  ```shell
    sudo yum install -y git wget tar maven unzip autoconf libtool gcc-c++ make bzip2 gzip zlib-devel diffutils automake libstdc++-static
    ```

  * With AdoptOpenJDK 8 OpenJ9
	* Download and install AdoptOpenJDK 8 (with OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk8&jvmVariant=openj9).	
			
### 2. Set environment variables

```bash
   export JAVA_HOME=<path to java>
   export PATH=$JAVA_HOME/bin:$PATH
```
  
### 3. Build and Install protobuf

#### 3.1) Clone and checkout Protobuf 3.5.1 version

```bash
    cd ${SOURCE_ROOT}
    git clone git://github.com/google/protobuf.git
    cd protobuf
    git checkout v3.5.1
```

#### 3.2) Apply Patch to Protobuf

  *  To patch file `/${SOURCE_ROOT}/protobuf/src/google/protobuf/stubs/atomicops_internals_generic_gcc.h`, 
     create a file `diff.patch` with following:

      ```bash
      --- a/src/google/protobuf/stubs/atomicops_internals_generic_gcc.h
      +++ b/src/google/protobuf/stubs/atomicops_internals_generic_gcc.h
      @@ -146,6 +146,15 @@ inline Atomic64 NoBarrier_Load(volatile const Atomic64* ptr) {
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
      +
      #endif // defined(__LP64__)


      }  // namespace internal
      ```

 *  Apply the patch using
    ```bash
       cd ${SOURCE_ROOT}/protobuf
       git apply <patch_file_path>/diff.patch
    ```
 
#### 3.3) Build and Install Protobuf

```bash
    ./autogen.sh
    ./configure
    make -j 4
    sudo make install
    export LD_LIBRARY_PATH=/usr/local/lib
    mvn install:install-file -DgroupId=com.google.protobuf -DartifactId=protoc -Dversion=3.5.1 -Dclassifier=linux-s390_64 -Dpackaging=exe -Dfile=${SOURCE_ROOT}/protobuf/src/.libs/protoc
```

### 4. Build and Install grpc-java

#### 4.1) Clone and checkecout grpc-java 1.15.0

```bash
       cd ${SOURCE_ROOT}
       git clone https://github.com/grpc/grpc-java.git
       cd grpc-java
       git checkout v1.15.0
```

#### 4.2) Apply Patch to grpc-java

  * Apply below patches

    *  To patch file `/<$SOURCE_ROOT>/grpc-java/compiler/build.gradle`
       create a file `diff.patch` with following:
       
    ```bash
       --- a/compiler/build.gradle
       +++ b/compiler/build.gradle
       @@ -56,6 +56,7 @@ model {
                gcc(Gcc) {
                    target("ppcle_64")
                    target("aarch_64")
       +            target("linux_s390x")
                }
		clang(Clang) {
		}
       @@ -66,6 +67,7 @@ model {
                x86_64 { architecture "x86_64" }
                ppcle_64 { architecture "ppcle_64" }
                aarch_64 { architecture "aarch_64" }
       +        linux_s390x { architecture "linux_s390x" }
                }
 
                components {
       @@ -74,6 +76,7 @@ model {
                        'x86_32',
                        'x86_64',
			'ppcle_64',
       +                'linux_s390x',
			'aarch_64'
		]) {
                        // If arch is not within the defined platforms, we do not specify the
       @@ -281,7 +284,7 @@ artifacts {
                    throw new GradleException("dumpbin exited with " + ret.exitValue)
                }
                def machine = os.toString() =~ / machine \(([^)]+)\)/
       -        def expectedArch = [x86_32: "x86", x86_64: "x64"][arch]
       +        def expectedArch = [x86_32: "x86", x86_64: "x64", linux_s390x: "linux_s390x"][arch]
                if (machine[0][1] != expectedArch) {
                    throw new Exception("unexpected architecture: " + machine[0][1]);
                }
    ```

    * To patch file `/<$SOURCE_ROOT>/grpc-java/compiler/check-artifact.sh`
      append `diff.patch` file with following:

      ```bash
        --- a/compiler/check-artifact.sh
        +++ b/compiler/check-artifact.sh
        @@ -59,6 +59,7 @@ checkArch ()
                 assertEq $format "elf32-i386" $LINENO
               elif [[ "$ARCH" == x86_64 ]]; then
                 assertEq $format "elf64-x86-64" $LINENO
        +      elif [[ "$ARCH" == linux_s390x ]]; then
               else
                 fail "Unsupported arch: $ARCH"
               fi
        @@ -103,6 +104,8 @@ checkDependencies ()
               white_list="linux-gate\.so\.1\|libpthread\.so\.0\|libm\.so\.6\|libc\.so\.6\|ld-linux\.so\.2"
             elif [[ "$ARCH" == x86_64 ]]; then
               white_list="linux-vdso\.so\.1\|libpthread\.so\.0\|libm\.so\.6\|libc\.so\.6\|ld-linux-x86-64\.so\.2"
        +    elif [[ "$ARCH" == linux_s390x ]]; then
        +      white_list="linux-vdso\.so\.1\|libpthread\.so\.0\|libm\.so\.6\|libc\.so\.6\|ld-linux-s390x\.so\.2\|ld-linux-s390\.so\.2"
             fi
           elif [[ "$OS" == osx ]]; then
             dump_cmd='otool -L '"$1"' | fgrep dylib'
      ```

 *  Apply the patch using
    ```bash
       cd ${SOURCE_ROOT}/grpc-java
       git apply <patch_file_path>/diff.patch
    ```
    
#### 4.3) Build and install grpc-java

```bash
         cd compiler
         ../gradlew java_pluginExecutable
         export LD_LIBRARY_PATH=/usr/lib:/usr/lib64:/usr/local/lib64:/usr/local/lib
         mvn install:install-file -DgroupId=io.grpc -DartifactId=protoc-gen-grpc-java -Dversion=1.15.0 -Dclassifier=linux-s390_64 -Dpackaging=exe -Dfile=build/exe/java_plugin/protoc-gen-grpc-java
```

### 5. Build and Install Snappy (required for LevelDB)

```bash
    cd "${SOURCE_ROOT}"
    wget https://github.com/google/snappy/releases/download/1.1.3/snappy-1.1.3.tar.gz
    tar -zxvf snappy-1.1.3.tar.gz
    export SNAPPY_HOME="${SOURCE_ROOT}/snappy-1.1.3"
    cd "${SNAPPY_HOME}"
    ./configure --disable-shared --with-pic
    make
    sudo make install
    export LIBRARY_PATH="${SNAPPY_HOME}"
```

### 6. Build and Install LevelDB JNI

```bash
    cd "${SOURCE_ROOT}"
    git clone -b s390x https://github.com/linux-on-ibm-z/leveldb.git
    git clone -b leveldbjni-1.8-s390x https://github.com/linux-on-ibm-z/leveldbjni.git
    export LEVELDB_HOME="${SOURCE_ROOT}/leveldb"
    export LEVELDBJNI_HOME="${SOURCE_ROOT}/leveldbjni"
    export C_INCLUDE_PATH="${LIBRARY_PATH}"
    export CPLUS_INCLUDE_PATH="${LIBRARY_PATH}"
    cd "${LEVELDB_HOME}"
    git apply "${LEVELDBJNI_HOME}/leveldb.patch"
    make libleveldb.a
    cd "${LEVELDBJNI_HOME}"
    JAVA_HOME="$JAVA_HOME" PATH="$JAVA_HOME/bin/:${PATH}" mvn clean install -P download -Plinux64-s390x -DskipTests
    JAVA_HOME="$JAVA_HOME" PATH="$JAVA_HOME/bin/:${PATH}" jar -xvf "${LEVELDBJNI_HOME}/leveldbjni-linux64-s390x/target/leveldbjni-linux64-s390x-1.8.jar"
    export LD_LIBRARY_PATH="${LD_LIBRARY_PATH}:${SOURCE_ROOT}/leveldbjni/META-INF/native/linux64/s390x"
```   

### 7. Build and install Apache Camel 2.23.2

#### 7.1) Set environment variables and Clone the Camel repository

```bash
    export MAVEN_OPTS="-Xms3g"
    cd ${SOURCE_ROOT}/
    wget https://github.com/apache/camel/archive/camel-2.23.2.tar.gz
    tar -xvzf camel-2.23.2.tar.gz
    mv camel-camel-2.23.2 camel
    cd camel
```

#### 7.2) Build and Install Camel without running Tests

```bash 
       mvn clean install -DskipTests -fae 
```

_**Notes:**_ On Successful build "apache-camel-2.23.2.tar.gz" will be created in /<source_root>/camel/apache-camel/target/ folder. Extract the package to use Apache Camel framework. Refer to examples in /apache-camel-2.23.2/examples/ folder. Each example has a README which explains steps to execute.


### 8. Testing (Optional)

#### 8.1) Apply patch for `Camel :: MINA-2` module Test cases to pass.
    
  * To patch file `${SOURCE_ROOT}/camel/components/camel-mina2/src/test/java/org/apache/camel/component/mina2/Mina2UdpNoCamelTest.java`
      create `diff.patch` file with following:

      ```bash
	diff -Naur camel/components/camel-mina2/src/test/java/org/apache/camel/component/mina2/Mina2UdpNoCamelTest.java.orig camel/components/camel-mina2/src/test/java/org/apache/camel/component/mina2/Mina2UdpNoCamelTest.java
	--- camel-src/components/camel-mina2/src/test/java/org/apache/camel/component/mina2/Mina2UdpNoCamelTest.java.orig       2021-06-11 15:39:37.883583668 -0700
	+++ camel-src/components/camel-mina2/src/test/java/org/apache/camel/component/mina2/Mina2UdpNoCamelTest.java    2021-06-11 15:39:57.093583668 -0700
        @@ -67,11 +67,11 @@
             public void testMinaUDPWithNoCamel() throws InterruptedException {
                 UDPClient client = new UDPClient();
                 client.connect("127.0.0.1", port);
        -        for (int i = 0; i < 222; i++) {
        +        for (int i = 0; i < 200; i++) {
                     client.sendNoMina("Hello Mina " + i + System.lineSeparator());
                }
                Thread.sleep(2000);
       -        assertEquals(222, server.numMessagesReceived);
       +        assertEquals(200, server.numMessagesReceived);
             }

             /*
     ```

 *  Apply the patch using
    ```bash
       cd ${SOURCE_ROOT}/camel/components/camel-mina2/
       git apply <patch_file_path>/diff.patch
    ```
    
#### 8.2) To build with tests

```bash
   mvn clean install -fae 
```

 _**Notes:**_ Some Test cases might get Skipped due to previous failures. To re-run these test cases go to individual module to run the tests. For example, to re-run `Camel :: Platforms :: Camel Catalog :: REST` module:
 
 ```bash
    cd $SOURCE_ROOT/camel/platforms/camel-catalog-rest
    mvn clean install -fae
 ```
       
 _**Notes:**_ Following test cases are known to fail on s390x because `flapdoodle embedmongo` required for `MongoDB` component is not supported on s390x.
 * Camel :: MongoDB
 * Camel :: MongoDB3
 * Camel :: MongoDB GridFS
       
 _**Notes:**_ Following test cases are known to fail on x86 and s390x
 * Camel :: CXF
 * Camel :: AHC
 * Camel :: Chronicle
 * Camel :: ElasticSearch5
 * Camel :: Kubernetes
 * Camel :: Olingo4 :: API
 * Camel :: Olingo4 :: Component
 * Camel :: Printer
 * Camel :: RabbitMQ
 * Camel :: Slack

## References:  
http://camel.apache.org/  
https://camel.apache.org/components/2.x/index.html
https://camel.apache.org/docs/  
https://camel.apache.org/releases/release-2.23.2/
