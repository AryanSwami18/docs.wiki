# Building Python 2.7.9

Below versions of Python are available in respective distributions at the time of this recipe creation:
*    RHEL 6.9 has `2.6.6`
*    RHEL 7.1, 7.2, 7.3 and 7.4 have `2.7.5`
*    SLES 11 SP4 has `2.6.9`
*    SLES 12, 12 SP1 and 12 SP2 have `2.7.9`
*    Ubuntu 16.04 and 16.10 have `2.7.11`
*    Ubuntu 17.04 has `2.7.13`

The instructions provided below specify the steps to build Python version 2.7.9 on Linux on IBM Z for following distributions:
* RHEL (6.9, 7.1, 7.2, 7.3, 7.4)
* SLES 11 SP4
* Ubuntu (16.04, 16.10, 17.04)

_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

## Step 1: Building and installing Python 2.7.9
#### 1.1) Install dependencies

* RHEL 6.9
  ```bash
  sudo yum install -y gcc gcc-c++ make ncurses patch wget tar openssl-devel xz xz-devel
  ```

* RHEL (7.1, 7.2, 7.3, 7.4)
  ```bash
  sudo yum install -y gcc gcc-c++ make ncurses patch wget tar openssl-devel
  ```

* SLES 11 SP4
  ```bash
  sudo zypper install -y gcc gcc-c++ make ncurses patch zlib zlib-devel wget tar xz awk
  ```

* Ubuntu (16.04, 16.10, 17.04)
  ```bash
  sudo apt-get update
  sudo apt-get install -y gcc g++ make libncurses5-dev libreadline6-dev libssl-dev libgdbm-dev libc6-dev libsqlite3-dev libbz2-dev xz-utils patch wget tar curl bzip2 zlib1g-dev python-bsddb3
  ```

#### 1.2) Download source code
```bash
cd /<source_root>/
wget https://www.python.org/ftp/python/2.7.9/Python-2.7.9.tar.xz
tar -xvf Python-2.7.9.tar.xz
```

#### 1.3) Configure the build
Skipping the prefix will result in installing Python in default location `/usr/local`.
```bash
cd /<source_root>/Python-2.7.9
./configure --prefix=<build-location> --exec-prefix=<build-location>
```
For instance,
```bash
cd /<source_root>/Python-2.7.9
./configure --prefix=/usr/local --exec-prefix=/usr/local
```

#### 1.4) Build and Install
```bash
cd /<source_root>/Python-2.7.9
make
sudo make install
```

## Step 2: Testing (Optional)
#### 2.1) Run the functional verification test suites
```bash
cd /<source_root>/Python-2.7.9
make test
```

#### 2.2) Make verbose test suite
```bash
cd /<source_root>/Python-2.7.9
./python Lib/test/regrtest.py -v test_<suite_name>
```
For instance,
```bash
cd /<source_root>/Python-2.7.9
./python Lib/test/regrtest.py -v test_posix
```
#### Notes on Verification Test Failures (not specific to Linux on IBM Z)
1. `test_ssl` will fail, the failure is seen on x86 too. 
2. `test_gdb` will crash on SLES 12.0. The crash is due to error in the test source code on line 23 and 24 in file `Python-2.7.9/Lib/test/test_gdb.py`. In particular, with the way the major and minor versions of gdb are extracted.
3. `test_gdb` will fail on RHEL 7.0. The bug has been reported to the community and can be tracked here: [Bug 23137](http://bugs.python.org/issue23137).

## References:
[Release notes for Python 2.7.9](https://www.python.org/downloads/release/python-279/).
