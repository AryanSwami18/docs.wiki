# Building Ruby

**ATTENTION: Please note that the verified version of this package is currently using an older version of log4j which has the security vulnerabilities. Please see [here](https://logging.apache.org/log4j/2.x/security.html) for more details.**

Below versions of Ruby are available in respective distributions at the time of creation of these build instructions:

*    RHEL (7.8, 7.9) have `2.0.0.648`
*    RHEL (8.2, 8.4) have `2.5.9`
*    SLES 12 SP5  has `2.1-1.6`
*    SLES 15 SP2,15 SP3 has `2.5-1.21`
*    Ubuntu 18.04 has `2.5.1`
*    Ubuntu 20.04 has `2.7.0`
*    Ubuntu 21.04 has `2.7.2`
*    Ubuntu 21.10 has `2.7.2`

The instructions provided below specify the steps to build Ruby version 3.0.2 on Linux on IBM Z following distributions:
*    RHEL (7.8, 7.9, 8.2, 8.4)
*    SLES (12 SP5, 15 SP2, 15 SP3)
*    Ubuntu (18.04, 20.04, 21.04, 21.10)


_**General Notes:**_

*  _When following the steps below please use a standard permission user unless otherwise specified._

*  _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

### 1.  Build using script

If you want to build Ruby using manual steps, go to STEP 2.

Use the following commands to build Ruby using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Ruby). Please make sure you have wget installed.

```
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Ruby/3.0.2/build_ruby.sh

# Build Ruby
bash build_ruby.sh   [Provide -t option for executing build with tests]

```

If the build completes successfully, go to STEP 7. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

### 2.   Install dependencies
  ```bash
  export SOURCE_ROOT=/<source_root>/
  ```

* RHEL (7.8, 7.9, 8.2, 8.4)

  ```bash
  sudo yum install -y bison flex openssl-devel readline-devel gdbm-devel gcc make wget tar
  ```

* SLES (12 SP5, 15 SP2, 15 SP3)

  ```bash
  sudo zypper install -y bison flex libopenssl-devel readline-devel gdbm-devel gcc make wget tar gzip gawk
  ```

* Ubuntu (18.04, 20.04, 21.04, 21.10)

  ```bash
  sudo apt-get update
  sudo apt-get install -y gcc make wget tar bison flex openssl libssl-dev libdb-dev libgdbm-dev libreadline-dev
  ```


### 3. Download Ruby 3.0.2 source code
```bash
cd $SOURCE_ROOT
wget http://cache.ruby-lang.org/pub/ruby/3.0/ruby-3.0.2.tar.gz
tar zxf ruby-3.0.2.tar.gz
cd ruby-3.0.2
```

### 4. Configure and Build Ruby
```bash
./configure
make
```

### 5. Install Ruby
```bash
sudo make install
```
   _**Note:** Add `/usr/local/bin` to PATH environment variable if not already present_

### 6. Test the results (optional)
```bash
make test
```
   _**Note:** The tests should not report any failures_


### 7. Verify Ruby
```bash
ruby -v
gem env
```
   _**Note:** Rubygems support is contained as part of this build, so `gem env` should work_

## References

* https://github.com/ruby/ruby
* http://www.ruby-lang.org
* http://www.ruby-lang.org/en/downloads
* http://en.wikipedia.org/wikiRubyGems
