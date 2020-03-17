# Building Sysdig

Below versions of Sysdig are available in respective distributions at the time of creation of these build instructions:
* Ubuntu 16.04 has `0.8.0`
* Ubuntu 18.04 has `0.19.1`
* Ubuntu 19.10 has `0.24.1`

The instructions provided below specify the steps to build Sysdig version 0.26.4 on Linux on IBM Z for following distributions:
*    RHEL (7.5, 7.6, 7.7)
*    SLES (12 SP4, 15 SP1)
*    Ubuntu (16.04, 18.04, 19.10)

_**General Notes:**_
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## 1) Install dependencies

  * RHEL (7.5, 7.6, 7.7)
    ```sh
    sudo yum install -y wget tar git gcc cmake gcc-c++ make lua-devel.s390x kernel-devel-$(uname -r) patch elfutils-libelf-devel.s390x elfutils-libelf-devel-static.s390x glibc-static libstdc++-static
    ```

  * SLES (12 SP4, 15 SP1)
    ```sh
    sudo zypper install -y which gawk wget tar git-core gcc cmake make gcc-c++ lua51 lua51-devel kernel-default-devel patch libelf-devel glibc-devel-static
    ```

  * Ubuntu (16.04, 18.04, 19.10)
    ```sh
	sudo apt-get update
	sudo apt-get install -y wget tar gcc git cmake g++ lua5.1 lua5.1-dev linux-headers-$(uname -r) patch libelf-dev
    ```

## 2) Download source code
```sh
    export SOURCE_ROOT=/<source_root>
    cd $SOURCE_ROOT
    git clone https://github.com/draios/sysdig.git
    cd sysdig
    git checkout 0.26.4
    mkdir build
```

## 3) Download `protobuf-3.5.0.patch`
```
cd $SOURCE_ROOT
wget https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Sysdig/0.26.4/patch/protobuf-3.5.0.patch
```

## 4) Download the `grpc.patch`
```
cd $SOURCE_ROOT
wget https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Sysdig/0.26.4/patch/grpc.patch
```

## 5) Modify `CMakeLists.txt` and add `PATCH_COMMAND` for `protobuf` and `grpc`. Download the `CMakeLists.txt` patch and apply.

```
cd $SOURCE_ROOT
wget https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Sysdig/0.26.4/patch/cmake.patch
cd sysdig
git apply "$SOURCE_ROOT"/cmake.patch
rm -fv $SOURCE_ROOT/*.patch
```

## 6) Configure Sysdig
```sh
cd $SOURCE_ROOT/sysdig/build
cmake -DUSE_BUNDLED_LUAJIT=OFF ..
```

_**Note:**_
* _`kernel_directory` is the one available in `/lib/modules/`. In case no `kernel_directory` is present in `/lib/modules` then create directory in `/lib/modules/` using `mkdir <dirname>`, dirname name should match with one which is present in `/usr/src` (SLES/Ubuntu) or `/usr/src/kernels` (RHEL). Once kernel directory is created in `/lib/modules/` perform the below softlink:_

  * RHEL (7.5, 7.6, 7.7)
    ```sh
    sudo ln -s /usr/src/kernels/<kernel_directory> /lib/modules/<kernel_directory>/build
    ```

  * SLES (12 SP4, 15 SP1) and Ubuntu (16.04, 18.04, 19.10)
    ```sh
    sudo ln -s /usr/src/<kernel_directory> /lib/modules/<kernel_directory>/build
    ```

## 7) Build and Install Sysdig
```sh
    cd $SOURCE_ROOT/sysdig/build/
    make
    sudo make install
```

## 8) Insert Sysdig driver module
```sh
    cd $SOURCE_ROOT/sysdig/build/driver/
    sudo insmod sysdig-probe.ko
```
_**Note:**_ if `sudo insmod sysdig-probe.ko` says command not found, though insmod is installed, then have this command modified as `sudo env PATH=/sbin:$PATH sysdig-probe.ko`

_**Note:**_
* _Refer to [this](https://github.com/draios/sysdig/wiki/How-to-Install-Sysdig-for-Linux#user-content-use-sysdig-as-non-root) for more information on running Sysdig as a non-root user._

## Reference:
http://www.sysdig.com/
https://github.com/draios/sysdig
