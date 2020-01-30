# Building MariaDB

Below versions of [MariaDB](https://mariadb.org/) are available in respective distributions at the time of creation of these build instructions:

*    RHEL (7.5, 7.6, 7.7) has `5.5.64`
*    RHEL (8.0)  has `10.3.11`
*    SLES (12 SP4, 15 SP1) has `10.2.22`
*    Ubuntu 16.04 has `10.0.38`
*    Ubuntu 18.04 has `10.1.43`
*    Ubuntu 19.10 has `10.3.20`

The instructions provided below specify the steps to build MariaDB v10.4.11 on Linux on IBM Z for the following distributions:
* RHEL (6.10, 7.5, 7.6, 7.7, 8.0)
* SLES (12 SP4, 15 SP1)
* Ubuntu (16.04, 18.04, 19.10)

_**General Notes:**_ 	 
 * _When following the steps below please use a standard permission user unless otherwise specified._

 * _A directory  `/<source_root>/`  will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

### Step 1: Build using script

   If you want to build mariaDB using manual steps, go to STEP 2.

   Use the following commands to build mariaDB using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/MariaDB). Please make sure you have wget installed.

   ```bash
   wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/MariaDB/10.4.11/build_mariadb.sh

   # Build MariaDB
   bash build_mariadb.sh   [Provide -t option for executing build with tests]
   ```

If the build completes successfully, go to STEP 3.7. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

### Step 2: Install following dependencies
  ```bash
  export SOURCE_ROOT=/<source_root>/
  ```
*   RHEL (6.10, 7.5, 7.6, 7.7)
    ```
    sudo yum install -y git which xz gcc gcc-c++ make wget tar cmake openssl-devel ncurses-devel bison python3 boost-devel check-devel perl-Test-Simple perl-Time-HiRes openssl pcre-devel pam-devel patch
    ```
*   RHEL (8.0)
    ```
    sudo yum install -y git gcc which gcc-c++ make wget tar cmake openssl-devel ncurses-devel bison python3 boost-devel check-devel perl-Test-Simple perl-Time-HiRes openssl pcre-devel pam-devel perl-Memoize.noarch patch diffutils hostname
    ```
*   SLES (12 SP4)
    ```
    sudo zypper install -y git xz which  gcc gcc-c++ make wget tar gzip cmake libopenssl-devel ncurses-devel bison glibc-locale python3 boost-devel check-devel scons gawk pam-devel patch
    ```

*   SLES (15 SP1)
    ```
    sudo zypper install -y which git gcc gcc-c++ make wget tar gzip cmake libopenssl-devel ncurses-devel bison glibc-locale python3 boost-devel libboost_program_options-devel check-devel gawk pam-devel patch python3-pip
    ```    

*   Ubuntu (16.04, 18.04, 19.10)
    ```
    sudo apt-get update
    sudo apt-get install -y git gcc g++ make wget tar cmake libssl-dev libncurses-dev bison libboost-dev libboost-program-options-dev check libpam0g-dev which python3 python3-pip
    ```   

* Install GCC 4.8.2 (For RHEL 6.10)
    ```bash
    cd $SOURCE_ROOT
    sudo yum install -y subversion gcc-c++ binutils-devel bzip2
    wget http://ftp.gnu.org/gnu/gcc/gcc-4.8.2/gcc-4.8.2.tar.bz2
    tar xf gcc-4.8.2.tar.bz2
    cd gcc-4.8.2
    ./contrib/download_prerequisites
    mkdir $SOURCE_ROOT/gccbuild
    cd $SOURCE_ROOT/gccbuild
    ../gcc-4.8.2/configure  --prefix="/opt/gcc"  --enable-shared --with-system-zlib --enable-threads=posix  --enable-__cxa_atexit --enable-checking --enable-gnu-indirect-function  --enable-languages="c,c++" --disable-bootstrap --disable-multilib
    make all
    sudo make install
    export PATH=/opt/gcc/bin:$PATH
    export LD_LIBRARY_PATH=/opt/gcc/lib64:/opt/gcc/lib:$LD_LIBRARY_PATH
    sudo mv /usr/bin/gcc /usr/bin/gcc.bkup
    sudo ln -s /opt/gcc/bin/gcc /usr/bin/gcc
    sudo mv /usr/bin/c++ /usr/bin/c++.bkup
    sudo ln -s /opt/gcc/bin/c++ /usr/bin/c++
    gcc --version
    ```

* Install python 3.5.2 as scons required it (For RHEL 6.10 and SLES 12-SP4)
    ```bash
    cd $CURDIR
    curl -SLO https://www.python.org/ftp/python/3.5.2/Python-3.5.2.tar.xz
    tar -xvf Python-3.5.2.tar.xz

    cd Python-3.5.2
    ./configure

    make
    sudo make install

    which python
    python --version
    ```

### Step 3: Build and Install MariaDB
**3.1** Get MariaDB source
   ```
   cd $SOURCE_ROOT
   git clone https://github.com/MariaDB/server.git
   cd server
   git checkout mariadb-10.4.11
   ```

**3.2** Build and install
   ```
	git submodule update --init --recursive
	mkdir $SOURCE_ROOT/build_mariadb
	cd $SOURCE_ROOT/build_mariadb
	cmake $SOURCE_ROOT/server
	make
	sudo make install 
   ```

