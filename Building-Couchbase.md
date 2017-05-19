# Building Couchbase

The instructions provided below specify the steps to build Couchbase version 4.6.2 on IBM z Systems for following distributions:

* RHEL (6.9, 7.1, 7.2, 7.3)
* SLES (11 SP4, 12, 12 SP1, 12 SP2)
* Ubuntu (16.04, 16.10)

_**General Notes:**_  

* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

#### Step 1 : Install the Dependencies

*	RHEL 6.9 
 
		sudo yum install autoconf automake bzip2-devel check-devel cmake curl expat-devel flex gcc gcc-c++ gettext-devel git java-1.7.1-ibm java-1.7.1-ibm-devel libcurl-devel libevent-devel libtool libxml2-devel libxslt-devel make ncurses-devel openssl-devel patch perl-devel pkgconfig openssl ruby-devel snappy-devel sqlite-devel subversion tar unixODBC unixODBC-devel vim wget xz xz-devel zlib-devel


*	RHEL (7.1 ,7.2, 7.3)
     
		sudo yum install autoconf automake bzip2-devel check-devel cmake curl flex gcc-c++ git java-1.7.1-ibm java-1.7.1-ibm-devel libcurl-devel libevent-devel libtool libxml2-devel libxslt-devel make ncurses-devel openssl openssl-devel pkgconfig ruby-devel snappy-devel sqlite-devel subversion tar unixODBC unixODBC-devel vim wget


*	SLES 11 SP4

		sudo zypper install autoconf automake bzip2 check-devel compat curl flex gawk gcc gcc-c++ gcc-z9 gcc48-c++ git java-1_7_1-ibm-devel libaio-devel libbz2-devel libcurl-devel libevent-devel libglib-2_0-0 libopenssl-devel libtool lksctp-tools-devel make m4 ncurses-devel openssl patch pkg-config python-devel python-xml sqlite3-devel subversion tar unixODBC unixODBC-devel vim wget xz xz-devel zip zlib-devel
		export CC=/usr/bin/gcc-4.8
		export CXX=/usr/bin/g++-4.8

    
*	SLES (12, 12 SP1, 12 SP2)

		sudo zypper install autoconf automake bzip2 check-devel cmake compat curl flex gcc gcc-c++ git java-1_7_1-ibm-devel libaio-devel libbz2-devel libcloog-isl4 libcurl-devel libevent-devel libglib-2_0-0 libmozjs-17_0 libopenssl-devel libstdc++-devel libtool libxml2-tools libxslt-tools lksctp-tools-devel make m4 ncurses-devel openssl patch pkg-config python-devel python-pyOpenSSL python-xml ruby2.1 snappy-devel sqlite3-devel subversion tar unixODBC unixODBC-devel vim wget which xz xz-devel zip zlib-devel
        
       
