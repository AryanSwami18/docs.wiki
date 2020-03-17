# Building Protobuf

Below versions of [Protobuf](https://developers.google.com/protocol-buffers/) are available in respective distributions at the time of creation of these build instructions:

*   RHEL (7.5, 7.6, 7.7) has `2.5.0`
*   RHEL (8.0, 8.1) has `3.5.0`
*   SLES 12 SP4 has `2.6.1`
*   SLES 15 SP1 has `3.5.0`
*   Ubuntu 16.04 has `2.6.1`
*   Ubuntu 18.04 has `3.0.0`
*   Ubuntu 19.10 has `3.6.1`

The instructions provided below specify the steps to build Google Protobuf v3.11.4 on Linux on IBM Z for

*   RHEL (7.5, 7.6, 7.7, 8.0, 8.1)
*   SLES (12 SP4, 15 SP1)
*   Ubuntu (16.04, 18.04, 19.10)

_**General notes:**_
*   When following the steps below please use a standard permission user unless otherwise specified.  
*   A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it


#### Step 1: Build using script

If you want to build Protobuf using manual steps, go to STEP 2.

Use the following commands to build Protobuf using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Protobuf). Please make sure you have wget installed.

```
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Protobuf/3.11.4/build_protobuf.sh

# Build Protobuf
bash build_protobuf.sh   [Provide -t option for executing build with tests]
```

If the build completes successfully, go to STEP 5. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

#### Step 2: Install the build dependencies
```
export SOURCE_ROOT=/<source_root>/
```

*   RHEL (8.0, 8.1)
    ```shell
    sudo yum install -y autoconf automake bzip2 diffutils gcc-c++ git gzip libtool make tar wget zlib-devel
    ```

*   RHEL (7.5, 7.6, 7.7)
    ```shell
    sudo yum install -y autoconf automake gcc-c++ git gzip libtool make
    ```

*   SLES 12 SP4
    ```shell
    sudo zypper install -y autoconf automake gawk gcc-c++ git gzip libtool make
    ```

*   SLES 15 SP1
    ```shell
    sudo zypper install -y autoconf automake bzip2 gawk gcc-c++ git gzip libtool make tar wget zlib-devel
    ```

*   Ubuntu (16.04, 18.04)
    ```shell
    sudo apt-get update  
    sudo apt-get install -y autoconf automake g++-4.8 git gzip libtool make

    sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-4.8 10
    sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-4.8 10
    ```

*   Ubuntu 19.10
    ```shell
    sudo apt-get update
    sudo apt-get install -y autoconf automake bzip2 g++ git gzip libtool make tar wget zlib1g-dev
    ```

*   GCC 4.9.4 (Only for RHEL (8.0, 8.1), SLES 15 SP1 and Ubuntu 19.10)
    ```bash
    cd $SOURCE_ROOT
    wget http://ftp.gnu.org/gnu/gcc/gcc-4.9.4/gcc-4.9.4.tar.gz
    tar xzf gcc-4.9.4.tar.gz
    cd gcc-4.9.4/
    ./contrib/download_prerequisites
    mkdir build
    cd build/
    ../configure --enable-shared --disable-multilib --enable-threads=posix --with-system-zlib --enable-languages=c,c++
    make -j 2       # Or a higher number for more parallelism
    sudo make install
    export PATH=/usr/local/bin:$PATH
    ```

#### Step 3: Build and install

```shell
cd $SOURCE_ROOT
git clone https://github.com/protocolbuffers/protobuf.git
cd protobuf
git checkout v3.11.4
git submodule update --init --recursive
./autogen.sh
./configure
make
sudo make install
sudo ldconfig
```

#### Step 4: Run tests

```shell
cd $SOURCE_ROOT/protobuf
make check
```

#### Step 5: Verify installation

```
> protoc --version
> libprotoc 3.11.4
```

## References:
[https://developers.google.com/protocol-buffers/](https://developers.google.com/protocol-buffers/)    
[https://github.com/protocolbuffers/protobuf/blob/v3.11.4/src/README.md](https://github.com/protocolbuffers/protobuf/blob/v3.11.4/src/README.md)
