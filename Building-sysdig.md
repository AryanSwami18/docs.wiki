# Building Sysdig

Below versions of Sysdig are available in respective distributions at the time of creation of these build instructions:
* Ubuntu 16.04 has `0.8.0`
* Ubuntu 18.04 has `0.19.1`

The instructions provided below specify the steps to build Sysdig version 0.26.1 on Linux on IBM Z for following distributions:
*    RHEL (7.5, 7.6)
*    SLES (12 SP4)
*    Ubuntu (16.04, 18.04)

_**General Notes:**_
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

### 1) Install dependencies

  * RHEL (7.5, 7.6)
    ```sh
    sudo yum install wget tar gcc cmake gcc-c++ make lua-devel.s390x kernel-devel patch elfutils-libelf-devel.s390x elfutils-libelf-devel-static.s390x glibc-static libstdc++-static
    ```

  * SLES (12 SP4)
    ```sh
    sudo zypper install wget tar gcc cmake make gcc-c++ lua51 lua51-devel kernel-default-devel patch libelf-devel glibc-devel-static
    ```

  * Ubuntu (16.04, 18.04)
    ```sh
    sudo apt-get update
    sudo apt-get install wget tar gcc cmake g++ lua5.1 lua5.1-dev linux-headers patch libelf-dev
    ```

_**Note:**_
* _Make sure that the `kernel-devel` or `linux-headers` packages and the kernel available on your system (which is used to build sysdig) are of same version. User can use below command to install `kernel-devel` or `linux-headers` with same version as of kernel available on system._
  * RHEL (7.5, 7.6)
    ```sh
	   sudo yum -y install kernel-devel-$(uname -r)
	```
  * Ubuntu (16.04, 18.04)
    ```sh
	   sudo apt-get -y install linux-headers-$(uname -r)
	```


### 2) Download source code
```sh
export SOURCE_ROOT=/<source_root>
cd $SOURCE_ROOT
wget https://github.com/draios/sysdig/archive/0.26.1.tar.gz
tar -xvzf 0.26.1.tar.gz
cd sysdig-0.26.1
mkdir build
```

### 3) Create `$SOURCE_ROOT/protobuf-3.5.0.patch` with the following content
```
--- src/google/protobuf/stubs/atomicops_internals_generic_gcc.h     2019-06-06 18:20:59.506309314 +0000
+++ src/google/protobuf/stubs/atomicops_internals_generic_gcc.h     2019-06-05 19:19:01.626309314 +0000
@@ -146,6 +146,14 @@
   return __atomic_load_n(ptr, __ATOMIC_RELAXED);
 }

+inline Atomic64 Release_CompareAndSwap(volatile Atomic64* ptr,
+                                       Atomic64 old_value,
+                                       Atomic64 new_value) {
+  __atomic_compare_exchange_n(ptr, &old_value, new_value, false,
+                              __ATOMIC_RELEASE, __ATOMIC_ACQUIRE);
+  return old_value;
+}
+
 #endif // defined(__LP64__)

 }  // namespace internal
```

### 4) Modify `CMakeLists.txt` and add `PATCH_COMMAND` for `protobuf`
```diff
--- CMakeLists.txt.orig 2019-05-24 18:51:55.000000000 -0500
+++ CMakeLists.txt      2019-06-07 12:13:01.065852735 -0500
@@ -465,6 +465,7 @@
                URL "http://download.sysdig.com/dependencies/protobuf-cpp-3.5.0.tar.gz"
                URL_MD5 "e4ba8284a407712168593e79e6555eb2"
                # TODO what if using system zlib?
+               PATCH_COMMAND cp $ENV{SOURCE_ROOT}/protobuf-3.5.0.patch . && patch -p0 -i protobuf-3.5.0.patch
                CONFIGURE_COMMAND /usr/bin/env CPPFLAGS=-I${ZLIB_INCLUDE} LDFLAGS=-L${ZLIB_SRC} ./configure --with-zlib --prefix=${PROTOBUF_SRC}/target
                BUILD_COMMAND ${CMD_MAKE}
                BUILD_IN_SOURCE 1
@@ -515,7 +516,7 @@
                BUILD_BYPRODUCTS ${GRPC_LIB} ${GRPCPP_LIB}
                # TODO s390x support
                # TODO what if using system zlib
-               PATCH_COMMAND rm -rf third_party/zlib && ln -s ${ZLIB_SRC} third_party/zlib && wget https://download.sysdig.com/dependencies/grpc-1.1.4-Makefile.patch && patch < grpc-1.1.4-Makefile.patch
+               PATCH_COMMAND rm -rf third_party/zlib && ln -s ${ZLIB_SRC} third_party/zlib && wget https://download.sysdig.com/dependencies/grpc-1.8.1-Makefile.patch && patch < grpc-1.8.1-Makefile.patch
                INSTALL_COMMAND "")
        endif()
 endif()
```

### 5) Modify `userspace/libscap/scap_fds.c`
```diff
--- userspace/libscap/scap_fds.c.orig   2019-05-24 18:51:55.000000000 -0500
+++ userspace/libscap/scap_fds.c        2019-06-07 12:13:23.395852735 -0500
@@ -25,6 +25,7 @@
 #include "scap_savefile.h"
 #include <sys/stat.h>
 #include <sys/types.h>
+#include <sys/sysmacros.h>
 #include <fcntl.h>
 #include "uthash.h"
 #ifdef _WIN32
```

### 6) Configure Sysdig
```sh
cd $SOURCE_ROOT/sysdig-0.26.1/build
cmake -DUSE_BUNDLED_LUAJIT=OFF ..
```

_**Note:**_
* _`kernel_directory` is the one available in `/lib/modules/`. In case no `kernel_directory` is present in `/lib/modules` then create directory in `/lib/modules/` using `mkdir <dirname>`, dirname name should match with one which is present in `/usr/src` (SLES/Ubuntu) or `/usr/src/kernels` (RHEL). Once kernel directory is created in `/lib/modules/` perform the below softlink:_

  * RHEL (7.5, 7.6)
    ```sh
    sudo ln -s /usr/src/kernels/<kernel_directory> /lib/modules/<kernel_directory>/build
    ```

  * SLES (12 SP4) and Ubuntu (16.04, 18.04)
    ```sh
    sudo ln -s /usr/src/<kernel_directory> /lib/modules/<kernel_directory>/build
    ```

### 7) Build and Install Sysdig
```sh
cd $SOURCE_ROOT/sysdig-0.26.1/build/
make
sudo make install
```

### 8) Insert Sysdig driver module
```sh
cd $SOURCE_ROOT/sysdig-0.26.1/build/driver/
sudo insmod sysdig-probe.ko
```

_**Note:**_
* _Refer [here](https://github.com/draios/sysdig/wiki/How-to-Install-Sysdig-for-Linux#user-content-use-sysdig-as-non-root), for more information on running Sysdig as a non-root user._

## Reference:
http://www.sysdig.org/
