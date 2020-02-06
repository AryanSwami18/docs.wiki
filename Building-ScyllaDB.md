# Building ScyllaDB

The instructions provided below specify the steps to build [ScyllaDB](http://www.scylladb.com) version 2.3.1 on Linux on IBM Z for following distributions:

* RHEL 7.5
* Ubuntu 16.04

Ensure that the kernel you are using is the latest available. If using RHEL 7.5 then the 4.14-series kernel is highly recommended.

_**General Notes:**_
* _ScyllaDB and its dependencies are large projects and take a significant amount of time to build. The build can be sped up on large systems by increasing the `-j` parameter passed to make and/or ninja. The build was tested on a machine with 8 vCPUs and 32GB RAM._
* _Building ScyllaDB takes a large amount of disk space. Ensure you have at least 75GB available on the filesystem you are using. Significantly more space will be necessary if you wish to add debug information to the test binaries._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

### 1) Build using script

If you want to build ScyllaDB using manual steps, go to STEP 2.

Use the following commands to build ScyllaDB using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/ScyllaDB). Please make sure you have wget installed.

```
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/ScyllaDB/2.3.1/build_scylladb.sh

# Build ScyllaDB
bash build_scylladb.sh -z [Provide -z option to select target for build as z13 or z14] [Provide -t option for executing build with tests]
```

If the build completes successfully, go to STEP 6. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.
 
### 2. Install Dependencies 

```
export SOURCE_ROOT=/<source_root>/
```

#### 2.1 Install Packages
* RHEL 7.5

   ```
   sudo subscription-manager repos --enable=rhel-7-server-for-system-z-rhscl-rpms
   sudo yum install ant java-1.8.0-openjdk-devel python-devel gnutls-devel libaio-devel systemtap-sdt-devel \
     lksctp-tools-devel xfsprogs-devel snappy-devel libyaml-devel maven cmake openssl-devel  \
     perl-devel libevent-devel libyaml-devel gmp-devel mpfr-devel libmpcdec xz-devel  \
     automake gcc git make texinfo protobuf-devel lz4-devel devtoolset-7 rh-python36 \
     wget libatomic libatomic_ops-devel devtoolset-7-libatomic-devel 
   ```

* Ubuntu 16.04

   ```
   sudo apt-get update
   sudo apt-get install ant openjdk-8-jdk python libgnutls-dev systemtap-sdt-dev lksctp-tools \
     xfsprogs snappy libyaml-dev maven cmake openssl perl libc-ares-dev libevent-dev libmpfr-dev libmpcdec-dev  \
     xz-utils automake gcc git make texinfo wget unzip libtool libssl-dev curl libsystemd-dev libhwloc-dev \
     libaio-dev libsctp-dev libsnappy-dev libpciaccess-dev libxml2-dev xfslibs-dev libgnutls28-dev libiconv-hook-dev \
     mpi-default-dev libbz2-dev python-dev libxslt-dev libjsoncpp-dev cmake ragel python3 python3-pyparsing \
     libprotobuf-dev protobuf-compiler liblz4-dev ninja-build libcrypto++-dev
   ```
   	* Build GCC 7.4.0:  

   	```
   	cd $SOURCE_ROOT
   	mkdir gcc
   	cd gcc
   	wget https://ftpmirror.gnu.org/gcc/gcc-7.4.0/gcc-7.4.0.tar.xz
   	tar -xf gcc-7.4.0.tar.xz
   	cd gcc-7.4.0
   	./contrib/download_prerequisites
   	mkdir objdir
   	cd objdir
   	../configure --prefix=/opt/gcc-7.4.0 --enable-languages=c,c++ --with-arch=zEC12 --with-long-double-128 \
   	             --build=s390x-linux-gnu --host=s390x-linux-gnu --target=s390x-linux-gnu                  \
   	             --enable-threads=posix --with-system-zlib --disable-multilib
   	make -j 8
   	sudo make install
   	sudo ln -sf /opt/gcc-7.4.0/bin/gcc /usr/bin/gcc
   	sudo ln -sf /opt/gcc-7.4.0/bin/g++ /usr/bin/g++
   	export PATH=/opt/gcc-7.4.0/bin:"$PATH"
   	export LD_LIBRARY_PATH=/opt/gcc-7.4.0/lib64:"$LD_LIBRARY_PATH"
   	```

