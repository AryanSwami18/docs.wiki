## Building Swift

Swift 3.1.1 has been built and tested on Linux on IBM Z.  The following instructions can be used for RHEL 7.1, 7.2, 7.3, SLES 12, SLES 12 SP1, 12 SP2 and Ubuntu 16.04.

##### General Notes:

*1. When following the steps below please use a standard permission user unless otherwise specified.*

*2. Building Swift requires a lot of disk space.  Before attempting the build, ensure that you have at least 60GB of free space in `/<source_root>/` and sufficient space in the root partition for the prerequisites.*

## Preparing to build

### Step 1: Install prerequisites

* Ubuntu 16.04
    ```
    sudo apt-get install autoconf libtool git cmake ninja-build python \
        python-dev python3-dev uuid-dev libicu-dev \
        icu-devtools libbsd-dev libedit-dev libxml2-dev \
        libsqlite3-dev swig libpython-dev libncurses5-dev \
        pkg-config libcurl4-openssl-dev tzdata
    ```
* SLES 12, 12 SP1, 12 SP2
    ```
    sudo zypper install binutils-devel gcc-c++ git \
      libarchive-devel libbz2-devel libcurl-devel \
      libedit-devel libexpat-devel libicu-devel \
      libuuid-devel libxml2-devel ncurses-devel \
      pkg-config python-devel sqlite3-devel swig xz-devel \
      wget tar make which python-xml autoconf libtool

    cd /usr/lib64
    sudo ln -s libncurses.so libcurses.so

    cd /usr/include
    sudo ln -s /usr/include/ncurses/panel.h

    cd $HOME
    ```
    Install GCC 5:

    ```
    sudo zypper addrepo http://download.opensuse.org/repositories/devel:gcc/SLE-12/devel:gcc.repo
    sudo zypper refresh devel_gcc

    sudo zypper install gcc5-c++ gcc5-32bit libatomic1-gcc5 \
        libatomic1-gcc5-32bit libgcc_s1-gcc5 libgcc_s1-gcc5-debuginfo \
        libgcc_s1-gcc5-32bit libgomp1-gcc5 libgomp1-gcc5-32bit libitm1-gcc5 \
        libitm1-gcc5-32bit libstdc++6-devel-gcc5 libstdc++6-devel-gcc5-32bit \
        libstdc++6-gcc5 libstdc++6-gcc5-32bit libstdc++6-gcc5-debuginfo

    (if there are conflicting packages, uninstall the older version (non-gcc5) when prompted)
    ```

    Configure symbolic links:
    ```
    sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-4.8 100 --slave /usr/bin/g++ g++ /usr/bin/g++-4.8
    sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-5 50 --slave /usr/bin/g++ g++ /usr/bin/g++-5
    sudo update-alternatives --config gcc

    (choose gcc-5 when prompted)
    ```

    Install additional prerequisites by adding the following repos:
    ```
    For SLES 12, 12 SP1:
    sudo zypper addrepo http://download.opensuse.org/repositories/devel:/tools:/building/SLE_12_SP1/devel:tools:building.repo
    sudo zypper addrepo http://download.opensuse.org/repositories/devel:/libraries:/c_c++/SLE_12_SP2/devel:libraries:c_c++.repo

    For SLES 12 SP2:
    sudo zypper addrepo http://download.opensuse.org/repositories/devel:/tools:/building/SLE_12_SP2/devel:tools:building.repo
    sudo zypper addrepo http://download.opensuse.org/repositories/devel:/libraries:/c_c++/SLE_12_SP2/devel:libraries:c_c++.repo
    ```

    Install the prerequisites:
    ```
    sudo zypper refresh
    sudo zypper install cmake ninja libbsd-devel libbsd0
    ```

