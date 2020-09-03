# Building Bazel

Following instructions specify the steps to build [Bazel](http://bazel.io/) version 3.4.1 on Linux on IBM Z:

* Ubuntu (18.04)

### _**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._  

## Step 1 : Building Bazel

#### 1.1) Build using script

   If you'd like to build Bazel using the manual steps, please go to STEP 1.2.

   Use the following commands to build Bazel using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Bazel). Please make sure you have wget installed.

   ```shell
   wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Bazel/3.4.1/build_bazel.sh

   # Build Bazel
   bash build_bazel.sh   [Provide -t option for executing build with tests]
   ```

In case of any errors, check `logs` for more details or go to STEP 1.2 to follow the manual build steps.  

#### 1.2) Install dependencies

 ```shell  
 export SOURCE_ROOT=/<source_root>/
 sudo apt-get update  
 sudo apt-get install -y wget curl openjdk-11-jdk unzip patch build-essential zip python3 git libapr1-dev
 ```

  * If applicable, link `/usr/bin/python` to `/usr/bin/python3`
 ```shell  
   sudo ln -sf /usr/bin/python3 /usr/bin/python   
 ```  
 
  * Set JAVA_HOME:
 ```
   export JAVA_HOME=/usr/lib/jvm/java-11-openjdk-s390x
   export PATH=$JAVA_HOME/bin:$PATH
 ```

#### 1.3) Build 

* Download Bazel 3.4.1 distribution archive:
  ```shell  
   cd $SOURCE_ROOT   
   mkdir bazel && cd bazel  
   wget https://github.com/bazelbuild/bazel/releases/download/3.4.1/bazel-3.4.1-dist.zip
   unzip bazel-3.4.1-dist.zip 
   chmod -R +w .
  ```  

* Bootstrap Bazel:
  ```shell  
  env EXTRA_BAZEL_ARGS="--host_javabase=@local_jdk//:jdk" bash ./compile.sh
  export PATH=$PATH:$SOURCE_ROOT/bazel/output/
  ```  

* Bazel version:
   ```shell
   bazel --version
   bazel 3.4.1- (@non-git)
   ```

**_Note_**: _While building Bazel, if build fails with an error `java.lang.OutOfMemoryError: Java heap space`, apply the patch and rebuild Bazel as mentioned below._
   ```bash
   curl -o compile.patch https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Bazel/3.4.1/patch/compile.patch
   patch --ignore-whitespace $SOURCE_ROOT/bazel/scripts/bootstrap/compile.sh < compile.patch
   cd $SOURCE_ROOT/bazel/
   env EXTRA_BAZEL_ARGS="--host_javabase=@local_jdk//:jdk" bash ./compile.sh
   export PATH=$PATH:$SOURCE_ROOT/bazel/output/
   ```

#### 1.4) Install Bazel

   * Checkout the source folder:
   ```shell
   cd $SOURCE_ROOT
   mkdir bazel-fork && cd bazel-fork
   git clone https://github.com/linux-on-ibm-z/bazel.git
   cd bazel
   git checkout v3.4.1-s390x
   ```

   **_Note_**: _Netty and netty-tcnative jar are needed to fix test case failures related to remote execution. If remote execution functionality is not required then directly go to `Build Bazel Distribution archive` section._
   
   * Build netty-tcnative 2.0.24:
   ```shell
   cd $SOURCE_ROOT
   sudo apt-get install -y ninja-build cmake perl golang libssl-dev autoconf automake libtool make tar maven
   git clone https://github.com/netty/netty-tcnative.git
   cd netty-tcnative
   git checkout netty-tcnative-parent-2.0.24.Final
   curl -sSL https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Bazel/3.4.1/patch/netty-tcnative.patch | git apply
   mvn install
   ```

   * Build netty 4.1.34:
   ```shell
   cd $SOURCE_ROOT
   git clone https://github.com/netty/netty.git
   cd netty
   git checkout netty-4.1.34.Final
   curl -sSL https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Bazel/3.4.1/patch/netty.patch | git apply
   ./mvnw clean install -DskipTests
   ```

   * Copy the netty and netty-tcnative jar into the respective bazel directory and apply the patch to use them:
   ```bash
   cp $SOURCE_ROOT/netty-tcnative/boringssl-static/target/netty-tcnative-boringssl-static-2.0.24.Final-linux-s390_64.jar $SOURCE_ROOT/bazel-fork/bazel/third_party/netty_tcnative/netty-tcnative-boringssl-static-2.0.24.Final.jar
   cp $SOURCE_ROOT/netty/all/target/netty-all-4.1.34.Final.jar $SOURCE_ROOT/bazel-fork/bazel/third_party/netty/

   cd $SOURCE_ROOT/bazel-fork/bazel
   curl -sSL https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Bazel/3.4.1/patch/bazel-netty.patch | git apply
   ```

   * Build Bazel distribution archive:
   ```
   bazel build --host_javabase=@local_jdk//:jdk //:bazel-distfile
   ```
   
   * Compile the bazel binary:
   ```
   cd $SOURCE_ROOT
   mkdir bazel-s390x && cd bazel-s390x
   unzip $SOURCE_ROOT/bazel-fork/bazel/bazel-bin/bazel-distfile.zip
   env EXTRA_BAZEL_ARGS="--host_javabase=@local_jdk//:jdk" bash ./compile.sh
   export PATH=$SOURCE_ROOT/bazel-s390x/output:$PATH
   ```

   * The bazel location:
   ```
   which bazel
   $SOURCE_ROOT/bazel-s390x/output/bazel
   ```

