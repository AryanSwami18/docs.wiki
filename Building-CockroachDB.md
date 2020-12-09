# Building CockroachDB

The instructions provided below specify the steps to build CockroachDB version 20.1.7 on Linux on IBM Z for the following distributions:
*   Ubuntu (18.04, 20.04)
*   SLES (12 SP5, 15 SP1, 15 SP2)
*   RHEL (7.6, 7.7, 7.8, 8.1, 8.2)

_**General Notes:**_
*   _When following the steps below please use a standard permission user unless otherwise specified._
*   _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

### Step 1: Build and Install CockroachDB

#### 1.1) Build using script

   If you'd like to build CockroachDB using the manual steps, please go to STEP 1.2.

   Use the following commands to build CockroachDB using the build script. Please make sure you have wget installed.

   ```
   wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/CockroachDB/20.1.7/build_crdb.sh

   # Build CockroachDB
   bash build_crdb.sh   [Provide -t option for executing build with tests]
   ```
   In case of any errors, check logs for more details or go to STEP 1.2 to follow the manual build steps.

#### 1.2) Install the Dependencies

   ```bash
   export SOURCE_ROOT=/<source_root>/
   ```

   * Ubuntu (18.04, 20.04)
   ```shell
   sudo apt-get update && sudo apt-get -y install g++ autoconf automake cmake wget libncurses5-dev bison xz-utils patch git curl
   ```

   * SLES (12 SP5)
   ```bash
   sudo zypper install -y autoconf automake wget ncurses-devel bison patch tar gzip cmake gawk xz python gcc7-c++ zlib-devel bzip2 curl git

   sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-7 100
   sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-7 100
   sudo update-alternatives --install /usr/bin/cpp cpp /usr/bin/cpp-7 100
   ```

   * SLES (15 SP1, 15 SP2)
   ```
   sudo zypper install -y autoconf automake wget ncurses-devel bison patch tar gzip cmake gawk xz gcc-c++ git python curl
   ```

   * If applicable, link `/usr/bin/s390x-linux-gnu-gcc` to `/usr/bin/gcc` on SLES
   ```
   sudo ln -s /usr/bin/gcc /usr/bin/s390x-linux-gnu-gcc
   ```

   * RHEL (7.6, 7.7, 7.8)
   ```bash
   sudo yum install -y git autoconf automake wget ncurses-devel bison patch tar gzip xz make bzip2 zlib-devel gcc-c++ curl diffutils
   ```

   * RHEL (8.1, 8.2)
   ```bash
   sudo yum install -y gcc-c++ autoconf cmake git wget make ncurses-devel curl xz diffutils bison
   sudo ln /usr/bin/gcc /usr/bin/s390x-linux-gnu-gcc
   ```

#### 1.3) Build and install CMake (Only for RHEL 7.x)

   ```bash
   cd $SOURCE_ROOT
   wget https://github.com/Kitware/CMake/releases/download/v3.13.4/cmake-3.13.4.tar.gz
   tar -xvzf cmake-3.13.4.tar.gz
   cd cmake-3.13.4
   ./bootstrap
   make
   sudo make install
   cmake --version
   ```

#### 1.4) Build and install GCC (Only for RHEL 7.x)

   ```bash
   cd $SOURCE_ROOT
   wget https://ftpmirror.gnu.org/gcc/gcc-7.5.0/gcc-7.5.0.tar.xz
   tar -xf gcc-7.5.0.tar.xz
   cd gcc-7.5.0
   ./contrib/download_prerequisites
   mkdir objdir
   cd objdir/
   ../configure --prefix=/opt/gcc --enable-languages=c,c++ --build=s390x-linux-gnu --host=s390x-linux-gnu --target=s390x-linux-gnu --enable-threads=posix --with-system-zlib --disable-multilib
   make
   sudo make install
   sudo ln -sf /opt/gcc/bin/gcc /usr/bin/gcc
   sudo ln -sf /opt/gcc/bin/g++ /usr/bin/g++
   sudo ln -sf /opt/gcc/bin/g++ /usr/bin/c++
   export PATH=/opt/gcc/bin:"$PATH"
   export LD_LIBRARY_PATH=/opt/gcc/lib64:"$LD_LIBRARY_PATH"
   sudo ln -sf /opt/gcc/lib64/libstdc++.so.6.0.24 /lib64/libstdc++.so.6
   gcc -v
   ```

