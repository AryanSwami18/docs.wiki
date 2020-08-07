# Building Bazel

The instructions provided below specify the steps to build Bazel version 2.2.0 on Linux on IBM Z for the following distributions:

* Ubuntu (16.04, 18.04, 20.04)

### _**General Notes:**_ 
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._


## Step 1: Build Bazel

#### 1.1) Install the dependencies

 ```shell  
 export SOURCE_ROOT=/<source_root>/
 ```  
 

  * Ubuntu 16.04
 ```shell
  sudo apt-get update
  sudo apt-get install wget curl unzip patch build-essential zip python3 -y
 ```
	
  * Additionally, on Ubuntu 16.04, Download and install AdoptOpenJDK (OpenJDK 11 with HotSpot) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk11&jvmVariant=hotspot#s390x_linux) and set path : 

 ```shell
  export JAVA_HOME=/<path to JDK>/
  export PATH=$JAVA_HOME/bin:$PATH
 ```  
  _**Note:** At the time of creation of these build instructions, TensorFlow was verified with AdoptOpenJDK 11 version (jdk-11.0.7+10)._     
	 
 
  * Ubuntu 18.04, 20.04
 ```shell
  sudo apt-get update
  sudo apt-get install wget curl openjdk-11-jdk unzip patch build-essential zip python3 -y
 ```
 
  * If applicable, link `/usr/bin/python` to `/usr/bin/python3`
 ```shell  
   sudo ln -sf /usr/bin/python3 /usr/bin/python
 ```  
  
#### 1.2)  Build Bazel

* Download Bazel  
  ```shell  
   cd $SOURCE_ROOT   
   mkdir bazel && cd bazel  
   wget https://github.com/bazelbuild/bazel/releases/download/2.0.0/bazel-2.0.0-dist.zip
   unzip bazel-2.0.0-dist.zip 
   chmod -R +w .
  ```  
* Apply patches
  * Create a patch file `$SOURCE_ROOT/bazel/patch1.diff` with the following contents:
  
     ```diff  
     --- tmp/src/conditions/BUILD    1980-01-01 00:00:00.000000000 +0000
     +++ src/conditions/BUILD        2020-04-17 13:30:11.485014696 +0000
     @@ -69,3 +69,9 @@
          values = {"define": "EXECUTOR=remote"},
          visibility = ["//visibility:public"],
      )
     +
     +config_setting(
     +    name = "linux_s390x",
     +    values = {"cpu": "s390x"},
     +    visibility = ["//visibility:public"],
     +)
     ``` 

  * Apply the patch
     ```shell  
     cd $SOURCE_ROOT/bazel
     patch src/conditions/BUILD < patch1.diff  
     ```  
  * Create a patch file `$SOURCE_ROOT/bazel/patch2.diff` with the following contents:

     ```diff  
     --- tmp/third_party/BUILD       1980-01-01 00:00:00.000000000 +0000
     +++ third_party/BUILD   2020-04-17 13:32:10.214914634 +0000
     @@ -469,9 +469,10 @@
          "//src/conditions:arm": "*.so *.jnilib *.dll",
          "//src/conditions:linux_aarch64": "*.so *.jnilib *.dll",
          "//src/conditions:linux_ppc": "*.so *.jnilib *.dll",
     +    "//src/conditions:linux_s390x": "*.so *.jnilib *.dll",
          # Play it safe -- better have a big binary than a slow binary
          # zip -d does require an argument. Supply something bogus.
     -    "//conditions:default": "*.bogusextension",
     +    "//conditions:default": "",
      })
         
      # Remove native libraries that are for a platform different from the one we are
     @@ -480,7 +481,10 @@
          name = "filter_netty_dynamic_libs",
          srcs = ["netty_tcnative/netty-tcnative-boringssl-static-2.0.24.Final.jar"],
          outs = ["netty_tcnative/netty-tcnative-filtered.jar"],
     -    cmd = "cp $< $@ && zip -qd $@ " + UNNECESSARY_DYNAMIC_LIBRARIES,
     +    cmd = "cp $< $@ && " +
     +      # End successfully if there is nothing to be deleted from the archive
     +      "if [ -n '" + UNNECESSARY_DYNAMIC_LIBRARIES + "' ]; then " +
     +      "zip -qd $@ " + UNNECESSARY_DYNAMIC_LIBRARIES + "; fi",
      )
     
      java_import(
     ```

  * Apply the patch
     ```shell  
     cd $SOURCE_ROOT/bazel
     patch third_party/BUILD < patch2.diff
     ```  

 * Build Bazel  

   ```shell  

   env EXTRA_BAZEL_ARGS="--host_javabase=@local_jdk//:jdk" bash ./compile.sh
   export PATH=$PATH:$SOURCE_ROOT/bazel/output/  
   ```  
  
  _**Note:** While building Bazel, if build fails with an error `java.lang.OutOfMemoryError: Java heap space`, apply the following patch and rebuild Bazel._  
  
  * Create a patch file `$SOURCE_ROOT/bazel/scripts/bootstrap/patch_compile.diff` with the following contents:
  
     ```diff  
     --- tmp/scripts/bootstrap/compile.sh    1980-01-01 00:00:00.000000000 +0000
     +++ scripts/bootstrap/compile.sh        2020-06-12 19:55:13.763310907 +0000
     @@ -149,7 +149,7 @@
        # Useful if your system chooses too small of a max heap for javac.
        # We intentionally rely on shell word splitting to allow multiple
        # additional arguments to be passed to javac.
     -  run "${JAVAC}" -classpath "${classpath}" -sourcepath "${sourcepath}" \
     +  run "${JAVAC}" -J-Xms1g -J-Xmx1g -classpath "${classpath}" -sourcepath "${sourcepath}" \
            -d "${output}/classes" -source "$JAVA_VERSION" -target "$JAVA_VERSION" \
            -encoding UTF-8 ${BAZEL_JAVAC_OPTS} "@${paramfile}"
     ``` 

  * Apply the patch file
     ```shell  
     cd $SOURCE_ROOT/bazel/scripts/bootstrap/
     patch --ignore-whitespace compile.sh < patch_compile.diff  
     ```  

  * Rebuild 
     ```shell  
     cd $SOURCE_ROOT/bazel/
     env EXTRA_BAZEL_ARGS="--host_javabase=@local_jdk//:jdk" bash ./compile.sh
     export PATH=$PATH:$SOURCE_ROOT/bazel/output/ 
     ```   
  
  _**Note:** If Bazel build continues to fail try increasing swap space and reducing number of jobs during compile, for example: `env EXTRA_BAZEL_ARGS="--host_javabase=@local_jdk//:jdk --jobs=20" bash ./compile.sh`_
  
