# Building MySQL 9.x
Below versions of MySQL are available in respective distributions at the time creation of these build instructions:
*   RHEL (8.10, 9.4, 9.6, 9.7) have `8.0.44`
*   Ubuntu 22.04, 24.04 has `8.0.45`

The instructions provided below specify the steps to build [MySQL](https://dev.mysql.com/) version 9.6.0 on Linux on IBM Z for the following distributions:
*   RHEL (8.10, 9.4, 9.6, 9.7, 10.0, 10.1)
*   SLES 15 SP7
*   Ubuntu (22.04, 24.04)

### _**General Notes:**_
*   _When following the steps below please use a standard permission user unless otherwise specified._
*   _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

### 1. Build using script
If you want to build MySQL using manual steps, go to Step 2.
Use the following commands to build MySQL using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/MySQL). Please make sure you have wget installed.
```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/MySQL/9.6.0/build_mysql.sh

# Build MySQL
bash build_mysql.sh   [Provide -t option for executing build with tests]
```
If the build completes successfully, go to STEP 4. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

### 2. Install dependencies
```
export SOURCE_ROOT=/<source_root>/
export PATCH_URL=https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/MySQL/9.6.0/patch
```
#### 2.1. Install required dependencies 
*   RHEL 8.10
    ```bash 
    sudo yum install -y curl wget bison bzip2 gcc gcc-c++ git hostname ncurses-devel openssl openssl-devel pkgconfig tar procps wget zlib-devel doxygen cmake diffutils rpcgen make libtirpc-devel libarchive net-tools gcc-toolset-14-gcc gcc-toolset-14-gcc-c++ gcc-toolset-14-binutils gcc-toolset-14-annobin-plugin-gcc cpan perl-JSON perl-Memoize psmisc zip mecab-ipadic
    sudo PERL_MM_USE_DEFAULT=1 cpan Expect
    sudo yum install -y xz python2 python2-pyyaml     # For Duktape
    source /opt/rh/gcc-toolset-14/enable
    ```
*   RHEL (9.4, 9.6, 9.7)
    ```bash
    sudo yum install -y --allowerasing curl
    sudo yum install -y wget bison bzip2 bzip2-devel gcc gcc-c++ git xz xz-devel hostname ncurses ncurses-devel openssl procps openssl-devel pkgconfig tar wget zlib-devel doxygen cmake diffutils rpcgen make libtirpc-devel libarchive tk-devel gdb gdbm-devel sqlite-devel readline-devel libdb-devel libffi-devel libuuid-devel libnsl2-devel net-tools gcc-toolset-14-gcc gcc-toolset-14-gcc-c++ gcc-toolset-14-binutils gcc-toolset-14-annobin-plugin-gcc cpan perl-JSON perl-Memoize psmisc zip mecab-ipadic
    sudo yum install -y protobuf-c-compiler protobuf-compiler protobuf-lite protobuf-c-devel protobuf-devel protobuf-lite-devel
    sudo PERL_MM_USE_DEFAULT=1 cpan Expect
    source /opt/rh/gcc-toolset-14/enable
    ```
* RHEL (10.0, 10.1)
  ```bash 
    sudo yum install -y --allowerasing curl
    sudo yum install -y wget bison bzip2 bzip2-devel gcc gcc-c++ git xz xz-devel hostname ncurses ncurses-devel openssl procps openssl-devel pkgconfig tar wget zlib-devel doxygen cmake diffutils rpcgen make libtirpc-devel libarchive tk-devel gdb gdbm-devel sqlite-devel readline-devel libdb-devel libffi-devel libuuid-devel libnsl2-devel net-tools cpan perl-JSON perl-Memoize psmisc zip mecab-ipadic 
    sudo yum install -y protobuf-c-compiler protobuf-compiler protobuf-lite protobuf-c-devel protobuf-devel protobuf-lite-devel 
    sudo PERL_MM_USE_DEFAULT=1 cpan Expect 
    ```
