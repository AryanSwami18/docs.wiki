# Building Python 2.7.x

Below versions of Python are available in respective distributions at the time of this recipe creation:
*    RHEL 6.9 has `2.6.6`
*    RHEL 7.1, 7.2, 7.3 and 7.4 have `2.7.5`
*    SLES 11 SP4 has `2.6.9`
*    SLES 12, 12 SP1 and 12 SP2 have `2.7.9`
*    SLES 12 SP3 has `2.7.13`
*    Ubuntu 16.04 has `2.7.11`
*    Ubuntu 17.04 has `2.7.13`

The instructions provided below specify the steps to build Python version 2.7.14 on Linux on IBM Z for following distributions:
* RHEL (6.9, 7.1, 7.2, 7.3, 7.4)
* SLES (11 SP4, 12, 12 SP1, 12 SP2, 12 SP3)
* Ubuntu (16.04, 17.04)

_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

## Step 1: Building and installing Python 2.7.x
#### 1.1) Install dependencies

* RHEL (6.9)
  ```bash
  sudo yum install -y gcc gcc-c++ make ncurses patch wget tar bzip2-devel zlib-devel xz xz-devel readline-devel sqlite-devel tk-devel ncurses-devel gdbm-devel openssl-devel db4-devel gdb
  ```

* RHEL (7.1, 7.2, 7.3, 7.4)
  ```bash
  sudo yum install -y gcc gcc-c++ make ncurses patch wget tar bzip2-devel zlib-devel xz xz-devel readline-devel sqlite-devel tk-devel ncurses-devel gdbm-devel openssl-devel libdb-devel gdb
  ```

* SLES 11 SP4
  ```bash
  sudo zypper install -y gcc gcc-c++ make ncurses patch wget tar bzip2 zlib-devel xz readline-devel sqlite-devel tk-devel ncurses-devel gdbm-devel openssl-devel libdb-4_5-devel gdb awk glibc-debuginfo netcfg libbz2-devel wget-openssl1 curl-openssl1
  ```

* SLES (12, 12 SP1, 12 SP2, 12 SP3)
  ```bash
  sudo zypper install -y gcc gcc-c++ make ncurses patch wget tar bzip2 zlib-devel xz readline-devel sqlite-devel tk-devel ncurses-devel gdbm-devel openssl-devel libdb-4_8-devel gdb awk netcfg libbz2-devel glibc-locale
  ```

* Ubuntu (16.04, 17.04)
  ```bash
  sudo apt-get update
  sudo apt-get install -y gcc g++ make libncurses5-dev libreadline6-dev libssl-dev libgdbm-dev libc6-dev libsqlite3-dev libbz2-dev xz-utils patch wget tar curl patch bzip2 zlib1g-dev libdb1-compat libdb-dev tk8.5-dev gdb
  ```

#### 1.2) Download source code
```bash
cd /<source_root>/
wget https://www.python.org/ftp/python/2.7.14/Python-2.7.14.tar.xz
tar -xvf Python-2.7.14.tar.xz
```

#### 1.3) Apply patch to fix test_regrtest on s390x
```bash
cd /<source_root>/Python-2.7.14
wget https://github.com/python/cpython/pull/3912/commits/ab35adc682ec51800aa19a77de9947c6aaa50f41.diff
cat ab35adc682ec51800aa19a77de9947c6aaa50f41.diff | patch -p1
```

#### 1.4) Create symlinks for ncurses header files in /usr/include/ (Only for SLES distros)
```bash
sudo ln -sfv /usr/include/ncurses/* /usr/include/
```

#### 1.5) Configure the build
Skipping the prefix will result in installing Python in default location `/usr/local`.
```bash
cd /<source_root>/Python-2.7.14
./configure --prefix=<build-location> --exec-prefix=<build-location>
```
For instance,
```bash
cd /<source_root>/Python-2.7.14
./configure --prefix=/usr/local --exec-prefix=/usr/local
```

#### 1.6) Build the source
```bash
cd /<source_root>/Python-2.7.14
make
```

#### 1.7) Install the binaries
```bash
cd /<source_root>/Python-2.7.14
sudo make install
```

## Step 2: Testing (Optional)
#### 2.1) Run the functional verification test suites
```bash
cd /<source_root>/Python-2.7.14
make test
```

_**Note:**_ `test_bz2` may fail intermittently on running test suite, but passes on running individually.

_**Note:**_ There will be 'unexpected skip' of `test_gdb` on RHEL 6.9. This is because of older version of gdb present in repo and is not related to IBM Z.

#### 2.2) Make verbose test suite
```bash
cd /<source_root>/Python-2.7.14
./python Lib/test/regrtest.py -v test_<suite_name>
```
For instance,
```bash
cd /<source_root>/Python-2.7.14
./python Lib/test/regrtest.py -v test_posix
```

## References:
[Release notes for Python 2.7.14](https://www.python.org/downloads/release/python-2714/).
