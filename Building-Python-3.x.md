# Building Python 3.12.x

Below versions of Python are available in respective distributions at the time of creation of these build instructions:
* RHEL (7.8, 7.9) have `3.6.8`
* RHEL (8.6, 8.8, 9.0, 9.2) have `3.11.2`
* SLES 12 SP5 has `3.6.15`
* SLES (15 SP4, 15 SP5) have `3.11.5`
* Ubuntu 20.04 has `3.9.5`
* Ubuntu 22.04 has `3.10.6`
* Ubuntu 23.04 has `3.11.2`
* Ubuntu 23.10 has `3.11.4`

The instructions provided below specify the steps to build [Python](https://www.python.org/) version 3.12.0 on Linux on IBM Z for following distributions:
* RHEL (7.8, 7.9, 8.6, 8.8, 9.0, 9.2)
* SLES (12 SP5, 15 SP4, 15 SP5)
* Ubuntu (20.04, 22.04, 23.04, 23.10)

_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Build and Install Python 3.12.x


#### 1.1) Build using script

   If you want to build Python using manual steps, go to STEP 1.2.

   Use the following commands to build Python using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Python3). Please make sure you have wget installed.

   ```shell
   wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Python3/3.12.0/build_python3.sh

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
    sudo yum install -y bzip2-devel gdbm-devel libdb-devel libffi-devel libuuid-devel make ncurses-devel readline-devel sqlite-devel tar tk-devel wget xz xz-devel zlib-devel

    sudo yum install -y devtoolset-11-gcc-c++
    source /opt/rh/devtoolset-11/enable
    ```  

*   RHEL (8.6, 8.8, 9.0, 9.2)
    ```bash
    sudo yum install -y bzip2-devel gcc gcc-c++ gdbm-devel libdb-devel libffi-devel libnsl2-devel libuuid-devel make ncurses ncurses-devel openssl openssl-devel readline-devel sqlite-devel tar tk-devel wget xz zlib-devel glibc-langpack-en diffutils xz-devel
    ```

*   SLES 12 SP5
    ```bash
    sudo zypper install -y gawk gcc gcc-c++ gdbm-devel libbz2-devel libdb-4_8-devel libffi48-devel libuuid-devel make ncurses-devel readline-devel sqlite3-devel tar tk-devel wget xz-devel zlib-devel gzip
    ```

*   SLES (15 SP4, 15 SP5)
    ```bash
    sudo zypper install -y gawk gcc gcc-c++ gdbm-devel libbz2-devel libdb-4_8-devel libffi-devel libnsl-devel libopenssl-devel libuuid-devel make ncurses-devel readline-devel sqlite3-devel tar tk-devel wget xz-devel zlib-devel gzip timezone
    ```


*   Ubuntu (20.04, 22.04, 23.04, 23.10)
    ```bash
    sudo apt-get update
    sudo apt-get install -y gcc g++ libbz2-dev libdb-dev libffi-dev libgdbm-dev liblzma-dev libncurses-dev libreadline-dev libsqlite3-dev libssl-dev make tar tk-dev uuid-dev wget xz-utils zlib1g-dev 
    ```

#### 1.3) Build additional dependencies

* Build and install OpenSSL from source (SLES 12 SP5 and RHEL 7.x only)
   ```
     cd $SOURCE_ROOT
     wget https://www.openssl.org/source/openssl-1.1.1q.tar.gz --no-check-certificate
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
wget https://www.python.org/ftp/python/3.12.0/Python-3.12.0.tgz
tar -xzf Python-3.12.0.tgz
```

#### 1.5) Configure the build
Skipping the prefix will result in installing Python in default location `/usr/local`.
```bash
cd $SOURCE_ROOT/Python-3.12.0
./configure --prefix=<build-location>
```
For instance,
```bash
cd $SOURCE_ROOT/Python-3.12.0
./configure --prefix=/usr/local
```

#### 1.6) Build the source and install the binaries
```bash
cd $SOURCE_ROOT/Python-3.12.0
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
Python 3.12.0
```
## Step 2: Testing (Optional)
#### 2.1) Run the functional verification test suites
```bash
cd $SOURCE_ROOT/Python-3.12.0
```
Add additional dependency
```bash
python3 -m pip install -U pip setuptools wheel
export SETUPTOOLS_USE_DISTUTILS=stdlib
```
Run the test suites
```bash
make test
```

#### 2.2) Make verbose test suite
```bash
cd $SOURCE_ROOT/Python-3.12.0
make test TESTOPTS="-v test_<suite_name>"
```
For instance,
```bash
cd $SOURCE_ROOT/Python-3.12.0
make test TESTOPTS="-v test_pdb"
```

_**Note:** Following python test cases have been observed to fail intermittently. They should pass on rerun._

* `test_cppext` 
* `test_peg_generator`
* `test_tools`

_**Note:** `test_email` fails on Ubuntu 23.10 for both s390x and Intel. Refer to [this](https://github.com/python/cpython/issues/109692) for more details._

## References:
- [Release notes for Python 3.12.0](https://www.python.org/downloads/release/python-3120/)
- https://github.com/python/cpython#testing
- https://www.python.org
- https://github.com/python/cpython/issues/105776
