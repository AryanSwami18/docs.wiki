# Building MariaDB Connector/ODBC

Below versions of MariaDB Connector/ODBC are available in respective distributions at the time of creation of these build instructions:
* SLES (15 SP2, 15 SP3) have `3.0.2`
* RHEL (8.2, 8.4, 8.5)  have `3.1.12`

The instructions provided below specify the steps to build [MariaDB Connector/ODBC](https://mariadb.com/kb/en/library/about-mariadb-connector-odbc/) version 3.1.15 on Linux on IBM Z for following distributions:
* RHEL (7.8, 7.9, 8.2, 8.4, 8.5)
* SLES (12 SP5, 15 SP2, 15 SP3)
* Ubuntu (18.04, 20.04, 21.04, 21.10)

_**General Notes:**_
* _When following the steps below, please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Build and Install MariaDB Connector/ODBC

### Step 1: Build using script

If you want to build MariaDB Connector/ODBC using manual steps, go to Step 2.

Use the following commands to build MariaDB Connector ODBC using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/MariaDB-Connector-ODBC). Please make sure you have wget installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/MariaDB-Connector-ODBC/3.1.15/build_mariadb_connector_odbc.sh
# Build MariaDB Connector/ODBC
bash build_mariadb_connector_odbc.sh   [Provide -t option for executing build with tests]
```

In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

### Step 2: Install dependencies

* MariaDB ODBC connector requires minimum MariaDB version 10.2.7. Instructions to build mariadb are provided [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-MariaDB-10.x) (Only for RHEL 7.x and Ubuntu 18.04)
  ```
   export SOURCE_ROOT=/<source_root>/
  ```
_**Note:** At the time of creation of these build instructions, MariaDB Connector/ODBC was verified with `MariaDB 10.6.5` on Ubuntu 18.04 and RHEL 7.x._

* RHEL (8.2, 8.4, 8.5)
   ```
   sudo yum install -y mariadb mariadb-server unixODBC unixODBC-devel git cmake gcc libarchive openssl-devel openssl tar curl libcurl-devel krb5-devel make patch
   ```

* RHEL (7.8, 7.9)
   ```
   sudo yum install -y unixODBC unixODBC-devel git gcc gcc-c++ libarchive openssl-devel openssl tar curl libcurl-devel krb5-devel make wget
   ```
   * Install cmake
   ```
   cd $SOURCE_ROOT
   wget https://cmake.org/files/v3.5/cmake-3.5.2.tar.gz
   tar -xzf cmake-3.5.2.tar.gz
   cd cmake-3.5.2
   ./bootstrap
   make
   sudo make install
   ```

*  SLES (12 SP5, 15 SP2, 15 SP3)
   ```
   sudo zypper install -y mariadb unixODBC unixODBC-devel git cmake gcc libopenssl-devel openssl glibc-locale tar curl libcurl-devel krb5-devel
   ```

* Ubuntu (20.04, 21.04, 21.10)
   ```
   sudo apt-get update
   sudo apt-get install -y mariadb-server unixodbc-dev git cmake gcc libssl-dev tar curl libcurl4-openssl-dev libkrb5-dev
   ```

* Ubuntu (18.04)
   ```
   sudo apt-get update
   sudo apt-get install -y unixodbc-dev git cmake gcc libssl-dev tar curl libcurl4-openssl-dev libkrb5-dev
   ```

### Step 3: Build and install MariaDB Connector/ODBC
* Download MariaDB Connector/ODBC source code
   ```shell
   cd $SOURCE_ROOT
   git clone https://github.com/MariaDB/mariadb-connector-odbc.git
   cd mariadb-connector-odbc
   git checkout 3.1.15
   git submodule init
   git submodule update
   ```

* Build and install
   *  For RHEL and SLES
   ```shell
   cmake -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=RelWithDebInfo -DCONC_WITH_UNIT_TESTS=Off  -DWITH_SSL=OPENSSL -DCMAKE_INSTALL_PREFIX=/usr/local
   make
   sudo make install
   sudo cp /usr/local/lib64/mariadb/libmaodbc.so /usr/local/lib64
   ```

   * For Ubuntu
   ```shell
   cmake -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=RelWithDebInfo -DCONC_WITH_UNIT_TESTS=Off  -DWITH_SSL=OPENSSL -DCMAKE_INSTALL_PREFIX=/usr/local  -DODBC_LIB_DIR=/usr/lib/s390x-linux-gnu/
   make
   sudo make install
   sudo cp /usr/local/lib/mariadb/libmaodbc.so /usr/local/lib
   ```
### Step 4: Testing (Optional)
#### 4.1) Start MariaDB server and configure for testing 
* Start MariaDB server 

   * RHEL 8.x, SLES, Ubuntu 20.x and 21.x
   ```shell
   sudo mysql_install_db --user=mysql
   sudo mysqld_safe --user=mysql &
  ```
   
   * RHEL 7.x and Ubuntu 18.04
   ```shell
   export PATH=/usr/local/mysql/bin/:$PATH
   sudo env PATH=$PATH mysqld_safe --user=mysql &
  ```

* Create the following softlink
   *  RHEL
   ```shell
   sudo ln -s /var/lib/mysql/mysql.sock /tmp/mysql.sock
   ```
   *  SLES
   ```shell
   sudo ln -s /run/mysql/mysql.sock /tmp/mysql.sock
   ```
   *  Ubuntu
   ```shell
   sudo ln -s /var/run/mysqld/mysqld.sock /tmp/mysql.sock
   ```

* Update root plugin and create test database (Only Ubuntu)

   * Ubuntu 20.x, 21.x
   ```shell
   sudo mysql -u root -e 'CREATE DATABASE IF NOT EXISTS test;'
   sudo mysql -u root -e "USE mysql; UPDATE user SET plugin='mysql_native_password'   WHERE User='root'; FLUSH PRIVILEGES;"
   ```

   * Ubuntu 18.04
   ```shell
   sudo env PATH=$PATH mysql -u root -e 'CREATE DATABASE IF NOT EXISTS test;'
   sudo env PATH=$PATH mysql -u root -e "ALTER USER 'root'@'localhost' IDENTIFIED VIA mysql_native_password USING PASSWORD('');"
   ```

#### 4.2) Run Connector/ODBC test cases 

* Set password for root@localhost
   * For Ubuntu:18.04, Ubuntu20.04 and RHEL7.x
    ```shell
   sudo env PATH=$PATH mysql -u root -e "SET PASSWORD FOR 'root'@'localhost' = PASSWORD('');"
    ```  
    * For all other distros
    ```shell
    sudo env PATH=$PATH mysql -u root -e "SET PASSWORD FOR 'root'@'localhost' = PASSWORD('rootpass');"
    ```
    
* Set the environment variables
    ```shell
    export TEST_DRIVER=maodbc_test
    export TEST_SCHEMA=test
    export TEST_DSN=maodbc_test
    export TEST_UID=root
    ```
   * For Ubuntu:18.04, Ubuntu20.04 and RHEL7.x
    ```shell
      export TEST_PASSWORD=
    ```
   * For all other distros
    ```shell
      export TEST_PASSWORD=rootpass
    ```
    
* Edit `odbc.ini` file and append the following text(Don't edit for Ubuntu:18.04, Ubuntu20.04 and RHEL7.x)

  _**Note**: Edit `/etc/odbc.ini` on RHEL, Ubuntu and `/etc/unixODBC/odbc.ini` on SLES._
   ```
   [maodbc_test]
   Driver      = maodbc_test
   DESCRIPTION = MariaDB ODBC Connector Test
   SERVER      = localhost
   PORT        = 3306
   DATABASE    = test
   UID         = root
   PASSWORD    = rootpass
    ```

* Edit `odbcinst.ini` file and append the following text

    *  For SLES and RHEL

    _**Note**:Edit `/etc/unixODBC/odbcinst.ini` on SLES, `/etc/odbcinst.ini` on RHEL._
     ```
     [ODBC]
     # Change to "yes" to turn on tracing
     Trace     = no
     TraceFile = /tmp/maodbc_trace.log

     [maodbc_test]
     Driver      = /usr/local/lib64/libmaodbc.so
     DESCRIPTION = MariaDB ODBC Connector
     Threading   = 0
     IconvEncoding=UTF16
     ```

    *  For Ubuntu

    _**Note**:Edit `/etc/odbcinst.ini` on Ubuntu._
    ```
    [ODBC]
    # Change to "yes" to turn on tracing
    Trace     = no
    TraceFile = /tmp/maodbc_trace.log

    [maodbc_test]
    Driver      = /usr/local/lib/libmaodbc.so
    DESCRIPTION = MariaDB ODBC Connector
    Threading   = 0
    IconvEncoding=UTF16
    ```

* Run tests
    ```shell
   cd $SOURCE_ROOT/mariadb-connector-odbc/test
   ```
   * Set the environment variables(Only for Ubuntu18.04, Ubuntu20.04 and RHEL7.x)
   ```shell
   export ODBCINI="$PWD/odbc.ini"
   export ODBCSYSINI=$PWD
   ```
   * Run command for test cases
   ```shell
   ctest
   ```
   
**Note**
* `odbc_connstring` is expected to fail for RHEL (7.8, 7.9). This [issue](https://jira.mariadb.org/browse/ODBC-338) is known as this test case fails on intel as well as ibm Z
* `odbc_prepare` may fail based on your --secure-file-priv option in your MariaDB configuration.

## References:
- https://mariadb.com/kb/en/library/about-mariadb-connector-odbc/
