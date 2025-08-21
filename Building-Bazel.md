# Building Bazel

Following instructions specify the steps to build [Bazel](http://bazel.io/) version 8.3.1 on Linux on IBM Z:

* Ubuntu (22.04, 24.04, 25.04)

### _**General Notes:**_
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## 1. Building Bazel

### 1.1. Build using script

   If you'd like to build Bazel using the manual steps, please go to STEP 1.2.

   Use the following commands to build Bazel using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Bazel). Please make sure you have wget installed.

```shell
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Bazel/8.3.1/build_bazel.sh

# Build Bazel
bash build_bazel.sh   [Provide -t option for executing build with tests]
```

In case of any errors, check `logs` for more details or go to STEP 1.2 to follow the manual build steps.

### 1.2. Install dependencies  
* Set environment variable `SOURCE_ROOT`:
```shell
export SOURCE_ROOT=/<source_root>/
export PATCH_URL="https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Bazel/8.3.1/patch"
sudo apt-get update
source "/etc/os-release"
DISTRO="$ID-$VERSION_ID"
```

* Ubuntu 22.04
```shell
sudo apt-get install -y --no-install-recommends bind9-host build-essential coreutils curl dnsutils ed expect file git gnupg2 iproute2 iputils-ping mkisofs lcov less libssl-dev lsb-release netcat-openbsd openjdk-21-jdk-headless zip zlib1g-dev unzip wget python3 gcc-11 g++-11
sudo ln -sf /usr/bin/python3 /usr/bin/python
sudo ln -sf /usr/bin/python3 /usr/bin/python
sudo ln -sf /usr/bin/gcc-11 /usr/bin/gcc
sudo ln -sf /usr/bin/g++-11 /usr/bin/g++
sudo ln -sf /usr/bin/gcov-11 /usr/bin/gcov
```

* Ubuntu (24.04, 25.04)
```shell
sudo apt-get install -y --no-install-recommends bind9-host build-essential coreutils curl dnsutils ed file git gnupg iproute2 iputils-ping mkisofs less libssl-dev lsb-release netcat-openbsd openjdk-21-jdk-headless zip zlib1g-dev unzip wget python3 gcc-13 g++-13 cmake
sudo ln -sf /usr/bin/python3 /usr/bin/python
sudo ln -sf /usr/bin/python3 /usr/bin/python
sudo ln -sf /usr/bin/gcc-13 /usr/bin/gcc
sudo ln -sf /usr/bin/g++-13 /usr/bin/g++
sudo ln -sf /usr/bin/gcov-13 /usr/bin/gcov
```

### 1.3. Build Bazel

**_Note_**: _Netty and netty-tcnative jar are needed to fix test case failures related to remote execution. If remote execution functionality is not required then go to "Set JAVA_HOME to JDK21 required for building Bazel" step._

* Install and build netty-tcnative 2.0.61:
```shell
cd $SOURCE_ROOT
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/netty-tcnative/2.0.61/build_netty.sh
if [[ $DISTRO =~ ^ubuntu-(24|25)\.04$ ]]; then
	sed -i "s/ubuntu-22.04/$DISTRO/g" build_netty.sh
        cd $SOURCE_ROOT
fi
bash build_netty.sh -y
export LD_LIBRARY_PATH=$SOURCE_ROOT/netty-tcnative/openssl-dynamic/target/native-build/.libs/:$LD_LIBRARY_PATH
```

* Set JAVA_HOME to JDK21 required for building netty:
```shell
export JAVA_HOME=/usr/lib/jvm/java-21-openjdk-s390x
export PATH=$JAVA_HOME/bin:$PATH
java -version
```

* Build netty 4.1.100:
```shell
cd $SOURCE_ROOT
git clone -b netty-4.1.100.Final https://github.com/netty/netty.git
cd netty
mvn clean install -DskipTests
```

* Download Bazel 8.3.1 distribution archive:
```shell
cd $SOURCE_ROOT
wget https://github.com/bazelbuild/bazel/releases/download/8.3.1/bazel-8.3.1-dist.zip
mkdir -p dist/bazel && cd dist/bazel
unzip -q ../../bazel-8.3.1-dist.zip
chmod -R +w .
```

