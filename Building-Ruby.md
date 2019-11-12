# Building Ruby

Below versions of Ruby are available in respective distributions at the time of creation of these build instructions:

*    RHEL 6.10 has `1.8.7.374`
*    RHEL (7.5, 7.6, 7.7) has `2.0.0.648`
*    RHEL 8.0 has `2.5.3`
*    SLES 12 SP4 has `2.1-2.1.9`  
*    SLES (15, 15 SP1) has `2.5-1.21`  
*    Ubuntu 16.04 has `2.3.1`
*    Ubuntu (18.04, 19.04) has `2.5.1`
*    Ubuntu 19.10 has `2.5.5`

The instructions provided below specify the steps to build Ruby version 2.6.5 on Linux on IBM Z following distributions:
*    RHEL (6.10, 7.5, 7.6, 7.7, 8.0)
*    SLES (12 SP4, 15, 15 SP1)
*    Ubuntu (16.04, 18.04, 19.04, 19.10)


_**General Notes:**_

*  _When following the steps below please use a standard permission user unless otherwise specified._

*  _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

### 1.  Build using script

If you want to build Ruby using manual steps, go to STEP 2.

Use the following commands to build Ruby using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Ruby). Please make sure you have wget installed.
    
```
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Ruby/2.6.3/build_ruby.sh

# Build Ruby
bash build_ruby.sh   [Provide -t option for executing build with tests]

```	
	
If the build completes successfully, go to STEP 7. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

### 2.   Install dependencies
  ```
  export SOURCE_ROOT=/<source_root>/
  ```  

* RHEL 6.10
    
  ```
  sudo yum install -y bison flex openssl-devel libyaml-devel libffi-devel readline-devel zlib-devel gdbm-devel ncurses-devel tcl-devel tk-devel sqlite-devel gcc make wget tar bzip2 svn
  ```

* RHEL (7.5, 7.6, 7.7, 8.0)
    
  ```
  sudo yum install -y bison flex openssl-devel libyaml-devel libffi-devel readline-devel zlib-devel gdbm-devel ncurses-devel tcl-devel tk-devel sqlite-devel gcc make wget tar
  ```
  
* SLES 12 SP4
    
  ```
  sudo zypper install -y bison flex libopenssl-devel libyaml-devel libffi48-devel readline-devel zlib-devel gdbm-devel ncurses-devel tcl-devel tk-devel sqlite3-devel gcc make wget tar
  ```  

* SLES 15

  ```
  sudo zypper install -y bison flex libopenssl-devel libyaml-devel libffi-devel readline-devel zlib-devel gdbm-devel ncurses-devel tcl-devel tk-devel sqlite3-devel gcc make wget tar
  ```  
  
* SLES 15 SP1

  ```
  sudo zypper install -y bison flex libopenssl-devel libyaml-devel libffi-devel readline-devel zlib-devel gdbm-devel ncurses-devel tcl-devel tk-devel sqlite3-devel gcc make wget tar gawk gzip
  ```  
  
* Ubuntu (16.04, 18.04, 19.04, 19.10)

  ```
  sudo apt-get install -y gcc make wget tar bzip2 subversion bison flex openssl
  ``` 
  
	
### 3. Download Ruby 2.6.5 source code 

 ```
 cd $SOURCE_ROOT
 wget http://cache.ruby-lang.org/pub/ruby/2.6/ruby-2.6.5.tar.gz
 tar zxf ruby-2.6.5.tar.gz
 cd ruby-2.6.5
 ```

### 4. Configure and build Ruby 2.6.5
 ```
 ./configure
 make
 ```

### 5. Install Ruby 2.6.5
 ```
 sudo -E make install
 ```
   _**Note:** Add `/usr/local/bin` to PATH environment variable if not already present_

### 6. Test the results (optional) 
 ```
 make test
 ```
   _**Note:** The tests should not report any failures_


### 7. Verify Ruby 2.6.5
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
