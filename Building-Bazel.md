# Building Bazel

Following instructions specify the steps to build [Bazel](http://bazel.io/) version 6.0.0 on Linux on IBM Z:

* Ubuntu (18.04, 20.04, 22.04, 22.10)

### _**General Notes:**_
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1 : Building Bazel

#### 1.1) Build using script

   If you'd like to build Bazel using the manual steps, please go to STEP 1.2.

   Use the following commands to build Bazel using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Bazel). Please make sure you have wget installed.

```shell
  wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Bazel/6.0.0/build_bazel.sh

  # Build Bazel
  bash build_bazel.sh   [Provide -t option for executing build with tests]
```

In case of any errors, check `logs` for more details or go to STEP 1.2 to follow the manual build steps.

#### 1.2) Install dependencies  

```shell
  export SOURCE_ROOT=/<source_root>/
  sudo apt-get update
  sudo apt-get install -y --no-install-recommends \
    bind9-host \
    build-essential \
    coreutils \
    curl \
    dnsutils \
    ed \
    expect \
    file \
    git \
    gnupg2 \
    iproute2 \
    iputils-ping \
    lcov \
    less \
    libssl-dev \
    lsb-release \
    netcat-openbsd \
    openjdk-11-jdk-headless \
    python3 \
    python3-dev \
    python3-pip \
    python3-requests \
    python3-setuptools \
    python3-six \
    python3-wheel \
    python3-yaml \
    unzip \
    wget \
    zip \
    zlib1g-dev \
    mkisofs
```

* On Ubuntu 18.04 only, install `python` and use `update-alternatives` to set python to python3
```shell
  sudo apt-get install -y --no-install-recommends python python-dev python-six
  sudo update-alternatives --install /usr/bin/python python /usr/bin/python3 40
```

* On Ubuntu 20.04, 22.04 and 22.10, install `python2` and use `python-is-python3` to set python to python3
```shell
  sudo apt-get install -y --no-install-recommends python2 python2-dev python-is-python3
```

* Set JAVA_HOME:
```shell
   export JAVA_HOME=/usr/lib/jvm/java-11-openjdk-s390x
 ```

#### 1.3) Build

* Download Bazel 6.0.0 distribution archive:
```shell
  cd $SOURCE_ROOT
  wget https://github.com/bazelbuild/bazel/releases/download/6.0.0/bazel-6.0.0-dist.zip
  mkdir -p dist/bazel && cd dist/bazel
  unzip ../../bazel-6.0.0-dist.zip
  chmod -R +w .
```

* Apply the patches and build the bootstrap bazel:
```shell
  cd ${SOURCE_ROOT}/dist/bazel
  curl -sSL https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Bazel/6.0.0/patch/dist-md5.patch | git apply
  env EXTRA_BAZEL_ARGS="--tool_java_runtime_version=local_jdk" bash ./compile.sh
```

* Checkout the Bazel 6.0.0 source code and apply the patches:
```shell
  cd $SOURCE_ROOT
  git clone https://github.com/bazelbuild/bazel.git
  cd bazel
  git checkout 6.0.0
  curl -sSL https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Bazel/6.0.0/patch/bazel.patch | patch -p1
```

  **_Note_**: _Netty and netty-tcnative jar are needed to fix test case failures related to remote execution. If remote execution functionality is not required then directly go to `Build Bazel` section._

* Install and patch netty-tcnative 2.0.51:
```shell
  cd $SOURCE_ROOT
  sudo apt-get install -y ninja-build cmake perl golang libssl-dev libapr1-dev autoconf automake libtool make tar git wget maven
  git clone https://github.com/netty/netty-tcnative.git
  cp -r netty-tcnative netty-tcnative_2.0.51
  cd netty-tcnative_2.0.51
  git checkout netty-tcnative-parent-2.0.51.Final
  curl -sSL https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Bazel/6.0.0/patch/netty-tcnative_2.0.51.patch | patch -p1
```

