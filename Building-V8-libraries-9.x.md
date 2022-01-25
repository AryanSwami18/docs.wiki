# Building V8

_**Note:**_ These instructions are no longer maintained. Please refer [here](https://www.ibm.com/community/z/open-source-software/) for latest information.

The instructions provided below specify the steps to build [V8 JavaScript](https://developers.google.com/v8/intro) engine version 9.4 on Linux on IBM Z for following distributions:

* Ubuntu (18.04, 20.04)

_**General Notes:**_

* _When following the steps below, please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you would like to place it._

## Build and Install V8

### Step 1: Build using script

If you want to build V8 using manual steps, go to Step 2.

Use the following commands to build V8 using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/V8JavaScript). Please make sure you have wget installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/V8JavaScript/9.4/build_v8.sh
# Build V8
bash build_v8.sh   [Provide -t option for executing build with tests]
```

If the build completes successfully, go to STEP 5. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

### Step 2: Install the dependencies

```bash
export SOURCE_ROOT=/<source_root>/
```
  * Ubuntu 18.04
    ```bash
    sudo apt-get update
    sudo -E DEBIAN_FRONTEND=noninteractive apt-get install -y python python3 curl pkg-config git wget clang g++ gcc ninja-build gcc-multilib g++-multilib python3-distutils lsb-release tzdata
    sudo dpkg-reconfigure --frontend noninteractive tzdata
    ```    
  * Ubuntu 20.04
    ```bash
    sudo apt-get update
    sudo -E DEBIAN_FRONTEND=noninteractive apt-get install -y python python3 curl pkg-config git wget clang g++ gcc ninja-build gcc-multilib g++-multilib python3-distutils lsb-release tzdata g++-7 gcc-7
    sudo dpkg-reconfigure --frontend noninteractive tzdata
    
    sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-7 7
    sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-7 7
    ```

  * Clone Depot tools
    ```bash
    cd $SOURCE_ROOT
    git clone https://chromium.googlesource.com/chromium/tools/depot_tools.git
    export PATH=$PATH:$SOURCE_ROOT/depot_tools
    export VPYTHON_BYPASS="manually managed python not supported by chrome operations"
    gclient
    ```

    _Note: You may encounter the following error when running a `gclient` command:_
    ```
    failed to resolve infra/3pp/tools/git/linux-s390x@version:2@2.33.0.chromium.6 (line 27): no such package: infra/3pp/tools/git/linux-s390x
    failed to resolve infra/3pp/tools/cpython/linux-s390x@version:2@2.7.18.chromium.39 (line 21): no such package: infra/3pp/tools/cpython/linux-s390x
    failed to resolve infra/3pp/tools/cpython3/linux-s390x@version:2@3.8.10.chromium.20 (line 24): no such package: infra/3pp/tools/cpython3/linux-s390x
    $SOURCE_ROOT/depot_tools/bootstrap_python3: line 32: bootstrap-2@3.8.10.chromium.20_bin/python3/bin/python3: No such file or directory
    ```
    _This error is caused by CIPD not supporting s390x architecture. It is only related to `depot_tools` and will not affect V8 functionality, so it could be safely ignored._

  * Install gn
    ```bash
    cd $SOURCE_ROOT
    git clone https://gn.googlesource.com/gn
    cd gn
    git checkout de86ec4
    python build/gen.py
    ninja -C out
    out/gn_unittests
    export PATH=$SOURCE_ROOT/gn/out:$PATH
    ```

### Step 3: Fetch V8 source code and apply patches
```bash
cd $SOURCE_ROOT
fetch v8
cd v8/
git checkout 9.4.146.16
gclient sync
curl -sSL https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/V8JavaScript/9.4/patch/install-build-deps.diff | patch build/install-build-deps.sh
```

### Step 4: Build V8
```bash
./build/install-build-deps.sh --no-arm --no-nacl
mkdir out/s390x.release
gn gen out/s390x.release --args='is_component_build=false target_cpu="s390x" v8_target_cpu="s390x" use_goma=false goma_dir="None" v8_enable_backtrace=true v8_enable_disassembler=true v8_enable_object_print=true v8_enable_verify_heap=true'
ninja -C $SOURCE_ROOT/v8/out/s390x.release
```

### Step 4: Verify V8 installation (Optional)
  * Verify V8 embedding
    ```bash
    >> cd $SOURCE_ROOT/v8
    >> curl -sSL https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/V8JavaScript/9.4/patch/mb_config.diff | patch infra/mb/mb_config.pyl
    >> tools/dev/v8gen.py s390x.release.sample
    >> ninja -C out.gn/s390x.release.sample v8_monolith
    >> g++ -I. -Iinclude samples/hello-world.cc -o hello_world -lv8_monolith -Lout.gn/s390x.release.sample/obj/ -pthread -std=c++14
    >> ./hello_world
    Hello, World!
    3 + 4 = 7
    ```

  * Verify V8 Shell
    ```bash
    >> echo $'console.log(\'Hello world!\');' > test.js
    >> $SOURCE_ROOT/v8/out/s390x.release/d8 test.js
    Hello world!
    ```

### Step 5: Run tests (Optional)
```bash
cd $SOURCE_ROOT/v8
tools/run-tests.py --time --progress=dots --outdir=out/s390x.release
```
_**Note**: The test case `wasm-spec-tests/skip-stack-guard-page` is expected to fail on s390x at this moment while there is an ongoing effort from V8 development team to fully support liftoff on s390x, and the failure could be safely ignored_

### Step 6: Start Shell
```bash
$SOURCE_ROOT/v8/out/s390x.release/d8
```

## References

- [Official website for the V8 JavaScript engine](https://developers.google.com/v8/intro)
- [Official documentation](https://v8.dev/docs)
