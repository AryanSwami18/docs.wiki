# Building XMLSec

Below versions of XMLSec are available in respective distributions:

*    RHEL 6.9 has `1.2.20`
*    RHEL (7.1, 7.2, 7.3, 7.4)   has `1.2.20`
*    Ubuntu (16.04, 16.10, 17.04) has `1.2.20`

The instructions provided below specify the steps to build XMLSec 1.2.25 on Linux on IBM Z for following distributions:  

*	RHEL (6.9, 7.1, 7.2, 7.3, 7.4)  
*	SLES (11-SP4, 12, 12 SP1, 12 SP2)  
*	Ubuntu (16.04, 16.10, 17.04)


_**General Notes:**_ 

 * _When following the steps below please use a standard permission user unless otherwise specified._
	 
 * _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it_

## Step 1: Building and Installing XMLSec

#### 1) Install dependencies

*	RHEL 6.9
  
    ```shell
    sudo yum install tar wget git make libtool libtool-ltdl-devel python-devel libgcrypt-devel
    ```

*	RHEL (7.1, 7.2, 7.3, 7.4)

    ```shell
    sudo yum install git make libtool libxslt-devel libtool-ltdl-devel    
    ```
    
*    SLES 11-SP4 
    
     ```shell
     sudo zypper install tar pkg-config autoconf automake git-core gcc make libtool libxslt-devel awk wget python-devel 
     ```

*   SLES (12, 12-SP1, 12-SP2)
    ```shell
    sudo zypper install git-core gcc make libtool libxslt-devel libopenssl-devel
    ```

*  Ubuntu (16.04, 16.10, 17.04) 
   ```shell
   sudo apt-get update
   sudo apt-get install git make libtool libtool-bin libxslt1-dev autoconf libxmlsec1-dev
    ```

#### 2) Higher versions of libraries 'libxml2' and 'libxslt' are required. Hence, build them from source

   * For RHEL 6.9 and SLES11-SP4
    
   ```shell
    cd /<source_root>/
    wget http://xmlsoft.org/sources/libxml2-2.9.4.tar.gz
    tar xzvf libxml2-2.9.4.tar.gz
    cd libxml2-2.9.4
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
     cd /<source_root>/
     git clone https://github.com/lsh123/xmlsec.git
     cd xmlsec
     git checkout xmlsec-1_2_25
   ```
  
#### 4) Generate and then run the configuration

   RHEL 6.9
    
   ```
     ./autogen.sh --with-libxml=/usr/local/lib/ --with-libxslt=/usr/local/lib/
   ```
      
   RHEL (7.1, 7.2, 7.3, 7.4), SLES (12, 12-SP1, 12-SP2) and Ubuntu (16.04, 16.10, 17.04)
   ```  
     ./autogen.sh
   ```
   SLES 11-SP4
   
   ```
	 ./autogen.sh --with-libxml=/usr/local/lib/ 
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

  e.g. `export LD_LIBRARY_PATH=/usr/local/lib`

   ```shell
    xmlsec1: error while loading shared libraries: libxmlsec1.so.1: cannot open shared object file: No such file or directory
   ``` 
   or
   ```shell
    xmlsec1: symbol lookup error: xmlsec1: undefined symbol: xmlSecGetDefaultCrypto
   ```
  
### References:
  https://github.com/GNOME/xmlsec