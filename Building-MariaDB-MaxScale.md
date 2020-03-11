# Building MariaDB MaxScale

The instructions provided below specify the steps to build [MariaDB MaxScale](https://mariadb.com/kb/en/mariadb-enterprise/maxscale/) version 2.4.7 on Linux on IBM Z for following distributions:
* RHEL (7.5, 7.6, 7.7, 8.0, 8.1)
* SLES (12 SP4, 12 SP5, 15 SP1)
* Ubuntu (16.04, 18.04, 19.10)

_**General Notes:**_      
* _When following the steps below, please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Building and Installing MariaDB MaxScale

### 1: Build using script

If you want to build MariaDB MaxScale using manual steps, go to Step 2.

Use the following commands to build MariaDB MaxScale using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/MariaDB_MaxScale). Please make sure you have wget installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/MariaDB_MaxScale/2.4.7/build_maxscale.sh
# Build MariaDB MaxScale
bash build_maxscale.sh   [Provide -t option for executing build with tests]
```

If the build completes successfully, go to STEP 5. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.


### 2. Install dependencies
* RHEL (7.5, 7.6, 7.7, 8.0, 8.1)
   ```
   sudo yum install -y flex bison gcc gcc-c++ cmake perl libtool openssl-devel libaio-devel git-core wget tar coreutils sqlite-devel sqlite tcl tcl-devel libuuid-devel libgcrypt-devel make ncurses-devel libcurl-devel mariadb-devel mariadb-embedded-devel lua-devel pam-devel pam redhat-lsb.s390x gnutls-devel.s390x valgrind libedit.s390x doxygen.s390x patch python2 xz xz-devel
   ```

*  SLES (12 SP4, 12 SP5)
   ```
   sudo zypper install -y gcc gcc-c++ bison flex cmake perl libtool openssl-devel libaio-devel git-core libmysqlclient18-32bit libmysqlclient18 mariadb-client mariadb-tools wget tar vim coreutils plotutils sqlite3-devel sqlite3 sqlite2-devel sqlite2 libsqlite3-0 tcl tcl-devel libuuid-devel libgnutls-openssl-devel libgnutls-devel libgcrypt-devel valgrind pam-devel doxygen libedit-devel patch curl python libcurl-devel xz-devel
   ```
*  SLES 15 SP1
   ```
   sudo zypper install -y gcc gcc-c++ bison flex cmake perl libtool openssl-devel libaio-devel git-core mariadb libmariadb-devel mariadb-client mariadb-tools wget tar vim coreutils sqlite3-devel sqlite3 libsqlite3-0 tcl tcl-devel libuuid-devel libgnutls-devel libopenssl-devel libgcrypt-devel valgrind pam-devel doxygen libedit-devel patch curl python xz
   ```
* Ubuntu 16.04
   ```
   sudo apt-get update
   sudo apt-get install -y gcc bison flex cmake perl libtool openssl libaio-dev git-core wget tar vim coreutils plotutils libc6 libssl-dev sqlite3 libmysqlclient20 libmysqlclient-dev pandoc mariadb-client libmariadb2 libmariadbd-dev librabbitmq-dev valgrind  libsqlite3-dev libsqlite3-0 tcl tcl-dev libuuid-perl libgnutls-dev libgnutls-openssl27 libgcrypt11-dev libdmalloc-dev libdmalloc5 libjemalloc-dev uuid uuid-dev libeditline-dev doxygen libedit-dev libpam0g-dev libpam-modules curl patch python
   ```
* Ubuntu 18.04
   ```
   sudo apt-get update
   sudo apt-get install -y gcc bison flex cmake perl libtool openssl libaio-dev git wget tar vim coreutils plotutils libc6 libssl-dev sqlite3 libmysqlclient20 pandoc mariadb-client libmariadb3 libmariadbd-dev librabbitmq-dev valgrind libsqlite3-dev libsqlite3-0 tcl tcl-dev libuuid-perl libcurl4-gnutls-dev libgnutls-openssl27 libgcrypt11-dev libdmalloc-dev libdmalloc5 libjemalloc-dev uuid uuid-dev libeditline-dev doxygen libedit-dev libpam0g-dev libpam-modules libmariadbclient-dev curl patch python
   ```
* Ubuntu 19.10
   ```
   sudo apt-get update
   sudo apt-get install -y gcc bison flex cmake perl libtool openssl libaio-dev git-core wget tar vim coreutils plotutils libc6 libssl-dev sqlite3 pandoc mariadb-client libmariadb-dev  librabbitmq-dev valgrind  libsqlite3-dev libsqlite3-0 tcl tcl-dev libuuid-perl libgnutls28-dev libgnutls-openssl27 libdmalloc-dev libdmalloc5 libjemalloc-dev uuid uuid-dev libeditline-dev doxygen libedit-dev libpam0g-dev libpam-modules curl patch python |& tee -a "$LOG_FILE"
   ```
### 3. Build and install MariaDB MaxScale
 * Install the Node v8.9.4
    ```bash
    export SOURCE_ROOT=/<source_root>
    cd $SOURCE_ROOT
    wget --quiet https://nodejs.org/dist/v8.9.4/node-v8.9.4-linux-s390x.tar.xz
    tar -axf node-v8.9.4-linux-s390x.tar.xz
    sudo cp -t /usr -r node-v8.9.4-linux-s390x/*
    ```
 * Download MariaDB MaxScale source code
     ```bash
     cd $SOURCE_ROOT
     git clone https://github.com/mariadb-corporation/MaxScale.git
     cd MaxScale
     git checkout maxscale-2.4.7
     export CFLAGS=-fsigned-char
     ```

 * Apply patches needed for build
     ```shell
     export PATCH_URL="https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/MariaDB_MaxScale/2.4.7/patch"
     curl -o patch_install_build_deps.diff $PATCH_URL/patch_install_build_deps.diff
     curl -o patch_maxctrl_build.diff $PATCH_URL/patch_maxctrl_build.diff
     patch --ignore-whitespace BUILD/install_build_deps.sh < patch_install_build_deps.diff
     patch --ignore-whitespace maxctrl/build.sh < patch_maxctrl_build.diff
     ```
 
 * Build MariaDB MaxScale  
     _**Note:** Make sure `/usr/local/bin`  is in PATH._  
     ```bash
     cd $SOURCE_ROOT
     mkdir build && cd build	 
     sed -i 's,https://www-eu.apache.org/dist/avro/stable/c,https://downloads.apache.org/avro/stable/c/,g'  ../MaxScale/BUILD/install_build_deps.sh
     ../MaxScale/BUILD/install_build_deps.sh
     cd $SOURCE_ROOT/MaxScale/pcre2
     ./configure --without-pcre2-jit
     cd $SOURCE_ROOT/build
     cmake ../MaxScale -DBUILD_TESTS=Y
     make
     sudo make install
     ```  

### 4. Run Testcases (Optional)    

     cd $SOURCE_ROOT/build
     make test

### 5. Start MariaDB MaxScale

  ```bash
   cd $SOURCE_ROOT/build
   sudo cp maxscale /usr/local/share/maxscale/
   sudo cp maxscale.conf /usr/local/share/maxscale/
   sudo ./postinst
   sudo /usr/local/bin/maxscale --user=maxscale
  ```

## References:
[MariaDB MaxScale](https://mariadb.com/kb/en/mariadb-enterprise/maxscale/)
