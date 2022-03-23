# Building Bazel

Following instructions specify the steps to build [Bazel](http://bazel.io/) version 4.2.2 on Linux on IBM Z:

* Ubuntu (18.04, 20.04)

### _**General Notes:**_
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1 : Building Bazel

#### 1.1) Build using script

   If you'd like to build Bazel using the manual steps, please go to STEP 1.2.

   Use the following commands to build Bazel using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Bazel). Please make sure you have wget installed.

   ```shell
   wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Bazel/4.2.2/build_bazel.sh

   # Build Bazel
   bash build_bazel.sh   [Provide -t option for executing build with tests]
   ```

In case of any errors, check `logs` for more details or go to STEP 1.2 to follow the manual build steps.

#### 1.2) Install dependencies  

```shell
 export SOURCE_ROOT=/<source_root>/
 sudo apt-get update
 sudo apt-get install -y wget curl openjdk-11-jdk unzip patch build-essential zip python3 git
```

  * If applicable, link `/usr/bin/python` to `/usr/bin/python3`
 ```shell
   sudo ln -sf /usr/bin/python3 /usr/bin/python
 ```

  * Set JAVA_HOME:
```shell
   export JAVA_HOME=/usr/lib/jvm/java-11-openjdk-s390x
   export PATH=$JAVA_HOME/bin:$PATH
 ```

#### 1.3) Build

* Download Bazel 4.2.2 distribution archive:
  ```shell
   cd $SOURCE_ROOT
   mkdir bazel && cd bazel
   wget https://github.com/bazelbuild/bazel/releases/download/4.2.2/bazel-4.2.2-dist.zip
   unzip bazel-4.2.2-dist.zip
   chmod -R +w .
  ```

* Apply the patches:
  ```shell
   curl -sSL https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Bazel/4.2.2/patch/bazel.patch | git apply
  ```

  **_Note_**: _Netty and netty-tcnative jar are needed to fix test case failures related to remote execution. If remote execution functionality is not required then directly go to `Build Bazel` section._

* Build netty-tcnative 2.0.24:
   ```shell
   cd $SOURCE_ROOT
   sudo apt-get install -y ninja-build cmake perl golang libssl-dev autoconf automake libtool make tar maven default-jdk libapr1-dev
   git clone https://github.com/netty/netty-tcnative.git
   cd netty-tcnative
   git checkout netty-tcnative-parent-2.0.24.Final
   curl -sSL https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Bazel/4.2.2/patch/netty-tcnative.patch | git apply
   mvn install
   ```

* Build netty 4.1.48:
   ```shell
   cd $SOURCE_ROOT
   git clone https://github.com/netty/netty.git
   cd netty
   git checkout netty-4.1.48.Final
   curl -sSL https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Bazel/4.2.2/patch/netty.patch | git apply
   ./mvnw clean install -DskipTests
   ```

* Copy the netty and netty-tcnative jar into the respective bazel directory and apply the patch to use them:
   ```bash
   cp $SOURCE_ROOT/netty-tcnative/boringssl-static/target/netty-tcnative-boringssl-static-2.0.24.Final-linux-s390_64.jar $SOURCE_ROOT/bazel/third_party/netty_tcnative/netty-tcnative-boringssl-static-2.0.24.Final.jar
   cp $SOURCE_ROOT/netty/all/target/netty-all-4.1.48.Final.jar $SOURCE_ROOT/bazel/third_party/netty/
   cd $SOURCE_ROOT/bazel
   curl -sSL https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Bazel/4.2.2/patch/bazel-netty.patch | git apply
   ```
* Build Bazel:
  ```shell
  bash ./compile.sh
  export PATH=$PATH:$SOURCE_ROOT/bazel/output/
  ```

* Bazel version:
   ```shell
   bazel --version
   bazel 4.2.2- (@non-git)
   ```

