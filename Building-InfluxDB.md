# Building InfluxDB

Below version of InfluxDB is available in respective distributions at the time of creation of these build instructions:

*   SLES 15 SP5 has `1.10.0`
*   SLES 15 SP6 has `1.11.1`
*   Ubuntu 20.04 has `1.6.4`
*   Ubuntu (22.04, 24.04) have `1.6.7`

The instructions provided below specify the steps to build [InfluxDB](https://www.influxdata.com/products/influxdb/) version 2.7.10 on Linux on IBM Z for the following distributions:
*   RHEL (8.8, 8.10, 9.2, 9.4)
*   SLES (12 SP5, 15 SP5, 15 SP6)
*   Ubuntu (20.04, 22.04, 24.04)

_**General Notes:**_
*   _When following the steps below please use a standard permission user unless otherwise specified._
*   _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

### Build and Install InfluxDB

#### 1: Build using script

If you want to build InfluxDB using manual steps, go to Step 2.

Use the following commands to build InfluxDB using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/InfluxDB). Please make sure you have `wget` installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/InfluxDB/2.7.10/build_influxdb.sh
# Build InfluxDB
bash build_influxdb.sh   [Provide -t option for executing build with tests]
```

In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

#### 2: Install dependencies
```bash
export SOURCE_ROOT=/<source_root>/
```

*   RHEL (8.8, 8.10)
    ```bash
    sudo yum install -y clang git gcc gcc-c++ wget protobuf protobuf-devel tar curl patch pkg-config make nodejs python3
    sudo ln -sf /usr/bin/python3 /usr/bin/python
    ```

*   RHEL (9.2, 9.4)
    ```bash
    sudo yum install -y --allowerasing clang git gcc gcc-c++ wget protobuf protobuf-devel tar curl patch pkg-config make nodejs python3
    sudo ln -sf /usr/bin/python3 /usr/bin/python
    ```

*   SLES 12 SP5
    ```bash
    sudo zypper install -y git gcc7 gcc7-c++ wget which bzr tar gzip curl patch pkg-config nodejs14 make bzip2 cmake libarchive13 libopenssl-devel unzip zip libnghttp2-devel autoconf automake libtool zlib-devel unzip
    
    sudo update-alternatives --install /usr/bin/cc cc /usr/bin/gcc-7 40
    sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-7 40
    sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-7 40
    sudo update-alternatives --install /usr/bin/c++ c++ /usr/bin/g++-7 40

    sudo /sbin/ldconfig
    gcc --version
    ```
      
*   SLES 15 SP5
    ```bash
    sudo zypper install -y git gcc gcc-c++ wget cmake which tar gzip curl patch pkg-config nodejs18 make clang7 unzip 
    ```

*   SLES 15 SP6
    ```bash
    sudo zypper install -y git gcc gcc-c++ wget which protobuf-devel tar gzip curl patch pkg-config nodejs20 make clang7   
    ```

*   Ubuntu (20.04, 22.04, 24.04)
    ```bash
    sudo apt-get update
    sudo apt-get install -y clang git gcc g++ wget bzr protobuf-compiler libprotobuf-dev curl pkg-config make nodejs
    ```
    
*   Add symlink to gcc(Only for SLES and RHEL distros) 
    ```bash
    sudo ln -sf /usr/bin/gcc /usr/bin/s390x-linux-gnu-gcc
    ```
    
*   Install CMake (SLES 12 SP5 only)
    ```bash
    cd $SOURCE_ROOT
    wget https://github.com/Kitware/CMake/releases/download/v3.28.1/cmake-3.28.1.tar.gz
    tar -xzf cmake-3.28.1.tar.gz
    cd cmake-3.28.1
    ./bootstrap
    make
    sudo make install
    hash -r
    ```

*   Install Clang (SLES 12 SP5 only)
    ```bash
    cd $SOURCE_ROOT
    git clone https://github.com/llvm/llvm-project.git
    cd llvm-project
    git checkout llvmorg-11.1.0
    mkdir build
    cd build
    cmake -DLLVM_ENABLE_PROJECTS=clang -DCMAKE_BUILD_TYPE=Release -G "Unix Makefiles" ../llvm
    make
    sudo make install
    clang -v
    ```
    
*   Install Protobuf (SLES 12 SP5 and SLES 15 SP5)
    ```bash
    cd $SOURCE_ROOT
    mkdir protobuf && cd protobuf
    wget https://github.com/protocolbuffers/protobuf/releases/download/v28.0/protoc-28.0-linux-s390_64.zip
    unzip protoc-28.0-linux-s390_64.zip
    export PATH=$SOURCE_ROOT/protobuf/bin:$PATH
    ```

*   Install bzr (RHEL 8.x, 9.x and SLES 15.x only)
    ```bash
    wget https://launchpad.net/bzr/2.7/2.7.0/+download/bzr-2.7.0.tar.gz
    tar zxf bzr-2.7.0.tar.gz
    export PATH=$PATH:$HOME/bzr-2.7.0
    ```

*   Install Yarn
    ```bash
    curl -o- -L https://yarnpkg.com/install.sh | bash
    export PATH="$HOME/.yarn/bin:$HOME/.config/yarn/global/node_modules/.bin:$PATH"
    ```

*   Install Rust
    ```bash
    curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y
    source $HOME/.cargo/env
    ```

* Install Go `1.21.12`
    ```bash
    export GOPATH=$SOURCE_ROOT
    cd $GOPATH
    GO_VERSION=1.21.12
    wget -q https://storage.googleapis.com/golang/go"${GO_VERSION}".linux-s390x.tar.gz
    chmod ugo+r go"${GO_VERSION}".linux-s390x.tar.gz
    sudo rm -rf /usr/local/go /usr/bin/go
    sudo tar -C /usr/local -xzf go"${GO_VERSION}".linux-s390x.tar.gz
    sudo ln -sf /usr/local/go/bin/go /usr/bin/ 
    sudo ln -sf /usr/local/go/bin/gofmt /usr/bin/
    go version  
    export PATH=$PATH:$GOPATH/bin
    ```


#### 3: Build and Install InfluxDB

*   Install pkg-config
    ```bash
    cd $SOURCE_ROOT
    export GO111MODULE=on
    go install github.com/influxdata/pkg-config@v0.2.13
    which -a pkg-config
    ```

*   Build and install InfluxDB
    ```bash
    cd $SOURCE_ROOT
    git clone -b v2.7.10 https://github.com/influxdata/influxdb.git
    cd influxdb
    export NODE_OPTIONS=--max_old_space_size=4096
    make
    ```

    The binaries will be generated in `$SOURCE_ROOT/influxdb/bin/linux`.

*   Verify the version of InfluxDB
    ```bash
    bin/$(uname -s | tr '[:upper:]' '[:lower:]')/influxd version
    ```
    Output should be similar to:
    ```bash
    InfluxDB v2.7.10 (git: f302d9730c) build_date: 2024-08-27T05:35:11Z
    ```

*   Start the InfluxDB service
    ```bash
    sudo cp $SOURCE_ROOT/influxdb/bin/linux/influxd /usr/bin/influxd
    influxd
    ```
        
_**Note:**_

* After starting InfluxDB service, you can view the UI at `http://<HOST_IP>:8086/`.

#### 4: Test (optional)
```bash
cd $SOURCE_ROOT/influxdb
make test
```

_**Notes:**_

Below mentioned test failures are observed in `github.com/influxdata/influxdb/v2/cmd/influxd/recovery` module as it uses hard coded x86 specific test data.
* github.com/influxdata/influxdb/v2/cmd/influxd/recovery/auth
* github.com/influxdata/influxdb/v2/cmd/influxd/recovery/organization
* github.com/influxdata/influxdb/v2/cmd/influxd/recovery/user

#### References:
- https://github.com/influxdata/influxdb/blob/v2.7.10/CONTRIBUTING.md#how-to-build-influxdb-from-source
- https://docs.influxdata.com/influxdb/v2.7/get-started