* Apply the netty-tcnative gcc patch on Ubuntu 22.04 and 22.10 only
```shell
  cd $SOURCE_ROOT/netty-tcnative_2.0.51
  curl -sSL https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Bazel/6.0.0/patch/netty-tcnative-gcc_2.0.51.patch | patch -p1
```

* Build netty-tcnative 2.0.51:
```shell
  cd $SOURCE_ROOT/netty-tcnative_2.0.51
  mvn install
```

* Install and patch netty-tcnative 2.0.50:
```shell
  cd $SOURCE_ROOT
  mv netty-tcnative netty-tcnative_2.0.50
  cd netty-tcnative_2.0.50
  git checkout netty-tcnative-parent-2.0.50.Final
  curl -sSL https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Bazel/6.0.0/patch/netty-tcnative_2.0.50.patch | patch -p1
```

* Apply the netty-tcnative gcc patch on Ubuntu 22.04 and 22.10 only
```shell
  cd $SOURCE_ROOT/netty-tcnative_2.0.50
  curl -sSL https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Bazel/6.0.0/patch/netty-tcnative-gcc_2.0.50.patch | patch -p1
```

* Build netty-tcnative 2.0.50:
```shell
  cd $SOURCE_ROOT/netty-tcnative_2.0.50
  mvn install
```

* Build netty 4.1.75:
```shell
  cd $SOURCE_ROOT
  git clone https://github.com/netty/netty.git
  cd netty
  git checkout netty-4.1.75.Final
  ./mvnw clean install -DskipTests
```

* Copy the netty and netty-tcnative jar into the respective bazel directory and apply the patch to use them:
```bash
  cp $SOURCE_ROOT/netty-tcnative_2.0.51/boringssl-static/target/netty-tcnative-boringssl-static-2.0.51.Final-linux-s390_64.jar \
		$SOURCE_ROOT/bazel/third_party/netty_tcnative/
  cp $SOURCE_ROOT/netty/buffer/target/netty-buffer-4.1.75.Final.jar \
    	$SOURCE_ROOT/netty/codec/target/netty-codec-4.1.75.Final.jar \
    	$SOURCE_ROOT/netty/codec-http/target/netty-codec-http-4.1.75.Final.jar \
    	$SOURCE_ROOT/netty/codec-http2/target/netty-codec-http2-4.1.75.Final.jar \
    	$SOURCE_ROOT/netty/common/target/netty-common-4.1.75.Final.jar \
    	$SOURCE_ROOT/netty/handler/target/netty-handler-4.1.75.Final.jar \
    	$SOURCE_ROOT/netty/handler-proxy/target/netty-handler-proxy-4.1.75.Final.jar \
    	$SOURCE_ROOT/netty/resolver/target/netty-resolver-4.1.75.Final.jar \
    	$SOURCE_ROOT/netty/resolver-dns/target/netty-resolver-dns-4.1.75.Final.jar \
    	$SOURCE_ROOT/netty/transport/target/netty-transport-4.1.75.Final.jar \
    	$SOURCE_ROOT/netty/transport-sctp/target/netty-transport-sctp-4.1.75.Final.jar \
    	$SOURCE_ROOT/netty/transport-native-unix-common/target/netty-transport-native-unix-common-4.1.75.Final.jar \
    	$SOURCE_ROOT/netty/transport-native-unix-common/target/netty-transport-native-unix-common-4.1.75.Final-linux-s390_64.jar \
    	$SOURCE_ROOT/netty/transport-native-kqueue/target/netty-transport-native-kqueue-4.1.75.Final.jar \
    	$SOURCE_ROOT/netty/transport-native-epoll/target/netty-transport-native-epoll-4.1.75.Final.jar \
    	$SOURCE_ROOT/netty/transport-native-epoll/target/netty-transport-native-epoll-4.1.75.Final-linux-s390_64.jar \
    	$SOURCE_ROOT/bazel/third_party/netty/
  cd $SOURCE_ROOT/bazel
  curl -sSL https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Bazel/6.0.0/patch/bazel-netty.patch | patch -p1
```

