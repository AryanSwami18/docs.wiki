# Building Istio Proxy

The instructions provided below specify the steps to build [Istio Proxy](https://github.com/istio/proxy) version 1.3.4 on Linux on IBM Z for following distributions:

* RHEL (7.5, 7.6, 7.7, 8.0)    
* SLES (12 SP4, 15 SP1)
* Ubuntu (16.04, 18.04, 19.10)

_**General Notes:**_ 	 
  * _When following the steps below please use a standard permission user unless otherwise specified._
  * _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._


## Step 1: Install dependencies  

```bash
export SOURCE_ROOT=/<source_root>/
```

* RHEL (7.5, 7.6, 7.7)  
    ```
    sudo yum install -y hostname git tar zip gcc-c++ unzip python3 libtool automake cmake curl wget gcc vim patch binutils-devel bzip2 make tcl gettext
    ```

    * Build GCC 7.3.0:  

      ```
      cd $SOURCE_ROOT
      mkdir gcc
      cd gcc
      wget https://ftpmirror.gnu.org/gcc/gcc-7.3.0/gcc-7.3.0.tar.xz
      tar -xf gcc-7.3.0.tar.xz
      cd gcc-7.3.0
      ./contrib/download_prerequisites
      mkdir objdir
      cd objdir
      ../configure --prefix=/opt/gcc --enable-languages=c,c++ --with-arch=zEC12 --with-long-double-128 \
             --build=s390x-linux-gnu --host=s390x-linux-gnu --target=s390x-linux-gnu                  \
             --enable-threads=posix --with-system-zlib --disable-multilib
      make -j 8
      sudo make install
      sudo ln -sf /opt/gcc/bin/gcc /usr/bin/gcc
      sudo ln -sf /opt/gcc/bin/g++ /usr/bin/g++
      sudo ln -sf /opt/gcc/bin/g++ /usr/bin/c++
      export PATH=/opt/gcc/bin:"$PATH"
      export LD_LIBRARY_PATH=/opt/gcc/lib64:"$LD_LIBRARY_PATH"
      export C_INCLUDE_PATH=/opt/gcc/lib/gcc/s390x-linux-gnu/7.3.0/include
      export CPLUS_INCLUDE_PATH=/opt/gcc/lib/gcc/s390x-linux-gnu/7.3.0/include
      sudo ln -sf /opt/gcc/lib64/libstdc++.so.6.0.24 /lib64/libstdc++.so.6
      sudo ln -sf /opt/gcc/lib64/libatomic.so.1 /lib64/libatomic.so.1
      ```	

    * Build Cmake 3.7.2:  

      ```
      cd $SOURCE_ROOT
      wget https://cmake.org/files/v3.7/cmake-3.7.2.tar.gz
      tar xzf cmake-3.7.2.tar.gz
      cd cmake-3.7.2
      ./configure --prefix=/usr/local
      make && sudo make install
      ```  
    * Build Git:  

      ```
      cd $SOURCE_ROOT
      wget https://github.com/git/git/archive/v2.17.1.tar.gz
      tar -zxf v2.17.1.tar.gz
      cd git-2.17.1
      make configure
      ./configure --prefix=/usr
      make
      sudo make install
      ```  
* RHEL 8.0 
    ```
    sudo yum install -y diffutils hostname git tar zip gcc gcc-c++ unzip python3 libtool automake cmake curl wget xz gcc vim patch binutils-devel bzip2 make tcl gettext 
    sudo ln -sf /usr/bin/python3 /usr/bin/python
    ```
    * Build GCC 7.3.0:  

        * Download GCC tar
        ```
        cd $SOURCE_ROOT
        mkdir gcc
        cd gcc
        wget https://ftpmirror.gnu.org/gcc/gcc-7.3.0/gcc-7.3.0.tar.xz
        tar -xf gcc-7.3.0.tar.xz
        cd gcc-7.3.0
        ```
        * Create a patch file `patch_gcc.diff` with the following contents:
        ```diff
        --- ./libsanitizer/sanitizer_common/sanitizer_platform_limits_posix.cc.oldfile  2019-07-25 12:50:36.176328501 +0000
        +++ ./libsanitizer/sanitizer_common/sanitizer_platform_limits_posix.cc  2019-07-26 05:27:27.645650678 +0000
        @@ -154,7 +154,6 @@
         # include <sys/procfs.h>
         #endif
         #include <sys/user.h>
        -#include <sys/ustat.h>
         #include <linux/cyclades.h>
         #include <linux/if_eql.h>
         #include <linux/if_plip.h>
        @@ -247,7 +246,19 @@
         #endif // SANITIZER_LINUX || SANITIZER_FREEBSD

         #if SANITIZER_LINUX && !SANITIZER_ANDROID
        -  unsigned struct_ustat_sz = sizeof(struct ustat);
        +  // Use pre-computed size of struct ustat to avoid <sys/ustat.h> which
        +  // has been removed from glibc 2.28.
        +#if defined(__aarch64__) || defined(__s390x__) || defined (__mips64) \
        +  || defined(__powerpc64__) || defined(__arch64__) || defined(__sparcv9) \
        +  || defined(__x86_64__)
        +#define SIZEOF_STRUCT_USTAT 32
        +#elif defined(__arm__) || defined(__i386__) || defined(__mips__) \
        +  || defined(__powerpc__) || defined(__s390__)
        +#define SIZEOF_STRUCT_USTAT 20
        +#else
        +#error Unknown size of struct ustat
        +#endif
        +  unsigned struct_ustat_sz = SIZEOF_STRUCT_USTAT;
           unsigned struct_rlimit64_sz = sizeof(struct rlimit64);
           unsigned struct_statvfs64_sz = sizeof(struct statvfs64);
         #endif // SANITIZER_LINUX && !SANITIZER_ANDROID

        ```
        * Apply patch using command mention below:
        ```
        patch "$SOURCE_ROOT/gcc/gcc-7.3.0/libsanitizer/sanitizer_common/sanitizer_platform_limits_posix.cc" patch_gcc.diff
        ```  
        * Build GCC
        ```  
        cd gcc-7.3.0     
        ./contrib/download_prerequisites
        mkdir objdir
        cd objdir
        ../configure --prefix=/opt/gcc --enable-languages=c,c++ --with-arch=zEC12 --with-long-double-128 \
             --build=s390x-linux-gnu --host=s390x-linux-gnu --target=s390x-linux-gnu                  \
             --enable-threads=posix --with-system-zlib --disable-multilib
        make -j 8
        sudo make install
        sudo ln -sf /opt/gcc/bin/gcc /usr/bin/gcc
        sudo ln -sf /opt/gcc/bin/g++ /usr/bin/g++
        sudo ln -sf /opt/gcc/bin/g++ /usr/bin/c++
        export PATH=/opt/gcc/bin:"$PATH"
        export LD_LIBRARY_PATH=/opt/gcc/lib64:"$LD_LIBRARY_PATH"
        export C_INCLUDE_PATH=/opt/gcc/lib/gcc/s390x-linux-gnu/7.3.0/include
        export CPLUS_INCLUDE_PATH=/opt/gcc/lib/gcc/s390x-linux-gnu/7.3.0/include
        sudo ln -sf /opt/gcc/lib64/libstdc++.so.6.0.24 /lib64/libstdc++.so.6
        sudo ln -sf /opt/gcc/lib64/libatomic.so.1 /lib64/libatomic.so.1
        ```	


* SLES 12 SP4
    ```
    sudo zypper install -y wget git tar pkg-config zip unzip python3 libtool automake cmake zlib-devel gcc7 gcc7-c++ binutils-devel patch which curl python-xml
    sudo ln -sf /usr/bin/gcc-7 /usr/bin/gcc
    sudo ln -sf /usr/bin/g++-7 /usr/bin/g++
    sudo ln -sf /usr/bin/gcc /usr/bin/cc  
    ```

* SLES 15 SP1 
    ```
    sudo zypper install -y wget git tar pkg-config zip unzip python3 libtool automake cmake zlib-devel gcc gcc-c++ binutils-devel patch which curl python-xml libxml2-devel ninja gzip awk
    ```   		

* Ubuntu 16.04  
    ```
    sudo apt-get update
    sudo apt-get install -y git tar pkg-config zip g++ zlib1g-dev unzip python3 libtool automake cmake curl wget build-essential realpath ninja-build clang-format-5.0
    ```  
        
    * Build GCC 7.3.0:  
      ```bash
      cd $SOURCE_ROOT
      mkdir gcc
      cd gcc
      wget https://ftpmirror.gnu.org/gcc/gcc-7.3.0/gcc-7.3.0.tar.xz
      tar -xf gcc-7.3.0.tar.xz
      cd gcc-7.3.0
      ./contrib/download_prerequisites
      mkdir objdir
      cd objdir
      ../configure --prefix=/opt/gcc --enable-languages=c,c++ --with-arch=zEC12 --with-long-double-128 \
             --build=s390x-linux-gnu --host=s390x-linux-gnu --target=s390x-linux-gnu                  \
             --enable-threads=posix --with-system-zlib --disable-multilib
      make -j 8
      sudo make install
      sudo ln -sf /opt/gcc/bin/gcc /usr/bin/gcc
      sudo ln -sf /opt/gcc/bin/g++ /usr/bin/g++
      sudo ln -sf /opt/gcc/bin/g++ /usr/bin/c++
      export PATH=/opt/gcc/bin:"$PATH"
      export LD_LIBRARY_PATH=/opt/gcc/lib64:"$LD_LIBRARY_PATH"
      export C_INCLUDE_PATH=/opt/gcc/lib/gcc/s390x-linux-gnu/7.3.0/include
      export CPLUS_INCLUDE_PATH=/opt/gcc/lib/gcc/s390x-linux-gnu/7.3.0/include
      sudo ln -sf /opt/gcc/lib64/libstdc++.so.6.0.24 /usr/lib/s390x-linux-gnu/libstdc++.so.6
      ```	

* Ubuntu 18.04  
    ```
    sudo apt-get update
    sudo apt-get install -y git pkg-config zip zlib1g-dev unzip python3 libtool automake cmake curl wget build-essential rsync clang gcc-7 g++-7 libgtk2.0-0 ninja-build clang-format-5.0
    sudo rm -rf /usr/bin/gcc /usr/bin/g++ /usr/bin/cc
    sudo ln -sf /usr/bin/gcc-7 /usr/bin/gcc
    sudo ln -sf /usr/bin/g++-7 /usr/bin/g++
    sudo ln -sf /usr/bin/gcc /usr/bin/cc
    ```

* Ubuntu 19.10  
    ```
    sudo apt-get update
    sudo apt-get install -y git pkg-config zip zlib1g-dev unzip python3 libtool automake cmake curl wget build-essential rsync clang gcc-7 g++-7 libgtk2.0-0 ninja-build clang-format-8
    sudo rm -rf /usr/bin/gcc /usr/bin/g++ /usr/bin/cc
    sudo ln -sf /usr/bin/gcc-7 /usr/bin/gcc
    sudo ln -sf /usr/bin/g++-7 /usr/bin/g++
    sudo ln -sf /usr/bin/gcc /usr/bin/cc
    ```

* Install Go - v1.13 
  
    ```  
   cd $SOURCE_ROOT
   wget https://storage.googleapis.com/golang/go1.13.linux-s390x.tar.gz
   tar -xzf go1.13.linux-s390x.tar.gz
   sudo ln -sf /usr/bin/gcc /usr/bin/s390x-linux-gnu-gcc (Only for RHEL and SLES)
   export PATH=$SOURCE_ROOT/go/bin:$PATH
   export GOROOT=$SOURCE_ROOT/go
   go version
    ```
		   
* Install AdoptOpenJDK11
    ```  
    cd $SOURCE_ROOT
    wget https://github.com/AdoptOpenJDK/openjdk11-binaries/releases/download/jdk-11.0.3%2B7/OpenJDK11U-jdk_s390x_linux_hotspot_11.0.3_7.tar.gz
    tar -xvf OpenJDK11U-jdk_s390x_linux_hotspot_11.0.3_7.tar.gz
    export JAVA_HOME=$SOURCE_ROOT/jdk-11.0.3+7
    export PATH=$JAVA_HOME/bin:$PATH
    java -version
    ``` 
 
## Step 2: Build dependencies
#### 2.1)  Build Bazel version 0.28.1

* Download Bazel 
    ```
    cd $SOURCE_ROOT
    mkdir bazel && cd bazel
    wget https://github.com/bazelbuild/bazel/releases/download/0.28.1/bazel-0.28.1-dist.zip
    unzip bazel-0.28.1-dist.zip
    chmod -R +w .
    export CC=/usr/bin/gcc
    export CXX=/usr/bin/g++
    ```

* Create a patch file `patch_BUILD.diff` with the following contents:
    ```diff 
    --- third_party/BUILD.old       2019-11-04 15:17:30.320111328 +0000
    +++ third_party/BUILD   2019-11-04 15:20:16.169881188 +0000
    @@ -525,6 +525,7 @@
         # The .so file is an x86 one, so we can just remove it if the CPU is not x86
         "//src/conditions:arm": "*.so *.jnilib *.dll",
         "//src/conditions:linux_aarch64": "*.so *.jnilib *.dll",
    +    "//src/conditions:linux_s390x": "*.so *.jnilib *.dll",
         # Play it safe -- better have a big binary than a slow binary
         # zip -d does require an argument. Supply something bogus.
         "//conditions:default": "*.bogusextension",
    ```
    Apply patch using command mention below:
    ```
    patch third_party/BUILD < patch_BUILD.diff
    ```  

* Create a patch file `patch_cond.diff` with the following contents:

    ```diff
    --- src/conditions/BUILD.old    2019-11-04 15:28:43.808910546 +0000
    +++ src/conditions/BUILD        2019-11-04 15:16:47.670151315 +0000
    @@ -63,3 +63,10 @@
         values = {"define": "EXECUTOR=remote"},
         visibility = ["//visibility:public"],
     )
    +
    +config_setting(
    +    name = "linux_s390x",
    +    values = {"cpu": "s390x"},
    +    visibility = ["//visibility:public"],
    +)
    +
    ```
    Apply patch using command mention below:
    ```
    patch src/conditions/BUILD < patch_cond.diff
    ```  
* Create following 3 patches to address Glibc update in `Ubuntu 19.10` only:

    `l1_epo.patch`
    ```diff
    --- bazel/src/core/lib/iomgr/ev_epollex_linux.cc.orig   2019-11-21 20:13:57.710907660 +0000
    +++ bazel/src/core/lib/iomgr/ev_epollex_linux.cc        2019-11-21 20:15:00.021168085 +0000
    @@ -1102,7 +1102,7 @@
     }

     #ifndef NDEBUG
    -static long gettid(void) { return syscall(__NR_gettid); }
    +static long sys_gettid(void) { return syscall(__NR_gettid); }
     #endif

     /* pollset->mu lock must be held by the caller before calling this.
    @@ -1122,7 +1122,7 @@
     #define WORKER_PTR (&worker)
     #endif
     #ifndef NDEBUG
    -  WORKER_PTR->originator = gettid();
    +  WORKER_PTR->originator = sys_gettid();
     #endif
       if (GRPC_TRACE_FLAG_ENABLED(grpc_polling_trace)) {
         gpr_log(GPR_INFO,    
    ```
    Apply patch using command mention below:
    ```
    patch third_party/grpc/src/core/lib/iomgr/ev_epollex_linux.cc < l1_epo.patch
    ``` 
    `l1_lin.patch`
    ```diff
    --- bazel/src/core/lib/gpr/log_linux.cc.orig    2019-11-21 20:14:05.400937681 +0000
    +++ bazel/src/core/lib/gpr/log_linux.cc 2019-11-21 20:15:21.761247940 +0000
    @@ -40,7 +40,7 @@
     #include <time.h>
     #include <unistd.h>

    -static long gettid(void) { return syscall(__NR_gettid); }
    +static long sys_gettid(void) { return syscall(__NR_gettid); }

     void gpr_log(const char* file, int line, gpr_log_severity severity,
                  const char* format, ...) {
    @@ -70,7 +70,7 @@
       gpr_timespec now = gpr_now(GPR_CLOCK_REALTIME);
       struct tm tm;
       static __thread long tid = 0;
    -  if (tid == 0) tid = gettid();
    +  if (tid == 0) tid = sys_gettid();

       timer = static_cast<time_t>(now.tv_sec);
       final_slash = strrchr(args->file, '/');
    ```
    Apply patch using command mention below:
    ```
    patch third_party/grpc/src/core/lib/gpr/log_linux.cc < l1_lin.patch
    ``` 
    `l1_pos.patch`
    ```diff
    --- bazel/src/core/lib/gpr/log_posix.cc.orig    2019-11-21 20:14:16.790988206 +0000
    +++ bazel/src/core/lib/gpr/log_posix.cc 2019-11-21 20:15:45.831337969 +0000
    @@ -31,7 +31,7 @@
     #include <string.h>
     #include <time.h>

    -static intptr_t gettid(void) { return (intptr_t)pthread_self(); }
    +static intptr_t sys_gettid(void) { return (intptr_t)pthread_self(); }

     void gpr_log(const char* file, int line, gpr_log_severity severity,
                  const char* format, ...) {
    @@ -86,7 +86,7 @@
       char* prefix;
       gpr_asprintf(&prefix, "%s%s.%09d %7" PRIdPTR " %s:%d]",
                    gpr_log_severity_string(args->severity), time_buffer,
    -               (int)(now.tv_nsec), gettid(), display_file, args->line);
    +               (int)(now.tv_nsec), sys_gettid(), display_file, args->line);

       fprintf(stderr, "%-70s %s\n", prefix, args->message);
       gpr_free(prefix);
    ```
    Apply patch using command mention below:
    ```
    patch third_party/grpc/src/core/lib/gpr/log_posix.cc < l1_pos.patch
    ``` 

* Build Bazel
    ```
    env EXTRA_BAZEL_ARGS="--host_javabase=@local_jdk//:jdk" bash ./compile.sh
    export PATH=$PATH:$SOURCE_ROOT/bazel/output/
    bazel version
    ```  

    _**Note:** While building Bazel, if build fails with an error java.lang.OutOfMemoryError: Java heap space, apply below patch and rebuild Bazel._  

  * Create a patch file `patch_compile.diff` with the following contents:
    ```diff
    --- scripts/bootstrap/compile.sh.oldfile        2019-06-26 13:07:57.628501655 +0000
    +++ scripts/bootstrap/compile.sh        2019-06-26 13:08:41.778491674 +0000
    @@ -127,7 +127,7 @@
       # Useful if your system chooses too small of a max heap for javac.
       # We intentionally rely on shell word splitting to allow multiple
       # additional arguments to be passed to javac.
    -  run "${JAVAC}" -classpath "${classpath}" -sourcepath "${sourcepath}" \
    +  run "${JAVAC}" -J-Xms1g -J-Xmx1g -classpath "${classpath}" -sourcepath "${sourcepath}" \
           -d "${output}/classes" -source "$JAVA_VERSION" -target "$JAVA_VERSION" \
           -encoding UTF-8 ${BAZEL_JAVAC_OPTS} "@${paramfile}"
    ```
  * Apply patch using command mention below:
    ```
    cd $SOURCE_ROOT/bazel
    patch scripts/bootstrap/compile.sh < patch_compile.diff
    ``` 
  * If build continues to fail with `java.lang.OutOfMemoryError` increase Java heap of `skylark` as follows:
    ```
    vi tools/build_rules/java_rules_skylark.bzl
    cmd += "%s/bin/javac -J-Xms1g -J-Xmx1g " % java_runtime.java_home
    ``` 

  * Rebuild:
    ```
    cd $SOURCE_ROOT/bazel
    env EXTRA_BAZEL_ARGS="--host_javabase=@local_jdk//:jdk" bash ./compile.sh
    export PATH=$PATH:$SOURCE_ROOT/bazel/output/
    bazel version


#### 2.2) Build Ninja (Only on RHEL and SLES 12 SP4)    

   ```   
    cd $SOURCE_ROOT 
    git clone git://github.com/ninja-build/ninja.git && cd ninja
    git checkout v1.8.2
    ./configure.py --bootstrap
    export PATH=/usr/local/bin:$PATH                              
    sudo ln -sf $SOURCE_ROOT/ninja/ninja /usr/local/bin/ninja     
    ninja --version       
   ```
  
#### 2.3) Download Envoy  
* Build compatible `gn` and `ninja` binaries:
    * Building `gn`
         ```
         cd $SOURCE_ROOT
         git clone https://gn.googlesource.com/gn
         cd gn
         python build/gen.py
         ninja -C out
         ```
    * Building `ninja` (Only on Ubuntu and SLES 12 SP4)
         ```
         cd $SOURCE_ROOT
         git clone https://github.com/ninja-build/ninja.git -b v1.8.2
         cd ninja
         ./configure.py --bootstrap
         ```

   ``` 
    cd $SOURCE_ROOT
    git clone https://github.com/istio/envoy/
    cd envoy/
    git checkout release-1.3
   ```    

* Create a patch file `BUILD-envoy.patch` with the following contents:

    ```diff
    --- a/bazel/BUILD
    +++ b/bazel/BUILD
    @@ -153,7 +153,7 @@ config_setting(
         name = "boringssl_fips",
         constraint_values = [
             "@bazel_tools//platforms:linux",
    -        "@bazel_tools//platforms:x86_64",
    +        "@bazel_tools//platforms:s390x",
         ],
         values = {"define": "boringssl=fips"},
     )
    @@ -194,6 +194,10 @@ config_setting(
         values = {"cpu": "x64_windows"},
     )

    +config_setting(
    +    name = "linux_s390x",
    +    values = {"cpu": "s390x"},
    +)
     # Configuration settings to make doing selects for Apple vs non-Apple platforms
     # easier. More details: https://docs.bazel.build/versions/master/configurable-    attributes.html#config_settingaliasing
     config_setting(
    ```
    Apply patch using command mention below:
    ```
    patch bazel/BUILD < BUILD-envoy.patch
    ```  
* Create a patch file `patch_wee8.patch` with the following contents: (Replace `$SOURCE_ROOT` with appropriate directory)
    ```diff
    --- a/bazel/external/wee8.genrule_cmd
    +++ b/bazel/external/wee8.genrule_cmd
    @@ -3,7 +3,7 @@
     set -e

     # This works only on Linux-x86_64 and macOS-x86_64.
    -if [[ ( `uname` != "Linux" && `uname` != "Darwin" ) || `uname -m` != "x86_64" ]]; then
    +if [[ ( `uname` != "Linux" && `uname` != "Darwin" ) || (`uname -m` != "s390x" && `uname -m` != "x86_64") ]]; then
       echo "ERROR: wee8 is currently supported only on Linux-x86_64 and macOS-x86_64."
       exit 1
     fi
    @@ -67,8 +67,8 @@ WEE8_BUILD_ARGS+=" v8_use_external_startup_data=false"
     WEE8_BUILD_ARGS+=" v8_enable_shared_ro_heap=false"

     # Build wee8.
    -third_party/depot_tools/gn gen out/wee8 --args="$$WEE8_BUILD_ARGS"
    -third_party/depot_tools/ninja -C out/wee8 wee8
    +/$SOURCE_ROOT/gn/out/gn gen out/wee8 --args="$$WEE8_BUILD_ARGS"
    +/$SOURCE_ROOT/ninja/ninja -C out/wee8 wee8

    # Move compiled library to the expected destinations.
    ```
    Apply patch using command mention below:
    ```bash
    patch bazel/external/wee8.genrule_cmd < patch_wee8.patch
    ``` 

* Create a patch file `luajit-patch.patch` with the following contents:
    ```diff
    --- a/bazel/foreign_cc/luajit.patch
    +++ b/bazel/foreign_cc/luajit.patch
    @@ -1,48 +1,3 @@
    -diff --git a/src/Makefile b/src/Makefile
    -index f56465d..3f4f2fa 100644
    ---- a/src/Makefile
    -+++ b/src/Makefile
    -@@ -27,7 +27,7 @@ NODOTABIVER= 51
    - DEFAULT_CC = gcc
    - #
    - # LuaJIT builds as a native 32 or 64 bit binary by default.
    --CC= $(DEFAULT_CC)
    -+CC ?= $(DEFAULT_CC)
    - #
    - # Use this if you want to force a 32 bit build on a 64 bit multilib OS.
    - #CC= $(DEFAULT_CC) -m32
    -@@ -71,10 +71,10 @@ CCWARN= -Wall
    - # as dynamic mode.
    - #
    - # Mixed mode creates a static + dynamic library and a statically linked luajit.
    --BUILDMODE= mixed
    -+#BUILDMODE= mixed
    - #
    - # Static mode creates a static library and a statically linked luajit.
    --#BUILDMODE= static
    -+BUILDMODE= static
    - #
    - # Dynamic mode creates a dynamic library and a dynamically linked luajit.
    - # Note: this executable will only run when the library is installed!
    -@@ -99,7 +99,7 @@ XCFLAGS=
    - # enabled by default. Some other features that *might* break some existing
    - # code (e.g. __pairs or os.execute() return values) can be enabled here.
    - # Note: this does not provide full compatibility with Lua 5.2 at this time.
    --#XCFLAGS+= -DLUAJIT_ENABLE_LUA52COMPAT
    -+XCFLAGS+= -DLUAJIT_ENABLE_LUA52COMPAT
    - #
    - # Disable the JIT compiler, i.e. turn LuaJIT into a pure interpreter.
    - #XCFLAGS+= -DLUAJIT_DISABLE_JIT
    -@@ -587,7 +587,7 @@ endif
    -
    - Q= @
    - E= @echo
    --#Q=
    -+Q=
    - #E= @:
    -
    - ##############################################################################
    -EOF
     diff --git a/build.py b/build.py
     new file mode 100755
     index 0000000..9c71271
    ```
    Apply patch using command mention below:
    ```bash
    patch bazel/foreign_cc/luajit.patch < luajit-patch.patch
    ``` 

* Create a patch file `repositories-envoy.bzl.patch` with the following contents:
    ```diff 
    --- a/bazel/repositories.bzl
    +++ b/bazel/repositories.bzl
    @@ -610,7 +610,7 @@ def _com_github_gperftools_gperftools():
         http_archive(
             name = "com_github_gperftools_gperftools",
             build_file_content = BUILD_ALL_CONTENT,
    -        patch_cmds = ["./autogen.sh"],
    +        #patch_cmds = ["./autogen.sh"],
             **location
         )

    @@ -632,5 +632,8 @@ def _is_arch(ctxt, arch):
     def _is_linux_ppc(ctxt):
         return _is_linux(ctxt) and _is_arch(ctxt, "ppc")

    +def _is_linux_s390x(ctxt):
    +    return _is_linux(ctxt) and _is_arch(ctxt, "s390x")
    +
     def _is_linux_x86_64(ctxt):
         return _is_linux(ctxt) and _is_arch(ctxt, "x86_64")
    ```
* Create following 3 patches to address Glibc update in `Ubuntu 19.10` in `$SOURCE_ROOT/envoy/bazel` direcory:

    `l1_epo.patch`
    ```diff
    --- bazel/src/core/lib/iomgr/ev_epollex_linux.cc.orig   2019-11-21 20:13:57.710907660 +0000
    +++ bazel/src/core/lib/iomgr/ev_epollex_linux.cc        2019-11-21 20:15:00.021168085 +0000
    @@ -1102,7 +1102,7 @@
     }

     #ifndef NDEBUG
    -static long gettid(void) { return syscall(__NR_gettid); }
    +static long sys_gettid(void) { return syscall(__NR_gettid); }
     #endif

     /* pollset->mu lock must be held by the caller before calling this.
    @@ -1122,7 +1122,7 @@
     #define WORKER_PTR (&worker)
     #endif
     #ifndef NDEBUG
    -  WORKER_PTR->originator = gettid();
    +  WORKER_PTR->originator = sys_gettid();
     #endif
       if (GRPC_TRACE_FLAG_ENABLED(grpc_polling_trace)) {
         gpr_log(GPR_INFO,    
    ```
    `l1_lin.patch`
    ```diff
    --- bazel/src/core/lib/gpr/log_linux.cc.orig    2019-11-21 20:14:05.400937681 +0000
    +++ bazel/src/core/lib/gpr/log_linux.cc 2019-11-21 20:15:21.761247940 +0000
    @@ -40,7 +40,7 @@
     #include <time.h>
     #include <unistd.h>

    -static long gettid(void) { return syscall(__NR_gettid); }
    +static long sys_gettid(void) { return syscall(__NR_gettid); }

     void gpr_log(const char* file, int line, gpr_log_severity severity,
                  const char* format, ...) {
    @@ -70,7 +70,7 @@
       gpr_timespec now = gpr_now(GPR_CLOCK_REALTIME);
       struct tm tm;
       static __thread long tid = 0;
    -  if (tid == 0) tid = gettid();
    +  if (tid == 0) tid = sys_gettid();

       timer = static_cast<time_t>(now.tv_sec);
       final_slash = strrchr(args->file, '/');
    ```
    `l1_pos.patch`
    ```diff
    --- bazel/src/core/lib/gpr/log_posix.cc.orig    2019-11-21 20:14:16.790988206 +0000
    +++ bazel/src/core/lib/gpr/log_posix.cc 2019-11-21 20:15:45.831337969 +0000
    @@ -31,7 +31,7 @@
     #include <string.h>
     #include <time.h>

    -static intptr_t gettid(void) { return (intptr_t)pthread_self(); }
    +static intptr_t sys_gettid(void) { return (intptr_t)pthread_self(); }

     void gpr_log(const char* file, int line, gpr_log_severity severity,
                  const char* format, ...) {
    @@ -86,7 +86,7 @@
       char* prefix;
       gpr_asprintf(&prefix, "%s%s.%09d %7" PRIdPTR " %s:%d]",
                    gpr_log_severity_string(args->severity), time_buffer,
    -               (int)(now.tv_nsec), gettid(), display_file, args->line);
    +               (int)(now.tv_nsec), sys_gettid(), display_file, args->line);

       fprintf(stderr, "%-70s %s\n", prefix, args->message);
       gpr_free(prefix);
    ```
* Create a patch file `repositories-envoy.bzl.patch` with the following contents: `Ubuntu 19.10 only`
    ```diff 
    --- a/bazel/repositories.bzl
    +++ b/bazel/repositories.bzl
    @@ -616,6 +616,9 @@ def _com_github_grpc_grpc():
                 "@envoy//bazel:grpc-protoinfo-2.patch",
                 # Pre-integration of https://github.com/grpc/grpc/pull/19860
                 "@envoy//bazel:grpc-protoinfo-3.patch",
     +           "@envoy//bazel:l1_epo.patch",
     +           "@envoy//bazel:l1_lin.patch",
     +           "@envoy//bazel:l1_pos.patch",
             ],
             patch_args = ["-p1"],
         )
    @@ -689,7 +692,7 @@ def _com_github_gperftools_gperftools():
         http_archive(
             name = "com_github_gperftools_gperftools",
             build_file_content = BUILD_ALL_CONTENT,
    -        patch_cmds = ["./autogen.sh"],
    +        #patch_cmds = ["./autogen.sh"],
             **location
         )

    @@ -753,3 +756,6 @@ def _is_linux_ppc(ctxt):

     def _is_linux_x86_64(ctxt):
         return _is_linux(ctxt) and _is_arch(ctxt, "x86_64")
    +
    +def _is_linux_s390x(ctxt):
    +    return _is_linux(ctxt) and _is_arch(ctxt, "s390x")
    ```
    Apply patch using command mention below:
    ```
    patch bazel/repositories.bzl < repositories-envoy.bzl.patch
    ```  
* Create a patch file `patch_rhel_foreign.patch` with the following contents `RHEL systems only`:

    _**Note:** Substitute for $SOURCE_ROOT in the below diff._
    ```diff
    --- a/bazel/foreign_cc/BUILD
    +++ b/bazel/foreign_cc/BUILD
    @@ -279,6 +279,7 @@ envoy_cmake_external(
         name = "zlib",
         cache_entries = {
             "CMAKE_BUILD_TYPE": "RelWithDebInfo",
    +        "CMAKE_MAKE_PROGRAM": "/$SOURCE_ROOT/ninja/ninja",
         },
         copy_pdb = True,
         lib_source = "@net_zlib//:all",
    ```
    Apply patch using command mention below:
    ```
    patch bazel/foreign_cc/BUILD < patch_rhel_foreign.patch
    ``` 
* Create a patch file `BUILD-api.patch` with the following contents:
    ```diff 
    --- source/common/api/BUILD.old 2019-11-04 15:38:40.759873280 +0000
    +++ source/common/api/BUILD     2019-11-04 15:39:40.280343148 +0000
    @@ -26,6 +26,7 @@
             "//bazel:linux_x86_64": ["os_sys_calls_impl_linux.cc"],
             "//bazel:linux_aarch64": ["os_sys_calls_impl_linux.cc"],
             "//bazel:linux_ppc": ["os_sys_calls_impl_linux.cc"],
    +        "//bazel:linux_s390x": ["os_sys_calls_impl_linux.cc"],
             "//bazel:linux_mips64": ["os_sys_calls_impl_linux.cc"],
             "//conditions:default": [],
         }) + envoy_select_hot_restart(["os_sys_calls_impl_hot_restart.cc"]),
    @@ -33,6 +34,7 @@
             "//bazel:linux_x86_64": ["os_sys_calls_impl_linux.h"],
             "//bazel:linux_aarch64": ["os_sys_calls_impl_linux.h"],
             "//bazel:linux_ppc": ["os_sys_calls_impl_linux.h"],
    +        "//bazel:linux_s390x": ["os_sys_calls_impl_linux.h"],
             "//bazel:linux_mips64": ["os_sys_calls_impl_linux.h"],
             "//conditions:default": [],
         }) + envoy_select_hot_restart(["os_sys_calls_impl_hot_restart.h"]),
    ```
    Apply patch using command mention below:
    ```
    patch source/common/api/BUILD < BUILD-api.patch
    ```  

* Create a patch file `BUILD-exe.patch` with the following contents:
    ```diff 
    --- source/exe/BUILD.old        2019-11-04 15:43:58.161661624 +0000
    +++ source/exe/BUILD    2019-11-04 15:44:39.221791705 +0000
    @@ -44,6 +44,7 @@
         ] + select({
             "//bazel:windows_x86_64": envoy_windows_extensions(),
             "//bazel:linux_ppc": envoy_all_extensions(PPC_SKIP_TARGETS),
    +        "//bazel:linux_s390x": envoy_all_extensions(),
             "//bazel:boringssl_disabled": envoy_all_extensions(NOBORINGSSL_SKIP_TARGETS),
             "//conditions:default": envoy_all_extensions(),
         }),
    ```
    Apply patch using command mention below:
    ```
    patch source/exe/BUILD < BUILD-exe.patch
    ```  

* Create a patch file `repository_locations.bzl.patch` with the following contents:
    ```diff 
    --- a/bazel/repository_locations.bzl
    +++ b/bazel/repository_locations.bzl
    @@ -85,9 +85,10 @@ REPOSITORY_LOCATIONS = dict(
             # TODO(cmluciano): Bump to release 2.8
             # This sha is specifically chosen to fix ppc64le builds that require inclusion
             # of asm/ptrace.h
    -        sha256 = "18574813a062eee487bc1b761e8024a346075a7cb93da19607af362dc09565ef",
    -        strip_prefix = "gperftools-fc00474ddc21fff618fc3f009b46590e241e425e",
    -        urls = ["https://github.com/gperftools/gperftools/archive/fc00474ddc21fff618fc3f009b46590e241e425e.tar.gz"],
    +        sha256 = "1ee8c8699a0eff6b6a203e59b43330536b22bbcbe6448f54c7091e5efb0763c9",
    +        strip_prefix = "gperftools-2.7",
    +        urls = ["https://github.com/gperftools/gperftools/releases/download/gperftools-2.7/gperftools-2.7.tar.gz"],
    +
         ),
         com_github_grpc_grpc = dict(
             sha256 = "bcb01ac7029a7fb5219ad2cbbc4f0a2df3ef32db42e236ce7814597f4b04b541",
    @@ -96,9 +97,9 @@ REPOSITORY_LOCATIONS = dict(
             urls = ["https://github.com/grpc/grpc/archive/79a8b5289e3122d2cea2da3be7151d37313d6f46.tar.gz"],
         ),
         com_github_luajit_luajit = dict(
    -        sha256 = "409f7fe570d3c16558e594421c47bdd130238323c9d6fd6c83dedd2aaeb082a8",
    -        strip_prefix = "LuaJIT-2.1.0-beta3",
    -        urls = ["https://github.com/LuaJIT/LuaJIT/archive/v2.1.0-beta3.tar.gz"],
    +        #sha256 = "409f7fe570d3c16558e594421c47bdd130238323c9d6fd6c83dedd2aaeb082a8",
    +        strip_prefix = "LuaJIT-2.1",
    +        urls = ["https://github.com/linux-on-ibm-z/LuaJIT/archive/v2.1.zip"],
         ),
         com_github_nanopb_nanopb = dict(
             sha256 = "5fb4dab0b7f6a239908407fe07c9d03877cd0502abb637e38c41091cb9c1d438",
    ```
    Apply patch using command mention below:
    ```
    patch bazel/repository_locations.bzl < repository_locations.bzl.patch
    ```  

* Create a patch file `http_integration.patch` with the following contents:
    ```diff 
    --- a/test/integration/http_integration.cc
    +++ b/test/integration/http_integration.cc
    @@ -309,7 +309,7 @@ void HttpIntegrationTest::cleanupUpstreamAndDownstream() {
     uint64_t HttpIntegrationTest::waitForNextUpstreamRequest(
         const std::vector<uint64_t>& upstream_indices,
         std::chrono::milliseconds /*connection_wait_timeout*/) {
    -  uint64_t upstream_with_request;
    +  uint64_t upstream_with_request = 0;
       // If there is no upstream connection, wait for it to be established.
       if (!fake_upstream_connection_) {
         AssertionResult result = AssertionFailure();
    ```
    Apply patch using command mention below:
    ```
    patch test/integration/http_integration.cc < http_integration.patch
    ``` 
* Create a patch file `patch_utility.diff` with the following contents:  

    ```diff  
    --- a/source/common/network/utility.cc
    +++ b/source/common/network/utility.cc
    @@ -452,16 +452,18 @@ bool Utility::portInRangeList(const Address::Instance& address, const std::list<

     absl::uint128 Utility::Ip6ntohl(const absl::uint128& address) {
       // TODO(ccaraman): Support Ip6ntohl for big-endian.
    -  static_assert(ABSL_IS_LITTLE_ENDIAN,
    -                "Machines using big-endian byte order is not supported for IPv6.");
    -  return flipOrder(address);
    +  //static_assert(ABSL_IS_LITTLE_ENDIAN,
    +   //             "Machines using big-endian byte order is not supported for IPv6.");
    +  //return flipOrder(address);
    +  return address;
     }

     absl::uint128 Utility::Ip6htonl(const absl::uint128& address) {
       // TODO(ccaraman): Support Ip6ntohl for big-endian.
    -  static_assert(ABSL_IS_LITTLE_ENDIAN,
    -                "Machines using big-endian byte order is not supported for IPv6.");
    -  return flipOrder(address);
    +  //static_assert(ABSL_IS_LITTLE_ENDIAN,
    +   //             "Machines using big-endian byte order is not supported for IPv6.");
    +  //return flipOrder(address);
    +  return address;
     }

     absl::uint128 Utility::flipOrder(const absl::uint128& input) {
    ```
    Apply patch using command mention below:
    ```
    patch source/common/network/utility.cc < patch_utility.diff
    ``` 

#### 2.4) Download BoringSSL  

   ```bash    
    cd $SOURCE_ROOT  
    git clone https://github.com/linux-on-ibm-z/boringssl
    cd boringssl  
    git checkout boringssl-Istio102-s390x
   ```	 
   

## Step 3: Building Istio-proxy	
#### 3.1) Download source code of Istio Proxy version 1.3.4

   ```bash
    cd $SOURCE_ROOT
    git clone https://github.com/istio/proxy.git
    cd proxy && git checkout 1.3.4
   ```

* Edit file `$SOURCE_ROOT/proxy/WORKSPACE`:

    _**Note:** Substitute for $SOURCE_ROOT in the below diff._  

    ```diff
    --- WORKSPACE.oldfile   2019-06-24 10:31:23.458994198 +0000
    +++ WORKSPACE.newfile   2019-06-26 12:48:33.088691442 +0000
    @@ -31,23 +31,28 @@
         name = "boringssl_crypto",
         actual = "//external:ssl",
     )
    -
    +local_repository(
    +     name = "boringssl",
    +     path = "$SOURCE_ROOT/boringssl",
    +)
    +bind(
    +     name = "ssl",
    +     actual = "@boringssl//:ssl",
    +)
     # When updating envoy sha manually please update the sha in istio.deps file also
     #
     # Determine SHA256 `wget https://github.com/envoyproxy/envoy/archive/COMMIT.tar.gz && sha256sum COMMIT.tar.gz`
     # envoy commit date  05/16/2019
     # bazel version: 0.25.0
    -ENVOY_SHA = "4f5b5e101a081e05924990b1903d9d46553558d4"
    +#ENVOY_SHA = "4f5b5e101a081e05924990b1903d9d46553558d4"

     ENVOY_SHA256 = "59b1599b8847543d7614c5507a33f14f9de49c34ac112cf0d6e082392294eaff"

     LOCAL_ENVOY_PROJECT = "/PATH/TO/ENVOY"

    -http_archive(
    +local_repository(
         name = "envoy",
    -    sha256 = ENVOY_SHA256,
    -    strip_prefix = "envoy-" + ENVOY_SHA,
    -    url = "https://github.com/istio/envoy/archive/" + ENVOY_SHA + ".tar.gz",
    +    path = "$SOURCE_ROOT/envoy"
     )

     # TODO(silentdai) Use bazel args to select envoy between local or http
    ```
* Comment `envoy_cc_test` in file `$SOURCE_ROOT/proxy/extensions/stats/BUILD` to address `non-trivial designated initializers not supported` warnings during compile process:
    ```diff
    --- a/extensions/stats/BUILD
    +++ b/extensions/stats/BUILD
    @@ -54,14 +54,14 @@ proto_library(
         srcs = ["config.proto"],
     )

    -envoy_cc_test(
    -    name = "plugin_test",
    -    size = "small",
    -    srcs = ["plugin_test.cc"],
    -    repository = "@envoy",
    -    deps = [
    -        ":stats_plugin",
    -        "//external:abseil_hash_testing",
    -        "@envoy//source/extensions/common/wasm:wasm_lib",
    -    ],
    -)
    +#envoy_cc_test(
    +#    name = "plugin_test",
    +#    size = "small",
    +#    srcs = ["plugin_test.cc"],
    +#    repository = "@envoy",
    +#    deps = [
    +#        ":stats_plugin",
    +#        "//external:abseil_hash_testing",
    +#        "@envoy//source/extensions/common/wasm:wasm_lib",
    +#    ],
    +#)
    ```
* Edit file `$SOURCE_ROOT/proxy/src/istio/utils/logger_test.cc` to prevent compiler warning related to `Wreturn-type`:
    ```diff
    --- a/src/istio/utils/logger_test.cc
    +++ b/src/istio/utils/logger_test.cc
    @@ -49,6 +49,7 @@ class CountingLogger : public Logger {
           case Level::ERROR_:
             return true;
         }
    +    return false;
       }
    ```
	
#### 3.2) Build Istio Proxy
Proxy binaries should be built in both `debug` and `release` mode. Once the build completes, the binary file named `envoy` will be created under `$SOURCE_ROOT/proxy/bazel-bin/src/envoy/`. Take backup of the debug binary before proceeding with release mode.

* In DEBUG mode
    * Modidy `Makefile` as follows: 

        * On Ubuntu , RHEL and SLES 15 SP1 
		   
            ```diff
            --- a/Makefile
            +++ b/Makefile
            @@ -39,7 +39,7 @@ endif

             UNAME := $(shell uname)
             ifeq ($(UNAME),Linux)
            -BAZEL_CONFIG_DEV  = --config=libc++
            +BAZEL_CONFIG_DEV  =
             BAZEL_CONFIG_REL  = --config=libc++ --config=release
             BAZEL_CONFIG_ASAN = --config=clang-asan --config=libc++
             BAZEL_CONFIG_TSAN = --config=clang-tsan --config=libc++
            @@ -52,7 +52,7 @@ BAZEL_CONFIG_TSAN = # no working config
            endif

             build:
            -       export PATH=$(PATH) CC=$(CC) CXX=$(CXX) && bazel $(BAZEL_STARTUP_ARGS) build $(BAZEL_BUILD_ARGS) 
            $(BAZEL_CONFIG_DEV) $(BAZEL_TARGETS)
            +       export PATH=$(PATH) CC=$(CC) CXX=$(CXX) && bazel $(BAZEL_STARTUP_ARGS) build $(BAZEL_BUILD_ARGS) 
            $(BAZEL_CONFIG_DEV) $(BAZEL_TARGETS) --host_javabase=@local_jdk//:jdk

            build_envoy:
                    export PATH=$(PATH) CC=$(CC) CXX=$(CXX) && bazel $(BAZEL_STARTUP_ARGS) build $(BAZEL_BUILD_ARGS) 
            $(BAZEL_CONFIG_REL) //src/envoy:envoy

            ``` 
        * on SLES 12 SP4
            ```diff
            --- Makefile.old        2019-11-15 21:12:05.213128798 +0000
            +++ Makefile    2019-11-15 21:50:05.664144114 +0000
            @@ -39,7 +39,7 @@

            UNAME := $(shell uname)
           ifeq ($(UNAME),Linux)
          -BAZEL_CONFIG_DEV  = --config=libc++
          +BAZEL_CONFIG_DEV  =
           BAZEL_CONFIG_REL  = --config=libc++ --config=release
           BAZEL_CONFIG_ASAN = --config=clang-asan --config=libc++
           BAZEL_CONFIG_TSAN = --config=clang-tsan --config=libc++
           @@ -52,7 +52,7 @@
           endif

           build:
           -       export PATH=$(PATH) CC=$(CC) CXX=$(CXX) && bazel $(BAZEL_STARTUP_ARGS) build $(BAZEL_BUILD_ARGS) 
           $(BAZEL_CONFIG_DEV) $(BAZEL_TARGETS)
           +       export PATH=$(PATH) CC=$(CC) CXX=$(CXX) && bazel $(BAZEL_STARTUP_ARGS) build --copt "- 
            DENVOY_IGNORE_GLIBCXX_USE_CXX11_ABI_ERROR=1" $(BAZEL_BUILD_ARGS) $(BAZEL_CONFIG_DEV) $(BAZEL_TARGETS) -- 
            host_javabase=@local_jdk//:jdk

            build_envoy:
                   export PATH=$(PATH) CC=$(CC) CXX=$(CXX) && bazel $(BAZEL_STARTUP_ARGS) build $(BAZEL_BUILD_ARGS) 
            $(BAZEL_CONFIG_REL) //src/envoy:envoy
            ``` 
    * Build Proxy   
        ```
        cd $SOURCE_ROOT/proxy
        make build
        ```
	
* In RELEASE mode

    * Modify `Makefile` as follows:  
  
        * On Ubuntu , RHEL and SLES 15 SP1       
    
            ```diff  
            --- Makefile.oldfile	2019-06-26 13:18:59.438394935 +0000
            +++ Makefile.newfile	2019-06-26 13:19:18.628394935 +0000
            @@ -35,7 +35,7 @@
 
             # Removed 'bazel shutdown' as it could cause CircleCI to hang
             build:
            -	PATH=$(PATH) CC=$(CC) CXX=$(CXX) bazel $(BAZEL_STARTUP_ARGS) build $(BAZEL_BUILD_ARGS) $(BAZEL_TARGETS) --host_javabase=@local_jdk//:jdk
            +	PATH=$(PATH) CC=$(CC) CXX=$(CXX) bazel $(BAZEL_STARTUP_ARGS) build -c opt $(BAZEL_BUILD_ARGS) $(BAZEL_TARGETS) --host_javabase=@local_jdk//:jdk
 
             # Build only envoy - fast
             build_envoy:
            ```
        
        * On SLES 12 SP4 
	
            ```diff   
            --- Makefile.old        2019-11-15 21:12:05.213128798 +0000
            +++ Makefile    2019-11-15 21:50:05.664144114 +0000
            @@ -39,7 +39,7 @@

            UNAME := $(shell uname)
           ifeq ($(UNAME),Linux)
          -BAZEL_CONFIG_DEV  = --config=libc++
          +BAZEL_CONFIG_DEV  =
           BAZEL_CONFIG_REL  = --config=libc++ --config=release
           BAZEL_CONFIG_ASAN = --config=clang-asan --config=libc++
           BAZEL_CONFIG_TSAN = --config=clang-tsan --config=libc++
           @@ -52,7 +52,7 @@
           endif

           build:
           -       export PATH=$(PATH) CC=$(CC) CXX=$(CXX) && bazel $(BAZEL_STARTUP_ARGS) build $(BAZEL_BUILD_ARGS) 
           $(BAZEL_CONFIG_DEV) $(BAZEL_TARGETS)
           +       export PATH=$(PATH) CC=$(CC) CXX=$(CXX) && bazel $(BAZEL_STARTUP_ARGS) build -c opt --copt "- 
            DENVOY_IGNORE_GLIBCXX_USE_CXX11_ABI_ERROR=1" $(BAZEL_BUILD_ARGS) $(BAZEL_CONFIG_DEV) $(BAZEL_TARGETS) -- 
            host_javabase=@local_jdk//:jdk

            build_envoy:
                   export PATH=$(PATH) CC=$(CC) CXX=$(CXX) && bazel $(BAZEL_STARTUP_ARGS) build $(BAZEL_BUILD_ARGS) 
            $(BAZEL_CONFIG_REL) //src/envoy:envoy
            ```
      	
    * Build Proxy   
	
        ```bash
        cd $SOURCE_ROOT/proxy
        make build
        ```
_**Note:** Build might crash with `gcc: internal compiler error` which typically happens due to high resource usage while building the `proxy`. Try limiting Bazel `jobs` to a smaller number in the `Makefile`: `export PATH=$(PATH) CC=$(CC) CXX=$(CXX) && bazel $(BAZEL_STARTUP_ARGS) build -c opt $(BAZEL_BUILD_ARGS) $(BAZEL_CONFIG_DEV) $(BAZEL_TARGETS) --host_javabase=@local_jdk//:jdk --jobs=10`.
On `RHEL` systems, `zlib` might fail to build. If this happens then modify `SOURCE_ROOT/envoy/bazel/foreign_cc/BUILD`to add `ninja` location for CMake as follows `"CMAKE_MAKE_PROGRAM": "SOURCE_ROOT/ninja/ninja",` as part of `cache_entries` of `zlib` build specification._

## Step 4:  Execute Test Suite (Optional)


* Create a patch file `patch_test.diff` with the following contents to run only ipv4 test cases as ipv6 ones are not supported:

    * On Ubuntu, RHEL and SLES 15 SP1 
        ```diff 	
        --- a/Makefile
        +++ b/Makefile
        @@ -39,7 +39,7 @@ endif

         UNAME := $(shell uname)
         ifeq ($(UNAME),Linux)
        -BAZEL_CONFIG_DEV  = --config=libc++
        +BAZEL_CONFIG_DEV  =
         BAZEL_CONFIG_REL  = --config=libc++ --config=release
         BAZEL_CONFIG_ASAN = --config=clang-asan --config=libc++
         BAZEL_CONFIG_TSAN = --config=clang-tsan --config=libc++
        @@ -61,7 +61,7 @@ clean:
                @bazel clean

         test:
        -	export PATH=$(PATH) CC=$(CC) CXX=$(CXX) && bazel $(BAZEL_STARTUP_ARGS) test $(BAZEL_BUILD_ARGS) $(BAZEL_CONFIG_DEV) $(BAZEL_TARGETS)
        +	export PATH=$(PATH) CC=$(CC) CXX=$(CXX) && bazel $(BAZEL_STARTUP_ARGS) test $(BAZEL_BUILD_ARGS) $(BAZEL_CONFIG_DEV) $(BAZEL_TARGETaS) --test_env=ENVOY_IP_TEST_VERSIONS=v4only --host_javabase=@local_jdk//:jdk

         test_asan:
                export PATH=$(PATH) CC=$(CC) CXX=$(CXX) && bazel $(BAZEL_STARTUP_ARGS) test $(BAZEL_BUILD_ARGS) $(BAZEL_CONFIG_ASAN) -- $(BAZEL_TARGETS) $(SANITIZER_EXCLUSIONS)

        ```

    * On SLES 12 SP4      
        ```diff
        --- Makefile.old        2019-11-15 21:12:05.213128798 +0000
        +++ Makefile    2019-11-15 22:49:43.443464578 +0000
        @@ -39,7 +39,7 @@

         UNAME := $(shell uname)
         ifeq ($(UNAME),Linux)
        -BAZEL_CONFIG_DEV  = --config=libc++
        +BAZEL_CONFIG_DEV  =
         BAZEL_CONFIG_REL  = --config=libc++ --config=release
         BAZEL_CONFIG_ASAN = --config=clang-asan --config=libc++
         BAZEL_CONFIG_TSAN = --config=clang-tsan --config=libc++
        @@ -61,7 +61,7 @@
                @bazel clean

         test:
        -       export PATH=$(PATH) CC=$(CC) CXX=$(CXX) && bazel $(BAZEL_STARTUP_ARGS) test $(BAZEL_BUILD_ARGS) 
        $(BAZEL_CONFIG_DEV) $(BAZEL_TARGETS)
        +       export PATH=$(PATH) CC=$(CC) CXX=$(CXX) && bazel $(BAZEL_STARTUP_ARGS) test --copt "- 
        DENVOY_IGNORE_GLIBCXX_USE_CXX11_ABI_ERROR=1" $(BAZEL_BUILD_ARGS) $(BAZEL_CONFIG_DEV) $(BAZEL_TARGETS) -- 
        test_env=ENVOY_IP_TEST_VERSIONS=v4only --host_javabase=@local_jdk//:jdk

        test_asan:
                export PATH=$(PATH) CC=$(CC) CXX=$(CXX) && bazel $(BAZEL_STARTUP_ARGS) test $(BAZEL_BUILD_ARGS) 
        $(BAZEL_CONFIG_ASAN) -- $(BAZEL_TARGETS) $(SANITIZER_EXCLUSIONS)
        ```
    
    Apply patch using command mention below:
    ```
    cd $SOURCE_ROOT/proxy
    patch Makefile < patch_test.diff
    ``` 	

* Run the test suite
    ```bash
    cd $SOURCE_ROOT/proxy
    make test
    ```

_**Note:** Test case ( `//test/integration:mixer_fault_test` ) is failing on both x86 and s390x ._

## References:
   https://github.com/istio/proxy 
