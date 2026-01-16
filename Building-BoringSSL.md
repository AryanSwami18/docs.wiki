# Building BoringSSL

The instructions provided below specify the steps to build [BoringSSL](https://github.com/google/boringssl) on Linux on IBM Z for following distributions:

* RHEL (8.10, 9.4, 9.6, 9.7, 10.0, 10.1)
* SLES (15 SP7, 16)
* Ubuntu (22.04, 24.04, 25.10)

_**General Notes:**_
  * _When following the steps below please use a standard permission user unless otherwise specified._
  * _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## 1. Build and Install BoringSSL

#### 1.1. Build using script

If you want to build boringssl using manual steps, go to STEP 1.2.

Use the following commands to build boringssl using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/BoringSSL). Please make sure you have wget installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/BoringSSL/0.20250514.0/build_boringssl.sh

# Build boringssl
bash build_boringssl.sh   [Provide -t option for executing build with tests]   
```

In case of error, check `logs` for more details or go to STEP 1.2 to follow manual build steps.

#### 1.2. Install dependencies

```bash
export SOURCE_ROOT=/<source_root>/
```

* RHEL 8.10
    ```bash
    sudo yum install -y wget tar make gcc-toolset-12-gcc-c++ gcc-toolset-12-libstdc++-devel bzip2 zlib zlib-devel git xz diffutils cmake ninja-build libarchive-devel.s390x curl
    source /opt/rh/gcc-toolset-12/enable
    ```

* RHEL (9.4, 9.6, 9.7, 10.0, 10.1)
    ```bash
    sudo yum install -y wget tar make gcc gcc-c++ bzip2 zlib zlib-devel git xz diffutils cmake ninja-build libarchive-devel.s390x
    sudo yum install -y --allowerasing curl
    ```

* SLES 15 SP7
    ```bash
    sudo zypper install -y wget git tar gzip cmake ninja zlib-devel gcc14 gcc14-c++ curl
    export CC=/usr/bin/gcc-14
    export CXX=/usr/bin/g++-14
    ```

* SLES 16
    ```bash
    sudo zypper install -y wget git tar gzip cmake ninja zlib-devel gcc gcc-c++ curl
    ```

* Ubuntu (22.04, 24.04, 25.10)
    ```bash
    sudo apt-get update
    sudo apt-get install -y wget tar make gcc g++ cmake ninja-build git curl
    ```

* Install Go - v1.24.6
  
    ```bash
    cd $SOURCE_ROOT
    wget https://go.dev/dl/go1.24.6.linux-s390x.tar.gz
    tar -xzf go1.24.6.linux-s390x.tar.gz
    export PATH=$SOURCE_ROOT/go/bin:$PATH
    export GOROOT=$SOURCE_ROOT/go
    export GOPATH=$SOURCE_ROOT/go/bin
    go version
    ```

#### 1.3. Download source code

```bash
cd $SOURCE_ROOT
git clone --depth=1 -b "0.20250514.0-s390x" https://github.com/linux-on-ibm-z/boringssl
cd boringssl
```

#### 1.4. Build BoringSSL

```bash
cd $SOURCE_ROOT/boringssl
mkdir build
cd build/
cmake -G Ninja ..
cd ..
ninja -C build
```  

## 2. Testing (Optional)

```bash
cd $SOURCE_ROOT/boringssl
ninja -C build run_tests
```

## Reference:

* https://github.com/google/boringssl