* Build Bazel:
```shell
  cd $SOURCE_ROOT/bazel
  ${SOURCE_ROOT}/dist/bazel/output/bazel build -c opt --stamp --embed_label "6.0.0" //src:bazel //src:bazel_jdk_minimal //src:test_repos //src/main/java/...
  mkdir output
  cp bazel-bin/src/bazel output/bazel
  ./output/bazel build  -c opt --stamp --embed_label "6.0.0" //src:bazel //src:bazel_jdk_minimal //src:test_repos //src/main/java/...
```

* Bazel version:
```shell
  cd $SOURCE_ROOT/bazel
  ./output/bazel --version
  bazel 6.0.0
```

## Step 2: Execute Test Suite (Optional)

* Run complete test suite:
```shell
  cd $SOURCE_ROOT/bazel
  ./output/bazel test -c opt --build_tests_only --flaky_test_attempts=3 --test_timeout=3600 --show_progress_rate_limit=5 --terminal_columns=143 --show_timestamps --verbose_failures  -- //scripts/... //src/java_tools/... //src/test/... //src/tools/execlog/... //src/tools/singlejar/... //src/tools/workspacelog/... //third_party/ijar/... -//tools/android/... //tools/aquery_differ/... //tools/python/... \
	-//src/java_tools/import_deps_checker/... -//src/test/shell/bazel/android/... -//src/test/java/com/google/devtools/build/android/... -//src/test/shell/bazel:bazel_determinism_test -//src/test/shell/bazel:git_repository_test -//src/test/shell/bazel:starlark_git_repository_test -//src/test/shell/bazel:workspace_resolved_test
```
_**Notes:**_

  _1. Some tests have been excluded in the `bazel test` command above:_
  * `//src/java_tools/import_deps_checker/...` fails on all platforms
  * `//src/test/shell/bazel/android/...` fails because an android sdk is required
  * `//src/test/java/com/google/devtools/build/android/...` fails because an android sdk is required
  * `//src/test/shell/bazel:bazel_determinism_test` fails because some archive files must be rebuilt during the test on s390x resulting in new md5sum values
  * `//src/test/shell/bazel:git_repository_test` fails on both s390x and x86
  * `//src/test/shell/bazel:starlark_git_repository_test` fails on both s390x and x86
  * `//src/test/shell/bazel:workspace_resolved_test` fails on both s390x and x86
  * `//scripts/docs:rewriter_test` fails on ubuntu 22.04 and 22.10 on both s390x and x86 due to the incompatibility of Python 3.10.x
  * `//src/java_tools/singlejar/javatests/com/google/devtools/build/zip:ZipTests` fails on ubuntu 22.10 on both s390x and x86
  
  _2. The following test may fail with an out of memory error if building on a machine with less than 4GB of memory:_
  * `//src/test/java/com/google/devtools/build/lib/graph:GraphTests`
  
  _3. More information on running Bazel in a low memory environment:_
  * `https://docs.bazel.build/versions/main/memory-saving-mode.html`

* Run individual test:
```shell
  ./output/bazel test -c opt --cache_test_results=no --build_tests_only --flaky_test_attempts=3 --test_timeout=3600 --show_progress_rate_limit=5 --show_timestamps --verbose_failures -- //<module_name>:<testcase_name>
```

   For example:
```shell
  ./output/bazel test -c opt --cache_test_results=no --build_tests_only --flaky_test_attempts=3 --test_timeout=3600 --show_progress_rate_limit=5 --show_timestamps --verbose_failures -- //src/test/cpp/util:md5_test
```

## References:
   - http://bazel.io/
   - https://bazel.build/basics/getting_started.html
   - https://bazel.build/install/compile-source
   - https://docs.bazel.build/versions/main/memory-saving-mode.html
