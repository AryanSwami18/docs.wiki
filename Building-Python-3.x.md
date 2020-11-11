# Building Python 3.8.x

Below versions of Python are available in respective distributions at the time of creation of these build instructions:
* SLES (12 SP5, 15 SP1, 15 SP2) has `3.6.10`
* RHEL (7.6, 7.7, 7.8, 8.1, 8.2) has `3.6.8`
* Ubuntu 18.04 has `3.8.0`
* Ubuntu 20.04 has `3.8.5`

The instructions provided below specify the steps to build Python version 3.8.6 on Linux on IBM Z for following distributions:
* RHEL (7.6, 7.7, 7.8, 8.1, 8.2)
* SLES (12 SP5, 15 SP1, 15 SP2)
* Ubuntu (18.04, 20.04)

_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Build and install Python 3.8.x


#### 1.1) Build using script

   If you want to build Python using manual steps, go to STEP 1.2.

   Use the following commands to build Python using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Python3). Please make sure you have wget installed.

   ```shell
   wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Python3/3.8.6/build_python3.sh

   # Build Python
   bash build_python3.sh   
   ```

If the build completes successfully, go to STEP 1.6. In case of error, check `logs` for more details or go to STEP 1.2 to follow manual build steps.

#### 1.2) Install dependencies
```bash
export SOURCE_ROOT=/<source_root>/
```
*   RHEL (7.6, 7.7, 7.8)
    ```bash
    sudo yum install -y bzip2-devel gcc gcc-c++ gdbm-devel libdb-devel libffi-devel libuuid-devel make ncurses-devel readline-devel sqlite-devel tar tk-devel wget xz xz-devel zlib-devel
    ```  

*   RHEL (8.1, 8.2)
    ```bash
	sudo yum install -y bzip2-devel gcc gcc-c++ gdbm-devel libdb libffi-devel libuuid make ncurses openssl readline sqlite tar tk wget xz xz zlib-devel glibc-langpack-en
    ```

*   SLES 12 SP5
    ```bash
    sudo zypper install -y gawk gcc gcc-c++ gdbm-devel libbz2-devel libdb-4_8-devel libffi48-devel libuuid-devel make ncurses-devel readline-devel sqlite3-devel tar tk-devel wget xz-devel zlib-devel
    ```

*   SLES (15 SP1, 15 SP2)
    ```bash
    sudo zypper install -y gawk gcc gcc-c++ gdbm-devel libbz2-devel libdb-4_8-devel libffi-devel libnsl-devel libopenssl-devel libuuid-devel make ncurses-devel readline-devel sqlite3-devel tar tk-devel wget xz-devel zlib-devel gzip
    ```

*   Ubuntu (18.04, 20.04)
    ```bash
    sudo apt-get update
    sudo apt-get install -y gcc g++ libbz2-dev libdb-dev libffi-dev libgdbm-dev liblzma-dev libncurses-dev libreadline-dev libsqlite3-dev libssl-dev make tar tk-dev uuid-dev wget xz-utils zlib1g-dev
    ```

#### 1.3) Build additional dependencies

* Build and install OpenSSL from source (SLES 12 SP5 and RHEL 7.x only)
   ```
     cd $SOURCE_ROOT
     wget https://www.openssl.org/source/openssl-1.1.1h.tar.gz
     tar -xzvf openssl-1.1.1h.tar.gz
     cd openssl-1.1.1h
     ./config --prefix=/usr/local --openssldir=/usr/local
     make
     sudo make install
     sudo ldconfig /usr/local/lib64
     export PATH=/usr/local/bin:$PATH

     export LDFLAGS="-L/usr/local/lib/ -L/usr/local/lib64/"
     export LD_LIBRARY_PATH="/usr/local/lib/ /usr/local/lib64/"
     export CPPFLAGS="-I/usr/local/include/ -I/usr/local/include/openssl"

   ```

#### 1.4) Download source code
```bash
cd $SOURCE_ROOT
wget https://www.python.org/ftp/python/3.8.6/Python-3.8.6.tgz
tar -xzf Python-3.8.6.tgz
```

#### 1.5) Configure the build
Skipping the prefix will result in installing Python in default location `/usr/local`.
```bash
cd $SOURCE_ROOT/Python-3.8.6
./configure --prefix=<build-location> --exec-prefix=<build-location>
```
For instance,
```bash
cd $SOURCE_ROOT/Python-3.8.6
./configure --prefix=/usr/local --exec-prefix=/usr/local
```

#### 1.6) Build the source and install the binaries
```bash
cd $SOURCE_ROOT/Python-3.8.6
make
sudo make install
```

#### 1.7) Verify Python3
```
python3 -V
```

## Step 2: Testing (Optional)
#### 2.1) Run the functional verification test suites
```bash
cd $SOURCE_ROOT/Python-3.8.6
make test
```
_**Note:**_
1. _User can ignore following intermittent test-case failures as it does not affect the functionality._
    *  `test_generators`
    *  `test_multiprocessing_fork`
    *  `test_multiprocessing_forkserver` 
    *  `test_multiprocessing_spawn`
    *  `test_pdb `
    *  `test_regrtest` 
    *  `test_signal `
    *  `test_threading`
2. _For Ubuntu 20.04 `test_ssl` fails both on x86_64 and s390x refer to this [issue](https://bugs.python.org/issue40018) for details._

#### 2.2) Make verbose test suite
```bash
cd $SOURCE_ROOT/Python-3.8.6
./python Lib/test/regrtest.py -v test_<suite_name>
```
For instance,
```bash
cd $SOURCE_ROOT/Python-3.8.6
./python Lib/test/regrtest.py -v test_posix
```

## References:
[Release notes for Python 3.8](https://docs.python.org/3.8/whatsnew/3.8.html)  
https://github.com/python/cpython#testing