* Build the bootstrap bazel:
```shell
cd ${SOURCE_ROOT}/dist/bazel
env EXTRA_BAZEL_ARGS="--java_runtime_version=21 \
    --java_language_version=21 \
    --tool_java_runtime_version=21 \
    --tool_java_language_version=21" \
    bash ./compile.sh
```

* Checkout the Bazel 8.3.1 source code and apply the patch:
```shell
cd $SOURCE_ROOT
git clone --depth 1 -b 8.3.1 https://github.com/bazelbuild/bazel.git
cd bazel
curl -sSLO $PATCH_URL/bazel.patch
patch -p1 < bazel.patch
rm -f bazel.patch
```

* Copy the netty and netty-tcnative jar into the respective bazel directory:
```bash
cp $SOURCE_ROOT/netty-tcnative/openssl-classes/target/netty-tcnative-classes-2.0.61.Final.jar \
    $SOURCE_ROOT/netty-tcnative/boringssl-static/target/netty-tcnative-boringssl-static-2.0.61.Final-linux-s390_64.jar \
    $SOURCE_ROOT/netty/buffer/target/netty-buffer-4.1.100.Final.jar \
    $SOURCE_ROOT/netty/codec/target/netty-codec-4.1.100.Final.jar \
    $SOURCE_ROOT/netty/codec-http/target/netty-codec-http-4.1.100.Final.jar \
    $SOURCE_ROOT/netty/codec-http2/target/netty-codec-http2-4.1.100.Final.jar \
    $SOURCE_ROOT/netty/common/target/netty-common-4.1.100.Final.jar \
    $SOURCE_ROOT/netty/handler/target/netty-handler-4.1.100.Final.jar \
    $SOURCE_ROOT/netty/handler-proxy/target/netty-handler-proxy-4.1.100.Final.jar \
    $SOURCE_ROOT/netty/resolver/target/netty-resolver-4.1.100.Final.jar \
    $SOURCE_ROOT/netty/resolver-dns/target/netty-resolver-dns-4.1.100.Final.jar \
    $SOURCE_ROOT/netty/transport/target/netty-transport-4.1.100.Final.jar \
    $SOURCE_ROOT/netty/transport-classes-epoll/target/netty-transport-classes-epoll-4.1.100.Final.jar \
    $SOURCE_ROOT/netty/transport-classes-kqueue/target/netty-transport-classes-kqueue-4.1.100.Final.jar \
    $SOURCE_ROOT/netty/transport-native-unix-common/target/netty-transport-native-unix-common-4.1.100.Final-linux-s390_64.jar \
    $SOURCE_ROOT/netty/transport-native-kqueue/target/netty-transport-native-kqueue-4.1.100.Final.jar \
    $SOURCE_ROOT/netty/transport-native-epoll/target/netty-transport-native-epoll-4.1.100.Final-linux-s390_64.jar \
    $SOURCE_ROOT/bazel/third_party
```

* Build Bazel:
```shell
cd $SOURCE_ROOT/bazel
${SOURCE_ROOT}/dist/bazel/output/bazel build --enable_bzlmod --lockfile_mode=update -c opt --stamp --embed_label "8.3.1" //src:bazel //src:bazel_jdk_minimal //src:test_repos //src/main/java/...
mkdir output
cp bazel-bin/src/bazel output/bazel
```

* Bazel version:
```shell
cd $SOURCE_ROOT/bazel
./output/bazel --version
bazel 8.3.1
```

## 2. Execute Test Suite (Optional)

