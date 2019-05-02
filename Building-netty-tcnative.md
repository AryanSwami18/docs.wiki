# Building netty-tcnative

The DRAFT(work in progress) instructions provided below specify the steps to build netty-tcnative v2.0.7.Final on Linux on IBM Z for following distributions:

* Ubuntu 16.04

**General Notes:**

* _When following the steps below please use a standard permission user unless otherwise specified._  
* _A directory `<source_root>` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._  

## Building netty-tcnative

#### 1.1) Install the build dependencies  

```shell                
 sudo apt-get update
 sudo apt-get install ninja-build cmake perl golang libssl-dev libapr1-dev autoconf automake libtool make tar git openjdk-8-jdk maven
```

#### 1.2) Download source code  

```shell 
 cd /<source_root>/
 git clone https://github.com/netty/netty-tcnative.git
 cd netty-tcnative   
 git checkout netty-tcnative-parent-2.0.7.Final       		
```  

#### 1.3) Apply patch to file `/<source_root>/netty-tcnative/openssl-static/pom.xml`

```shell
 diff --git a/openssl-static/pom.xml b/openssl-static/pom.xml
 index afb391b..508d690 100644
 --- a/openssl-static/pom.xml
 +++ b/openssl-static/pom.xml
 @@ -206,7 +206,7 @@
                     </ftp>
                     <!-- Use the tar command (rather than the untar ant task) in order to preserve file permissions.    -->
                     <exec executable="tar" failonerror="true" dir="${project.build.directory}/" resolveexecutable="true">
-                      <arg line="xfvz openssl-${opensslVersion}.tar.gz" />
+                      <arg line="xfvz ${project.build.directory}/old/1.0.2/openssl-${opensslVersion}.tar.gz" />
                     </exec>

                     <mkdir dir="${sslHome}" />

```  

#### 1.4) Build  
```shell
   cd /<source_root>/netty-tcnative
   mvn install -DskipTests    
```  

_**Note**: Add below code patch to file `/<source_root>/netty-tcnative/boringssl-static/target/boringssl-chromium-stable/CMakeLists.txt`  when `mvn install` fails with an error: `Unknown processor`_  

```bash
@@ -420,6 +420,8 @@
 # Apple A12 Bionic chipset which is added in iPhone XS/XS Max/XR uses arm64e architecture.
 elseif(${CMAKE_SYSTEM_PROCESSOR} STREQUAL "arm64e")
   set(ARCH "aarch64")
+elseif (${CMAKE_SYSTEM_PROCESSOR} STREQUAL "s390x")
+  set(ARCH "s390x")
 elseif(${CMAKE_SYSTEM_PROCESSOR} MATCHES "^arm*")
   set(ARCH "arm")
 elseif(${CMAKE_SYSTEM_PROCESSOR} STREQUAL "mips")
```  

_**Note**: Add below code patch to file `/<source_root>/netty-tcnative/boringssl-static/target/boringssl-chromium-stable/include/openssl/base.h`  when `mvn install` fails with an error: `Unknown target CPU`_  

```bash                
@@ -114,6 +114,8 @@
 #define OPENSSL_32_BIT
 #elif defined(__myriad2__)
 #define OPENSSL_32_BIT
+#elif defined(__s390x__)
+#define OPENSSL_64_BIT
 #else
 // Note BoringSSL only supports standard 32-bit and 64-bit two's-complement,
 // little-endian architectures. Functions will not produce the correct answer
```  

#### 1.5) Set LD_LIBRARY_PATH
```shell
  export LD_LIBRARY_PATH=/<source_root>/netty-tcnative/openssl-dynamic/target/native-build/.libs/:$LD_LIBRARY_PATH  
```  

		   
### References:
http://netty.io/wiki/forked-tomcat-native.html  
https://github.com/netty/netty-tcnative  
