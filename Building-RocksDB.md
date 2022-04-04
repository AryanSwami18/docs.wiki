# Building RocksDB

_**Note:**_ These instructions are no longer maintained. Please refer [here](https://www.ibm.com/community/z/open-source-software/) for the latest information.

# Downloading rocksdbjni

Starting with rocksdb version 6.27.3, the [rocksdbjni-6.27.3.jar](https://repo1.maven.org/maven2/org/rocksdb/rocksdbjni/6.27.3/rocksdbjni-6.27.3.jar) includes native support for s390x. See the [maven dependency information](https://search.maven.org/artifact/org.rocksdb/rocksdbjni/6.27.3/jar) for instructions on how to use it in your build.

Below versions of rocksdb C++ library are available in respective distributions at the time of creation of these build instructions:

*    Ubuntu 18.04 has `5.8.8`
*    Ubuntu 20.04 has `5.17.2`
*    Ubuntu 21.10 has `6.11.4`

The instructions provided below specify the steps to build and install version 6.27.3 of the rocksdb C++ static library and build the rocksdbjni jar files on Linux on IBM Z for following distributions:

* RHEL (7.8, 7.9, 8.2, 8.4, 8.5)
* SLES (12 SP5, 15 SP3)
* Ubuntu (18.04, 20.04, 21.10)

## _**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._
* _Directory `/<source root>/` will be referred to in these instructions, these are temporary writable directories anywhere you'd like to place them._

## Step 1: Build and Install the rocksdb C++ static library

### Step 1.1: Build using script

If you want to build rocksdb and rocksdbjni using manual steps, go to Step 1.2.

Use the following commands to build rocksdb and rocksdbjni using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/RocksDB). Please make sure you have wget installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/RocksDB/v6.27.3/build_rocksdb.sh
# Build rocksdb and rockdbjni
bash build_rocksdb.sh [Provide -h option to check usage, provide -t option to run tests after building, provide -j option to select a JDK]
```

If the build completes successfully, go to STEP 3. In case of error, check `logs` for more details or go to STEP 1.2 to follow manual build steps.

### Step 1.2: Install the dependencies

* Set environment variables:

  ```bash
  export SOURCE_ROOT=/<source_root>/
  export PREFIX=/usr/local
  ```

* RHEL (7.8, 7.9)
  ```bash
  sudo subscription-manager repos --enable=rhel-7-server-for-system-z-rhscl-rpms || true
  sudo yum install -y git patch snappy-devel zlib-devel bzip2 bzip2-devel lz4-devel devtoolset-8-gcc-c++ devtoolset-8-gcc devtoolset-8-binutils make python3 perl curl wget libarchive diffutils which openssl openssl-devel gzip file procps
  ```

* RHEL (8.2, 8.4, 8.5)
  ```bash
  sudo yum install -y git patch snappy-devel zlib-devel bzip2 bzip2-devel lz4-devel libzstd-devel libasan gcc-c++ binutils make python3 perl cmake curl wget libarchive diffutils which openssl openssl-devel gzip file procps
  ```

* SLES (12 SP5)
  ```bash
  sudo zypper install -y git patch libsnappy1 snappy-devel libz1 zlib-devel bzip2 libbz2-devel liblz4-devel libzstd-devel gcc7-c++ binutils make python3 perl curl wget diffutils which openssl openssl-devel awk gzip file procps
  sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-7 100
  sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-7 100
  sudo update-alternatives --install /usr/bin/cpp cpp /usr/bin/cpp-7 100
  sudo update-alternatives --install /usr/bin/cc cc /usr/bin/gcc-7 100
  ```

* SLES (15 SP3)
  ```bash
  sudo zypper install -y git patch libsnappy1 snappy-devel libz1 zlib-devel bzip2 libbz2-devel liblz4-devel libzstd-devel gcc-c++ binutils make python3 perl cmake curl wget diffutils which openssl openssl-devel awk gzip file procps
  ```

* Ubuntu (18.04, 20.04, 21.10)
  ```bash
  sudo apt-get update
  sudo apt-get install -y tzdata git patch libsnappy-dev zlib1g-dev libbz2-dev liblz4-dev libzstd-dev g++ binutils make python3 perl cmake curl wget libarchive-dev diffutils openssl gzip file procps
  ```

### Step 1.3: Enable GCC 8 from Software Collections: (Only for RHEL 7.x)

  GCC 8 is required to get complete C++11 support. It is available on RHEL 7.x via the 'Software Collections' packaging system.
  You can find out more about Software Collections here: https://www.softwarecollections.org/en/.

  The following command will enable GCC 8. The changes are not persistent and these commands will need to be re-run every time a new terminal session is started.

  ```bash
  source /opt/rh/devtoolset-8/enable
  ```

### Step 1.4: Build and Install CMake: (Only for RHEL 7.x and SLES 12.5)

```bash
  cd "$SOURCE_ROOT"
  curl -sSL "https://github.com/Kitware/CMake/releases/download/v3.21.2/cmake-3.21.2.tar.gz" | tar xzf -
  cd cmake-3.21.2
  ./bootstrap
  make
  sudo make install
```

### Step 1.5: Build and Install libzstd: (Only for RHEL 7.x)

```bash
  cd "$SOURCE_ROOT"
  curl -sSL "https://github.com/facebook/zstd/releases/download/v1.5.2/zstd-1.5.2.tar.gz" | tar xzf -
  cd zstd-1.5.2/lib
  make
  sudo make install
```

### Step 1.6: Build and Install libgflags

  ```bash
  cd "$SOURCE_ROOT"
  git clone https://github.com/gflags/gflags.git
  cd gflags
  git checkout v2.0
  ./configure --prefix="/usr/local"
  make
  sudo make install
  export LD_LIBRARY_PATH=/usr/local/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}
  ```

### Step 1.7: Install Java JDK 8

* RHEL (7.8, 7.9, 8.2, 8.4)
  * With OpenJDK JDK 8:
    ```
    sudo yum install -y java-1.8.0-openjdk java-1.8.0-openjdk-devel
    ```
  * With IBM Semeru JDK 8 (previously known as AdoptOpenJDK openj9):
	  * Download and install IBM Semeru JDK 8 from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).	

* SLES (12 SP5, 15 SP3)
  * With OpenJDK JDK 8:
    ```
    sudo zypper install -y java-1_8_0-openjdk java-1_8_0-openjdk-devel
    ```
  * With IBM Semeru JDK 8 (previously known as AdoptOpenJDK openj9):
	  * Download and install IBM Semeru JDK 8 from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).	

* Ubuntu (18.04, 20.04, 21.10)
  * With OpenJDK JDK 8:
    ```
    sudo apt-get install -y openjdk-8-jdk
    ```
  * With IBM Semeru JDK 8 (previously known as AdoptOpenJDK openj9):
	  * Download and install IBM Semeru JDK 8 from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).	

_**Note:** At the time of creation of these build instructions, rocksdbjni was verified with `OpenJDK JDK 8 (latest distro provided version)` and `IBM Semeru JDK 8 (1.8.0_302-b08 openj9-0.27.0)` on all above distributions._

* Set the environment variables for Java JDK 8
  ```bash
  export JAVA_HOME=/<Path to JDK 8>/
  export PATH=$JAVA_HOME/bin:$PATH
  ```

### Step 1.8: Build and Install librocksdb

  ```bash
  cd "$SOURCE_ROOT"
  git clone https://github.com/facebook/rocksdb.git
  cd rocksdb/
  git checkout v6.27.3
  
  # Build and install the rocksdb C++ static library
  sed -i 's/1.2.11/1.2.12/g' Makefile
  sed -i 's/c3e5e9fdd5004dcb542feda5ee4f0ff0744628baf8ed2dd5d66f8ca1197cb1a1/91844808532e5ce316b3c010929493c0244f3d37593afd6de04f71821d5136d9/g' Makefile
  make -j$(nproc) static_lib
  sudo make install-static
  ```

The librocksdb files are installed to `/usr/local` by default.

### Step 1.9: Build the rocksdbjni jars

  ```bash
  cd "$SOURCE_ROOT/rocksdb/"
  PORTABLE=1 make -j$(nproc) rocksdbjavastatic
  cp ./java/target/*.jar* ./
  ```

The rocksdbjni jars and checksum files will be located in the `$SOURCE_ROOT/rocksdb/` directory.

## Step 2: Run the Test Cases (optional)

### Step 2.1: Delete rocksdb Release Build Artifacts 

  ```bash
  cd "$SOURCE_ROOT/rocksdb/"
  # The tests targets build a debug version of librocksdb so need to remove any release version artifacts first.
  make clean
  ```

### Step 2.2: Run the librocksdb Test Cases

  ```bash
  cd "$SOURCE_ROOT/rocksdb/"
  # For tests, disable jemalloc and tcmalloc if previously installed.
  # jemalloc causes test failures on both s390x and x86_64.
  ROCKSDB_DISABLE_JEMALLOC=1 ROCKSDB_DISABLE_TCMALLOC=1 make -j$(nproc) all
  ROCKSDB_DISABLE_JEMALLOC=1 ROCKSDB_DISABLE_TCMALLOC=1 make -j$(nproc) J=1 SKIP_FORMAT_BUCK_CHECKS=1 check
  ```

All tests should pass.

_**Note:**_ If building in a container, some tests will fail due to missing filesystem capabilities that container
filesystems do not provide. An environment variable can be used to set a host filesystem directory mounted in the
container: `export TEST_IOCTL_FRIENDLY_TMPDIR=/<Path to host filesystem directory>/`

### Step 2.3: Run the rocksdbjni Test Cases

_**Note:**_ If testing with Semeru JDK 8, the java option `-Xcheck:jni` must be removed from the file `java/Makefile`
because it causes the jvm to run very slowly. The option can be removed by running:

  ```bash
  cd "$SOURCE_ROOT/rocksdb/"
  sed -i 's/-ea -Xcheck:jni/-ea/g' java/Makefile
  ```
  Run the rocksdbjni tests:
  ```bash
  cd "$SOURCE_ROOT/rocksdb/"
  ROCKSDB_DISABLE_JEMALLOC=1 ROCKSDB_DISABLE_TCMALLOC=1 LIB_MODE=shared PORTABLE=1 make -j1 rocksdbjava jtest
  ```
All tests should pass.

## Reference

  * https://rocksdb.org
  * https://github.com/facebook/rocksdb
