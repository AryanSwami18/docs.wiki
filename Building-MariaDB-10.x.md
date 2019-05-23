# Building MariaDB

Below versions of MariaDB are available in respective distributions at the time of creation of these build instructions:

*    RHEL (7.4, 7.5, 7.6) has `5.5.60`
*    SLES 12 SP4 has `10.2.22`
*    SLES 15 has `10.2.15`
*    Ubuntu 16.04 has `10.0.38`
*    Ubuntu 18.04 has `10.1.38`
*    Ubuntu 19.04 has `10.3.13`

The instructions provided below specify the steps to build MariaDB v10.3.13 on Linux on IBM Z for the following distributions:
* RHEL (6.10, 7.4, 7.5, 7.6)
* SLES (12 SP4, 15) 
* Ubuntu (16.04, 18.04)

_**General Notes:**_ 	 
 * _When following the steps below please use a standard permission user unless otherwise specified._

 * _A directory  `/<source_root>/`  will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

### Section 1: Build using script

   If you want to build mariaDB using manual steps, go to STEP 2.

   Use the following commands to build mariaDB using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/MariaDB). Please make sure you have wget installed.
    
   ```bash
   wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/MariaDB/10.3.13/build_mariadb.sh

   # Build MariaDB
   bash build_mariadb.sh   [Provide -t option for executing build with tests]
   ```	
	
If the build completes successfully, go to STEP 3.9. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

### Section 2: Install following dependencies
  ```bash
  export SOURCE_ROOT=/<source_root>/
  ```
*   RHEL (6.10, 7.4, 7.5, 7.6)
    ```
    sudo yum install -y git wget cmake gcc gcc-c++ make ncurses-devel bison hostname tar boost-devel check-devel openssl-devel perl-CPAN 'perl(Test::More)' python
    ```

*   SLES 12 SP4
    ```
    sudo zypper install -y git wget tar cmake gcc gcc-c++ make ncurses-devel boost-devel check-devel libopenssl-devel bison scons glibc-locale gawk net-tools
    ```
    
*   SLES 15
    ```
    sudo zypper install -y git wget tar cmake gcc gcc-c++ make ncurses-devel libboost*-devel check-devel libopenssl-devel bison glibc-locale gawk net-tools python
    ```    

*   Ubuntu (16.04, 18.04)
    ```
    sudo apt-get update
    sudo apt-get install -y build-essential hostname libncurses-dev git wget cmake gcc make tar libpcre3-dev bison scons libboost-dev libboost-program-options-dev openssl dh-autoreconf libssl-dev texinfo check           
    ```   
    
### Section 3: Build and Install MariaDB
**3.1** Get MariaDB source
   ```
   cd $SOURCE_ROOT
   wget https://github.com/MariaDB/server/archive/mariadb-10.3.13.tar.gz
   tar xzf mariadb-10.3.13.tar.gz
   ```

**3.2** Get MariaDB Connector/C source into `libmariadb` folder 
   ```
   cd $SOURCE_ROOT
   git clone git://github.com/MariaDB/mariadb-connector-c.git
   cd mariadb-connector-c
   git checkout v3.0.2
   cp -r $SOURCE_ROOT/mariadb-connector-c/* $SOURCE_ROOT/server-mariadb-10.3.13/libmariadb/
   ```

**3.3** Edit the file `$SOURCE_ROOT/server-mariadb-10.3.13/libmariadb/include/mariadb_com.h` as shown below
```diff
@@ -228,7 +228,9 @@
 #define SERVER_STATUS_METADATA_CHANGED    1024
 #define SERVER_QUERY_WAS_SLOW             2048
 #define SERVER_PS_OUT_PARAMS              4096
-#define SERVER_SESSION_STATE_CHANGED      (1UL << 14)
+#define SERVER_STATUS_ANSI_QUOTES         32768
+#define SERVER_SESSION_STATE_CHANGED      16384
+#define SERVER_STATUS_IN_TRANS_READONLY   8192

 #define MYSQL_ERRMSG_SIZE	512
 #define NET_READ_TIMEOUT	30		/* Timeout on read */
```

**3.4** Build and install
   ```
   cd $SOURCE_ROOT/server-mariadb-10.3.13
   BUILD/autorun.sh 
   ./configure 
   make 
   sudo make install 
   ```
 
**3.5** Create a user and group with name mysql
   ```
   sudo useradd mysql
   sudo groupadd mysql
   ```

**3.6** Give owner permission to the mysql directory
   ```
   cd /usr/local/mysql		
   sudo chmod -R o+rwx .
   ```

**3.7** Create database and populate test data into database
   ```
   sudo scripts/mysql_install_db --user=mysql
   ```

**3.8** Copy script to start and stop MySQL server
   ```
   sudo cp support-files/mysql.server /etc/init.d/mysql
   ```

**3.9** Start MySQL server
   ```
   sudo /usr/local/mysql/bin/mysqld_safe --user=mysql &
   ```
		
**3.10** Display version
   ```
   sudo bin/mysqladmin version --user=mysql
   ```
   The output should look similar to this:
   ```
Copyright (c) 2000, 2018, Oracle, MariaDB Corporation Ab and others.
 
Server version		10.3.13-MariaDB
Protocol version	10
Connection		Localhost via UNIX socket
UNIX socket		/tmp/mysql.sock
Uptime:			1 min 39 sec

Threads: 7  Questions: 1  Slow queries: 0  Opens: 17  Flush tables: 1  Open tables: 11  Queries per second avg: 0.010
   ```
   
### Section 4: Execute MariaDB test cases(Optional)
   ```
   cd $SOURCE_ROOT/server-mariadb-10.3.13
   make test
   ```
_**Note:** All test cases should pass successfully._

   
### Section 5: Building the Galera wsrep Provider
 The Galera wsrep ("write set replication") provider is a library that extends a number of database products (including MariaDB) with replication capabilities. It will need to be installed before MariaDB clustering can be enabled.

**5.1** Building Galera requires SCons. Download the SCons RPM and install it (Only for **RHEL** and **SLES 15**)
   ```
   cd $SOURCE_ROOT
   wget http://downloads.sourceforge.net/project/scons/scons/2.3.4/scons-2.3.4-1.noarch.rpm
   sudo rpm -i scons-2.3.4-1.noarch.rpm
   ```
   _**Note:** python >= 2.4 is needed by scons-2.3.4-1.noarch_

**5.2** Clone the Galera source code from the official GitHub repository, then check out 25.3.25 release:
   ```
   cd $SOURCE_ROOT
   git clone git://github.com/codership/galera.git
   cd galera
   git checkout release_25.3.25
   git submodule init
   git submodule update
   ```

**5.3** Issue following command to build the code:
   ```
   scons 
   ```

**5.4** Issue following commands to install the Galera arbitration daemon (garbd) and the wsrep provider library:
   ```
   sudo cp garb/garbd /usr/local/sbin/
   sudo cp libgalera_smm.so /usr/local/lib64/
   sudo /sbin/ldconfig -v
   ```
 _**Note:** For Ubuntu, if `/usr/local/lib64/` path does not exist, then we can create `sudo mkdir -p /usr/local/lib64/` path and copy `libgalera_smm.so`._

The MariaDB configuration file  `/server-mariadb-10.3.13/support-files/my-innodb-heavy-4G.cnf` needs to be updated as well. The exact configuration values will be different for each installation. The following is an example for a two-node cluster:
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


## References:
https://mariadb.com
https://galeracluster.com