## Step 2: Execute Test Suite (Optional)
   
* Run complete test suite:
   ```shell
   cd $SOURCE_ROOT/bazel-s390x
   bazel test --flaky_test_attempts=3 --build_tests_only --local_test_jobs=12 --show_progress_rate_limit=5 --terminal_columns=143 --show_timestamps --verbose_failures --keep_going --jobs=32 --host_javabase=@local_jdk//:jdk --test_timeout=1200 -- //src/... //third_party/ijar/...
   ```

* Run individual test:
   ```shell
   bazel test --flaky_test_attempts=3 --build_tests_only --local_test_jobs=12 --show_progress_rate_limit=5 --terminal_columns=143 --show_timestamps --verbose_failures --keep_going --jobs=32 --host_javabase=@local_jdk//:jdk -- //src/<module_name>:<testcase_name>
   ```

   For example:
   ```shell
   bazel test --flaky_test_attempts=3 --build_tests_only --local_test_jobs=12 --show_progress_rate_limit=5 --terminal_columns=143 --show_timestamps --verbose_failures --keep_going --jobs=32 --host_javabase=@local_jdk//:jdk -- //src/test/cpp/util:md5_test
   ```  
   
  _**Note:**_       
  _1. Following tests are failing on s390x and x86:_     
     `//src/test/shell/bazel/android:aapt_integration_test`  
     `//src/test/shell/bazel/android:aapt_integration_test_with_head_android_tools`  
     `//src/test/shell/bazel/android:aar_integration_test`  
     `//src/test/shell/bazel/android:aar_integration_test_with_head_android_tools`  
     `//src/test/shell/bazel/android:aidl_integration_test`  
     `//src/test/shell/bazel/android:aidl_integration_test_with_head_android_tools`  
     `//src/test/shell/bazel/android:android_instrumentation_test_integration_test`                
     `//src/test/shell/bazel/android:android_instrumentation_test_integration_test_with_head_android_tools`  
     `//src/test/shell/bazel/android:android_integration_test`  
     `//src/test/shell/bazel/android:android_integration_test_with_head_android_tools`  
     `//src/test/shell/bazel/android:android_ndk_integration_test`  
     `//src/test/shell/bazel/android:android_ndk_integration_test_with_head_android_tools`  
     `//src/test/shell/bazel/android:android_sdk_integration_test`  
     `//src/test/shell/bazel/android:android_sdk_integration_test_with_head_android_tools`  
     `//src/test/shell/bazel/android:desugarer_integration_test`  
     `//src/test/shell/bazel/android:desugarer_integration_test_with_head_android_tools`  
     `//src/test/shell/bazel/android:proguard_integration_test`  
     `//src/test/shell/bazel/android:proguard_integration_test_with_head_android_tools`  
     `//src/test/shell/bazel/android:resource_processing_integration_test`  
     `//src/test/shell/bazel/android:resource_processing_integration_test_with_head_android_tools`  
     `//src/test/shell/bazel:bazel_bootstrap_distfile_test`  
     `//src/test/shell/bazel:bazel_determinism_test`              
     `//src/test/shell/bazel:python_version_test`                     
     `//src/test/shell/bazel:srcs_test`                        
     `//src/test/shell/bazel:workspace_resolved_test`  
     `//src/java_tools/import_deps_checker/javatests/com/google/devtools/build/importdeps:string_annotation_value_test` 

  _2. Some tests from below modules failed to build on both s390x and x86:_                                                               
     `//src/java_tools/import_deps_checker/javatests/com/google/devtools`                                                              
     `//src/test/java/com/google/devtools/build/android/desugar`  
   
  _3. Test `//src/test/shell/bazel/remote:remote_execution_mtls_test` fails with an exception message on s390x and x86. This is still under investigation._

  _4. There also might be certain test cases that timeout. Those will pass after rerunning individually_  
     `//src/test/java/com/google/devtools/build/lib/blackbox/tests:ManagedDirectoriesBlackBoxTest`  
     `//src/test/java/com/google/devtools/build/lib/blackbox/tests:NinjaBlackBoxTest`                   
     `//src/test/shell/integration:client_test`  
     `//src/test/shell/bazel:bazel_proto_library_test`  

## References:
   http://bazel.io/        
   https://bazel.build/basics/getting_started.html     
   https://docs.bazel.build/versions/3.4.0/install-compile-source.html  