#### 2.2 Enable Software Collections: (Only for RHEL)

ScyllaDB requires GCC 7 and Python 3. These are available on RHEL 7.5 via the 'software collections' packaging system. You can find out more about software collections here: https://www.softwarecollections.org/en/.

These commands will enable Python 3 and GCC 7. The changes are not persistent and these commands will need to be re-run every time a new terminal session is started.

```
scl enable rh-python36 bash
scl enable devtoolset-7 bash
```

Some scripts require `/usr/bin/python3` to exist. Create the link using a command like this:

```
sudo ln -sf "$(which python)" /usr/bin/python3
```

#### 2.3 Install following additional dependencies: (Only for RHEL)
   * Pyparsing
   ```
   pip install --user pyparsing
   ```

   * Ninja
   ```
   cd $SOURCE_ROOT
   mkdir ninja
   cd ninja
   wget https://github.com/ninja-build/ninja/archive/v1.7.2.zip
   unzip v1.7.2.zip
   cd ninja-1.7.2
   ./configure.py --bootstrap
   sudo cp ninja /usr/local/bin
   ```

   * Ragel 
   ```
   cd $SOURCE_ROOT
   mkdir ragel
   cd ragel
   wget http://www.colm.net/files/ragel/ragel-6.10.tar.gz
   tar -xzf ragel-6.10.tar.gz
   cd ragel-6.10
   ./configure
   make -j 8
   sudo make install
   ```

   * Crypto++
   ```
   cd $SOURCE_ROOT
   mkdir cryptopp
   cd cryptopp
   wget https://www.cryptopp.com/cryptopp565.zip
   unzip cryptopp565.zip
   CXXFLAGS="-std=c++11 -g -O2" make
   sudo make install
   ```

   * CMake 
   ```
   cd $SOURCE_ROOT
   mkdir cmake
   cd cmake
   wget https://github.com/Kitware/CMake/releases/download/v3.12.4/cmake-3.12.4.tar.gz
   tar -xf cmake-3.12.4.tar.gz
   cd cmake-3.12.4
   ./bootstrap
   make
   sudo make install
   ```

   * jsoncpp
   ```
   cd $SOURCE_ROOT
   mkdir jsoncpp
   cd jsoncpp
   wget https://github.com/open-source-parsers/jsoncpp/archive/1.7.7.tar.gz
   tar -xzf 1.7.7.tar.gz
   cd jsoncpp-1.7.7
   mkdir -p build/release
   cd build/release
   cmake ../..
   make -j 8
   sudo make install
   ```

#### 2.4 Install Ant

```
cd $SOURCE_ROOT
mkdir ant
cd ant
wget http://mirrors.estointernet.in/apache/ant/binaries/apache-ant-1.10.6-bin.tar.gz
tar -xvf apache-ant-1.10.6-bin.tar.gz
export ANT_HOME=$SOURCE_ROOT/ant/apache-ant-1.10.6
export PATH=$ANT_HOME/bin:$PATH
ant -version
```

#### 2.5 Install Antlr 3

```
cd $SOURCE_ROOT
mkdir antlr3
cd antlr3
wget https://github.com/antlr/antlr3/archive/3.5.2.tar.gz
tar -xzf 3.5.2.tar.gz
cd antlr3-3.5.2
sudo cp runtime/Cpp/include/antlr3* /usr/local/include/
cd antlr-complete
MAVEN_OPTS="-Xmx4G" mvn
echo 'java -cp '"$(pwd)"'/target/antlr-complete-3.5.2.jar org.antlr.Tool $@' | sudo tee /usr/local/bin/antlr3
sudo chmod +x /usr/local/bin/antlr3
```