* SLES 15 SP7
    ```bash
    sudo zypper install -y curl make cmake bison gcc14 gcc14-c++ git-core hostname ncurses-devel openssl procps openssl-devel pkg-config gawk doxygen libtirpc-devel rpcgen tar wget net-tools-deprecated xz timezone |& tee -a "$LOG_FILE"
    sudo update-alternatives --install /usr/bin/cc cc /usr/bin/gcc-14 14
    sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-14 14
    sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-14 14
    sudo update-alternatives --install /usr/bin/c++ c++ /usr/bin/g++-14 14
    sudo ln -sf /usr/bin/gcc /usr/bin/s390x-linux-gnu-gcc
    sudo ln -sf /usr/bin/cpp-14 /usr/bin/cpp
    ```
*   Ubuntu 22.04
    ```bash
    sudo apt-get update
    sudo DEBIAN_FRONTEND=noninteractive apt-get install -y curl dpkg-dev wget tar bison cmake gcc g++ git hostname libncurses-dev libssl-dev make openssl pkg-config gawk procps doxygen python-is-python3 python2 net-tools libtirpc-dev libarchive-tools xz-utils libjson-perl libexpect-perl mecab-ipadic-utf8 psmisc zip
    sudo apt-get install -y libprotoc-dev libprotobuf-c-dev libprotobuf-dev protobuf-c-compiler protobuf-compiler
    curl https://bootstrap.pypa.io/pip/2.7/get-pip.py --output get-pip.py 
    sudo python2 get-pip.py
    python2 -m pip install --upgrade pip setuptools --force-reinstall
    python2 -m pip install PyYAML==3.13
    ```
*   Ubuntu 24.04
    ```bash
    sudo apt-get update
    sudo DEBIAN_FRONTEND=noninteractive apt-get install -y curl dpkg-dev wget tar bison cmake gcc g++ git hostname libncurses-dev libssl-dev make openssl pkg-config gawk procps doxygen python-is-python3 net-tools libtirpc-dev libarchive-tools xz-utils libjson-perl libexpect-perl mecab-ipadic-utf8 psmisc zip zlib1g-dev
    sudo apt-get install -y libprotoc-dev libprotobuf-c-dev libprotobuf-dev protobuf-c-compiler protobuf-compiler
    ```
#### 2.2. Install additional dependencies
* Build Python 2.7.18 (Only on RHEL 9.x,RHEL 10.0, RHEL 10.1, SLES 15.7, Ubuntu 24.04)    
  ```bash
  cd $SOURCE_ROOT
  wget https://www.python.org/ftp/python/2.7.18/Python-2.7.18.tar.xz
  tar -xvf Python-2.7.18.tar.xz
  cd $SOURCE_ROOT/Python-2.7.18
  ./configure --prefix=/usr/local --exec-prefix=/usr/local
  make
  sudo make install
  sudo ln -sf /usr/local/bin/python /usr/bin/python2
  python2 -V
  # Install pip
  curl https://bootstrap.pypa.io/pip/2.7/get-pip.py --output get-pip.py 
  sudo python2 get-pip.py
  # Install PyYAML for Duktape
  python2 -m pip install --upgrade pip setuptools --force-reinstall
  python2 -m pip install PyYAML==3.13
  ```

* Build Duktape 
  ```bash
  cd $SOURCE_ROOT
  wget https://duktape.org/duktape-2.7.0.tar.xz
  tar xfJ duktape-2.7.0.tar.xz
  cd duktape-2.7.0
  # Add s390x related code changes
  sed -i '/\/* Durango (Xbox One)/i \/* s390x *\/\n#if defined(__s390x__)\n#define DUK_F_S390X \n#endif' src/duk_config.h
  sed -i '/#elif defined(DUK_F_SPARC32)/i #elif defined(DUK_F_S390X)\n\/* --- s390x --- *\/\n#define DUK_USE_ARCH_STRING "s390x"\n#define DUK_USE_BYTEORDER 3\n#undef DUK_USE_PACKED_TVAL\n#define DUK_F_PACKED_TVAL_PROVIDED'  src/duk_config.h 
  sed -i 's/duk_memcpy_unsafe((void \*) p, (const void \*) ins, (size_t) (ins_end - ins));/duk_memcpy_unsafe((void *) p, (const void *) ins, (size_t) (ins_end - ins) * 4);/' src-input/duk_api_bytecode.c 
  sed -i 's/p += (size_t) (ins_end - ins);/p += (size_t) (ins_end - ins) * 4;/' src-input/duk_api_bytecode.c
  python2 tools/configure.py --output-directory src-duktape
  ```
