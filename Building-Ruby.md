# Building Ruby

Below versions of Ruby are available in respective distributions at the time of creation of these build instructions:

*    RHEL 6.9 has `1.8.7.374`
*    RHEL (7.1, 7.2, 7.3, 7.4) has `2.0.0.648`
*    SLES 12 has `2.1-1.6`
*    SLES (12 SP1, 12 SP2, 12 SP3) has `2.1.9p490`  
*    SLES 11 SP4 has `1.8.7.p357`
*    Ubuntu 16.04 has `	2.3.1-2`
*    Ubuntu (17.04, 17.10) has `2.3.3`

The instructions provided below specify the steps to build Ruby version 2.5.0 on Linux on IBM Z following distributions:
*    RHEL (6.9, 7.1, 7.2, 7.3, 7.4)
*    SLES (11 SP4, 12, 12 SP1, 12 SP2, 12 SP3)
*    Ubuntu (16.04, 17.04, 17.10)
 


_**General Notes:**_

*  _When following the steps below please use a standard permission user unless otherwise specified._

*  _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._


### 1.   Install dependencies

* RHEL 6.9
    
  ```sh
  sudo yum install bison openssl-devel libyaml-devel libffi-devel readline-devel zlib-devel gdbm-devel ncurses-devel tcl-devel tk-devel sqlite-devel gcc make wget tar bzip2 svn subversion gcc-c++ binutils-devel
  ```


* RHEL (7.1, 7.2, 7.3, 7.4)
    
  ```sh
  sudo yum install bison flex openssl-devel libyaml-devel libffi-devel readline-devel zlib-devel gdbm-devel ncurses-devel tcl-devel tk-devel sqlite-devel gcc make wget tar
  ```

* SLES (12, 12 SP1, 12 SP2, 12 SP3)
    
  ```
  sudo zypper install bison flex libopenssl-devel libyaml-devel libffi48-devel readline-devel zlib-devel gdbm-devel ncurses-devel tcl-devel tk-devel sqlite3-devel gcc make wget tar
  ```
* SLES 11 SP4 

  ```
  sudo zypper install bison libopenssl-devel libffi-devel readline-devel zlib-devel gdbm-devel ncurses-devel tcl-devel tk-devel sqlite3-devel gcc make awk wget tar bzip2 subversion gcc-c++ binutils-devel ncurses patch zlib git unzip openssl-devel automake autoconf libtool net-tools libxslt-devel libbz2-devel xz
  ```
* Ubuntu (16.04, 17.04, 17.10)

  ```
  sudo apt-get install -y gcc make wget tar bzip2 subversion bison flex openssl
  ``` 
	
 * Install GCC 4.8.2 (For RHEL 6.9 and SLES11-SP4)
   ```bash
   cd /<source_root>/
   wget http://ftp.gnu.org/gnu/gcc/gcc-4.8.2/gcc-4.8.2.tar.bz2
   tar xvf gcc-4.8.2.tar.bz2
   cd gcc-4.8.2
   ./contrib/download_prerequisites
   mkdir /<source_root>/gccbuild
   cd /<source_root>/gccbuild
   ../gcc-4.8.2/configure  --prefix="/opt/gcc"  --enable-shared --with-system-zlib --enable-threads=posix  --enable-__cxa_atexit --enable-checking --enable-gnu-indirect-function  --enable-languages="c,c++" --disable-bootstrap --disable-multilib
   make all
   sudo make install
   export PATH=/opt/gcc/bin:$PATH
   export LD_LIBRARY_PATH=/opt/gcc/lib64:/opt/gcc/lib:$LD_LIBRARY_PATH
   sudo mv /usr/bin/gcc /usr/bin/gcc.bkup
   sudo ln -s /opt/gcc/bin/gcc /usr/bin/gcc
   gcc --version
   ```
 
 * Build openssl (For SLES11-SP4)
   ```bash
   cd /<source_root>/
   wget ftp://ftp.openssl.org/source/old/1.0.2/openssl-1.0.2.tar.gz
   tar -xf openssl-1.0.2.tar.gz
   cd openssl-1.0.2	 
   ./config --prefix=/usr --openssldir=/usr/local/openssl shared
   make
   sudo make install
   openssl version
   ```
	
 * Build curl (For SLES11-SP4)
   ```bash
   cd /<source_root>/
   sudo rm -rf curl
   git clone git://github.com/curl/curl.git
   cd curl
   git checkout curl-7_52_1
   ./buildconf 
   ./configure --prefix=/usr/local --with-ssl --disable-shared
   make && sudo make install
   export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/lib64
   export PATH=/usr/local/bin:$PATH
   ```
   
 * Generate ca-bundle.crt for curl (For SLES11-SP4)
   ```bash
   echo insecure >> $HOME/.curlrc
   wget https://raw.githubusercontent.com/curl/curl/curl-7_53_0/lib/mk-ca-bundle.pl
   perl mk-ca-bundle.pl -k
   export SSL_CERT_FILE=`pwd`/ca-bundle.crt
   rm  $HOME/.curlrc
   ```
   
	
### 2. Download Ruby 2.5.0 source code 

 ```sh
 cd /<source_root>/
 wget http://cache.ruby-lang.org/pub/ruby/2.5/ruby-2.5.0.tar.gz
 tar zxf ruby-2.5.0.tar.gz
 cd ruby-2.5.0
 ```

### 3. Configure and build Ruby 2.5.0
 ```sh
 ./configure
 make
 ```
 
### 4. Configure and build Ruby 2.5.0 (For SLES11-SP4 Only)
 ```sh
 ./configure LDFLAGS='-L/<source_root>/openssl' --with-openssl-include=/<source_root>/openssl/include --with-openssl-dir=/usr/
 make
 ```

### 5. Install Ruby 2.5.0
 ```sh
 sudo -E make install
 ```
   _**Note:** Add `/usr/local/bin` to PATH environment variable if not already present_

### 6. Test the results (optional) 
 ```sh
 make test
 ```
   _**Note:** The tests should not report any failures_


### 7. Verify Ruby 2.5.0
 ```
 ruby -v
 gem env
 ```
   _**Note:** Rubygems support is contained as part of this build, so `gem env` should work_

## References

https://github.com/ruby/ruby  
http://www.ruby-lang.org  
http://www.ruby-lang.org/en/downloads  
http://en.wikipedia.org/wikiRubyGems  
