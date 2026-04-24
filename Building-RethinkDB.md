
# Building RethinkDB

The instructions specify the steps to build [RethinkDB](https://www.rethinkdb.com/) version v2.4.4 on Linux on IBM Z for following distributions:

*	RHEL (8.10, 9.4, 9.6, 9.7, 10.0, 10.1)
*	SLES (15 SP7, 16)

*	Ubuntu 24.04

_**Note**: For Ubuntu 22.04, please refer to this [link](https://rethinkdb.com/docs/install/ubuntu/) to install RethinkDB from the community RethinkDB repository._

_**General Notes:**_
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it_

### 1. Build using script

If you want to build RethinkDB using manual steps, go to STEP 2.

Use the following commands to build RethinkDB using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/RethinkDB). Please make sure you have wget installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/RethinkDB/2.4.4/build_rethinkdb.sh

# Build RethinkDB
bash build_rethinkdb.sh   [Provide -h option to print help menu]
```

If the build completes successfully, go to STEP 3. In case of error, check logs for more details or go to STEP 2 to follow manual build steps.

### 2. Build and Install RethinkDB
```bash
export SOURCE_ROOT=/<source_root>/
```
#### 2.1. Install the Dependencies

  * RHEL (8.10)

  ```bash
sudo yum install -y python2-devel python2 openssl-devel libcurl-devel jemalloc-devel wget tar unzip bzip2 m4 git-core boost gcc-c++ ncurses-devel curl which patch make ncurses zlib-devel zlib procps protobuf-devel protobuf-compiler xz
sudo ln -s /usr/bin/python2 /usr/bin/python
  ```

  * RHEL (9.4, 9.6, 9.7, 10.0, 10.1)
```bash
sudo yum install -y openssl-devel libcurl-devel jemalloc-devel wget tar unzip bzip2 m4 git-core boost gcc-c++ ncurses-devel curl which patch make ncurses zlib-devel zlib procps protobuf-devel protobuf-compiler xz	
```

* SLES 15 SP7
```bash
sudo zypper install -y gcc gcc-c++ make libopenssl-devel zlib-devel wget tar patch unzip autoconf automake m4 libtool libicu-devel protobuf-devel libprotobuf-c-devel boost-devel termcap curl libcurl-devel git bzip2 awk gzip xz readline-devel libncurses5 ncurses-devel netcfg libbz2-devel glibc-locale	
```

* SLES 16

```bash
sudo zypper install -y gcc13 gcc13-c++ make libopenssl-devel zlib-devel wget tar patch unzip autoconf automake m4 libtool libicu-devel protobuf-devel protobuf-c-devel boost-devel curl libcurl-devel git bzip2 gawk gzip xz readline-devel libncurses5 ncurses-devel netcfg libbz2-devel glibc-locale which
sudo ln -sf $(which gcc-13) /usr/local/bin/gcc
sudo ln -sf $(which g++-13) /usr/local/bin/g++
sudo ln -sf $(which gcc-ar-13) /usr/local/bin/gcc-ar
```

* Ubuntu 24.04
```bash
sudo apt update
sudo apt install -y gcc g++ protobuf-compiler libjemalloc-dev libncurses-dev libboost-dev curl openssl make xz-utils bzip2 libssl-dev m4
```

#### 2.2. Build and Install Python 2.7.18 (Not applicable for RHEL 8.x)
```
wget https://www.python.org/ftp/python/2.7.18/Python-2.7.18.tar.xz
tar -xvf Python-2.7.18.tar.xz
cd $SOURCE_ROOT/Python-2.7.18
./configure --prefix=/usr/local --exec-prefix=/usr/local
make
sudo make install
sudo ln -s /usr/bin/python2 /usr/bin/python
python -V
```

#### 2.3. Clone and build RethinkDB
```bash
cd $SOURCE_ROOT
git clone -b v2.4.4 https://github.com/rethinkdb/rethinkdb
cd rethinkdb
./configure --allow-fetch --fetch protoc
make -j4
```

_**Note:** `make -j4` will execute up to 4 build tasks in parallel. This number may be increased or decreased as necessary to match the resources available on the machine._

#### 2.4. Install RethinkDB
```
sudo make install
```

#### 2.5. Start RethinkDB server
```
rethinkdb --bind all
```

### 3. Testing (Optional) 

#### 3.1. Execute Unit Tests
* Rebuild the binary with debug info
```bash
cd $SOURCE_ROOT/rethinkdb
make -j4 DEBUG=1
```

* To run the whole unit test suite
```bash
./build/debug/rethinkdb-unittest
```

* To run a subset of test suite (For example test cases in RPCDirectoryTest category)
```bash
./build/debug/rethinkdb-unittest --gtest_filter=RPCDirectoryTest.*
```

* To run an individual test case (For example test case TimerTest.TestApproximateWaitTimes)
```bash
./build/debug/rethinkdb-unittest --gtest_filter=TimerTest.TestApproximateWaitTimes
```

_**Notes:**_

* _`./test/run unit -j4` will execute up to 4 unit tests in parallel. This number may be increased or decreased to match the resources available on the machine._

* _Test case `UtilsTest.TimeLocal` may fail if the local Time Zone is not defined._

* _Several test cases such as `TimerTest.TestApproximateWaitTimes` may fail intermittently but will pass after rerun._

#### 3.2. Execute Integration Tests
* Build Python and Ruby drivers
```bash
git clone -b v2.4.1 https://github.com/rethinkdb/rethinkdb $SOURCE_ROOT/rethinkdb-v2.4.1
cd $SOURCE_ROOT/rethinkdb-v2.4.1
./configure --allow-fetch
make py-driver
make rb-driver
cp -r build/drivers ../rethinkdb/build/
```

_**Note**: Since the drivers were extracted from this repo in release v2.4.1, we need to build them separately._
* Run the whole integration test suite
```bash
cd $SOURCE_ROOT/rethinkdb
./test/run -j4
```
* Run an individual test case (For example regression.4383)
```bash
cd $SOURCE_ROOT/rethinkdb
./test/run regression.4383
```
_**Notes**:_

* _Test case `regression.known_failures_1774`, `interface.artificial_table` and `cpplint.cpplint` fail on both s390x and Intel._

* _Several test cases such as `regression.4383` or `static_cluster.append-stress` may fail or get timeout intermittently but will pass after rerun._
  
## Reference
- https://www.rethinkdb.com/
- https://rethinkdb.com/docs/quickstart/