## Step 2: Bazel tools

* Patch the Bazel tools to fix [issue 11098](https://github.com/bazelbuild/bazel/issues/11098)

  ```bash
  cd $SOURCE_ROOT/bazel
  bazel --host_jvm_args="-Xms1024m" --host_jvm_args="-Xmx2048m" build --host_javabase="@local_jdk//:jdk" //:bazel-distfile
  ```

  * Create a patch file `$SOURCE_ROOT/bazel/tools.diff` with the following contents:
  
     ```diff -Naur old/java_tools/src/tools/singlejar/zip_headers.h new/java_tools/src/tools/singlejar/zip_headers.h
     --- old/java_tools/src/tools/singlejar/zip_headers.h	2020-04-09 07:44:20.569073239 -0700
     +++ new/java_tools/src/tools/singlejar/zip_headers.h	2020-04-09 07:46:27.399313372 -0700
     @@ -265,7 +265,7 @@
        void file_name(const char *filename, uint16_t len) {
          file_name_length_ = htole16(len);
          if (len) {
     -      memcpy(file_name_, filename, file_name_length_);
     +      memcpy(file_name_, filename, len);
          }
        }
        bool file_name_is(const char *name) const {
     diff -Naur old/WORKSPACE new/WORKSPACE
     --- old/WORKSPACE	1969-12-31 16:00:00.000000000 -0800
     +++ new/WORKSPACE	2020-04-09 07:45:28.349203350 -0700
     @@ -0,0 +1 @@
     +workspace(name = remote_java_tools_linux)
     ``` 
  
  * Apply the patch file	 
  ```
  JTOOLS=$SOURCE_ROOT/remote_java_tools_linux
  mkdir -p $JTOOLS && cd $JTOOLS
  unzip $SOURCE_ROOT/bazel/derived/distdir/java_tools_javac11_linux-v7.0.zip
  patch -p1 <$SOURCE_ROOT/bazel/tools.diff
  ```
 
## References:
   http://bazel.io/
    
