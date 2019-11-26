# Building Python 3.8.x

Below versions of Python are available in respective distributions at the time of creation of these build instructions:
* SLES 12 SP4 has `3.4.6`
* SLES 15 has `3.6.5`
* SLES 15 SP1 has `3.6.8`
* RHEL (7.5, 7.6, 7.7, 8.0) has `3.6.8`
* Ubuntu 16.04 has `3.5.2`
* Ubuntu 18.04 has `3.6.8`
* Ubuntu 19.04 has `3.7.3`
* Ubuntu 19.10 has `3.7.5`

The instructions provided below specify the steps to build Python version 3.8.0 on Linux on IBM Z for following distributions:
* RHEL (6.10, 7.5, 7.6, 7.7, 8.0)
* SLES (12 SP4, 15, 15 SP1)
* Ubuntu (16.04, 18.04, 19.04, 19.10)

_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Building and installing Python 3.8.x


#### 1.1) Build using script

   If you want to build Python using manual steps, go to STEP 1.2.

   Use the following commands to build Python using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Python3). Please make sure you have wget installed.

   ```shell
   wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Python3/3.8.0/build_python3.sh

   # Build Python
   bash build_python3.sh   
   ```

If the build completes successfully, go to STEP 1.7. In case of error, check `logs` for more details or go to STEP 1.2 to follow manual build steps.

#### 1.2) Install dependencies
```bash
export SOURCE_ROOT=/<source_root>/
```

*   RHEL 6.10
    ```
    sudo yum -y install bzip2-devel db4-devel gcc gcc-c++ gdbm-devel git libtool libffi-devel libuuid-devel make ncurses-devel tar tk-devel wget xz xz-devel zlib-devel
    ```

    *   Build OpenSSL 1.0.2
        ```
        cd $SOURCE_ROOT
        git clone git://github.com/openssl/openssl.git
        cd openssl
        git checkout OpenSSL_1_0_2l
        ./config --prefix=/usr --openssldir=/usr/local/openssl shared
        make
        sudo make install
        ```

    *   Build Readline 6.3
        ```
        cd $SOURCE_ROOT
        wget https://ftp.gnu.org/gnu/readline/readline-6.3.tar.gz
        tar -xzf readline-6.3.tar.gz
        cd readline-6.3
        ./configure
        make
        sudo make install
        export LD_LIBRARY_PATH=/usr/local/lib/
        ```

    *   Build SQLite 3.10.2
        ```
        cd $SOURCE_ROOT
        wget https://www.sqlite.org/src/tarball/17efb420/SQLite-17efb420.tar.gz
        tar -xzf SQLite-17efb420.tar.gz
        cd SQLite-17efb420
        mkdir bld && cd bld
        ../configure
        make
        sudo make install
        export LD_LIBRARY_PATH=/usr/local/lib/
        ```

*   RHEL (7.5, 7.6, 7.7)
    ```bash
    sudo yum install -y bzip2-devel gcc gcc-c++ gdbm-devel libdb-devel libffi-devel libuuid-devel make ncurses-devel openssl-devel readline-devel sqlite-devel tar tk-devel wget xz xz-devel zlib-devel
    ```  

*   RHEL 8.0
    ```bash
    sudo yum update -y
	sudo yum install -y bzip2-devel gcc gcc-c++ gdbm-devel libdb libffi-devel libuuid make ncurses openssl readline sqlite tar tk wget xz xz zlib-devel glibc-langpack-en
    ```

*   SLES 12 SP4
    ```bash
    sudo zypper install -y gawk gcc gcc-c++ gdbm-devel libbz2-devel libdb-4_8-devel libffi48-devel libopenssl-devel libuuid-devel make ncurses-devel readline-devel sqlite3-devel tar tk-devel wget xz-devel zlib-devel
    ```

*   SLES (15, 15 SP1)
    ```bash
    sudo zypper install -y gawk gcc gcc-c++ gdbm-devel libbz2-devel libdb-4_8-devel libffi-devel libnsl-devel libopenssl-devel libuuid-devel make ncurses-devel readline-devel sqlite3-devel tar tk-devel wget xz-devel zlib-devel gzip
    ```

*   Ubuntu (16.04, 18.04, 19.04, 19.10)
    ```bash
    sudo apt-get update
    sudo apt-get install -y gcc g++ libbz2-dev libdb-dev libffi-dev libgdbm-dev liblzma-dev libncurses-dev libreadline-dev libsqlite3-dev libssl-dev make tar tk-dev uuid-dev wget xz-utils zlib1g-dev
    ```

#### 1.3) Download source code
```bash
cd $SOURCE_ROOT
wget https://www.python.org/ftp/python/3.8.0/Python-3.8.0.tgz
tar -xzf Python-3.8.0.tgz
```

#### 1.4) Configure the build
Skipping the prefix will result in installing Python in default location `/usr/local`.
```bash
cd $SOURCE_ROOT/Python-3.8.0
./configure --prefix=<build-location> --exec-prefix=<build-location>
```
For instance,
```bash
cd $SOURCE_ROOT/Python-3.8.0
./configure --prefix=/usr/local --exec-prefix=/usr/local
```

#### 1.5) Build the source and install the binaries
```bash
cd $SOURCE_ROOT/Python-3.8.0
make
sudo make install
```

#### 1.6) Verify Python3
```
python3 -V
```

## Step 2: Testing (Optional)
#### 2.1) Run the functional verification test suites
```bash
cd $SOURCE_ROOT/Python-3.8.0
make test
```
**Note:** User can ignore intermittent test-case failures as it does not affect the functionality.

#### 2.2) Make verbose test suite
```bash
cd $SOURCE_ROOT/Python-3.8.0
./python Lib/test/regrtest.py -v test_<suite_name>
```
For instance,
```bash
cd $SOURCE_ROOT/Python-3.8.0
./python Lib/test/regrtest.py -v test_posix
```

## References:
[Release notes for Python 3.8.0](https://docs.python.org/3.8/whatsnew/3.8.html)
