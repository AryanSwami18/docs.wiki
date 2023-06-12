# Building PostgreSQL

**Note**: These instructions are no longer maintained. Please refer [here](https://www.ibm.com/community/z/open-source-software/) for latest information.

Below versions of PostgreSQL are available in respective distributions at the time of creation of these build instructions:

* RHEL (7.8, 7.9) has `9.2.24`
* RHEL (8.2, 8.3, 8.4) has `10.17`
* SLES (12 SP5, 15 SP2) has `12.8`
* Ubuntu 18.04 has `10.19`
* Ubuntu 20.04 has `12.9`
* Ubuntu 21.04 has `13.5`

The instructions provided below specify the steps to build PostgreSQL version 12.4 on Linux on IBM Z for
* RHEL( 7.8, 7.9, 8.2, 8.3, 8.4)
* SLES 12 SP5
* Ubuntu (18.04, 20.04)

_**General Notes:**_
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Build using script

If you want to build postgreSQL using manual steps, go to STEP 2.

Use the following commands to build postgreSQL using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/PostgreSQL ). Please make sure you have wget installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/PostgreSQL/12.4/build_postgresql.sh

# Build PostgreSQL
bash build_postgresql.sh
```
If the build completes successfully, follow the notes at the end of the script and go to STEP 3. In case of error, check logs for more details or go to STEP 2 to follow manual build steps.

## Step 2: Build and Install PostgreSQL
#### 2.1) Install dependencies

  ```
  export SOURCE_ROOT=/<source_root>/
  PATCH_URL="https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/PostgreSQL/12.4/patch"
  ```
  
* RHEL (7.8, 7.9)
  ```
  sudo yum install -y git wget tar build-essential gcc gcc-c++ make readline-devel zlib-devel bison flex curl patch
  ```

* RHEL (8.2, 8.3, 8.4)
  ```
  sudo yum install -y git wget gcc gcc-c++ tar make readline-devel zlib-devel bison flex  glibc-langpack-en procps-ng diffutils curl patch
  ```

* SLES 12 SP5
  ```
  sudo zypper install -y git gcc gcc-c++ make readline-devel tar wget zlib-devel bison flex gawk curl patch
  ```

* Ubuntu (18.04, 20.04)
  ```
  sudo apt-get update
  sudo apt-get install -y bison flex wget build-essential git gcc tar make zlib1g-dev libreadline-dev curl patch
  ```

#### 2.2) Create postgres user

  ```
  sudo useradd postgres -m -U
  sudo passwd postgres
  ```
 
  _**Note:** Please note that `/usr/sbin` is available in `PATH` environment variable._

#### 2.3) Download PostgreSQL source code

  ```
  cd $SOURCE_ROOT
  wget https://ftp.postgresql.org/pub/source/v12.4/postgresql-12.4.tar.gz
  tar xf postgresql-12.4.tar.gz
  ```

#### 2.4) Build and Install PostgreSQL

  ```
  cd $SOURCE_ROOT/postgres-12.4
  ./configure
  curl -o timetz.sql_12.diff $PATCH_URL/timetz.sql_12.diff
  curl -o timetz.out_12.diff $PATCH_URL/timetz.out_12.diff
  patch src/test/regress/sql/timetz.sql timetz.sql_12.diff
  patch src/test/regress/expected/timetz.out timetz.out_12.diff
  make
  make check
  sudo make install
  ```
  _**Note:** Before you run `make check` make sure LANG environment variable is *not* set. `unset LANG` if it is already set. And for sles 15 SP1, make sure LC_CTYPE environment variable is *not* set. `unset LC_CTYPE` if it is already set._

#### 2.5) Update the PATH variable

  ```
  export PATH=$PATH:/usr/local/pgsql/bin
  ```

## Step 3: Set up PostgreSQL server (Optional)
#### 3.1) Create PostgreSQL data directory to store data and make postgres user as the owner

  ```
  sudo mkdir /usr/local/pgsql/data
  sudo chown postgres:postgres /usr/local/pgsql/data
  ```

#### 3.2) Initialize PostgreSQL data directory as postgres user

  ```
  su postgres -s /bin/bash
  cd /home/postgres/
  /usr/local/pgsql/bin/initdb -D /usr/local/pgsql/data/
  ```

  _**Note:** Please make sure the directory `/usr/local/` has sufficient read and execute permissions when initializing._

#### 3.3) Start the PostgreSQL server

  ```
  /usr/local/pgsql/bin/pg_ctl -D /usr/local/pgsql/data/ -l logfile start
  ```

## References:
* https://www.postgresql.org/   
* https://github.com/postgres/postgres.git
