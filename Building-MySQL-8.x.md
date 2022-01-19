## Building MySQL 8.x

Below versions of MySQL are available in respective distributions at the time creation of these build instructions:

*	RHEL (8.2, 8.4, 8.5) have `8.0.26`
*	Ubuntu 18.04 has `5.7.36`
*	Ubuntu (20.04, 21.04, 21.10) has `8.0.27`


The instructions provided below specify the steps to build MySQL version 8.0.27 on Linux on IBM Z for the following distributions:
*	RHEL (7.8, 7.9, 8.2, 8.4, 8.5)
*	SLES (12 SP5, 15 SP3)
*	Ubuntu 18.04

_**General Notes:**_
*   _When following the steps below please use a standard permission user unless otherwise specified._
*   _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Build MySQL

### Step 1: Build using script

If you want to build MySQL using manual steps, go to Step 2.

Use the following commands to build MySQL using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/MySQL). Please make sure you have wget installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/MySQL/8.0.27/build_mysql.sh
# Build MySQL
bash build_mysql.sh   [Provide -t option for executing build with tests]
```

If the build completes successfully, go to STEP 4. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

### Step 2: Install the dependencies
```
export SOURCE_ROOT=/<source_root>/
```
#### 2.1) Install the required dependencies 

*   RHEL (7.8, 7.9)
    ```shell
    sudo yum install -y bison bzip2 gcc gcc-c++ git hostname ncurses-devel openssl openssl-devel pkgconfig tar wget zlib-devel doxygen llvm-toolset-10.0-cmake devtoolset-10-gcc devtoolset-10-gcc-c++ devtoolset-10-binutils 
    sudo yum install -y xz python2 python-yaml     # For Duktape
    sudo ln -sf /opt/rh/llvm-toolset-10.0/root/bin/cmake /usr/local/bin/cmake 
    ```

*   RHEL (8.2, 8.4, 8.5)
    ```shell
    sudo yum install -y bison bzip2 gcc gcc-c++ git hostname ncurses-devel openssl openssl-devel pkgconfig tar wget zlib-devel doxygen cmake diffutils rpcgen make libtirpc-devel libarchive gcc-toolset-10-gcc gcc-toolset-10-gcc-c++ gcc-toolset-10-binutils 
    sudo yum install -y xz python2 python2-pyyaml     # For Duktape
    ```

*   SLES 12 SP5
    ```shell
    sudo zypper install -y cmake bison gcc gcc-c++ git ncurses-devel openssl openssl-devel pkg-config gawk doxygen tar gcc10 gcc10-c++ libtirpc-devel wget 
    sudo zypper install -y python python2-PyYAML      # For Duktape 
    ```

*   SLES 15 SP3
    ```
    sudo zypper install -y cmake bison gcc gcc-c++ git hostname ncurses-devel openssl openssl-devel pkg-config gawk doxygen libtirpc-devel rpcgen wget tar 
    sudo zypper install -y xz python python2-PyYAML   # For Duktape
    ```

*   Ubuntu 18.04
    ```
    sudo apt-get update
    sudo apt-get install -y bison cmake gcc-8 g++-8 git hostname libncurses-dev libssl-dev make openssl pkg-config doxygen wget tar 
    sudo apt-get install -y python python-yaml        # For Duktape
    ```

#### 2.2) Install the additional dependencies
    
* Build OpenSSL (Only on RHEL 7.x and SLES 12 SP5)    

  ```
  cd $SOURCE_ROOT
  wget https://www.openssl.org/source/openssl-1.1.1k.tar.gz --no-check-certificate
  tar -xzf openssl-1.1.1k.tar.gz
  cd openssl-1.1.1k
  ./config --prefix=/usr/local --openssldir=/usr/local
  make
  sudo make install
  sudo ldconfig /usr/local/lib64
  export PATH=/usr/local/bin:$PATH
  export LDFLAGS="-L/usr/local/lib/ -L/usr/local/lib64/"
  export LD_LIBRARY_PATH="/usr/local/lib/:/usr/local/lib64/"
  export CPPFLAGS="-I/usr/local/include/ -I/usr/local/include/openssl"
  ```
  
* Build Duktape 

  ```
  cd $SOURCE_ROOT
  wget https://duktape.org/duktape-2.6.0.tar.xz     # Use wget with `--no-check-certificate` on RHEL 7.x and SLES 12 SP5
  tar xfJ duktape-2.6.0.tar.xz
  cd duktape-2.6.0
  # Add s390x related code changes
  sed -i '/\/* Durango (Xbox One)/i \/* s390x *\/\n#if defined(__s390x__)\n#define DUK_F_S390X \n#endif' src/duk_config.h
  sed -i '/#elif defined(DUK_F_SPARC32)/i #elif defined(DUK_F_S390X)\n\/* --- s390x --- *\/\n#define DUK_USE_ARCH_STRING "s390x"\n#define DUK_USE_BYTEORDER 3\n#undef DUK_USE_PACKED_TVAL\n#define DUK_F_PACKED_TVAL_PROVIDED'  src/duk_config.h 
  sed -i 's/duk_memcpy_unsafe((void \*) p, (const void \*) ins, (size_t) (ins_end - ins));/duk_memcpy_unsafe((void *) p, (const void *) ins, (size_t) (ins_end - ins) * 4);/' src-input/duk_api_bytecode.c 
  sed -i 's/p += (size_t) (ins_end - ins);/p += (size_t) (ins_end - ins) * 4;/' src-input/duk_api_bytecode.c
  python2 tools/configure.py --output-directory src-duktape
  ```
    
### Step 3: Product Build - MySQL

#### 3.1) Download the MySQL source code

```shell
cd $SOURCE_ROOT
git clone https://github.com/mysql/mysql-server.git
cd mysql-server
git checkout mysql-8.0.27
sed -i '130 a #define MY_TIMER_ROUTINE_ASM_S390X 29' include/my_rdtsc.h
sed -i '171 i #elif defined(__GNUC__) && defined(__s390x__)\n  {\n    uint64_t result;\n    __asm __volatile__("stck %0" : "=Q" (result) : : "cc");\n    return result;\n  }' mysys/my_rdtsc.cc
sed -i '462 i #elif defined(__GNUC__) && defined(__s390x__)\n   mti->cycles.routine = MY_TIMER_ROUTINE_ASM_S390X;' mysys/my_rdtsc.cc
# Copy Duktape files
rm $SOURCE_ROOT/mysql-server/extra/duktape/duktape-2.6.0/src/*
cp $SOURCE_ROOT/duktape-2.6.0/src-duktape/* $SOURCE_ROOT/mysql-server/extra/duktape/duktape-2.6.0/src/
mkdir build
cd build
```  

#### 3.2) Configure, Build and Install MySQL

*   RHEL (7.x)
    ```shell
    export PATH=/usr/local/bin:$PATH
    export LD_LIBRARY_PATH=/usr/local/lib64:$LD_LIBRARY_PATH
    wget https://boostorg.jfrog.io/artifactory/main/release/1.73.0/source/boost_1_73_0.tar.bz2
    cmake .. -DDOWNLOAD_BOOST=0 -DWITH_BOOST=$SOURCE_ROOT/mysql-server/build -DWITH_SSL=system -DCMAKE_C_COMPILER=/opt/rh/devtoolset-10/root/bin/gcc -DCMAKE_CXX_COMPILER=/opt/rh/devtoolset-10/root/bin/g++
    make
    sudo make install   
    ```

*   RHEL(8.x), SLES and Ubuntu
    ```
    cmake .. -DDOWNLOAD_BOOST=1 -DWITH_BOOST=. -DWITH_SSL=system
    make
    sudo make install
    ```
    **Note:** For more MySQL source configuration options, please visit their official [guide](https://dev.mysql.com/doc/refman/8.0/en/source-configuration-options.html).

#### 3.3) Run unit tests (Optional)

```
make test
```

**Note:** 
  * _Below test cases might fail if IPv6 is not enabled:_
    * _routertest_harness_net_ts_internet_
    * _routertest_component_clusterset_
    * _routertest_component_http_server_
  * _Below tests fail on RHEL 7.x due to timeout and investigation is in progress:_
    * _rpl_commit_order_queue_
    * _integrals_lockfree_queue_

### Step 4: Post installation Setup and Testing (Optional)

Refer to this [guide](https://dev.mysql.com/doc/refman/8.0/en/postinstallation.html) for the Postinstallation Setup and Testing overview.

### References:

- [https://dev.mysql.com/doc/refman/8.0/en/](https://dev.mysql.com/doc/refman/8.0/en/) - MySQL 8.0 Reference Manual  
- [https://dev.mysql.com/doc/refman/8.0/en/source-installation.html](https://dev.mysql.com/doc/refman/8.0/en/source-installation.html) - Installing MySQL from Source
