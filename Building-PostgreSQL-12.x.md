# Building PostgreSQL

Below versions of PostgreSQL are available in respective distributions at the time of creation of these build instructions:

* RHEL 6.10 has `8.4.20`
* RHEL (7.5, 7.6, 7.7) has `9.2.24`
* RHEL 8.0 has `10.6`
* SLES 12 SP4 has `10.10`
* SLES 15 SP1 has `10.10`
* Ubuntu 16.04 has `9.5.19`
* Ubuntu 18.04 has `10.10`
* Ubuntu 19.10 has `11.5`

The instructions provided below specify the steps to build PostgreSQL version 12.1 on Linux on IBM Z for
* RHEL(6.10, 7.5, 7.6, 7.7, 8.0)
* SLES (12 SP4, 15 SP1)
* Ubuntu (16.04, 18.04, 19.10)

_**General Notes:**_
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Build using script

If you want to build postgreSQL using manual steps, go to STEP 2.

Use the following commands to build postgreSQL using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/PostgreSQL ). Please make sure you have wget installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/PostgreSQL/12.1/build_postgresql.sh

# Build PostgreSQL
bash build_postgresql.sh
```
If the build completes successfully, follow the notes at the end of the script and go to STEP 3. In case of error, check logs for more details or go to STEP 2 to follow manual build steps.

## Step 2: Building and installing PostgreSQL
#### 2.1) Install dependencies

  ```
  export SOURCE_ROOT=/<source_root>/
  ```  
  
* RHEL (6.10, 7.5, 7.6, 7.7)
  ```
  sudo yum install -y git wget build-essential gcc gcc-c++ make readline-devel zlib-devel bison flex 
  ```

* RHEL 8.0
  ```
  sudo yum install -y git wget gcc gcc-c++ make readline-devel zlib-devel bison flex  glibc-langpack-en procps-ng diffutils
  ```

* SLES (12 SP4, 15 SP1)
  ```
  sudo zypper install -y git gcc gcc-c++ make readline-devel  zlib-devel bison flex gawk
  ```

* Ubuntu (16.04, 18.04, 19.10)
  ```
  sudo apt-get update
  sudo apt-get install -y bison flex wget build-essential git gcc make zlib1g-dev libreadline-dev
  ```

#### 2.2) Create postgres user, group and home directory

  ```
  sudo groupadd -r postgres
  sudo useradd -r -m -g postgres postgres
  sudo passwd postgres
  ```
 
  _**Note:** Please note that `/usr/sbin` is available in `PATH` environment variable._

#### 2.3) Download PostgreSQL source code from github

  ```
  su postgres -s /bin/bash
  cd $SOURCE_ROOT
  git clone git://github.com/postgres/postgres.git
  cd postgres/
  git checkout REL_12_1
  ```

  _**Note:** Login as postgres user and download the source in postgres home directory. Give proper permission to the postgres directory._

#### 2.4) Build and install PostgreSQL

  ```
  cd $SOURCE_ROOT/postgres
  ./configure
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
  /usr/local/pgsql/bin/initdb -D /usr/local/pgsql/data/
  ```	

  _**Note:** Please make sure the directory `/usr/local/` has sufficient read and execute permissions when initializing._

#### 3.3) Start the PostgreSQL server

  ```
  /usr/local/pgsql/bin/postmaster -D /usr/local/pgsql/data
  ```

## References:
https://www.postgresql.org/   
https://github.com/postgres/postgres.git
