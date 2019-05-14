# Building PostgreSQL

Below versions of PostgreSQL are available in respective distributions at the time of creation of these build instructions:

* RHEL 6.10 has `8.4.20`
* RHEL (7.4, 7.5, 7.6) has `9.2.24`
* SLES 12 SP4 has `10.6`
* SLES 15 has `10.3`
* Ubuntu 16.04 has `9.5.14`
* Ubuntu 18.04 has `10.7`
* Ubuntu 19.04 has `11.2`


The instructions provided below specify the steps to build PostgreSQL version 11.2 on Linux on IBM Z for
* RHEL(6.10, 7.4, 7.5, 7.6)
* SLES (12 SP4, 15)
* Ubuntu (16.04, 18.04)


_**General Notes:**_
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._


## Step 1: Building and installing PostgreSQL
#### 1.1) Install dependencies

  ```
  export SOURCE_ROOT=/<source_root>/
  ```  
  
* RHEL (6.10, 7.4, 7.5, 7.6)
  ```
  sudo yum install git wget build-essential gcc gcc-c++ make readline-devel zlib-devel bison flex 
  ```

* SLES (12 SP4, 15)
  ```
  sudo zypper install git gcc  gcc-c++ make readline-devel  zlib-devel bison flex
  ```

* Ubuntu (16.04, 18.04)
  ```
  sudo apt-get update
  sudo apt-get install bison flex wget build-essential git gcc make zlib1g-dev libreadline-dev
  ```

#### 1.2) Create postgres user, group and home directory

  ```
  sudo groupadd -r postgres
  sudo useradd -r -m -g postgres postgres
  sudo passwd postgres
  ```
 
  _**Note:** Please note that `/usr/sbin` is available in `PATH` environment variable._

#### 1.3) Download PostgreSQL source code from github

  ```
  su postgres -s /bin/bash
  cd $SOURCE_ROOT
  git clone git://github.com/postgres/postgres.git
  cd postgres/
  git checkout REL_11_2
  ```

  _**Note:** Login as postgres user and download the source in postgres home directory._

#### 1.4) Build and install PostgreSQL

  ```
  cd $SOURCE_ROOT/postgres
  ./configure
  make
  make check
  sudo make install
  ```
 _**Note:** Before you run `make check` make sure LANG environment variable is *not* set. `unset LANG` if it is already set._

#### 1.5) Update the PATH variable

  ```
  export PATH=$PATH:/usr/local/pgsql/bin
  ``` 

## Step 2: Set up PostgreSQL server (Optional)
#### 2.1) Create PostgreSQL data directory to store data and make postgres user as the owner

  ```
  sudo mkdir /usr/local/pgsql/data
  sudo chown postgres:postgres /usr/local/pgsql/data
  ```

#### 2.2) Initialize PostgreSQL data directory as postgres user

  ```
  su postgres -s /bin/bash
  /usr/local/pgsql/bin/initdb -D /usr/local/pgsql/data/
  ```	

  _**Note:** Please make sure the directory `/usr/local/` has sufficient read and execute permissions when initializing._

#### 2.3) Start the PostgreSQL server

  ```
  /usr/local/pgsql/bin/postmaster -D /usr/local/pgsql/data
  ```

## References:
https://www.postgresql.org/   
https://github.com/postgres/postgres.git
