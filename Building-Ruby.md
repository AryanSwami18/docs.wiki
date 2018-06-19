# Building Ruby

Below versions of Ruby are available in respective distributions at the time of creation of these build instructions:

*    RHEL 6.9 has `1.8.7.374`
*    RHEL (7.3, 7.4, 7.5) has `2.0.0.648`
*    SLES 11 SP4 has `1.8.7.p357-0.9.19.1`
*    SLES 12 SP3 has `2.1-1.6`  
*    Ubuntu 16.04 has `2.3.0+1`
*    Ubuntu 18.04 has `2.5.1`

The instructions provided below specify the steps to build Ruby version 2.5.1 on Linux on IBM Z following distributions:
*    RHEL (6.9, 7.3, 7.4, 7.5)
*    SLES (11 SP4, 12 SP3)
*    Ubuntu 16.04


_**General Notes:**_

*  _When following the steps below please use a standard permission user unless otherwise specified._

*  _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._


### 1.   Install dependencies

* RHEL 6.9
    
  ```sh
  sudo yum install -y bison flex openssl-devel libyaml-devel libffi-devel readline-devel zlib-devel gdbm-devel ncurses-devel tcl-devel tk-devel sqlite-devel gcc make wget tar bzip2 svn
  ```


* RHEL (7.3, 7.4, 7.5)
    
  ```sh
  sudo yum install bison flex openssl-devel libyaml-devel libffi-devel readline-devel zlib-devel gdbm-devel ncurses-devel tcl-devel tk-devel sqlite-devel gcc make wget tar
  ```

* SLES 11 SP4 

  ```sh
  sudo zypper install -y bison flex libopenssl-devel libffi-devel readline-devel zlib-devel gdbm-devel ncurses-devel tcl-devel tk-devel sqlite3-devel gcc make awk wget tar bzip2 subversion
  ```
* SLES 12 SP3
    
  ```sh
  sudo zypper install bison flex libopenssl-devel libyaml-devel libffi48-devel readline-devel zlib-devel gdbm-devel ncurses-devel tcl-devel tk-devel sqlite3-devel gcc make wget tar
  ```
* Ubuntu 16.04

  ```sh
  sudo apt-get install -y gcc make wget tar bzip2 subversion bison flex openssl
  ``` 
 
 * Build openssl (For SLES11-SP4)
   ```sh
   cd /<source_root>/
   git clone git://github.com/openssl/openssl.git
   cd openssl
   git checkout OpenSSL_1_1_0
   ./config --prefix=/usr --openssldir=/usr/local/openssl shared
   make
   sudo make install
   openssl version
   ```
   
	
### 2. Download Ruby 2.5.1 source code 

 ```sh
 cd /<source_root>/
 wget http://cache.ruby-lang.org/pub/ruby/2.5/ruby-2.5.1.tar.gz
 tar zxf ruby-2.5.1.tar.gz
 cd ruby-2.5.1
 ```

### 3. Configure and build Ruby 2.5.1
 ```sh
 ./configure
 make
 ```

### 4. Install Ruby 2.5.1
 ```sh
 sudo -E make install
 ```
   _**Note:** Add `/usr/local/bin` to PATH environment variable if not already present_

### 5. Test the results (optional) 
 ```sh
 make test
 ```
   _**Note:** The tests should not report any failures_


### 6. Verify Ruby 2.5.1
 ```sh
 ruby -v
 gem env
 ```
   _**Note:** Rubygems support is contained as part of this build, so `gem env` should work_

## References

https://github.com/ruby/ruby  
http://www.ruby-lang.org  
http://www.ruby-lang.org/en/downloads  
http://en.wikipedia.org/wikiRubyGems  
