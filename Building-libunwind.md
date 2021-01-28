# Building libunwind

The instructions provided below specify the steps to build libunwind v1.5.0 on Linux on IBM Z for following distributions:

* RHEL (7.8, 7.9, 8.1, 8.2, 8.3)
* SLES (12 SP5, 15 SP2)
* Ubuntu (18.04, 20.04, 20.10)

General Notes:

* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Building and installing libunwind

### 1.1) Install dependencies

* RHEL (7.8, 7.9)

```bash
sudo yum install automake gcc git make texinfo libtool gcc-c++
```

* RHEL (8.1, 8.2, 8.3)

```bash
sudo yum install automake gcc git make libtool gcc-c++
```

* SLES (12 SP5, 15 SP2)

```bash
sudo zypper install automake gcc git make texinfo libtool pkg-config gcc-c++
```

* Ubuntu (18.04, 20.04, 20.10)

```bash
sudo apt-get update
sudo apt-get install automake gcc g++ git make texinfo libtool libltdl-dev pkg-config
```

### 1.2) Download libunwind

```bash
cd /<source_root>/
git clone -b v1.5.0 https://github.com/libunwind/libunwind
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

_**Note:** The test case test-ptrace passes RHEL 7.x and SLES 12.x, however it may fail on other distros depending on the linux kernel version, g++/gcc version or the glibc version. It is a known issue tracked [here](https://github.com/libunwind/libunwind/issues/111)._

### 1.4) Install libunwind

```bash
cd /<source_root>/
sudo make install
```

## References

<http://www.nongnu.org/libunwind/>  
