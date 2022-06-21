# Building MariaDB

Below versions of [MariaDB](https://mariadb.org/) are available in respective distributions at the time of creation of these build instructions:

*    RHEL (7.8, 7.9) has `5.5.68`
*    RHEL (8.4, 8.5, 8.6) has `10.3.32`
*    SLES 12 SP5 has `10.2.43`
*    SLES 15 SP3 has `10.5.16`
*    Ubuntu 18.04 has `10.1.48`
*    Ubuntu 20.04 has `10.3.34`
*    Ubuntu 21.10 has `10.5.15`
*    Ubuntu 22.04 has `10.6.7`

The instructions provided below specify the steps to build MariaDB v10.8.3 on Linux on IBM Z for the following distributions:
*    RHEL (7.8, 7.9, 8.4, 8.5, 8.6)
*    SLES (12 SP5, 15 SP3)
*    Ubuntu (18.04, 21.10)

_**Note**: For Ubuntu (20.04, 22.04), please refer to this [link](https://mariadb.org/download/) to download and [install](https://mariadb.com/kb/en/installing-mariadb-deb-files/) MariaDB from the community MariaDB repository._

_**General Notes:**_
 * _When following the steps below please use a standard permission user unless otherwise specified._

 * _A directory  `/<source_root>/`  will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

### Step 1: Build using script

   If you want to build MariaDB using manual steps, go to STEP 2.

   Use the following commands to build MariaDB using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/MariaDB). Please make sure you have `wget` installed.

   ```bash
   wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/MariaDB/10.8.3/build_mariadb.sh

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
    sudo subscription-manager repos --enable=rhel-7-server-for-system-z-rhscl-rpms
    sudo yum install -y devtoolset-7-gcc-c++ devtoolset-7-gcc make wget curl tar cmake openssl-devel ncurses-devel bison boost-devel check-devel perl-Test-Simple perl-Time-HiRes openssl libpcre3-dev pam-devel patch hostname
    source /opt/rh/devtoolset-7/enable
    ```
    * Build Git
    ```bash
    sudo yum groupinstall "Development Tools"
    sudo yum install -y gettext-devel openssl-devel perl-devel perl-CPAN zlib-devel curl-devel
    wget https://github.com/git/git/archive/refs/tags/v2.26.3.tar.gz
    tar -xvzf v2.26.3.tar.gz
    cd git-2.26.3
    make configure
    ./configure --prefix=/usr/local
    sudo make install
    export PATH=/usr/local/bin:$PATH
    ```
    _**Note:** RHEL (7.8, 7.9) has older version of git in repo because of which cmake throws error while updating submodules_

    * Build CMake v3.7.3
    ```bash
    cd $SOURCE_ROOT
    wget https://cmake.org/files/v3.7/cmake-3.7.2.tar.gz
    tar xzf cmake-3.7.2.tar.gz
    cd cmake-3.7.2
    ./configure --prefix=/usr/
    ./bootstrap --system-curl --parallel=16
    make -j16
    sudo make install
    export PATH=/usr/local/bin:$PATH
    cmake --version
    ```    

*   RHEL (8.4, 8.5, 8.6)
    ```bash
    sudo yum install -y git gcc which gcc-c++ make wget tar cmake openssl-devel ncurses-devel bison boost-devel check-devel perl-Test-Simple perl-Time-HiRes openssl pcre-devel pam-devel perl-Memoize.noarch patch diffutils hostname libarchive
    ```
*   SLES 12 SP5
    ```bash
    sudo zypper install -y git gcc7 gcc7-c++ make which wget tar gzip cmake libopenssl-devel ncurses-devel bison glibc-locale boost-devel check-devel gawk pam-devel patch
    ```
*   SLES 15 SP3
    ```bash
    sudo zypper install -y which git gcc gcc-c++ make wget tar gzip cmake libopenssl-devel ncurses-devel bison glibc-locale boost-devel libboost_program_options-devel check-devel gawk pam-devel patch hostname
    ```
*   Ubuntu (18.04, 21.10)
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
   git checkout mariadb-10.8.3
   git submodule update --init --recursive
   ```

**3.2** Build and install
   ```bash
   mkdir $SOURCE_ROOT/build_mariadb
   cd $SOURCE_ROOT/build_mariadb
   cmake $SOURCE_ROOT/server
   make
   sudo make install
   sudo ln -sf /usr/local/mysql/bin/mysqladmin /usr/bin/mysqladmin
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
   sudo -u mysql mysqladmin version --user=mysql
   ```
   The output should look similar to this:
   ```bash
 mysqladmin  Ver 9.1 Distrib 10.8.3-MariaDB, for Linux on s390x
 Copyright (c) 2000, 2018, Oracle, MariaDB Corporation Ab and others.

 Server version          10.8.3-MariaDB
 Protocol version        10
 Connection              Localhost via UNIX socket
 UNIX socket             /tmp/mysql.sock
 Uptime:                 9 sec

 Threads: 1  Questions: 1  Slow queries: 0  Opens: 17  Open tables: 10  Queries per second avg: 0.111
  ```

### Step 4: Execute MariaDB test cases(Optional)
   ```bash
   cd $SOURCE_ROOT/build_mariadb/mysql-test
   ./mtr --suite=unit --force --max-test-fail=0
   ```
_**Note:** All test cases should pass successfully._


### Step 5: Building the Galera wsrep provider
 The Galera wsrep ("write set replication") provider is a library that extends a number of database products (including MariaDB) with replication capabilities. It will need to be installed before MariaDB clustering can be enabled.

**5.1** Clone the Galera source code from the official GitHub repository, then check out 26.4.11 release:
   ```bash
   cd $SOURCE_ROOT
   git clone https://github.com/codership/galera.git
   cd galera
   git checkout release_26.4.11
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

The MariaDB configuration file, for example /etc/my.cnf,  needs to be updated as well.
The exact configuration values will be different for each installation. The following is an example for a two-node cluster:
   ```ini
[mysqld]
user=mysql
binlog_format=ROW
bind-address=0.0.0.0
default_storage_engine=innodb
innodb_autoinc_lock_mode=2
innodb_flush_log_at_trx_commit=0
innodb_buffer_pool_size=122M
wsrep_provider=/usr/local/lib/libgalera_smm.so
wsrep_on=1
wsrep_debug=1
wsrep_provider_options="gcache.size=300M; gcache.page_size=300M"
wsrep_cluster_name="example_cluster"
wsrep_node_name='dbnode1'
wsrep_cluster_address='gcomm://<node1>,<node2>'
wsrep_node_address=<node1>
wsrep_node_incoming_address=<node2>
wsrep_sst_method=rsync
 ```
 Please refer [wsrep.cnf](https://github.com/MariaDB/server/blob/mariadb-10.8.3/support-files/wsrep.cnf.sh) for more configuration details.
 MariaDB is now ready for clustering. Refer to following tutorials and documentation for more information on setting up and configuring a Galera cluster
- [MariaDB documentation ](https://mariadb.com/kb/en/getting-started-with-mariadb-galera-cluster/)


## References
-  [https://mariadb.org/get-involved/getting-started-for-developers/get-code-build-test/](https://mariadb.org/get-involved/getting-started-for-developers/get-code-build-test/)
-  [https://mariadb.com/kb/en/library/generic-build-instructions/](https://mariadb.com/kb/en/library/generic-build-instructions/)
-  [https://mariadb.com](https://mariadb.com)
-  [https://galeracluster.com](https://galeracluster.com)
-  [https://mariadb.com/get-started-with-mariadb/](https://mariadb.com/get-started-with-mariadb/)
