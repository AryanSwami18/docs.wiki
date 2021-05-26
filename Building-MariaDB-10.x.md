# Building MariaDB

Below versions of [MariaDB](https://mariadb.org/) are available in respective distributions at the time of creation of these build instructions:

*    RHEL (7.8, 7.9) has `5.5.68`
*    RHEL (8.1, 8.2, 8.3) has `10.3.28`
*    SLES (12 SP5) has `10.2.36`
*    SLES (15 SP2) has `10.4.17`
*    Ubuntu (18.04) has `10.1.48`
*    Ubuntu (20.04) has `10.3.29`

The instructions provided below specify the steps to build MariaDB v10.5.10 on Linux on IBM Z for the following distributions:
* RHEL (7.8, 7.9, 8.1, 8.2, 8.3)
* SLES (12 SP5, 15 SP2)
* Ubuntu (18.04, 20.04, 21.04)

_**General Notes:**_
 * _When following the steps below please use a standard permission user unless otherwise specified._

 * _A directory  `/<source_root>/`  will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

### Step 1: Build using script

   If you want to build mariaDB using manual steps, go to STEP 2.

   Use the following commands to build mariaDB using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/MariaDB). Please make sure you have wget installed.

   ```bash
   wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/MariaDB/10.5.10/build_mariadb.sh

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
    sudo yum install -y git which xz gcc gcc-c++ make wget tar cmake openssl-devel ncurses-devel bison boost-devel check-devel perl-Test-Simple perl-Time-HiRes openssl pcre-devel pam-devel patch hostname
    ```
*   RHEL (8.1, 8.2, 8.3)
    ```bash
    sudo yum install -y git gcc which gcc-c++ make wget tar cmake openssl-devel ncurses-devel bison boost-devel check-devel perl-Test-Simple perl-Time-HiRes openssl pcre-devel pam-devel perl-Memoize.noarch patch diffutils hostname libarchive
    ```
*   SLES (12 SP5)
    ```bash
    sudo zypper install -y git xz which gcc gcc-c++ make wget tar gzip cmake libopenssl-devel ncurses-devel bison glibc-locale boost-devel check-devel gawk pam-devel patch
    ```

*   SLES (15 SP2)
    ```bash
    sudo zypper install -y which git gcc gcc-c++ make wget tar gzip cmake libopenssl-devel ncurses-devel bison glibc-locale boost-devel libboost_program_options-devel check-devel gawk pam-devel patch hostname
    ```

*   Ubuntu (18.04, 20.04, 21.04)
    ```bash
    sudo apt-get update
    sudo apt-get install -y git gcc g++ make wget tar cmake libssl-dev libncurses-dev bison libboost-dev libboost-program-options-dev check libpam0g-dev
    ```

### Step 3: Build and Install MariaDB
**3.1** Get MariaDB source
   ```bash
   cd $SOURCE_ROOT
   git clone https://github.com/MariaDB/server.git
   cd server
   git checkout mariadb-10.5.10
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
   ```bash
   sudo scripts/mysql_install_db --user=mysql
   ```

**3.6** Copy script to start and stop MySQL server
   ```bash
   sudo cp support-files/mysql.server /etc/init.d/mysql
   ```

**3.7** Start MySQL server
   ```bash
   sudo /usr/local/mysql/bin/mysqld_safe --user=mysql &
   ```

**3.8** Display version
   ```bash
   sudo -u mysql bin/mysqladmin version --user=mysql
   ```
   The output should look similar to this:
   ```bash
   bin/mysqladmin  Ver 9.1 Distrib 10.5.10-MariaDB, for Linux on s390x
   Copyright (c) 2000, 2018, Oracle, MariaDB Corporation Ab and others.

   Server version          10.5.10-MariaDB
   Protocol version        10
   Connection              Localhost via UNIX socket
   UNIX socket             /tmp/mysql.sock
   Uptime:                 8 sec

   Threads: 1  Questions: 1  Slow queries: 0  Opens: 17  Open tables: 10  Queries per second avg: 0.125
  ```

### Step 4: Execute MariaDB test cases(Optional)
   ```bash
   cd $SOURCE_ROOT/build_mariadb/mysql-test
   ./mtr --suite=unit --force --max-test-fail=0
   ```
_**Note:** All test cases should pass successfully._


### Step 5: Building the Galera wsrep Provider
 The Galera wsrep ("write set replication") provider is a library that extends a number of database products (including MariaDB) with replication capabilities. It will need to be installed before MariaDB clustering can be enabled.

**5.1** Clone the Galera source code from the official GitHub repository, then check out 26.4.7 release:
   ```bash
   cd $SOURCE_ROOT
   git clone git://github.com/codership/galera.git
   cd galera
   git checkout release_26.4.8
   git submodule init
   git submodule update
   ```

**5.2** Issue following commands to build and install the Galera arbitration daemon (garbd) and the wsrep provider library:
   ```bash
   mkdir build
   cd build
   cmake ..
   make
   make test
   sudo make install
   ```

The MariaDB configuration file, for example /etc/mysql/conf.d/galera.cnf,  needs to be updated as well.
The exact configuration values will be different for each installation. The following is an example for a two-node cluster:
   ```ini
   [mysqld]
   binlog_format=row
   innodb_autoinc_lock_mode=2
   query_cache_size=0
   wsrep_provider=/usr/local/lib/libgalera_smm.so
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
[https://mariadb.org/get-involved/getting-started-for-developers/get-code-build-test/](https://mariadb.org/get-involved/getting-started-for-developers/get-code-build-test/)</br>
[https://mariadb.com/kb/en/library/generic-build-instructions/](https://mariadb.com/kb/en/library/generic-build-instructions/) </br>
[https://mariadb.com](https://mariadb.com)</br>
[https://galeracluster.com](https://galeracluster.com)
