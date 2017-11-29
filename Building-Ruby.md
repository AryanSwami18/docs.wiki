# Building Ruby

Below versions of Ruby are available in respective distributions at the time of creation of these build instructions:

*    RHEL 6.9 has `1.8.7p374`
*    RHEL 7.1 has `2.0.0p598`
*    RHEL (7.2, 7.3) has `2.0.0.648`
*    SLES 12 has `2.1-1.6`
*    SLES (12 SP1, 12 SP2) has `2.1.2-12.3`  
*    SLES 12 SP3 has `2.1.9p490`
*    SLES 11 SP4 has `1.8.7p357`
*    Ubuntu (16.04) has `2.3.1p112`

The instructions provided below specify the steps to build Ruby version 2.4.2 on Linux on IBM Z following distributions:
*    RHEL (6.9, 7.1, 7.2, 7.3, 7.4)
*    SLES (11 SP4, 12, 12 SP1, 12 SP2, 12 SP3)
*    Ubuntu (16.04, 17.04)
 


_**General Notes:**_

*  _When following the steps below please use a standard permission user unless otherwise specified._

*  _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._


### 1.   Install dependencies

* RHEL 6.9
    
  ```sh
  sudo yum install bison flex openssl-devel libyaml-devel libffi-devel readline-devel zlib-devel gdbm-devel ncurses-devel tcl-devel tk-devel sqlite-devel gcc make wget tar bzip2 svn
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
  sudo zypper install bison flex libopenssl-devel libffi-devel readline-devel zlib-devel gdbm-devel ncurses-devel tcl-devel tk-devel sqlite3-devel gcc make awk wget tar bzip2 subversion
  ```
* Ubuntu (16.04, 17.04)

  ```
  sudo apt-get install -y gcc make wget tar bzip2 subversion bison flex openssl
  ``` 
	
### 2. Download Ruby 2.4.2 source code 

 ```sh
 cd /<source_root>/
 wget http://cache.ruby-lang.org/pub/ruby/ruby-2.4.2.tar.gz
 tar zxf ruby-2.4.2.tar.gz
 cd ruby-2.4.2
 ```

### 3. Configure and build Ruby 2.4.2
 ```sh
 ./configure
 make
 ```

### 4. Install Ruby 2.4.2
 ```sh
 sudo -E make install
 ```
   _**Note:** Add `/usr/local/bin` to PATH environment variable if not already present_

### 5. Test the results (optional) 
 ```sh
 make test
 ```
   _**Note:** The tests should not report any failures_


### 6. Verify Ruby 2.4.2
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
