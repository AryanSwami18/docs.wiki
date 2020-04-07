# Building libunwind

The instructions provided below specify the steps to build libunwind v1.3.1 on Linux on IBM Z for following distributions:

* RHEL (7.5, 7.6, 7.7, 8.0, 8.1)
* SLES (12 SP4, 12 SP5, 15 SP1)
* Ubuntu (16.04, 18.04, 19.10)

General Notes:

* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Building and installing libunwind

### 1.1) Install dependencies

* RHEL (7.5, 7.6, 7.7)
```
sudo yum install automake gcc git make texinfo libtool gcc-c++
```
* RHEL (8.0, 8.1)
```
sudo yum install automake gcc git make libtool gcc-c++
```
* SLES (12 SP4, 12 SP5, 15 SP1)
```
sudo zypper install automake gcc git make texinfo libtool pkg-config gcc-c++
```
* Ubuntu (16.04, 18.04, 19.10)
```
sudo apt-get install automake gcc git make texinfo libtool libltdl-dev pkg-config
```
### 1.2) Download libunwind

```
cd /<source_root>/
git clone https://github.com/linux-on-ibm-z/libunwind 
cd libunwind
git checkout s390x-v1.3.1
```

### 1.3) Build and test libunwind

```
cd /<source_root>/
./autogen.sh
./configure
make check
```

Note: Some testcases may fail on the first attempt but rerunning `make check` addresses those issues.

### 1.4) Install libunwind

```
cd /<source_root>/
sudo make install
```

# References:

http://www.nongnu.org/libunwind/