**3.3** Create a user and group with name mysql
   ```
   sudo groupadd mysql
   sudo useradd -g mysql mysql
   ```

**3.4** Give owner permission to the mysql directory
   ```
   cd /usr/local/mysql
   sudo chown -R mysql .
   sudo chmod -R o+rwx .
   ```

**3.5** Create database and populate test data into database
   ```
   sudo scripts/mysql_install_db --user=mysql  # For all except RHEL 6.10
   sudo LD_LIBRARY_PATH=/opt/gcc/lib64:/opt/gcc/lib scripts/mysql_install_db --user=mysql  # For RHEL 6.10 only
   ```

**3.6** Copy script to start and stop MySQL server
   ```
   sudo cp support-files/mysql.server /etc/init.d/mysql
   ```

**3.7** Start MySQL server
   ```
   sudo /usr/local/mysql/bin/mysqld_safe --user=mysql &  # For all except RHEL 6.10
   sudo LD_LIBRARY_PATH=/opt/gcc/lib64:/opt/gcc/lib /usr/local/mysql/bin/mysqld_safe --user=mysql &  # For RHEL 6.10 only
   ```

**3.8** Display version
   ```
   sudo -u mysql bin/mysqladmin version --user=mysql
   ```
   The output should look similar to this:
   ```
   sqladmin  Ver 9.1 Distrib 10.4.11-MariaDB, for Linux on s390x
   Copyright (c) 2000, 2018, Oracle, MariaDB Corporation Ab and others.

   Server version          10.4.11-MariaDB
   Protocol version        10
   Connection              Localhost via UNIX socket
   UNIX socket             /tmp/mysql.sock
   Uptime:                 52 sec

   Threads: 7  Questions: 1  Slow queries: 0  Opens: 16  Flush tables: 1  Open tables: 10  Queries per second avg: 0.019
   ```

### Step 4: Execute MariaDB test cases(Optional)
   ```
   cd $SOURCE_ROOT/build_mariadb/mysql-test
   ./mtr --suite=unit --force --max-test-fail=0
   ```
_**Note:** All test cases should pass successfully._


### Step 5: Building the Galera wsrep Provider
 The Galera wsrep ("write set replication") provider is a library that extends a number of database products (including MariaDB) with replication capabilities. It will need to be installed before MariaDB clustering can be enabled.

**5.1** Building Galera requires SCons. Scons requires python >= 3.5
*   Install SCons
    ```
    sudo env PATH=$PATH:/usr/local/bin python3 -m pip install scons ( for all RHEL and SLES 12-SP4)

    or
    sudo pip3 install scons ( SLES 15-SP1)

    or
    sudo pip3 install scons ( For all Ubuntu)

    # make sure we got with python3 
    alias scons3="/usr/bin/env python3 $(which scons)"
    ```

**5.2** Clone the Galera source code from the official GitHub repository, then check out 26.4.3 release:
   ```
   cd $SOURCE_ROOT
   git clone git://github.com/codership/galera.git
   cd galera
   git checkout release_26.4.3
   git submodule init
   git submodule update
   ```

**5.3** Issue following command to build the code:
   ```
   scons3
   ```

**5.4** Issue following commands to install the Galera arbitration daemon (garbd) and the wsrep provider library:
   ```
   sudo cp garb/garbd /usr/local/sbin/
   sudo cp libgalera_smm.so /usr/local/lib64/
   sudo /sbin/ldconfig -v
   ```
 _**Note:** For Ubuntu, if `/usr/local/lib64/` path does not exist, then we can create `sudo mkdir -p /usr/local/lib64/` path and copy `libgalera_smm.so`.

The MariaDB configuration file, for example /etc/mysql/conf.d/galera.cnf,  needs to be updated as well.
The exact configuration values will be different for each installation. The following is an example for a two-node cluster:
   ```
   [mysqld]
   binlog_format=row
   innodb_autoinc_lock_mode=2
   query_cache_size=0
   wsrep_provider=/usr/local/lib64/libgalera_smm.so
   wsrep_cluster_address='gcomm://192.168.0.101,192.168.0.102'
   wsrep_cluster_name='mariacluster'
   wsrep_node_address='192.168.0.101'
   wsrep_node_name='dbnode1'
   wsrep_sst_method=rsync
   wsrep_sst_auth=root:rootpw
   ```

 MariaDB is now ready for clustering. Refer to following tutorials and documentation for more information on setting up and configuring a Galera cluster:


* [MariaDB documentation ](https://mariadb.com/kb/en/mariadb/getting-started-with-mariadb-galera-cluster/)
* [Galera documentation](http://galeracluster.com/documentation-webpages/dbconfiguration.html)


## References
[https://mariadb.org/get-involved/getting-started-for-developers/get-code-build-test/](https://mariadb.org/get-involved/getting-started-for-developers/get-code-build-test/)  
[https://mariadb.com/kb/en/library/generic-build-instructions/](https://mariadb.com/kb/en/library/generic-build-instructions/)  
[https://mariadb.com](https://mariadb.com)  
[https://galeracluster.com](https://galeracluster.com)
