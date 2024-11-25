# Building PostgreSQL

Below versions of PostgreSQL are available in respective distributions at the time of creation of these build instructions:

* RHEL (8.8, 8.10) have `10.23`
* RHEL (9.2, 9.4) have `13.16`
* SLES (15 SP5, 15 SP6) have `16.4`
* Ubuntu 20.04 has `12.20`
* Ubuntu 22.04 has `14.13`
* Ubuntu (24.04, 24.10) have `16.4`

The instructions provided below specify the steps to build [PostgreSQL](https://www.postgresql.org/) version 17.0 on Linux on IBM Z for
* RHEL(8.8, 8.10, 9.2, 9.4)
* SLES (15 SP5, 15 SP6)
* Ubuntu 24.10

_**Note:** On Ubuntu (20.04, 22.04, 24.04), PostgresQL can be installed using APT repository maintained by community [here](http://apt.postgresql.org/pub/repos/apt/)._

_**General Notes:**_
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## 1. Build using script

If you want to build postgreSQL using manual steps, go to STEP 2.

Use the following commands to build postgreSQL using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/PostgreSQL ). Please make sure you have wget installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/PostgreSQL/17.0/build_postgresql.sh

# Build PostgreSQL
bash build_postgresql.sh   [Provide -t option for executing build with tests]
```
If the build completes successfully, follow the notes at the end of the script and go to STEP 3. In case of error, check logs for more details or go to STEP 2 to follow manual build steps.

## 2. Build and Install PostgreSQL
#### 2.1. Install dependencies

  ```
  export SOURCE_ROOT=/<source_root>/
  ```

* RHEL (8.8, 8.10)
  ```
  sudo yum install -y git wget gcc gcc-c++ tar make readline-devel zlib-devel bison flex glibc-langpack-en procps-ng diffutils patch curl libicu-devel
  ```
* RHEL (9.2, 9.4)
  ```
  sudo yum install -y git wget gcc gcc-c++ tar make readline-devel zlib-devel bison flex glibc-langpack-en procps-ng diffutils patch curl libicu-devel perl-FindBin perl-File-Compare
  ```
* SLES (15 SP5, 15 SP6)
  ```
  sudo zypper install -y git-core wget gcc gcc-c++ tar make readline-devel zlib-devel bison flex gawk patch curl gzip
  ```
* Ubuntu 24.10  
  ```
  sudo apt-get update
  sudo apt-get install -y bison flex wget build-essential git gcc tar make zlib1g-dev libreadline-dev patch curl
  ```

#### 2.2. Create postgres user 

  ```
  sudo useradd postgres -m -U
  sudo passwd postgres
  ```
 
  _**Note:** Please note that `/usr/sbin` is available in `PATH` environment variable._

#### 2.3. Download PostgreSQL source code 

  ```
  cd $SOURCE_ROOT
  wget https://ftp.postgresql.org/pub/source/v17.0/postgresql-17.0.tar.gz
  tar xf postgresql-17.0.tar.gz
  ```

#### 2.4. Build and Install PostgreSQL 

  ```
  cd $SOURCE_ROOT/postgresql-17.0
  ./configure --without-icu
  make
  make check
  sudo make install
  ```
  _**Note:**_
 
  - _Before you run `make check` make sure LANG environment variable is *not* set. `unset LANG` if it is already set._

  - _The testcase `jsonb_jsonpath` fails on s390x and Intel._

#### 2.5. Update the PATH variable 

  ```
  export PATH=$PATH:/usr/local/pgsql/bin
  ```

## 3. Set up PostgreSQL server (Optional)
#### 3.1. Create PostgreSQL data directory to store data and make postgres user as the owner

  ```
  sudo mkdir -p /usr/local/pgsql/data
  sudo chown postgres:postgres /usr/local/pgsql/data
  ```

#### 3.2. Initialize PostgreSQL data directory as postgres user

  ```
  su postgres -s /bin/bash
  export PATH=$PATH:/usr/local/pgsql/bin
  cd /home/postgres/
  initdb -D /usr/local/pgsql/data/
  ```

  _**Note:** Please make sure the directory `/usr/local/` has sufficient read and execute permissions when initializing._

#### 3.3. Start the PostgreSQL server

  ```
  pg_ctl -D /usr/local/pgsql/data/ -l logfile start
  ```

## References:
- https://www.postgresql.org/
- https://github.com/postgres/postgres.git