#### 1.5) Install Go 1.13.11

   ```bash
   cd $SOURCE_ROOT
   wget https://storage.googleapis.com/golang/go1.13.11.linux-s390x.tar.gz
   sudo tar -C /usr/local -xzf go1.13.11.linux-s390x.tar.gz
   export PATH=/usr/local/go/bin:$PATH
   ```

#### 1.6) Install Nodejs and yarn

   ```bash
   cd $SOURCE_ROOT
   wget https://nodejs.org/dist/v12.18.2/node-v12.18.2-linux-s390x.tar.xz
   chmod ugo+r node-v12.18.2-linux-s390x.tar.xz
   sudo tar -C /usr/local -xf node-v12.18.2-linux-s390x.tar.xz
   export PATH=$PATH:/usr/local/node-v12.18.2-linux-s390x/bin
   node -v

   # For Ubuntu and RHEL
   sudo env PATH=$PATH npm install -g yarn

   # For SLES
   sudo chmod ugo+w -R /usr/local/node-v12.18.2-linux-s390x
   env PATH=$PATH npm install -g yarn
   ```

#### 1.7) Change the ownership of .config (Only for Ubuntu)

   ```bash
   cd
   mkdir -p .config
   sudo chown -R $(whoami):$(whoami) .config
   ```

#### 1.8) Build and Install CockroachDB

*  Download source code

   ```bash
   export GOPATH=$SOURCE_ROOT
   cd $SOURCE_ROOT
   mkdir -p $(go env GOPATH)/src/github.com/cockroachdb
   cd $(go env GOPATH)/src/github.com/cockroachdb
   git clone https://github.com/cockroachdb/cockroach
   cd cockroach
   git checkout v20.1.7
   git submodule update --init --recursive # Fetch the submodules
   ```

*  Apply patches to code using below command:

   ```bash
   cd $SOURCE_ROOT/src/github.com/cockroachdb/cockroach
   curl -sSL https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/CockroachDB/20.1.7/patch/cockroach.diff | git apply
   ```

*  Apply patches to `c-deps/snappy` using below command:

   ```bash
   cd $SOURCE_ROOT/src/github.com/cockroachdb/cockroach
   curl -sSL https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/CockroachDB/20.1.7/patch/storage.diff | git apply
   ```

*  Apply patches to vendor files using below command:

   ```bash
   cd $SOURCE_ROOT/src/github.com/cockroachdb/cockroach/vendor
   curl -sSL https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/CockroachDB/20.1.7/patch/vendor.diff | git apply
   ```

*  Apply patch to rocksdb files using below command (only for RHEL 7.x):

  ```bash
  cd $SOURCE_ROOT/src/github.com/cockroachdb/cockroach/
  curl -sSL https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/CockroachDB/20.1.7/patch/rocksdb.diff | git apply
  ```

*  Build and install
   ```bash
   cd $(go env GOPATH)/src/github.com/cockroachdb/cockroach
   make build
   sudo env GOPATH=$GOPATH PATH=$PATH make install
   ```

### Step 2: Testing (Optional)

   ```bash
   cd $(go env GOPATH)/src/github.com/cockroachdb/cockroach
   make test
   ```

   _**Note:**_

   _1.`TestReportUsage` under `github.com/cockroachdb/cockroach/pkg/server` test can be ignored according to a discussion thread [here](https://groups.google.com/g/cockroach-db/c/NNVvOUrMBik)._

   _2. Some test cases might experience time out problem. They should pass after increasing the timeout and run the test again. To run individual test with an increased time out. For example, `github.com/cockroachdb/cockroach/pkg/sql/logictest ` could fail due to timeout, we do the following:_

   ```
   cd $(go env GOPATH)/src/github.com/cockroachdb/cockroach/pkg/sql/logictest
   go test . -timeout 1h
   ```

### Step 3: Verify

```bash
cockroach version
```

_Output should look like:_

```bash
Build Tag:    v20.1.7-dirty
Build Time:   2020/10/15 17:42:55
Distribution: CCL
Platform:     linux s390x (s390x-linux-gnu)
Go Version:   go1.13.11
C Compiler:   gcc 7.5.0
Build SHA-1:  406792b58d32dc053008cc129b409252798f509c
Build Type:   development
```

Please visit [this](https://www.cockroachlabs.com/docs/stable/start-a-local-cluster.html) link to start a local cluster and CockroachDB SQL.

#### References:
https://www.cockroachlabs.com/docs
https://www.cockroachlabs.com/docs/stable/learn-cockroachdb-sql.html#before-you-begin
https://github.com/cockroachdb/cockroach
https://wiki.crdb.io/wiki/spaces/CRDB/pages/181338446/Getting+and+building+from+source
