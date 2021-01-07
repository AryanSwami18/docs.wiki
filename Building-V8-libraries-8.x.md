# Building V8

The instructions provided below specify the steps to build [V8 JavaScript](https://developers.google.com/v8/intro) engine version 8.7 on Linux on IBM Z for following distributions:

* Ubuntu (18.04, 20.04, 20.10)

_**General Notes:**_

* _When following the steps below, please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you would like to place it._

## Build and Install V8

### Step 1: Build using script

If you want to build V8 using manual steps, go to Step 2.

Use the following commands to build V8 using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/V8JavaScript). Please make sure you have wget installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/V8JavaScript/8.7/build_v8.sh
# Build V8
bash build_v8.sh   [Provide -t option for executing build with tests]
```

If the build completes successfully, go to STEP 5. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

### Step 2: Install the dependencies

```bash
export SOURCE_ROOT=/<source_root>/
```
  * Ubuntu 18.04
    ```
    sudo apt-get update
    sudo -E DEBIAN_FRONTEND=noninteractive apt-get install -y python python3 curl pkg-config libnss3-dev libcups2-dev git vim libglib2.0-dev libpango1.0-dev libgconf2-dev libgnome-keyring-dev libatk1.0-dev libgtk-3-dev wget clang g++ gcc ninja-build gcc-multilib g++-multilib tzdata
    sudo dpkg-reconfigure --frontend noninteractive tzdata
    ```    
  * Ubuntu (20.04, 20.10)
    ```
    sudo apt-get update
    sudo -E DEBIAN_FRONTEND=noninteractive apt-get install -y python python3 curl pkg-config libnss3-dev libcups2-dev git vim libglib2.0-dev libpango1.0-dev libgconf2-dev gnome-keyring libatk1.0-dev libgtk-3-dev wget clang g++ gcc ninja-build gcc-multilib g++-multilib tzdata re2c bison flex texinfo
    sudo dpkg-reconfigure --frontend noninteractive tzdata
    ```
     * Build GCC 7.5.0
       ```
       cd $SOURCE_ROOT
       mkdir gcc
       cd gcc
       wget https://ftpmirror.gnu.org/gcc/gcc-7.5.0/gcc-7.5.0.tar.xz
       tar -xf gcc-7.5.0.tar.xz
       cd gcc-7.5.0
       ./contrib/download_prerequisites
       mkdir objdir
       cd objdir
       ../configure --prefix=/opt/gcc --enable-languages=c,c++ --with-arch=zEC12 --with-long-double-128 \
         --build=s390x-linux-gnu --host=s390x-linux-gnu --target=s390x-linux-gnu                  \
         --enable-threads=posix --with-system-zlib
       make -j 8
       sudo make install
       sudo ln -sf /opt/gcc/bin/gcc /usr/bin/gcc
       sudo ln -sf /opt/gcc/bin/g++ /usr/bin/g++
       sudo ln -sf /opt/gcc/bin/g++ /usr/bin/c++
       export PATH=/opt/gcc/bin:"$PATH"
       export LD_LIBRARY_PATH=/opt/gcc/lib64:"$LD_LIBRARY_PATH"
       export C_INCLUDE_PATH=/opt/gcc/lib/gcc/s390x-linux-gnu/7.5.0/include
       export CPLUS_INCLUDE_PATH=/opt/gcc/lib/gcc/s390x-linux-gnu/7.5.0/include
       sudo ln -sf /opt/gcc/lib64/libstdc++.so.6.0.24 /usr/lib/s390x-linux-gnu/libstdc++.so.6
       sudo ln -sf $SOURCE_ROOT/gcc/gcc-7.5.0/objdir/s390x-linux-gnu/libatomic/.libs/libatomic.so.1 /usr/lib/s390x-linux-gnu/libatomic.so
       export CC=/usr/bin/gcc
       export CXX=/usr/bin/g++
       gcc --version
       ``` 

  * Clone Depot tools
    ```
    cd $SOURCE_ROOT
    git clone https://chromium.googlesource.com/chromium/tools/depot_tools.git
    export PATH=$PATH:$SOURCE_ROOT/depot_tools/
    export VPYTHON_BYPASS="manually managed python not supported by chrome operations"
    ```

  * Install gn
    ```
    cd $SOURCE_ROOT
    git clone https://gn.googlesource.com/gn
    cd gn 
    git checkout c5f5cb2
    sed -i -e 's/-Wl,--icf=all//g' ./build/gen.py
    python build/gen.py
    ninja -C out
    out/gn_unittests
    export PATH=$SOURCE_ROOT/gn/out:$PATH
    ```

### Step 3: Build V8
   ```
    cd $SOURCE_ROOT
    fetch v8
    cd v8/
    git checkout 8.7.220.29
    gclient sync
    mkdir out/s390x.release
    gn gen out/s390x.release --args='is_component_build=false target_cpu="s390x" v8_target_cpu="s390x" use_goma=false goma_dir="None" v8_enable_backtrace=true v8_enable_disassembler=true v8_enable_object_print=true v8_enable_verify_heap=true'
    ninja -C $SOURCE_ROOT/v8/out/s390x.release
   ```

### Step 4: Run tests (Optional)
   ```
   cd $SOURCE_ROOT/v8
   tools/run-tests.py --time --progress=dots --outdir=out/s390x.release
   ```

### Step 5: Start Shell
   ```
   $SOURCE_ROOT/v8/out/s390x.release/d8
   ```
## References

- [Official website for the V8 JavaScript engine](https://developers.google.com/v8/intro)