* RHEL 7.1, 7.2, 7.3

    Ensure the RHEL 7 [Optional and Supplementary repositories](Adding-RHEL-Optional-and-Supplementary-Repositories) are enabled before installing the prerequisites.

    ```
    sudo yum install binutils-devel gcc-c++ git \
           libcurl-devel bzip2-devel sqlite-devel \
           libicu-devel libuuid-devel libxml2-devel ncurses-devel \
           python-devel swig xz-devel wget tar make \
           rpm-build rpmdevtools libedit-devel glibc-devel \
           autoconf libtool automake which openssl-devel \
           cpio curl-devel expat-devel gcc gettext-devel \
           perl-ExtUtils-MakeMaker zlib-devel

    cd $HOME
    wget https://github.com/git/git/archive/v2.13.0.tar.gz
    tar xzf v2.13.0.tar.gz
    cd git-2.13.0
    make configure
    ./configure --prefix=/opt/git
    make
    sudo make install
    export PATH=/opt/git/bin:$PATH
    cd ..

    sudo yum remove perl-devel gdbm-devel libdb-devel systemtap-sdt-devel expat-devel

    wget https://cmake.org/files/v3.5/cmake-3.5.2.tar.gz
    tar xzf cmake-3.5.2.tar.gz
    cd cmake-3.5.2
    ./configure --prefix=/opt/cmake
    make
    sudo make install
    export PATH=/opt/cmake/bin:$PATH
    cd ..
    ```
    Upgrade `curl` to version 7.37.  This is required to build `swift-foundation` and `swiftpm`:
    ```
    git clone https://github.com/curl/curl.git
    cd curl
    git checkout curl-7_37_0
    ./buildconf
    ./configure --prefix=/opt/curl
    make
    sudo make install
    cd ..

    export PATH=/opt/curl/bin:$PATH
    export LD_LIBRARY_PATH=/opt/curl/lib:$LD_LIBRARY_PATH
    export CPATH=/opt/curl/include:$CPATH

    wget http://repos.opensuse.org/repositories/server:/mail/CentOS_6/src/libbsd-0.7.0-2.1.src.rpm
    rpmbuild --rebuild libbsd-0.7.0-2.1.src.rpm
    cd $HOME/rpmbuild/RPMS/s390x/
    sudo rpm -i libbsd0-0.7.0-2.1.s390x.rpm \
                libbsd-devel-0.7.0-2.1.s390x.rpm
    cd $HOME
    ```
    Due to a bug in `glibc-headers` (https://bugzilla.redhat.com/show_bug.cgi?id=1009623), edit `/usr/include/unistd.h` as follows:

    ```
    sudo sed -i -e 's/\*__block/\*__libc_block/g' /usr/include/unistd.h
    ```

    **_Note:_** The link to wget is tested at the time when this recipe is verified.  If the above link does not work, try to search for a similar source rpm.

### Step 2: Install Blocks runtime library:
   ```
   git clone https://github.com/mackyle/blocksruntime
   cd blocksruntime
   ./buildlib
   sudo env prefix=/usr ./installlib
   cd ..
   ```

### Step 3: Install Gold Linker
You will also need the gold linker (part of the binutils package), which was ported to z in late 2015.  See [[Building Gold Linker]] for details on building binutils from source and installing it. Then, add the binutils installation directory to the PATH variable:
```
export PATH=/opt/binutils-2.27/bin:$PATH
cd ..
```
## Building LLVM/clang

LLVM 3.9 or above is needed for building Swift and its components.

1. Clone the LLVM and clang code

    Use the steps here to obtain the version tested, available in linux-on-ibm-z GitHub.

        mkdir llvm && cd llvm
        git clone https://github.com/linux-on-ibm-z/llvm.git
        cd llvm
        git checkout llvm-for-swift-3.1
        cd tools
        git clone https://github.com/linux-on-ibm-z/clang.git
        cd clang
        git checkout clang-for-swift-3.1
        cd ../../projects
        git clone https://github.com/linux-on-ibm-z/compiler-rt.git
        cd compiler-rt
        git checkout compiler-rt-for-swift-3.1
        cd ../..

2. Configure and build LLVM

    In-tree build is not supported by LLVM.  See steps below to configure and build LLVM outside of the source tree.

    The build is highly parallelizable, no more than 4 job slots should be used with parallel make (`-j`) when building LLVM.  This will prevent the machine from quickly running out of memory.

  * For Ubuntu 16.04
  (Library discovery on Ubuntu 16.04 seems to be very broken, hence the extra -D options, in order to allow LLDB to build):
    ```
    cd ..
    mkdir build

    cd build
    cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/opt/llvm \
          -DPYTHON_INCLUDE_DIR=/usr/include/python2.7 \
          -DPYTHON_LIBRARY=/usr/lib/python2.7/config-s390x-linux-gnu/libpython2.7.so \
          -DCURSES_INCLUDE_PATH=/usr/include \
          -DCURSES_LIBRARY=/usr/lib/s390x-linux-gnu/libncurses.so \
          -DCURSES_PANEL_LIBRARY=/usr/lib/s390x-linux-gnu/libpanel.so \
          ../llvm

    make -j4
    make check   # optional
    make install # or "sudo make install"
    cd ../..
    ```

  * For SLES 12, 12 SP1, 12 SP2 & RHEL 7.1, 7.2, 7.3
    ```
    cd ..
    mkdir build

    cd build
    cmake -DCMAKE_BUILD_TYPE=Release \
            -DCMAKE_INSTALL_PREFIX=/opt/llvm \
            ../llvm

    make -j4
    make check   # optional
    make install # or "sudo make install"
    cd ../..
    ```

3. Add the new LLVM installation to the PATH variable

        export PATH=/opt/llvm/bin:$PATH


## Building Swift

1. Clone from our team's repository (which may have additional fixes pending upstream) and update the other swift components:

        mkdir swift31 && cd swift31
        git clone https://github.com/linux-on-ibm-z/swift.git
        cd swift
        git checkout swift-3.1.1-RELEASE-s390x
        ./utils/update-checkout --clone --scheme swift-3.1.1-RELEASE-s390x --config $PWD/utils/update-checkout-config-s390x.json
        rm -f ./utils/swift_build_support/__init__.pyc
        cd ../swift-corelibs-libdispatch
        git submodule init
        git submodule update --recursive
        cd ../swift

2. Build the code (`$MYDESTDIR` can be any blank directory where the installable package is assembled, for example `$HOME/swift/install`):

        ./utils/build-script -j 2 -r \
        --lldb --foundation --xctest --llbuild --swiftpm --libdispatch -- \
        --verbose-build=1 \
        --install-swift --install-foundation --install-xctest --install-llbuild --install-swiftpm --install-libdispatch --install-lldb \
        --swift-install-components='autolink-driver;compiler;clang-builtin-headers;stdlib;sdk-overlay;license' \
        --build-swift-static-stdlib=1 \
        --install-prefix=/usr \
        --install-destdir=$MYDESTDIR

**_Notes:_**

1. The -j option must be set to a small number of parallel build threads (e.g. 2), otherwise the linkers will exhaust all system memory during the build.

2. --install-prefix must either be omitted or set to its default value of "/usr".

3. When the build completes, the Swift binaries will be laid out under $MYDESTDIR, with the complete prefix (i.e. usr). The contents of the installation destination can be moved to another location (e.g. /opt/swift), or tarred up and unpacked on another machine.

4. Additional useful build options

    - Add the -c (--clean) option before the "--" delimiter to start the build from scratch; i.e. do not attempt an incremental build.

    - Replace the -r option with -d to get a debug build.

    - Replace the -r option with -R to get a release build (no debugging symbols and no assert).

**_Additional Notes for SLES 12, 12 SP1, 12 SP2 & RHEL 7.1, 7.2, 7.3:_**

Currently, the build will stop during the installation phase due to a known issue in LLDB's CMake files.

This is a LLDB bug (https://llvm.org/bugs/show_bug.cgi?id=23785), preventing the installation of REPL/LLDB on SLES and RHEL:

        CMake Error at scripts/cmake_install.cmake:36 (file):
          file INSTALL cannot find
          "/localbox/bryanpkc/swift/build/Ninja-RelWithDebInfoAssert/lldb-linux-s390x/lib/python2.7".
        Call Stack (most recent call first):
          cmake_install.cmake:42 (include)

According to SR-39 (https://bugs.swift.org/browse/SR-39), this can be worked around by adjusting the generated Ninja scripts to use lib64/python2.7 instead of lib/python2.7. Two files need to be changed:

1. Replace all occurrences of `/lib` with `/lib64` in `build/Ninja-RelWithDebInfoAssert/lldb-linux-s390x/scripts/cmake_install.cmake`

        vim [Swift_source_root]/build/Ninja-RelWithDebInfoAssert/lldb-linux-s390x/scripts/cmake_install.cmake

        (in vim)
        :%s#/lib#/lib64#g

2. Replace all occurrences of `lib/python2.7` with `lib64/python2.7` in `build/Ninja-RelWithDebInfoAssert/lldb-linux-s390x/scripts/Python/modules/readline/cmake_install.cmake`

        vim [Swift_source_root]/build/Ninja-RelWithDebInfoAssert/lldb-linux-s390x/scripts/Python/modules/readline/cmake_install.cmake

        (in vim)
        :%s#/lib/python2.7#/lib64/python2.7#g

After editing the cmake_install.cmake files as described, the (incremental, i.e. no -c) build-script command can be re-issued and it will pick from where it left off and finish the installation. The corrected files will continue to work for future incremental builds unless the build is reconfigured with CMake.



## Using Swift

To run the Swift compiler:

    $ export PATH=$MYDESTDIR/usr/bin:/opt/llvm/bin:/opt/binutils-2.27/bin:$PATH

    $ echo 'print("Hello World")' > hello.swift

    $ swiftc -v hello.swift

    $ ./hello
    Hello World

If the LLVM and Clang binaries are not found on $PATH, `swiftc` will fail in the link step with this cryptic message:

    <unknown>:0: error: link command failed with exit code 127 (use -v to see invocation)

To run the symbol demangler:

    $ swift-demangle _TSS
    _TSS ---> Swift.String

#### Useful Swift Options

1. To make the Swift frontend generate Swift IL for a .swift program, add the option -emit-sil.

2. To make the Swift frontend generate LLVM IR for a .swift program, add the option -emit-ir. The LLVM IR output can be fed to llc to debug optimization and code generation.

The output of -emit-sil and -emit-ir can be filtered through swift-demangle to get human-readable function names. But the filtered LLVM IR may be unusable by llc.


## Running Test (Optional)

To run unit tests

    ./utils/build-script -j 2 -r -t

And for the complete validation test suite

    ./utils/build-script -j 2 -r -T

It is possible to add the -t or -T option to the build Swift command to build and test at the same run.

To run tests in Foundation and Swift Package Manager

    ./utils/build-script -j 2 -r -t \
    --lldb --xctest --foundation --llbuild --swiftpm --libdispatch -- \
    --verbose-build=1 \
    --swift-install-components='autolink-driver;compiler;clang-builtin-headers;stdlib;sdk-overlay;license' \
    --build-swift-static-stdlib=1 \
    --install-prefix=/usr \
    --skip-test-cmark --skip-test-swift --skip-test-lldb --skip-test-llbuild --skip-test-xctest --skip-test-libdispatch


There are a small number of test failures which are currently being investigated.  The unit test success rate is at 99.7% and validation test success rate is at 99.9%.  The success rates in Foundation and Swift Package Manager are 99.4% and 99.8% respectively.


## Swift LinuxONE Sandbox

IBM Swift Sandbox (https://swift.sandbox.bluemix.net/) also supports running Swift code in LinuxONE.  Version 3.1.1 is created using the steps outlined in this recipe.

To run Swift code in Swift LinuxONE Sandbox


* Click on "Settings" in the bottom right corner, select `LinuxONE (s390x)` as the architecture

* Select a version to use, such as `Ver. 3.1.1 (Release)`

* Put or load Swift code in the left pane

* Click the Play icon in the bottom to see the code at work
