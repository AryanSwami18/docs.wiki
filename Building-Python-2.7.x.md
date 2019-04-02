# Building Python 2.7.x

Below versions of Python are available in respective distributions at the time of this recipe creation:
*    RHEL 6.10 has `2.6.6`
*    RHEL 7.4 ,7.5 and 7.6 have `2.7.5`
*    SLES 12 SP4 has `2.7.13`
*    SLES 15 has `2.7.14`
*    Ubuntu 16.04 has `2.7.12`
*    Ubuntu 18.04 has `2.7.15`

The instructions provided below specify the steps to build Python version 2.7.16 on Linux on IBM Z for following distributions:
* RHEL (6.10, 7.4, 7.5, 7.6)
* SLES (12 SP4, 15)
* Ubuntu (16.04, 18.04)

_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

## Step 1: Building and installing Python 2.7.x

#### 1.1) Build using script

If you want to build Python using manual steps, go to STEP 1.2.

Use the following commands to build Python using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Python2). Please make sure you have wget installed.

```shell
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Python2/2.7.16/build_python2.sh

# Build Python
bash build_python2.sh  
```	
	
If the build completes successfully, go to STEP 1.7. In case of error, check `logs` for more details or go to STEP 1.2 to follow manual build steps.

#### 1.2) Install dependencies
```
export SOURCE_ROOT=/<source_root>/
```

*   RHEL 6.10
    ```bash
    sudo yum install -y gcc gcc-c++ make wget tar bzip2-devel zlib-devel xz xz-devel readline-devel sqlite-devel tk-devel ncurses-devel gdbm-devel openssl-devel db4-devel gdb bzip2
    ```

*   RHEL (7.4, 7.5, 7.6)
    ```bash
    sudo yum install -y gcc gcc-c++ make wget tar bzip2-devel zlib-devel xz xz-devel readline-devel sqlite-devel tk-devel ncurses-devel gdbm-devel openssl-devel libdb-devel gdb bzip2
    ```

*   SLES  12 SP4
    ```bash
    sudo zypper install -y gcc gcc-c++ make wget tar zlib-devel xz readline-devel sqlite3-devel tk-devel ncurses-devel gdbm-devel libopenssl-devel libdb-4_8-devel gdb gawk netcfg libbz2-devel glibc-locale
    ```

*   SLES 15
    ```bash
    sudo zypper install -y gcc gcc-c++ make wget tar zlib-devel xz readline-devel sqlite-devel tk-devel ncurses-devel gdbm-devel libopenssl-1_1-devel libdb-4_8-devel gdb gawk netcfg libbz2-devel glibc-locale libnsl-devel
    ```

*   Ubuntu (16.04, 18.04)
    ```bash
    sudo apt-get update
    sudo apt-get install -y gcc g++ make libncurses5-dev libreadline6-dev libssl-dev libgdbm-dev libc6-dev libsqlite3-dev libbz2-dev xz-utils wget tar curl bzip2 zlib1g-dev libdb1-compat libdb-dev tk-dev gdb
    ```

#### 1.3) Download source code

```bash
cd $SOURCE_ROOT
wget https://www.python.org/ftp/python/2.7.16/Python-2.7.16.tar.xz
tar -xvf Python-2.7.16.tar.xz
```

#### 1.4) Create symlinks for ncurses header files in /usr/include/ (Only for SLES)

```bash
sudo ln -sfv /usr/include/ncurses/* /usr/include/
```

#### 1.5) Configure the build

Skipping the prefix will result in installing Python in default `/usr/local` location.
```bash
cd $SOURCE_ROOT/Python-2.7.16
./configure --prefix=<build-location> --exec-prefix=<build-location>
```

For instance,
```bash
cd $SOURCE_ROOT/Python-2.7.16
./configure --prefix=/usr/local --exec-prefix=/usr/local
```

#### 1.6) Build and install Python

```bash
cd $SOURCE_ROOT/Python-2.7.16
make
sudo make install
```
_**Note:**_ You may ignore building any of these modules, `bsddb185`, `dl`, `imageop`and `sunaudiodev` as they unnecessary or deprecated.


#### 1.7) Verify Python

```
python -V (To check Python version)
```

## Step 2: Testing (Optional)
#### 2.1) Run the functional verification test suites

```bash
cd /<source_root>/Python-2.7.16
make test
```
_**Note:**_ There will be 'unexpected skip' of `test_gdb` on RHEL 6.10. This is because of an older version of gdb present in repo and it is not related to IBM Z.

#### 2.2) Make verbose test suite

```bash
cd /<source_root>/Python-2.7.16
./python Lib/test/regrtest.py -v test_<suite_name>
```

For instance,
```bash
cd /<source_root>/Python-2.7.16
./python Lib/test/regrtest.py -v test_posix
```

## References:
[Release notes for Python 2.7.16](https://www.python.org/downloads/release/python-2716/).
