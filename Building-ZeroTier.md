# Building ZeroTier

_**Note:**_ These instructions are no longer maintained. Please refer [here](https://www.ibm.com/community/z/open-source-software/) for latest information.

The DRAFT instructions provided below specify the steps to build ZeroTier version 1.2.12 on Linux on IBM Z for following distributions:

* RHEL (7.4, 7.5, 7.6)
* SLES (12 SP4, 15)
* Ubuntu (16.04, 18.04)

_**General Notes:**_ 	 
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

#### Step 1: Install the Dependencies 

  ```bash
  export SOURCE_ROOT=/<source_root>/
  ```
  
* RHEL (7.4, 7.5, 7.6)
  ```bash
  sudo yum install gcc gcc-c++ make cmake wget tar bzip2 binutils-devel git patch iputils
  ```

    * Build GCC 7.3.0:  

      ```bash
      cd $SOURCE_ROOT/
      wget ftp://gcc.gnu.org/pub/gcc/releases/gcc-7.3.0/gcc-7.3.0.tar.gz  
      tar -xvzf gcc-7.3.0.tar.gz  
      cd gcc-7.3.0/  
      ./contrib/download_prerequisites  
      cd $SOURCE_ROOT/  
      mkdir gcc_build  
      cd gcc_build/  
      ../gcc-7.3.0/configure --prefix="/opt/gcc" --enable-shared --with-system-zlib --enable-threads=posix --enable-__cxa_atexit --enable-checking --enable-gnu-indirect-function --enable-languages="c,c++" --disable-bootstrap --disable-multilib  
      make  
      sudo make install  
      export PATH=/opt/gcc/bin:$PATH  
      sudo ln -sf /opt/gcc/bin/gcc /usr/bin/gcc
      export C_INCLUDE_PATH=/opt/gcc/lib/gcc/s390x-ibm-linux-gnu/7.3.0/include  
      export CPLUS_INCLUDE_PATH=/opt/gcc/lib/gcc/s390x-ibm-linux-gnu/7.3.0/include
      sudo ln -sf /opt/gcc/lib64/libstdc++.so.6.0.24 /lib64/libstdc++.so.6
      export LD_LIBRARY_PATH='/opt/gcc/$LIB'
      ```	

* SLES 12 SP4  
  ```bash
  sudo zypper install -y gcc gcc5 gcc5-c++ make git tar cmake wget binutils-devel patch bzip2 iputils
  sudo ln -sf /usr/bin/gcc-5 /usr/bin/gcc
  sudo ln -sf /usr/bin/g++-5 /usr/bin/g++
  sudo ln -sf /usr/bin/gcc /usr/bin/cc
  ```   	

* SLES 15  
  ```bash  
  sudo zypper install -y wget git tar make cmake gcc gcc-c++ binutils-devel patch which bzip2 iputils
  ```  
	
* Ubuntu (16.04, 18.04)
  ```bash
  sudo apt-get update  
  sudo apt-get install gcc gcc-5 g++ make git tar cmake wget patch binutils bzip2 iputils-ping
  ```  
  

#### Step 2: Download and Install ZeroTier
* Download ZeroTier source code
  ```bash
  cd $SOURCE_ROOT/
  git clone https://github.com/zerotier/ZeroTierOne.git
  cd ZeroTierOne
  git checkout 1.2.12
  ```

* Modify the file `include/ZeroTierOne.h` to add Architecture type for `enum ZT_Architecture`  

  * Create a patch file `$SOURCE_ROOT/ZeroTierOne/include/patch_ZeroTierOne.diff` with the following contents:  
  ```diff
  @@ -1038,7 +1038,8 @@ enum ZT_Architecture
  	ZT_ARCHITECTURE_SPARC64 = 12,
  	ZT_ARCHITECTURE_DOTNET_CLR = 13,
  	ZT_ARCHITECTURE_JAVA_JVM = 14,
  -	ZT_ARCHITECTURE_WEB = 15
  +	ZT_ARCHITECTURE_WEB = 15,
  +	ZT_ARCHITECTURE_S390X = 16
   };
  
   /**
  ```
  
  * Apply the patch file  
  ```bash  
  cd $SOURCE_ROOT/ZeroTierOne/include/
  patch ZeroTierOne.h < patch_ZeroTierOne.diff
  ```
  
* Modify the file `make-linux.mk` to determine system build architecture from compiler target for `s390x`  
  
  * Create a patch file `$SOURCE_ROOT/ZeroTierOne/patch_make-linux.diff` with the following contents: 
  ```diff
  @@ -205,6 +205,9 @@ ifeq ($(CC_MACH),mips64el)
  	ZT_ARCHITECTURE=6
  	override DEFS+=-DZT_NO_TYPE_PUNNING
   endif
  +ifeq ($(CC_MACH),s390x)
  +	ZT_ARCHITECTURE=16
  +endif
  
   # Fail if system architecture could not be determined
   ifeq ($(ZT_ARCHITECTURE),999)
  ```

  * Apply the patch file  
  ```bash  
  cd $SOURCE_ROOT/ZeroTierOne/
  patch make-linux.mk < patch_make-linux.diff
  ```  

* Build and Test ZeroTier  
  ```bash  
  cd $SOURCE_ROOT/ZeroTierOne
  make
  make selftest
  ./zerotier-selftest
  sudo make install
  export PATH=/usr/sbin:$PATH
  ```
  
#### Step 3:  Start ZeroTier Service
  ```bash
  zerotier-one -v
  sudo zerotier-one -d
  ```

## References
https://github.com/zerotier/ZeroTierOne

https://www.zerotier.com/

https://zerotier.atlassian.net/wiki/spaces/SD/pages/7110657/General+Help

https://zerotier.atlassian.net/wiki/spaces/SD/pages/7536656/Running+ZeroTier+in+a+Docker+Container