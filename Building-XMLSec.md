# Building XMLSec

Below versions of XMLSec are available in respective distributions:

*    RHEL (6.9, 7.3, 7.4, 7.5) has `1.2.20`
*    Ubuntu 16.04 has `1.2.20`
*    Ubuntu 18.04 has `1.2.25`

The instructions provided below specify the steps to build XMLSec 1.2.26 on Linux on IBM Z for following distributions:  

*	RHEL (6.9, 7.3, 7.4, 7.5)  
*	SLES (11 SP4, 12 SP3)  
*	Ubuntu (16.04, 18.04)


_**General Notes:**_ 

 * _When following the steps below please use a standard permission user unless otherwise specified._
	 
 * _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it_

## Step 1: Building and Installing XMLSec

#### 1) Install dependencies

*	RHEL 6.9
  
    ```shell
    sudo yum install tar wget git make libtool libtool-ltdl-devel python-devel bzip2
    ```

*	RHEL (7.3, 7.4, 7.5)

    ```shell
    sudo yum install git make libtool libxslt-devel libtool-ltdl-devel    
    ```
    
*    SLES 11 SP4 
    
     ```shell
     sudo zypper install tar pkg-config autoconf automake git-core gcc make libtool awk wget python-devel 
     ```

*   SLES (12 SP3)
    ```shell
    sudo zypper install git-core gcc make libtool libxslt-devel libopenssl-devel
    ```

*  Ubuntu (16.04, 18.04) 
   ```shell
   sudo apt-get update
   sudo apt-get install git make libtool libtool-bin libxslt1-dev autoconf libxmlsec1-dev
    ```

#### 2) Higher versions of libraries 'libgpg-error', 'libgcrypt', 'libxml2' and 'libxslt' are required. Hence, build them from source

   * For RHEL 6.9 and SLES 11 SP4
   
   ```shell
   cd /<source_root>/
   wget https://www.gnupg.org/ftp/gcrypt/libgpg-error/libgpg-error-1.31.tar.bz2
   tar -xvf libgpg-error-1.31.tar.bz2
   cd libgpg-error-1.31
   ./configure --prefix=/usr && make && sudo make install
   ```
   * For RHEL 6.9 and SLES 11 SP4
   
   ```shell
   cd /<source_root>/
   wget https://www.gnupg.org/ftp/gcrypt/libgcrypt/libgcrypt-1.8.3.tar.bz2
   tar -xvf libgcrypt-1.8.3.tar.bz2
   cd libgcrypt-1.8.3
   ./configure --prefix=/usr && make && sudo make install
   export LD_LIBRARY_PATH=/usr/lib
   ```
   
   * For RHEL 6.9 and SLES 11 SP4
    
   ```shell
    cd /<source_root>/
    wget http://xmlsoft.org/sources/libxml2-2.9.8.tar.gz
    tar xzvf libxml2-2.9.8.tar.gz
    cd libxml2-2.9.8
    ./configure && make && sudo make install
   ```
    
   * For RHEL 6.9 
	
   ```shell
	cd /<source_root>/
    wget http://xmlsoft.org/sources/libxslt-1.1.29.tar.gz
    tar zxvf libxslt-1.1.29.tar.gz
    cd libxslt-1.1.29
    ./configure && make && sudo make install
   ```
 
#### 3) Get the source code
   ```shell
     export LD_LIBRARY_PATH=/usr/local/lib:/usr/lib:/usr/lib64
     cd /<source_root>/
     git clone git://github.com/lsh123/xmlsec.git
     cd xmlsec
     git checkout xmlsec-1_2_26
   ```
  
#### 4) Generate and then run the configuration

   RHEL 6.9
    
   ```
     ./autogen.sh --with-libxml=/usr/local/ --with-libxslt=/usr/local/
   ```
      
   RHEL (7.3, 7.4, 7.5), SLES (12 SP3) and Ubuntu (16.04, 18.04)
   ```  
     ./autogen.sh
   ```
   SLES 11 SP4
   
   ```
	 ./autogen.sh --with-libxml=/usr/local
   ```   
  
#### 5) Build and (_optionally_) test

   ```shell
     make
     make check
   ```
#### 6) Install XMLSec and verify the installation

   ```shell
     sudo make install
     xmlsec1 --version
   ```
  
   _**Note:**_ If the following error is shown, set the environment variable "LD_LIBRARY_PATH" to path of XMLSec binaries

  e.g. `export LD_LIBRARY_PATH=/usr/local/lib:$LD_LIBRARY_PATH`

   ```shell
    xmlsec1: error while loading shared libraries: libxmlsec1.so.1: cannot open shared object file: No such file or directory
   ``` 
   or
   ```shell
    xmlsec1: symbol lookup error: xmlsec1: undefined symbol: xmlSecGetDefaultCrypto
   ```
  
### References:
  https://github.com/GNOME/xmlsec