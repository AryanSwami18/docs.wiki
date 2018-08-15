## Building Swift

Swift 4.1.2 has been built and tested on Linux on IBM Z on Ubuntu 16.04 distribution.  The official Swift supports [Ubuntu 16.04](https://swift.org/download/#using-downloads).

##### General Notes:

*1. When following the steps below please use a standard permission user unless otherwise specified.*

*2. Building Swift requires a lot of disk space.  Before attempting the build, ensure that you have at least 60GB of free space in `/<source_root>/` and sufficient space in the root partition for the prerequisites.*

## Preparing to build

### Step 1: Install prerequisites 

```
    sudo apt-get install autoconf libtool git cmake ninja-build python \
        python-dev python3-dev uuid-dev libicu-dev \
        icu-devtools libbsd-dev libedit-dev libxml2-dev \
        libsqlite3-dev swig libpython-dev libncurses5-dev \
        pkg-config libcurl4-openssl-dev systemtap-sdt-dev tzdata
```
### Step 2: Install Blocks runtime library:

```
   git clone https://github.com/mackyle/blocksruntime
   cd blocksruntime
   ./buildlib
   sudo env prefix=/usr ./installlib
   cd ..
```

### Step 3: Install Gold Linker
You will also need the gold linker (part of the binutils package), which was ported to z in late 2015.  See [Building Gold Linker](https://github.com/linux-on-ibm-z/docs/wiki/Building-Gold-Linker) for details on building binutils from source and installing it. Then, add the binutils installation directory to the PATH variable:

```
export PATH=/opt/binutils-2.27/bin:$PATH
cd ..
```
## Building LLVM/clang

LLVM 4.0 or above is needed for building Swift and its components.

1. Clone the LLVM and clang code

    Use the steps here to obtain the version tested, available in linux-on-ibm-z GitHub.
```
        mkdir llvm && cd llvm
        git clone https://git.llvm.org/git/llvm.git/
        cd llvm
        git checkout release_40
        cd tools
        git clone https://git.llvm.org/git/clang.git/
        cd clang
        git checkout release_40
        cd ../../projects
        git clone https://git.llvm.org/git/compiler-rt.git/
        cd compiler-rt
        git checkout release_40
        cd ../..
```
2. Configure and build LLVM

    In-tree build is not supported by LLVM.  See steps below to configure and build LLVM outside of the source tree.

    The build is highly parallelizable, no more than 4 job slots should be used with parallel make (`-j`) when building LLVM.  This will prevent the machine from quickly running out of memory.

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

3. Add the new LLVM installation to the PATH variable

        export PATH=/opt/llvm/bin:$PATH

## Building libedit

1. Download libedit
```
    wget http://thrysoee.dk/editline/libedit-20170329-3.1.tar.gz
    tar zxf libedit-20170329-3.1.tar.gz
```
2.  Build, install and setup libedit
```
    cd libedit-20170329-3.1
    ./configure
    make
    sudo make install
    cd ..
    ln -s /usr/local/lib/libedit.so.0.0.56 /usr/local/lib/libedit.so.2
    export LD_LIBRARY_PATH=/usr/local/lib:$LD_LIBRARY_PATH
```

## Building Swift

1. Clone from linux-on-ibm-z repository (which may have additional fixes pending upstream) and update other swift components:
```
       mkdir swift4 && cd swift4
       git clone https://github.com/linux-on-ibm-z/swift.git
       cd swift
       git checkout swift-4.1.2-s390x-branch
       ./utils/update-checkout --clone --scheme swift-4.1.2-s390x --config $PWD/utils/update-checkout-config-s390x.json
```

2. Build the code (`$MYDESTDIR` can be any blank directory where the installable package is assembled, for example `$HOME/swift/install`):
```
        ./utils/build-script -j 2 -r \
        --lldb --foundation --xctest --llbuild --swiftpm --libdispatch -- \
        --verbose-build=1 \
        --install-swift --install-foundation --install-xctest --install-llbuild --install-swiftpm --install-libdispatch --install-lldb \
        --swift-install-components='autolink-driver;compiler;clang-builtin-headers;stdlib;sdk-overlay;license' \
        --build-swift-static-stdlib=1 \
        --install-prefix=/usr \
        --install-destdir=$MYDESTDIR
```
**_Notes:_**

1. The -j option must be set to a small number of parallel build threads (e.g. 2), otherwise the linkers will exhaust all system memory during the build.

2. --install-prefix must either be omitted or set to its default value of "/usr".

3. When the build completes, the Swift binaries will be laid out under $MYDESTDIR, with the complete prefix (i.e. usr). The contents of the installation destination can be moved to another location (e.g. /opt/swift), or tarred up and unpacked on another machine.

4. Additional useful build options

    - Add the -c (--clean) option before the "--" delimiter to start the build from scratch; i.e. do not attempt an incremental build.

    - Replace the -r option with -d to get a debug build.

    - Replace the -r option with -R to get a release build (no debugging symbols and no assert).

## Using Swift

To run the Swift compiler:
```
    $ export PATH=$MYDESTDIR/usr/bin:/opt/llvm/bin:/opt/binutils-2.27/bin:$PATH

    $ echo 'print("Hello World")' > hello.swift

    $ swiftc -v hello.swift

    $ ./hello
    Hello World
```
If the LLVM and Clang binaries are not found on $PATH, `swiftc` will fail in the link step with this cryptic message:

    <unknown>:0: error: link command failed with exit code 127 (use -v to see invocation)

To run the symbol demangler:
```
    $ swift-demangle _TSS
    _TSS ---> Swift.String
```
#### Useful Swift Options

1. To make the Swift frontend generate Swift IL for a .swift program, add the option -emit-sil.

2. To make the Swift frontend generate LLVM IR for a .swift program, add the option -emit-ir. The LLVM IR output can be fed to llc to debug optimization and code generation.

The output of -emit-sil and -emit-ir can be filtered through swift-demangle to get human-readable function names. But the filtered LLVM IR may be unusable by llc.


## Running Test (Optional)

To run unit tests
```
    ./utils/build-script -j 2 -r -t
```
And for the complete validation test suite
```
    ./utils/build-script -j 2 --assertions --release --test --validation-test --lit-args=-v
```
It is possible to add the -t or -T option to the build Swift command to both build and test on the same run.

To run tests in Foundation and Swift Package Manager
```
    ./utils/build-script -j 2 -r -t \
    --lldb --xctest --foundation --llbuild --swiftpm --libdispatch -- \
    --verbose-build=1 \
    --swift-install-components='autolink-driver;compiler;clang-builtin-headers;stdlib;sdk-overlay;license' \
    --build-swift-static-stdlib=1 \
    --install-prefix=/usr \
    --skip-test-cmark --skip-test-swift --skip-test-lldb --skip-test-llbuild --skip-test-xctest --skip-test-libdispatch
```
There are a small number of test failures which are currently being investigated. 