#### 2.6 Install Boost

```
cd $SOURCE_ROOT
mkdir boost
cd boost
wget https://dl.bintray.com/boostorg/release/1.68.0/source/boost_1_68_0.tar.gz
tar -xf boost_1_68_0.tar.gz
cd boost_1_68_0
```

We need to patch a couple of files to work around https://svn.boost.org/trac/boost/ticket/12982.

```
sed -i 's/array\.hpp/array_wrapper.hpp/g' boost/numeric/ublas/matrix.hpp
sed -i 's/array\.hpp/array_wrapper.hpp/g' boost/numeric/ublas/storage.hpp
```

Once the patches have been applied we can continue with the build.
* RHEL
```
./bootstrap.sh
sudo ./b2 toolset=gcc variant=release link=static runtime-link=static threading=multi cxxflags="-g -std=c++11" --prefix=/usr/local/ --without-python install
```

* Ubuntu
```
./bootstrap.sh
sudo ./b2 toolset=gcc variant=release link=static runtime-link=static threading=multi cxxstd=14 --prefix=/usr/local/ --without-python install
```
#### 2.7 Install Thrift 0.9.3

```
cd $SOURCE_ROOT
mkdir thrift
cd thrift
wget http://archive.apache.org/dist/thrift/0.9.3/thrift-0.9.3.tar.gz
tar -xzf thrift-0.9.3.tar.gz
cd thrift-0.9.3
./configure --without-lua --without-go
make -j 8
sudo make install
```

#### 2.8 Install yaml-cpp

```
cd $SOURCE_ROOT
mkdir yaml-cpp
cd yaml-cpp
wget https://github.com/jbeder/yaml-cpp/archive/yaml-cpp-0.6.2.tar.gz
tar -xzf yaml-cpp-0.6.2.tar.gz
mkdir yaml-cpp-yaml-cpp-0.6.2/build
cd yaml-cpp-yaml-cpp-0.6.2/build
cmake ..
make
sudo make install
```

### 3. Build ScyllaDB

#### 3.1 Checkout

The following commands will clone the repository for v2.3.1 and initialize its submodules.

```
cd $SOURCE_ROOT
git clone -b branch-2.3-s390x https://github.com/linux-on-ibm-z/scylla
cd scylla
git submodule update --init --recursive
```

#### 3.2 Configure and compile ScyllaDB

The following commands will build a release binary that is optimized for, and will only run on, a z14. You can override the target (e.g. to target a z196, zEC12 or z13) by modifying the `--target` flag. It is _not_ recommended to omit the flag since GCC 7 may not have been compiled with a good standard set of flags. Boost and Thrift are linked into ScyllaDB statically in this example.

```
cd $SOURCE_ROOT/scylla
export PATH=/usr/local/bin:"$PATH" # for latest cmake
export PKG_CONFIG_PATH=/usr/local/lib/pkgconfig/
./configure.py --mode=release --target=z14 --debuginfo 1 --static --static-boost --static-thrift
ninja -j 8
```

### 4. Test ScyllaDB

Once ScyllaDB has been built we can run the tests. By default the tests will not contain debug information. To enable debug information add `--tests-debuginfo 1` to the `configure.py` parameters above. This will make the build significantly larger (10s of gigabytes).

```
./test.py --mode=release
```

_**Note:**_ The `sstable_3_x` tests are expected to fail due to golden data mismatches when compression is enabled.

### 5. Performance Tuning

The performance tuning scripts that ship with ScyllaDB don't fully support LinuxONE at this stage. To maximize performance receive packet steering (RPS) should be enabled on network adapters.

### 6. Run ScyllaDB

The `scylla` binary can be found at `/<source_root>/scylla/build/release/scylla`.

```
$SOURCE_ROOT/scylla/build/release/scylla --help
```

For more information on how to run and test ScyllaDB see the links below.

### References

* http://www.scylladb.com/
* https://github.com/scylladb/scylla/blob/master/HACKING.md
