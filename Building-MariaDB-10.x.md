# Building MariaDB

Below versions of [MariaDB](https://mariadb.org/) are available in respective distributions at the time of creation of these build instructions:

*    RHEL (7.8, 7.9) has `5.5.68`
*    RHEL (8.1, 8.2, 8.3)  has `10.3.17`
*    SLES (12 SP5, 15 SP1) has `10.2.32`
*    SLES (15 SP2) has `10.4.14`
*    Ubuntu (18.04) has `10.1.47`
*    Ubuntu (20.04, 20.10) has `10.3.25`

The instructions provided below specify the steps to build MariaDB v10.5.8 on Linux on IBM Z for the following distributions:
* RHEL (7.8, 7.9, 8.1, 8.2, 8.3)
* SLES (12 SP5, 15 SP1, 15 SP2)
* Ubuntu (18.04, 20.04, 20.10)

_**General Notes:**_ 	 
 * _When following the steps below please use a standard permission user unless otherwise specified._

 * _A directory  `/<source_root>/`  will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

### Step 1: Build using script

   If you want to build mariaDB using manual steps, go to STEP 2.

   Use the following commands to build mariaDB using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/MariaDB). Please make sure you have wget installed.

   ```bash
   wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/MariaDB/10.5.8/build_mariadb.sh

   # Build MariaDB
   bash build_mariadb.sh   [Provide -t option for executing build with tests]
   ```

If the build completes successfully, go to STEP 3.7. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

### Step 2: Install following dependencies
  ```bash
  export SOURCE_ROOT=/<source_root>/
  ```
*   RHEL (7.8, 7.9)
    ```bash
    sudo yum install -y git which xz gcc gcc-c++ make wget tar cmake openssl-devel ncurses-devel bison python3 boost-devel check-devel perl-Test-Simple perl-Time-HiRes openssl pcre-devel pam-devel patch hostname
    ```
*   RHEL (8.1, 8.2, 8.3)
    ```bash
    sudo yum install -y git gcc which gcc-c++ make wget tar cmake openssl-devel ncurses-devel bison python3 boost-devel check-devel perl-Test-Simple perl-Time-HiRes openssl pcre-devel pam-devel perl-Memoize.noarch patch diffutils hostname
    ```
*   SLES (12 SP5)
    ```bash
    sudo zypper install -y git xz which gcc gcc-c++ make wget tar gzip cmake libopenssl-devel ncurses-devel bison glibc-locale python3 boost-devel check-devel gawk pam-devel patch curl
    ```

*   SLES (15 SP1, 15 SP2)
    ```bash
    sudo zypper install -y which git gcc gcc-c++ make wget tar gzip cmake libopenssl-devel ncurses-devel bison glibc-locale python3 boost-devel libboost_program_options-devel check-devel gawk pam-devel patch python3-pip hostname
    ```    

*   Ubuntu (18.04, 20.04, 20.10)
    ```bash
    sudo apt-get update
    sudo apt-get install -y git gcc g++ make wget tar cmake libssl-dev libncurses-dev bison libboost-dev libboost-program-options-dev check libpam0g-dev python3 python3-pip
    ```   

* scons requires a newer version of python than provided by SLES 12 SP5. For SLES 12 SP5 only, install python 3.5.2
    ```bash
    cd $SOURCE_ROOT
    curl -SLO https://www.python.org/ftp/python/3.5.2/Python-3.5.2.tar.xz
    tar -xvf Python-3.5.2.tar.xz

    cd Python-3.5.2
    ./configure

    make
    sudo make install

    export PATH=$SOURCE_ROOT/Python-3.5.2:$PATH
    which python3
    python3 --version
    ```

### Step 3: Build and Install MariaDB
**3.1** Get MariaDB source
   ```bash
   cd $SOURCE_ROOT
   git clone https://github.com/MariaDB/server.git
   cd server
   git checkout mariadb-10.5.8
   ```

**3.2** Build and install
   ```bash
	git submodule update --init --recursive
	mkdir $SOURCE_ROOT/build_mariadb
	cd $SOURCE_ROOT/build_mariadb
	cmake $SOURCE_ROOT/server
	make
	sudo make install 
   ```