* Run complete test suite:
```shell
export LC_ALL=C.UTF-8     #only for ubuntu-24.04
export LANG=en_US.UTF-8   #only for ubuntu-24.04

cd $SOURCE_ROOT/bazel
./output/bazel --host_jvm_args=-Xmx2g test --enable_bzlmod --lockfile_mode=update -c opt --build_tests_only --flaky_test_attempts=1 --test_timeout=3600 --show_progress_rate_limit=5 --terminal_columns=143 --show_timestamps --verbose_failures \
-- //scripts/... //src/java_tools/... //src/main/starlark/tests/builtins_bzl/... //src/test/... //src/tools/execlog/... //src/tools/one_version/... //src/tools/singlejar/... //src/tools/workspacelog/... //third_party/ijar/... //tools/aquery_differ/... //tools/python/... //tools/bash/... \
-//src/test/shell/bazel:bazel_android_tools_test
```
* Run individual test:
```shell
cd $SOURCE_ROOT/bazel
./output/bazel test --enable_bzlmod --lockfile_mode=update -c opt --cache_test_results=no --build_tests_only --flaky_test_attempts=3 --test_timeout=3600 --show_progress_rate_limit=5 --show_timestamps --verbose_failures -- //<module_name>:<testcase_name>
```
  For example:
```shell
cd $SOURCE_ROOT/bazel
./output/bazel test --enable_bzlmod --lockfile_mode=update -c opt --cache_test_results=no --build_tests_only --flaky_test_attempts=3 --test_timeout=3600 --show_progress_rate_limit=5 --show_timestamps --verbose_failures -- //src/test/cpp/util:md5_test
```
_**Notes:**_

  _1. Some tests have been excluded in the `bazel test` command above:_
  * `//src/test/py/bazel:mod_command_test` fails as buildozer binary does not have support for s390x.
  * `//src/test/shell/bazel:command_profiler_test` fails as async-profiler does not have support for s390x.

  _2. The following test would be skipped, since prebuilt `ijar` and `singlejar` binaries haven't been released for s390x:_
  * `//src/test/shell/bazel:bazel_java_test_defaults_prebuilt`
  
  _3. The following test would fail unless ipv6 is enabled on the system:_
  * `//src/test/java/com/google/devtools/build/lib/bazel/bzlmod:BzlmodTests`

  _4. Below test cases fail on both s390x and x86_64 on all distros:_
  ```
//src/test/java/com/google/devtools/build/lib/bazel/bzlmod:BzlmodTests
//src/test/java/com/google/devtools/build/lib/vfs:VfsTests 
//src/test/shell/bazel:bazel_determinism_test
//src/test/shell/bazel:bazel_cc_code_coverage_test
//src/test/shell/bazel:bazel_java_test_jdk11_toolchain_head
//src/test/shell/bazel:bazel_java_test_jdk17_toolchain_head
//src/test/shell/bazel:bazel_java_test_jdk21_toolchain_head

Note: Below tests are flaky across all distros:
//src/test/tools:daemonize_test
//src/test/shell/bazel:bazel_spawnstats_test
//src/test/shell/integration:test_test
//src/test/shell/integration:sandboxing_test
//src/test/shell/integration:bazel_hardened_sandboxed_worker_test
//src/test/java/com/google/devtools/build/lib/sandbox:SpawnRunnerTests
//src/test/java/com/google/devtools/build/lib/shell:CommandUsingLinuxSandboxTest

Note: Below 3 tests fail only on Ubuntu 25.04:
//src/main/starlark/tests/builtins_bzl:cc_builtin_tests
//src/test/java/com/google/devtools/build/lib/skyframe/rewinding:RewindingTest
//src/test/shell/bazel:path_mapping_test
  ```

  _5. More information on running Bazel in a low memory environment:_
  * [https://bazel.build/advanced/performance/memory](https://bazel.build/advanced/performance/memory)

## 3. Use the new module-focused external dependencies management system in Bazel (Optional)

The new module-focused `MODULE.bazel` system can be enabled by the flag `--enable_bzlmod`, for example:
```shell
cd $SOURCE_ROOT/bazel
./output/bazel build --enable_bzlmod //src:bazel_nojdk
```

## References:
   - https://bazel.build/
   - https://bazel.build/start
   - https://bazel.build/install/compile-source
   - https://bazel.build/external/overview#bzlmod
   - https://bazel.build/advanced/performance/memory
