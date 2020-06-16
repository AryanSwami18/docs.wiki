# Building libunwind

The instructions provided below specify the steps to build libunwind v1.4.0 on Linux on IBM Z for following distributions:

* RHEL (7.6, 7.7, 7.8, 8.1, 8.2)
* SLES (12 SP4, 12 SP5, 15 SP1)
* Ubuntu (16.04, 18.04, 20.04)

General Notes:

* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Building and installing libunwind

### 1.1) Install dependencies

* RHEL (7.6, 7.7, 7.8)

```bash
sudo yum install automake gcc git make texinfo libtool gcc-c++
```

* RHEL (8.1, 8.2)

```bash
sudo yum install automake gcc git make libtool gcc-c++
```

* SLES (12 SP4, 12 SP5, 15 SP1)

```bash
sudo zypper install automake gcc git make texinfo libtool pkg-config gcc-c++
```

* Ubuntu (16.04, 18.04, 20.04)

```bash
sudo apt-get update
sudo apt-get install automake gcc g++ git make texinfo libtool libltdl-dev pkg-config
```

### 1.2) Download libunwind

```bash
cd /<source_root>/
git clone -b v1.4.0 https://github.com/libunwind/libunwind
cd libunwind
```

### 1.3) Build and test libunwind

```bash
cd /<source_root>/
./autogen.sh
./configure
make check
```

_**Note:** Some testcases may fail on the first attempt but rerunning `make check` addresses those issues._

_**Note:** The test case `test-ptrace` may fail depending on the linux kernel version, g++/gcc version, or the glibc version. It is a known issue tracked [here](https://github.com/libunwind/libunwind/issues/111)._

### 1.4) Install libunwind

```bash
cd /<source_root>/
sudo make install
```

## References

<http://www.nongnu.org/libunwind/>  