**_Note_**: _While building Bazel, if build fails with an error `java.lang.OutOfMemoryError: Java heap space`, apply the patch and rebuild Bazel as mentioned below._
   ```bash
   curl -o compile.patch https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Bazel/4.2.2/patch/compile.patch
   patch --ignore-whitespace $SOURCE_ROOT/bazel/scripts/bootstrap/compile.sh < compile.patch
   cd $SOURCE_ROOT/bazel/
   bash ./compile.sh
   export PATH=$PATH:$SOURCE_ROOT/bazel/output/
   ```

## Step 2: Execute Test Suite (Optional)

* Run complete test suite:
   ```shell
   cd $SOURCE_ROOT/bazel
   bazel test --flaky_test_attempts=3 --build_tests_only --copt="-Wimplicit-fallthrough=0" --local_test_jobs=12 --show_progress_rate_limit=5 --terminal_columns=143 --show_timestamps --verbose_failures --keep_going --jobs=32 --test_timeout=1200 -- //src/... //third_party/ijar/...
   ```

* Run individual test:
   ```shell
   bazel test --flaky_test_attempts=3 --build_tests_only --copt="-Wimplicit-fallthrough=0" --local_test_jobs=12 --show_progress_rate_limit=5 --terminal_columns=143 --show_timestamps --verbose_failures --keep_going --jobs=32 -- //src/<module_name>:<testcase_name>
   ```

   For example:
   ```shell
   bazel test --flaky_test_attempts=3 --build_tests_only --copt="-Wimplicit-fallthrough=0" --local_test_jobs=12 --show_progress_rate_limit=5 --terminal_columns=143 --show_timestamps --verbose_failures --keep_going --jobs=32 -- //src/test/cpp/util:md5_test
   ```

  _**Note:**_

  _1. Following tests are failing on s390x and x86:_
     * `//src/java_tools/import_deps_checker/javatests/com/google/devtools/build/importdeps:string_annotation_value_test, //src/test/shell/bazel:external_integration_test`
     * `//src/test/shell/bazel:srcs_test` & `//src/test/shell/bazel:bazel_determinism_test` passes on individual run.
     * `//src/test/shell/bazel:python_version_test` passes by setting python version to 2.x.
     * `//src/test/shell/bazel:workspace_resolved_test` fails due to netowk issue, can be fixed by using sandbox option as mentioned below:

       ```shell
       mkdir -p /var/lib/sandbox
       bazel test --flaky_test_attempts=3 --build_tests_only --local_test_jobs=12 --show_progress_rate_limit=5
       --curses=yes --color=yes --terminal_columns=143 --show_timestamps --verbose_failures --jobs=30 --announce_rc --experimental_repository_cache_hardlinks --disk_cache= --sandbox_tmpfs_path=/tmp --experimental_build_event_json_file_path_conversion=false  --sandbox_default_allow_network=false
       --sandbox_writable_path=/var/lib/sandbox --test_env=TEST_INSTALL_BASE=/var/lib/sandbox/install_base
       --test_env=TEST_REPOSITORY_HOME=$(bazel info output_base)/external  -- //src/test/shell bazel:workspace_resolved_test
       ```

  _2. Tests from following module fail to build on s390x and x86 :_
     * `//src/java_tools/import_deps_checker/javatests/com/google/devtools/build/importdeps`

  _3. There also might be certain test cases that timeout. Those will pass after rerunning individually_
    * `//src/test/java/com/google/devtools/build/lib/blackbox/tests/workspace:WorkspaceBlackBoxTest`
    * `//src/test/shell/bazel:bazel_bootstrap_distfile_tar_test`
    * `//src/test/shell/bazel:bazel_proto_library_test`

## References:
   - http://bazel.io/
   - https://bazel.build/basics/getting_started.html
   - https://docs.bazel.build/versions/4.2.2/install-compile-source.html
   - https://github.com/bazelbuild/bazel/issues/8833#issuecomment-629039759
