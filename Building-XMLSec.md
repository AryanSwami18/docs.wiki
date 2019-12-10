# Building XMLSec

Below versions of XMLSec are available in respective distributions:

*    RHEL (6.10, 7.5, 7.6, 7.7) has `1.2.20`
*    RHEL 8.0 has `1.2.25`
*    SLES (12 SP4, 15, 15 SP1) has `1.2.26`
*    Ubuntu 16.04 has `1.2.20`
*    Ubuntu 18.04 has `1.2.25`
*    Ubuntu 19.04 has `1.2.27-2`
*    Ubuntu 19.10 has `1.2.28`

The instructions provided below specify the steps to build XMLSec 1.2.29 on Linux on IBM Z for following distributions:  

*	RHEL (6.10, 7.5, 7.6, 7.7, 8.0)
*	SLES (12 SP4, 15, 15 SP1)
*	Ubuntu (16.04, 18.04, 19.04, 19.10)


_**General Notes:**_ 

 * _When following the steps below please use a standard permission user unless otherwise specified._
	 
 * _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it_

## Step 1: Building and Installing XMLSec

#### 1) Install dependencies

*	RHEL 6.10
  
    ```shell
    sudo yum install tar wget git make libtool libtool-ltdl-devel python-devel bzip2
    ```

*	RHEL (7.5, 7.6, 7.7, 8.0)

    ```shell
    sudo yum install git make libtool libxslt-devel libtool-ltdl-devel    
    ```
    
*   SLES (12 SP4, 15, 15 SP1)
    ```shell
    sudo zypper install git-core gcc make libtool libxslt-devel libopenssl-devel
    ```

*  Ubuntu (16.04, 18.04, 19.04, 19.10)
   ```shell
   sudo apt-get update
   sudo apt-get install git make libtool libxslt1-dev autoconf libssl-dev libtool-bin pkg-config
    ```

#### 2) Higher versions of libraries 'libgpg-error', 'libgcrypt', 'libxml2' and 'libxslt' are required. (RHEL 6.10 Only)

   *  libgpg-error
   
   ```shell
   cd /<source_root>/
   wget https://www.gnupg.org/ftp/gcrypt/libgpg-error/libgpg-error-1.31.tar.bz2
   tar -xvf libgpg-error-1.31.tar.bz2
   cd libgpg-error-1.31
   ./configure --prefix=/usr && make && sudo make install
   ```
   *  libgcrypt
   
   ```shell
   cd /<source_root>/
   wget https://www.gnupg.org/ftp/gcrypt/libgcrypt/libgcrypt-1.8.3.tar.bz2
   tar -xvf libgcrypt-1.8.3.tar.bz2
   cd libgcrypt-1.8.3
   ./configure --prefix=/usr && make && sudo make install   
   ```
   
   * libxml2
    
   ```shell
    cd /<source_root>/
    wget http://xmlsoft.org/sources/libxml2-2.9.8.tar.gz
    tar xzvf libxml2-2.9.8.tar.gz
    cd libxml2-2.9.8
    ./configure && make && sudo make install
   ```
    
   * libxslt 
	
   ```shell
	cd /<source_root>/
    wget http://xmlsoft.org/sources/libxslt-1.1.29.tar.gz
    tar zxvf libxslt-1.1.29.tar.gz
    cd libxslt-1.1.29
    ./configure && make && sudo make install
   ```
 
#### 3) Get the source code
   ```shell
     export LD_LIBRARY_PATH=/usr/local/lib:/usr/lib:/usr/lib64:$LD_LIBRARY_PATH  # Only for RHEL 6.10
	 export LD_LIBRARY_PATH=/usr/local/lib:$LD_LIBRARY_PATH
     cd /<source_root>/
     git clone git://github.com/lsh123/xmlsec.git
     cd xmlsec
     git checkout xmlsec-1_2_29
   ```
  
#### 4) Generate and then run the configuration

   RHEL 6.10
    
   ```
     ./autogen.sh --with-libxml=/usr/local/ --with-libxslt=/usr/local/
   ```
      
   RHEL (7.x and 8.x), SLES and Ubuntu 
   ```  
     ./autogen.sh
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
   
### References:
  https://www.aleksey.com/xmlsec/  
  https://github.com/lsh123/xmlsec  
  