### 3. Build, install and test
#### 3.1. Download MySQL source code
```bash
cd $SOURCE_ROOT
git clone -b mysql-9.6.0 --depth 1 https://github.com/mysql/mysql-server.git
cd mysql-server
curl -sSL "${PATCH_URL}/mt-asm.patch" | git apply -
curl -sSL "${PATCH_URL}/NdbHW.patch" | git apply -
curl -sSL "${PATCH_URL}/router-test.patch" | git apply -
curl -sSL "${PATCH_URL}/ut0rnd.patch" | git apply -
curl -sSL "${PATCH_URL}/type_vector.patch" | git apply -
# Copy Duktape files
rm $SOURCE_ROOT/mysql-server/extra/duktape/duktape-2.7.0/src/*
cp $SOURCE_ROOT/duktape-2.7.0/src-duktape/* $SOURCE_ROOT/mysql-server/extra/duktape/duktape-2.7.0/src/
mkdir build
cd build
```  
#### 3.2. Configure, build and install MySQL
```bash
# For RHEL 8.x, SLES 15 Only
cmake .. -DWITH_SSL=system

# For RHEL 9.x, Ubuntu Only
cmake .. -DWITH_SSL=system -DWITH_PROTOBUF=system

# For all distros
make -j $(nproc)
sudo make install
```
_**Note:**_ For more MySQL source configuration options, please visit their official [guide](https://dev.mysql.com/doc/refman/9.0/en/source-configuration-options.html).

#### 3.3. Run unit tests (Optional)
* Use the below commands to run the unit test suite:
  ```bash
  cd $SOURCE_ROOT/mysql-server/build

  # For RHEL 8.x, SLES 15 Only
  export LD_PRELOAD=$SOURCE_ROOT/mysql-server/build/library_output_directory/libprotobuf-lite.so.24.4.0:$LD_PRELOAD   # To fix routertest test failures

  # For all distros
  make test
  ```
* Use the below command to run an individual test case (for example `routertest_component_routing_splicer`):
  ```bash
  ctest -VV -R routertest_component_routing_splicer
  ```
#### 3.4. Run integration tests (Optional)
* Use the below commands to run the integration test suite:
  ```bash
  # Temporarily change permissions of install dirs that tests write to.
  sudo chmod -f 777 /usr/local/mysql/bin /usr/local/mysql/lib/plugin
  mkdir -p $SOURCE_ROOT/mysql-test/var/tmp
  cd /usr/local/mysql/mysql-test/
  # Skip the main.file_contents test because the docs dir path hardcoded in the test is broken when mysql is installed under /usr
  ./mysql-test-run.pl --vardir=${SOURCE_ROOT}/mysql-test/var --tmpdir=${SOURCE_ROOT}/mysql-test/var/tmp --suite=main --force --skip-test=file_contents
  sudo chmod -f 755 /usr/local/mysql/bin /usr/local/mysql/lib/plugin
  ```
* Use the below commands to run an individual test case (for example `main.slow_log`):
  ```bash
  sudo chmod -f 777 /usr/local/mysql/bin /usr/local/mysql/lib/plugin
  ./mysql-test-run.pl --vardir=${SOURCE_ROOT}/mysql-test/var --tmpdir=${SOURCE_ROOT}/mysql-test/var/tmp --suite=main main.slow_log
  sudo chmod -f 755 /usr/local/mysql/bin /usr/local/mysql/lib/plugin
  ```
_**Note:**_
  * _Below test cases might fail if IPv6 is not enabled:_
    * NdbGetInAddr-t
    * _routertest_harness_net_ts_internet_
    * _routertest_component_http_server_

### 4. Post installation setup and testing (Optional)
Refer to this [guide](https://dev.mysql.com/doc/refman/9.6/en/postinstallation.html) for the Postinstallation Setup and Testing overview.

## References:
- <https://dev.mysql.com/doc/refman/9.6/en/> - MySQL 9.6 Reference Manual
- <https://dev.mysql.com/doc/refman/9.6/en/source-installation.html> - Installing MySQL from Source