**3.3** Create a user and group with name mysql
   ```bash
   sudo groupadd mysql
   sudo useradd -g mysql mysql
   ```

**3.4** Give owner permission to the mysql directory
   ```bash
   cd /usr/local/mysql
   sudo chown -R mysql .
   sudo chmod -R o+rwx .
   ```

**3.5** Create database and populate test data into database

For all distributions except RHEL 7.*:
   ```bash
   sudo scripts/mysql_install_db --user=mysql
   ```
For RHEL 7.*:
   ```bash
   sudo scripts/mysql_install_db --no-defaults --user=mysql
   ```

**3.6** Copy script to start and stop MySQL server
   ```bash
   sudo cp support-files/mysql.server /etc/init.d/mysql
   ```

**3.7** Start MySQL server

For all distributions except RHEL 7.*:
   ```bash
   sudo /usr/local/mysql/bin/mysqld_safe --user=mysql &
   ```
   For RHEL 7.*:
   ```bash
   sudo /usr/local/mysql/bin/mysqld_safe --no-defaults --user=mysql &
   ```

**3.8** Display version
   ```bash
   sudo -u mysql bin/mysqladmin version --user=mysql
   ```
   The output should look similar to this:
   ```bash
   bin/mysqladmin  Ver 9.1 Distrib 10.5.8-MariaDB, for Linux on s390x
   Copyright (c) 2000, 2018, Oracle, MariaDB Corporation Ab and others.

   Server version          10.5.8-MariaDB
   Protocol version        10
   Connection              Localhost via UNIX socket
   UNIX socket             /tmp/mysql.sock
   Uptime:                 25 sec

   Threads: 2  Questions: 1  Slow queries: 0  Opens: 16  Open tables: 10  Queries per second avg: 0.040
  ```

### Step 4: Execute MariaDB test cases(Optional)
   ```bash
   cd $SOURCE_ROOT/build_mariadb/mysql-test
   ./mtr --suite=unit --force --max-test-fail=0
   ```
_**Note:** All test cases should pass successfully._


### Step 5: Building the Galera wsrep Provider
 The Galera wsrep ("write set replication") provider is a library that extends a number of database products (including MariaDB) with replication capabilities. It will need to be installed before MariaDB clustering can be enabled.

**5.1** Building Galera requires SCons. Scons requires python >= 3.5
*   Install SCons
    ```bash
    sudo env PATH=$PATH:/usr/local/bin python3 -m pip install "scons==3.1.2" (SLES 12 SP5)

    or
    sudo pip3 install "scons==3.1.2" (for all Ubuntu, all RHEL and SLES 15.x)

    # make sure we got with python3 
    alias scons3="/usr/bin/env python3 $(which scons)"
    ```

**5.2** Clone the Galera source code from the official GitHub repository, then check out 26.4.6 release:
   ```bash
   cd $SOURCE_ROOT
   git clone git://github.com/codership/galera.git
   cd galera
   git checkout release_26.4.6
   git submodule init
   git submodule update
   ```

**5.3** Issue following command to build the code:
   ```bash
   scons3
   ```

**5.4** Issue following commands to install the Galera arbitration daemon (garbd) and the wsrep provider library:
   ```bash
   sudo cp garb/garbd /usr/local/sbin/
   sudo cp libgalera_smm.so /usr/local/lib64/
   sudo /sbin/ldconfig -v
   ```
 _**Note:** For Ubuntu, if `/usr/local/lib64/` path does not exist, then we can create `sudo mkdir -p /usr/local/lib64/` path and copy `libgalera_smm.so`._

The MariaDB configuration file, for example /etc/mysql/conf.d/galera.cnf,  needs to be updated as well.
The exact configuration values will be different for each installation. The following is an example for a two-node cluster:
   ```ini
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


## References
[https://mariadb.org/get-involved/getting-started-for-developers/get-code-build-test/](https://mariadb.org/get-involved/getting-started-for-developers/get-code-build-test/)  
[https://mariadb.com/kb/en/library/generic-build-instructions/](https://mariadb.com/kb/en/library/generic-build-instructions/)  
[https://mariadb.com](https://mariadb.com)  
[https://galeracluster.com](https://galeracluster.com)