*	Ubuntu (16.04, 16.10)
 
		sudo apt-get update && sudo apt-get install autoconf automake check cmake curl flex gcc-4.8 git g++-4.8 libcloog-pplv4-dev libcurl4-openssl-dev libevent-dev libglib2.0-dev libmozjs-24-dev libncurses5-dev libsnappy-dev libssl-dev libtool libxml2-utils make openssl pkg-config python python-dev ruby sqlite3 subversion tar unixodbc unixodbc-dev vim wget xsltproc
		sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-4.8 40
		sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-4.8 40
		sudo update-alternatives --config gcc
		sudo update-alternatives --config g++


	Install java using the below link **(Ubuntu 16.04/16.10 Only)**
    
	Download the Java SDK 8 Installable package for Linux on z Systems 64-bit from [here](https://developer.ibm.com/javasdk/downloads/#tab_sdk8) and use the command below to install java  
		
		chmod +x ibm-java-s390x-sdk-8.0-4.2.bin
		sudo ./ibm-java-s390x-sdk-8.0-4.2.bin	
		export JAVA_HOME=<path_to_java_installation_directory>
		export PATH=$JAVA_HOME/bin:$PATH


*	For RHEL 6.9 and SLES 11 SP4, install following additional dependencies:

	* **gcc**(4.8.5) - RHEL 6.9 only
		
		```bash
		wget http://ftp.gnu.org/gnu/gcc/gcc-4.8.5/gcc-4.8.5.tar.gz
		tar -xzf gcc-4.8.5.tar.gz && cd gcc-4.8.5
		./contrib/download_prerequisites
		mkdir build && cd build/
		../configure --disable-multilib --disable-checking --enable-languages=c,c++ --enable-multiarch --enable-shared --enable-threads=posix --without-included-gettext --with-system-zlib --prefix=/usr/local
		make && sudo make install
		sudo ln -sv ../usr/local/bin/cpp /lib
		sudo ln -sv gcc /usr/local/bin/cc
		export CC=/usr/local/bin/s390x-ibm-linux-gnu-gcc
		export CXX=/usr/local/bin/s390x-ibm-linux-gnu-g++
		export LD_LIBRARY_PATH=/usr/local/lib64/:/usr/local/lib/:$LD_LIBRARY_PATH
		sudo /sbin/ldconfig
		gcc --version
		```

	* **git**(2.0.0) - RHEL 6.9 only
		
		```bash
		wget https://www.kernel.org/pub/software/scm/git/git-2.0.0.tar.gz  
		tar -xzf git-2.0.0.tar.gz && cd git-2.0.0
		./configure --prefix=/usr/local && make && sudo make install
		git --version
		```
     
	* **libevent**(2.0.22)
		
		```bash
		git clone https://github.com/couchbasedeps/libevent.git
		cd libevent && git checkout release-2.0.22-stable
		ACLOCAL="aclocal -I /usr/share/aclocal" autoreconf -if
		./autogen.sh && ./configure && make && sudo make install
		sudo cp /usr/local/lib/libevent*  /usr/local/lib64 (For RHEL 6.9 only)
		```
     
	* **snappy**(1.1.1) - SLES 11 SP4 only
		
		```bash
		git clone https://github.com/couchbasedeps/snappy.git
		cd snappy && git checkout 1.1.1
		./configure --prefix=/usr/local --enable-shared --disable-static --disable-dependency-tracking --disable-gtest
		make && sudo make install
		```

		
**Other dependencies**

*	To install Go 1.8+, please refer to the [Go](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go) recipe
  
  	_**Note:**_ Replace ```sudo ln gcc s390x-linux-gnu-gcc``` with ```sudo ln /usr/bin/gcc-4.8 /usr/bin/s390x-linux-gnu-gcc``` for SLES 11 SP4 and with ```sudo ln /usr/local/bin/s390x-ibm-linux-gnu-gcc /usr/bin/s390x-linux-gnu-gcc``` for RHEL 6.9


*	To install Python 2.7.12 (For RHEL and SLES (11 SP4, 12) only), follow the steps given below
     
	```bash
	cd /<source_root>/
	wget https://www.python.org/ftp/python/2.7.12/Python-2.7.12.tar.xz
	tar -xf Python-2.7.12.tar.xz
	cd Python-2.7.12
	./configure --prefix=/usr/local
	make && sudo make install
	sudo mv /usr/bin/python /usr/bin/python_old
	sudo ln -sf /usr/local/bin/python /usr/bin/
	python -V
	```    
	_**Note:** ```python -V``` should show ```2.7.12```._

  
*	To install CMake 3.5.2 (For RHEL and SLES only), follow the steps given below:
   
	```bash
	sudo ln -sf /usr/local/lib64/libstdc++.so.6 /usr/lib64/libstdc++.so.6 (For RHEL 6.9 only)
	cd /<source_root>/
	wget https://cmake.org/files/v3.5/cmake-3.5.2.tar.gz
	tar -xzf cmake-3.5.2.tar.gz
	cd cmake-3.5.2
	./configure --prefix=/usr/local
	make && sudo make install
	```
  
*	To install Glibc 2.23 (For Ubuntu 16.10 only), follow the steps given below
     
	```bash
	sudo apt-get install gawk
	cd /<source_root>/
	wget https://ftp.gnu.org/gnu/libc/glibc-2.23.tar.gz
	tar -xzf glibc-2.23.tar.gz && cd glibc-2.23
	mkdir build && cd build
	../configure --prefix=/usr/local --disable-sanity-checks
	make && sudo make install
	sudo mv /usr/bin/ldd /usr/bin/ldd_old
	sudo ln -sf /usr/local/bin/ldd /usr/bin/
	ldd --version
	```    
	_**Note:** ```ldd --version``` should show ```ldd (GNU libc) 2.23```. Glibc version >=2.24 generates errors while compiling V8 libraries with required configuration_
	

*	To install Erlang couchbase-watson, follow the steps given below:
   
	```bash
	cd /<source_root>/
	git clone https://github.com/couchbasedeps/erlang.git
	cd erlang && git checkout couchbase-watson
	./otp_build autoconf
	touch lib/debugger/SKIP lib/megaco/SKIP lib/observer/SKIP lib/wx/SKIP
	./configure --prefix=/usr/local --enable-smp-support --disable-hipe --disable-fp-exceptions CFLAGS="-fno-strict-aliasing -O3 -ggdb3 -DOPENSSL_NO_EC=1"
	make -j$(cat /proc/cpuinfo | grep processor | wc -l) && sudo make install
	```	 
  
*	To install Flatbuffers, follow the steps given below:
    	
	* Download the source code
		
		```bash
		cd /<source_root>/
		git clone https://github.com/google/flatbuffers
		cd flatbuffers && git checkout v1.5.0
		```
    	
	* Edit the file `include/flatbuffers/flatbuffers.h`

	```diff
	@@ -69,6 +69,7 @@
 
 	// The wire format uses a little endian encoding (since that's efficient for
 	// the common platforms).
	+#define FLATBUFFERS_LITTLEENDIAN 0
 	#if !defined(FLATBUFFERS_LITTLEENDIAN)
   	#if defined(__GNUC__) || defined(__clang__)
	#ifdef __BIG_ENDIAN__
	```

	* Install Flatbuffers 

		```bash
		cmake -G "Unix Makefiles"
		make && export PATH=$PATH:`pwd`
		sudo make install
		```
  
*	To install ICU 54.1, follow the steps given below:
  
	```bash
	cd /<source_root>/
	git clone https://github.com/couchbasedeps/icu4c.git
	cd icu4c/source && git checkout r54.1
	./configure --prefix=/usr/local --disable-extras --disable-layout --disable-tests --disable-samples
	make && sudo make install
	```
    
	* For RHEL/SLES
     
		```
		sudo cp /usr/local/lib/libicu*  /usr/local/lib64
		```
  
*	To install Jemalloc 4.3.1, follow the steps given below:
   
	```bash
	cd /<source_root>/
	git clone https://github.com/couchbasedeps/jemalloc.git
	cd jemalloc && git checkout 4.3.1
	autoconf configure.ac > configure
	chmod u+x configure
	CPPFLAGS=-I/usr/local/include ./configure --prefix=/usr/local --with-jemalloc-prefix=je_ --disable-cache-oblivious --disable-zone-allocator
	make build_lib_shared
	sudo make install_lib_shared install_include
	```
  
*	To install V8 5.2-couchbase libraries, follow the steps given below:
   
	```bash
	cd /<source_root>/
	git clone https://github.com/couchbasedeps/v8.git
	cd v8 && git checkout 5.2-couchbase
	make -j$(cat /proc/cpuinfo | grep processor | wc -l) s390x.release GYPFLAGS+="-Dcomponent=shared_library -Dv8_enable_backtrace=1 -Dv8_use_snapshot='true' -Dclang=0 -Dv8_use_external_startup_data=0 -Dv8_enable_i18n_support=0 -Dtest_isolation_mode=noop" PYTHONPATH=`pwd`/third_party/argparse-1.4.0 (For RHEL, SLES (12, 12 SP1, 12 SP2), and Ubuntu only)
	make -j$(cat /proc/cpuinfo | grep processor | wc -l) s390x.release GYPFLAGS+="-Dcomponent=shared_library -Dv8_enable_backtrace=1 -Dv8_use_snapshot='true' -Dclang=0 -Dv8_use_external_startup_data=0 -Dv8_enable_i18n_support=0 -Dtest_isolation_mode=noop" CC_host=/usr/bin/gcc-4.8 CXX_host=/usr/bin/g++-4.8 PYTHONPATH=`pwd`/third_party/argparse-1.4.0 (For SLES 11 SP4 only)
	sudo cp -vR include/* /usr/local/include/
	sudo chmod 644 /usr/local/include/libplatform/libplatform.h
	sudo chmod 644 /usr/local/include/v8*h
	```
    
	* For RHEL/SLES
    
		```
		sudo cp -v out/s390x.release/lib.target/libv8.so /usr/local/lib64/
		sudo chmod -f 755 /usr/local/lib64/libv8.so
		```
    
	* For Ubuntu
    
		```
		sudo cp -v out/s390x.release/lib.target/libv8.so /usr/local/lib/
		sudo chmod -f 755 /usr/local/lib/libv8.so
		```

		
#### Step 2 : Download the Repo tool

*	Download the Repo tool using cURL tool and ensure that it has execute permissions
        
	```bash
	cd /<source_root>/
	curl https://storage.googleapis.com/git-repo-downloads/repo > repo
	chmod a+x repo
	```	
            
#### Step 3 : Build, install and test Couchbase

*	Create a directory couchbase

	```bash
	mkdir -p /<source_root>/couchbase
	```
		
*	Clone the Couchbase 4.6.2 release using the the manifest file via Repo tool with the _init_ and _sync_ commands
	
	```bash
	cd /<source_root>/couchbase
	git config --global user.email your@email.addr
	git config --global user.name  your_name
	../repo init -u git://github.com/couchbase/manifest -m released/4.6.2.xml
	../repo sync
	```
		
*	Edit the following files
   
	1. `/<source_root>/couchbase/tlm/CMakeLists.txt`
	
 		```diff
		@@ -65,7 +65,7 @@ SET(COUCHBASE_SERVER_BUILD True CACHE BOOL "Indicating this is a server build")
 
 		# Try to download the prebuilt 3rd-party dependencies by default
 		IF (NOT DEFINED CB_DOWNLOAD_DEPS)
		-   SET(CB_DOWNLOAD_DEPS True
		+   SET(CB_DOWNLOAD_DEPS False 
        CACHE BOOL "Download prebuilt dependencies by default")
 		ENDIF (NOT DEFINED CB_DOWNLOAD_DEPS)
 
		@@ -99,7 +99,7 @@ INCLUDE(FindCouchbasePythonInterp)
 		INCLUDE(FindCouchbaseErlang)
 		INCLUDE(FindCouchbaseDtrace)
 		INCLUDE(FindCouchbaseGo)
		- INCLUDE(FindCouchbaseBreakpad)
		+ #INCLUDE(FindCouchbaseBreakpad)
 		INCLUDE(FindCouchbaseFlatbuffers)
 		INCLUDE(FindCouchbaseValgrind)
 		INCLUDE(CouchbaseCompilerOptions)
 		```
 	
 	2. `/<source_root>/couchbase/forestdb/src/arch.h`
	
 		```diff
		@@ -315,6 +315,10 @@
       	#define spin_unlock(arg) pthread_spin_unlock(arg)
       	#define spin_destroy(arg) pthread_spin_destroy(arg)
       	#define SPIN_INITIALIZER (spin_t)(1)
		+     #if defined(__s390x__)
		+        #undef SPIN_INITIALIZER
		+        #define SPIN_INITIALIZER (spin_t)(0)
		+     #endif
     	#endif
     	#ifndef mutex_t
       	// mutex
 		```
			             
	3. `/<source_root>/couchbase/couchstore/src/views/bin/couch_view_file_merger.c`

 		```diff
		@@ -35,7 +35,7 @@
     	MERGE_FILE_TYPE_ID_BTREE = 'i',
     	MERGE_FILE_TYPE_MAPREDUCE_VIEW = 'v',
     	MERGE_FILE_TYPE_SPATIAL = 's'
		- } merge_file_type_t;
		+ }; typedef unsigned char merge_file_type_t;


 		int main(int argc, char *argv[])
 		```

	4. `/<source_root>/couchbase/forestdb/utils/debug.cc`

 		```diff
		@@ -89,6 +89,8 @@ static void sigsegv_handler(int sig, siginfo_t *siginfo, void *context)
     	ucontext *u = (ucontext *)context;
 		#ifdef REG_RIP // Test if the Program Counter is 64 bits
     		unsigned char *pc = (unsigned char *)u->uc_mcontext.gregs[REG_RIP];
		+ #elif __s390x__
		+    unsigned char *pc = (unsigned char *)u->uc_mcontext.psw.addr;
 		#else // 32 bit machine, PC is stored in %eip register
     		unsigned char *pc = (unsigned char *)u->uc_mcontext.gregs[REG_EIP];
 		#endif // REG_RIP for 64-bit machines
 		```	
 		
	5. `/<source_root>/couchbase/platform/CMakeLists.txt`

	 	```diff
	 	@@ -147,7 +147,6 @@ ADD_LIBRARY(platform_so SHARED ${PLATFORM_FILES}
                             src/cbassert.c
                             src/checked_snprintf.cc
                             src/crc32c.cc
		- 		     src/crc32c_sse4_2.cc
                             src/crc32c_private.h
                             src/global_new_replacement.cc
                             src/processclock.cc
 	 	```

	6. `/<source_root>/couchbase/platform/include/platform/crc32c.h`
 
 		```diff
		@@ -39,7 +39,7 @@
 		// To fix will require refactoring to hide the X86 dependencies when
 		// built on another platform.
 		//
		- #if !defined(__x86_64__) && !defined(_M_X64) && !defined(_M_IX86)
		+ #if !defined(__x86_64__) && !defined(_M_X64) && !defined(_M_IX86) && !defined(__s390x__)
 		#error "crc32c requires X86 SSE4.2 for hardware acceleration"
 		#endif
 		```

	7. `/<source_root>/couchbase/platform/src/crc32c.cc `

	 	```diff
 		@@ -52,6 +52,7 @@
 		//
 
 		#include "platform/crc32c.h"
		+ #include <crc32-s390x.h>
 		#include "crc32c_private.h"
 
 		#include <stdint.h>
		@@ -60,7 +61,7 @@
 		// select header file for cpuid.
 		#if defined(WIN32)
 		#include <intrin.h>
		- #elif defined(__clang__) || defined(__GNUC__)
		+ #elif defined(__clang__) || defined(__GNUC__) && !defined(__s390x__)
 		#include <cpuid.h>
 		#endif
 
		@@ -367,10 +368,10 @@ extern uint32_t crc32c_hw(const uint8_t* buf, size_t len, uint32_t crc_in);
 		// If SSE4.2 is available then hardware acceleration is used.
 		//
 		crc32c_function setup_crc32c() {
		-    const uint32_t SSE42 = 0x00100000;
		+    //const uint32_t SSE42 = 0x00100000;
 
     		crc32c_function f = crc32c_sw;
		-
		+/*
 		#if defined(WIN32)
     		std::array<int, 4> registers = {{0,0,0,0}};
     		__cpuid(registers.data(), 1);
		@@ -382,7 +383,7 @@ crc32c_function setup_crc32c() {
     		if (registers[2] & SSE42) {
         		f = crc32c_hw;
     		}
		-
		+*/
     		return f;
 		}
 
		@@ -397,4 +398,4 @@ PLATFORM_PUBLIC_API
 		uint32_t crc32c (const uint8_t* buf, size_t len, uint32_t crc_in) {
     			return safe_crc32c(buf, len, crc_in);
 		}
		-}
		\ No newline at end of file
		+}
 		```

	8. `/<source_root>/couchbase/platform/tests/CMakeLists.txt`
 
 		```diff
 		@@ -6,7 +6,7 @@ ADD_SUBDIRECTORY(backtrace)
 		ADD_SUBDIRECTORY(base64)
 		ADD_SUBDIRECTORY(checked_snprintf)
 		ADD_SUBDIRECTORY(cjson)
		- ADD_SUBDIRECTORY(crc32)
		+ #ADD_SUBDIRECTORY(crc32)
 		ADD_SUBDIRECTORY(dirutils)
 		ADD_SUBDIRECTORY(gethrtime)
 		ADD_SUBDIRECTORY(gettimeofday)
 		```

	9. `/<source_root>/couchbase/goproj/src/github.com/couchbase/indexing/secondary/memdb/skiplist/skiplist.go `
 
 		```diff
		@@ -74,12 +74,13 @@ func NewWithConfig(cfg Config) *Skiplist {
        	}

        	if cfg.UseMemoryMgmt {
		-               s.freeNode = func(n *Node) {
		-                       if Debug {
		-                               debugMarkFree(n)
		-                       }
		-                       cfg.Free(unsafe.Pointer(n))
		-               }
		+                s.freeNode = func(*Node) {}
		+               //s.freeNode = func(n *Node) {
		+                       //if Debug {
		+                               //debugMarkFree(n)
		+                       //}
		+                       //cfg.Free(unsafe.Pointer(n))
		+       //      }
        	} else {
                	s.freeNode = func(*Node) {}
        	}
 		```

	10. `/<source_root>/couchbase/memcached/include/libgreenstack/Message.h`
 
 		```diff
		@@ -187,6 +187,7 @@ namespace Greenstack {
         /**
          * The flags in the message
          */
		+ #if !defined(__s390x__)
         struct Flags {
             bool response
                 : 1;
		@@ -203,6 +204,24 @@ namespace Greenstack {
             bool next
                 : 1;
         } flags;
		+#else
		+        struct Flags {
		+            bool next
		+                : 1;
		+            bool unassigned
		+                : 2;
		+            bool quiet
		+                : 1;
		+            bool more
		+                : 1;
		+            bool fence
		+                : 1;
		+            bool flexHeaderPresent
		+                : 1;
		+            bool response
		+                : 1;
		+        } flags;
		+ #endif

         /**
          * The flex header in the message
 		```
 	
 	11. `/<source_root>/couchbase/memcached/daemon/subdocument_validators.cc`
 
 		```diff
		@@ -210,7 +210,7 @@ subdoc_multi_validator(void* packet, const SubdocMultiCmdTraits traits)
 
     		if ((req->request.magic != PROTOCOL_BINARY_REQ) ||
         		(req->request.keylen == 0) ||
		-        (req->request.bodylen < minimum_body_len) ||
		+        (htonl(__bswap_32(req->request.bodylen)) < minimum_body_len) ||
         		(req->request.datatype != PROTOCOL_BINARY_RAW_BYTES)) {
         		return PROTOCOL_BINARY_RESPONSE_EINVAL;
     		}
 		```
 	
 	12. `/<source_root>/couchbase/ep-engine/src/couch-kvstore/couch-kvstore.cc`
 
 		```diff
		@@ -1433,7 +1433,7 @@ couchstore_error_t CouchKVStore::fetchDoc(Db *db, DocInfo *docinfo,
     	sized_buf metadata = docinfo->rev_meta;
     	uint32_t itemFlags = 0;
     	uint64_t cas = 0;
		-    time_t exptime = 0;
		+    uint32_t exptime = 0;
     	uint8_t ext_meta[EXT_META_LEN];
     	uint8_t ext_len = 0;
 
		@@ -1463,7 +1463,7 @@ couchstore_error_t CouchKVStore::fetchDoc(Db *db, DocInfo *docinfo,
 
     	if (metaOnly || (fetchDelete && docinfo->deleted)) {
         Item *it = new Item(docinfo->id.buf, (size_t)docinfo->id.size,
		-                            itemFlags, (time_t)exptime, NULL, docinfo->size,
		+                            itemFlags, exptime, NULL, docinfo->size,
                             ext_meta, ext_len, cas, docinfo->db_seq, vbId);
         if (docinfo->deleted) {
             it->setDeleted();
		@@ -1509,7 +1509,7 @@ couchstore_error_t CouchKVStore::fetchDoc(Db *db, DocInfo *docinfo,
                 }
 
                 Item *it = new Item(docinfo->id.buf, (size_t)docinfo->id.size,
		-                                    itemFlags, (time_t)exptime, valuePtr, valuelen,
		+                                    itemFlags, exptime, valuePtr, valuelen,
                                     ext_meta, ext_len, cas, docinfo->db_seq, vbId,
                                     docinfo->rev_seq);
 
		@@ -1641,7 +1641,7 @@ int CouchKVStore::recordDbDump(Db *db, DocInfo *docinfo, void *ctx) {
     	Item *it = new Item((void *)key.buf,
                         		key.size,
                         		itemflags,
		-                        (time_t)exptime,
		+                        exptime,
                         		valuePtr, valuelen,
                         		ext_meta, ext_len,
                         		cas,
 		```


*	Replace Boltdb package

	```bash
	cd ./godeps/src/github.com/
	mv boltdb boltdb_ORIG
	mkdir boltdb
	cd boltdb
	git clone https://github.com/boltdb/bolt.git
	cd bolt/
	git checkout v1.3.0
	```
  	
*	Add the  s390x crc32 support to the source code.

	```
	git clone https://github.com/linux-on-ibm-z/crc32-s390x
	cd crc32-s390x
	export CC=/usr/bin/gcc (For RHEL 6.9 and SLES 11 SP4 only)
	export CC=/usr/bin/gcc-5 (For Ubuntu 16.04 only)
	export CC=/usr/bin/gcc-6 (For Ubuntu 16.10 only)
	make && sudo cp crc32-s390x.h /usr/local/include/
	```
    
	* For RHEL/SLES
    	
		```
		sudo cp libcrc32_s390x.a /usr/local/lib64/
		```
    
	* For Ubuntu
    
		```
		sudo cp libcrc32_s390x.a /usr/local/lib/
		```
   	 	
*	Set environment variables
  
	```bash
	export CB_MULTI_GO=0
	export CC=/usr/local/bin/s390x-ibm-linux-gnu-gcc (For RHEL 6.9 only)
	export CC=/usr/bin/gcc-4.8 (For SLES 11 SP4 only)
	```

*	Install go tool yacc
 
	```bash
	export GOPATH=$HOME/go
	go get -u golang.org/x/tools/cmd/goyacc
	sudo cp $HOME/go/bin/goyacc /usr/local/go/pkg/tool/linux_s390x/
	sudo chown root:root /usr/local/go/pkg/tool/linux_s390x/goyacc
	sudo chmod -f 755 /usr/local/go/pkg/tool/linux_s390x/goyacc
	sudo ln -sf /usr/local/go/pkg/tool/linux_s390x/goyacc /usr/local/go/pkg/tool/linux_s390x/yacc
	```	

*	Run the make command and start the building procedure
 
	```bash
	cd /<source_root>/couchbase/
	make
	```		
   	
*	Run the test cases using ctest tool

	```bash
	cd /<source_root>/couchbase/build/
	ctest
	```    
	_***Note**: There are some test case failures, which are also observed on Intel x86 VM. These failures can be ignored.*_


#### Step 5 : Start the server
			
*	Use the below command to start Couchbase Server

		/<source_root>/couchbase/install/bin/couchbase-server -- -noinput &
		
	You can view the Couchbase UI at   `http://hostname:8091`           
      


##### References:
http://www.couchbase.com/nosql-databases/couchbase-server
