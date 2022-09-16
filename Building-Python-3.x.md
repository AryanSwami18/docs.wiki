# Building Python 3.10.x

Below versions of Python are available in respective distributions at the time of creation of these build instructions:
* RHEL (7.8, 7.9) have `3.6.8`
* RHEL (8.4, 8.6) have `3.9.7`
* RHEL 9.0 has `3.9.10`
* SLES 12 SP5 has `3.6.15`
* SLES 15 SP3 has `3.9.13`
* SLES 15 SP4 has `3.10.5`
* Ubuntu 18.04 has `3.8.0`
* Ubuntu 20.04 has `3.9.5`
* Ubuntu 22.04 has `3.10.4`

The instructions provided below specify the steps to build [Python](https://www.python.org/) version 3.10.6 on Linux on IBM Z for following distributions:
* RHEL (7.8, 7.9, 8.4, 8.6, 9.0)
* SLES (12 SP5, 15 SP3, 15 SP4)
* Ubuntu (18.04, 20.04, 22.04)

_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Build and Install Python 3.10.x


#### 1.1) Build using script

   If you want to build Python using manual steps, go to STEP 1.2.

   Use the following commands to build Python using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Python3). Please make sure you have wget installed.

   ```shell
   wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Python3/3.10.6/build_python3.sh

   # Build Python
   bash build_python3.sh  [Provide -t option for executing build with tests] 
   ```

If the build completes successfully, go to STEP 1.7. In case of error, check `logs` for more details or go to STEP 1.2 to follow manual build steps.
#### 1.2) Install dependencies
```bash
export SOURCE_ROOT=/<source_root>/
```
*   RHEL (7.8, 7.9)
    ```bash
    sudo yum install -y bzip2-devel gcc gcc-c++ gdbm-devel libdb-devel libffi-devel libuuid-devel make ncurses-devel readline-devel sqlite-devel tar tk-devel wget xz xz-devel zlib-devel
    ```  

*   RHEL (8.4, 8.6, 9.0)
    ```bash
    sudo yum install -y bzip2-devel gcc gcc-c++ gdbm-devel libdb-devel libffi-devel libnsl2-devel libuuid-devel make ncurses ncurses-devel openssl openssl-devel readline-devel sqlite-devel tar tk-devel wget xz zlib-devel glibc-langpack-en diffutils xz-devel
    ```

*   SLES 12 SP5
    ```bash
    sudo zypper install -y gawk gcc gcc-c++ gdbm-devel libbz2-devel libdb-4_8-devel libffi48-devel libuuid-devel make ncurses-devel readline-devel sqlite3-devel tar tk-devel wget xz-devel zlib-devel gzip
    ```

*   SLES (15 SP3, 15 SP4)
    ```bash
    sudo zypper install -y gawk gcc gcc-c++ gdbm-devel libbz2-devel libdb-4_8-devel libffi-devel libnsl-devel libopenssl-devel libuuid-devel make ncurses-devel readline-devel sqlite3-devel tar tk-devel wget xz-devel zlib-devel gzip timezone
    ```

*   Ubuntu (18.04, 20.04, 22.04)
    ```bash
    sudo apt-get update
    sudo apt-get install -y gcc g++ libbz2-dev libdb-dev libffi-dev libgdbm-dev liblzma-dev libncurses-dev libreadline-dev libsqlite3-dev libssl-dev make tar tk-dev uuid-dev wget xz-utils zlib1g-dev 
    ```

#### 1.3) Build additional dependencies

* Build and install OpenSSL from source (SLES 12 SP5 and RHEL 7.x only)
   ```
     cd $SOURCE_ROOT
     wget https://www.openssl.org/source/openssl-1.1.1q.tar.gz
     tar -xzf openssl-1.1.1q.tar.gz
     cd openssl-1.1.1q
     ./config --prefix=/usr/local --openssldir=/usr/local
     make
     sudo make install
     sudo ldconfig /usr/local/lib64
     export PATH=/usr/local/bin:$PATH

     export LDFLAGS="-L/usr/local/lib/ -L/usr/local/lib64/"
     export LD_LIBRARY_PATH="/usr/local/lib/:/usr/local/lib64/"
     export CPPFLAGS="-I/usr/local/include/ -I/usr/local/include/openssl"

   ```

#### 1.4) Download source code
```bash
cd $SOURCE_ROOT
wget https://www.python.org/ftp/python/3.10.6/Python-3.10.6.tgz
tar -xzf Python-3.10.6.tgz
```

#### 1.5) Configure the build
Skipping the prefix will result in installing Python in default location `/usr/local`.
```bash
cd $SOURCE_ROOT/Python-3.10.6
./configure --prefix=<build-location> --exec-prefix=<build-location>
```
For instance,
```bash
cd $SOURCE_ROOT/Python-3.10.6
./configure --prefix=/usr/local --exec-prefix=/usr/local
```

#### 1.6) Build the source and install the binaries
```bash
cd $SOURCE_ROOT/Python-3.10.6
make
sudo make install

sudo cp -f /etc/python3start /etc/pythonstart  #Only on SLES 12 SP5 if file `/etc/pythonstart` does not exist
```

#### 1.7) Verify Python3 version
```
python3 -V
```
The output should be:
```bash
Python 3.10.6
```
## Step 2: Testing (Optional)
#### 2.1) Run the functional verification test suites
```bash
cd $SOURCE_ROOT/Python-3.10.6
export SETUPTOOLS_USE_DISTUTILS=stdlib
make test
```
_**Note: Following test cases have been observed to fail intermittently. They should pass on rerun.**_
*  `test_generators`
*  `test_multiprocessing_fork`
*  `test_multiprocessing_forkserver`
*  `test_multiprocessing_spawn`
*  `test_pdb`
*  `test_regrtest`
*  `test_signal `
*  `test_threading`
*  `test_decimal` and `test_io` requires memory size of 16GB

_**Note: test_zlib fails on s390x because of different data compression output generated due to usage of s390x hardware accelerator. More details can be found [here](https://bugs.python.org/issue46623). Also [PR](https://github.com/python/cpython/pull/31096) has been already merged to skip those tests. However it is been tagged to v3.11. Thus above changes can be added using patch for v3.10.6 as follows:**_
```
curl -o zlib.patch https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Python3/3.10.6/patch/zlib.patch
patch --ignore-whitespace $SOURCE_ROOT/Python-3.10.6/Lib/test/test_zlib.py < zlib.patch
```

#### 2.2) Make verbose test suite
```bash
cd $SOURCE_ROOT/Python-3.10.6
make test TESTOPTS="-v test_<suite_name>"
```
For instance,
```bash
cd $SOURCE_ROOT/Python-3.10.6
make test TESTOPTS="-v test_pdb"
```

## References:
- [Release notes for Python 3.10.6](https://docs.python.org/3.10/whatsnew/3.10.html)
- https://github.com/python/cpython#testing
- https://www.python.org
