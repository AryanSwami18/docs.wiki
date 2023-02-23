# Building CouchDB

The instructions provided below specify the steps to build [CouchDB](https://couchdb.apache.org/) version 3.3.1 on Linux on IBM Z for the following distributions:
* RHEL (7.8, 7.9, 8.4, 8.6, 8.7, 9.0, 9.1)
* Ubuntu (18.04, 20.04, 22.04, 22.10)

### _**General Note:**_
 * _When following the steps below please use a standard permission user unless otherwise specified._
 * _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1 : Build CouchDB

#### 1.1) Build using script

   If you'd like to build CouchDB using the manual steps, please go to STEP 1.2.

   Use the following commands to build CouchDB using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/CouchDB). Please make sure you have wget installed.

   ```shell
   wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/CouchDB/3.3.1/build_couchdb.sh

   # Build CouchDB
   bash build_couchdb.sh   [Provide -t option for executing build with tests]
   ```

If the build completes successfully, go to STEP 2.2. In case of any errors, check `logs` for more details or go to STEP 1.2 to follow the manual build steps.

#### 1.2) Install dependencies

```bash
export SOURCE_ROOT=/<source_root>
```

* RHEL (7.8, 7.9)
  ```bash
  sudo yum install -y libicu-devel libcurl-devel wget tar m4 pkgconfig make libtool which gcc-c++ gcc openssl openssl-devel patch js-devel java-1.8.0-openjdk-devel perl-devel gettext-devel unixODBC-devel bzip2-devel gdbm-devel libdb-devel libffi-devel libuuid-devel ncurses-devel readline-devel sqlite-devel tk-devel xz xz-devel zlib-devel
  ```
       
* RHEL (8.4, 8.6, 8.7)
  ```bash
  sudo yum install -y autoconf flex flex-devel gawk gzip hostname libxml2-devel libxslt libicu-devel libcurl-devel wget tar m4 pkgconfig make libtool which gcc-c++ gcc openssl openssl-devel patch mozjs60-devel java-1.8.0-openjdk-devel perl-devel gettext-devel unixODBC-devel python38 python38-devel git ncurses-devel glibc-common
  ```
  _**Note:**_
  * _Make sure to install at least mozjs60-devel-60.9.0-4 otherwise some of the tests will fail due to some bugs on s390x in earlier releases._
* RHEL (9.0, 9.1)
  ```bash
  sudo yum install -y autoconf flex flex-devel gawk gzip hostname libxml2-devel libxslt libicu-devel libcurl-devel wget tar m4 pkgconfig make libtool which gcc-c++ gcc openssl openssl-devel patch mozjs78-devel java-1.8.0-openjdk-devel perl-devel gettext-devel unixODBC-devel python3 python3-devel git ncurses-devel glibc-common
  ```
* Ubuntu 18.04
  ```bash
  sudo apt-get update
  sudo apt-get install -y build-essential pkg-config ncurses-base g++-5 gcc-5 python python3 python3-pip python3-venv python3-markupsafe hostname curl git patch wget tar make zip autoconf2.13 automake libicu-dev libcurl4-openssl-dev libncurses5-dev locales libncurses-dev libssl-dev unixodbc-dev libwxgtk3.0-dev openjdk-8-jdk xsltproc libxml2-utils libbz2-dev libdb-dev libffi-dev libgdbm-dev liblzma-dev libncurses-dev libreadline-dev libsqlite3-dev libssl-dev make tar tk-dev uuid-dev wget xz-utils zlib1g-dev

  sudo rm -rf /usr/bin/gcc /usr/bin/g++ /usr/bin/cc
  sudo ln -s /usr/bin/gcc-5 /usr/bin/gcc
  sudo ln -s /usr/bin/g++-5 /usr/bin/g++
  sudo ln -s /usr/bin/gcc /usr/bin/cc
  ```
  
* Ubuntu 20.04
  ```bash
  sudo apt-get update
  sudo apt-get install -y build-essential pkg-config ncurses-base g++ gcc python python3 python3-pip python3-venv hostname curl git patch wget tar make zip libicu-dev libcurl4-openssl-dev libncurses5-dev locales libncurses-dev libssl-dev unixodbc-dev libwxgtk3.0-gtk3-dev openjdk-8-jdk xsltproc libxml2-utils libmozjs-68-dev
  ```

* Ubuntu (22.04, 22.10)
  ```bash
  sudo apt-get update
  sudo apt-get install -y build-essential pkg-config ncurses-base g++ gcc hostname curl git patch wget tar make zip libicu-dev libcurl4-openssl-dev libncurses5-dev locales libncurses-dev libssl-dev unixodbc-dev libwxgtk3.0-gtk3-dev openjdk-8-jdk xsltproc libxml2-utils libmozjs-78-dev libbz2-dev libdb-dev libffi-dev libgdbm-dev liblzma-dev libncurses-dev libreadline-dev libsqlite3-dev libssl-dev make tar tk-dev uuid-dev wget xz-utils zlib1g-dev
  ```


#### 1.3) Install git 2.16.0 (Only for RHEL 7.x)
  ```bash
  cd $SOURCE_ROOT
  wget https://github.com/git/git/archive/v2.16.0.tar.gz
  tar -zxf v2.16.0.tar.gz
  cd git-2.16.0
  make configure
  ./configure --prefix=/usr
  make
  sudo make install
  ```

#### 1.4) Install python 3.8 (Only for RHEL 7.x, Ubuntu (18.04, 22.04 and 22.10)
  ```bash
  wget https://www.python.org/ftp/python/3.8.2/Python-3.8.2.tgz
  tar -xzf Python-3.8.2.tgz
  cd Python-3.8.2
  ./configure --prefix=/usr --exec-prefix=/usr
  make
  sudo make install
  ```

#### 1.5) Install needed python packages
```bash
sudo pip3 install --upgrade wheel sphinx==5.3.0 sphinx_rtd_theme docutils==0.17 nose requests hypothesis virtualenv jinja2
```

#### 1.6) Install Erlang

  ```bash
  cd $SOURCE_ROOT
  wget http://www.erlang.org/download/otp_src_24.3.tar.gz
  tar zxf otp_src_24.3.tar.gz
  cd otp_src_24.3
  export ERL_TOP=$SOURCE_ROOT/otp_src_24.3
  ./configure --prefix=/usr
  make
  sudo make install
  ```
 #### 1.7) Install elixir 
 
  ```bash
  cd $SOURCE_ROOT
  git clone https://github.com/elixir-lang/elixir.git
  cd elixir
  git checkout v1.14.3
  export LANG=en_US.UTF-8 
  sudo locale-gen en_US.UTF-8  # for Ubuntu
  make
  sudo make install
  elixir -v
  ```

#### 1.8) Install node and npm
  
  ```bash
  cd $SOURCE_ROOT
  sudo mkdir -p /usr/local/lib/nodejs
  wget https://nodejs.org/dist/v16.19.0/node-v16.19.0-linux-s390x.tar.gz
  sudo tar xzvf node-v16.19.0-linux-s390x.tar.gz -C /usr/local/lib/nodejs
  sudo ln -s /usr/local/lib/nodejs/node-v16.19.0-linux-s390x/bin/* /usr/bin/
  node -v
  npm -v
  ```

#### 1.9) Install SpiderMonkey 1.8.5 from source (Only for Ubuntu 18.04)

* Get the source, extract it, and patch with needed changes.
  ```bash
  cd $SOURCE_ROOT
  wget http://ftp.mozilla.org/pub/spidermonkey/releases/1.8.5/js185-1.0.0.tar.gz
  tar zxf js185-1.0.0.tar.gz
  export PATCH_URL="https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/CouchDB/3.3.1/patch"
  curl -o jsval.h.diff $PATCH_URL/jsval.h.diff
  patch "$SOURCE_ROOT/js-1.8.5/js/src/jsval.h" jsval.h.diff
  curl -o jsvalue.h.diff $PATCH_URL/jsvalue.h.diff
  patch "$SOURCE_ROOT/js-1.8.5/js/src/jsvalue.h" jsvalue.h.diff
  curl -o Makefile.in.diff $PATCH_URL/Makefile.in.diff
  patch "$SOURCE_ROOT/js-1.8.5/js/src/Makefile.in" Makefile.in.diff
  ```

* Prepare the source code
  ```bash
  cd $SOURCE_ROOT/js-1.8.5/js/src
  autoconf2.13
  ```

* Configure, build & install SpiderMonkey
  ```bash
  mkdir $SOURCE_ROOT/js-1.8.5/js/src/build_OPT.OBJ
  cd $SOURCE_ROOT/js-1.8.5/js/src/build_OPT.OBJ
  ../configure --prefix=/usr
  make
  sudo make install
  ```

#### 1.10) Download the CouchDB source code
```bash
cd $SOURCE_ROOT
git clone https://github.com/apache/couchdb.git
cd couchdb
git checkout 3.3.1
sed -i '151,151 s/v1.2.9/v1.2.8/g' rebar.config.script
```

#### 1.11) Build CouchDB

```bash
cd $SOURCE_ROOT/couchdb
export LD_LIBRARY_PATH=/usr/lib
```

* Ubuntu 20.04
    ```bash
    ./configure  --spidermonkey-version 68
    make release
    ```
* Ubuntu (22.04, 22.10)
    ```bash
    ./configure  --spidermonkey-version 78
    make release
    ```
* RHEL (8.4, 8.6, 8.7)
    ```bash
    ./configure  --spidermonkey-version 60
    make release
    ```
* RHEL (9.0, 9.1)
    ```bash
    ./configure  --spidermonkey-version 78
    make release
    ```
* Everything else
    ```bash
    ./configure 
    make release
    ```

#### 1.12) Add user to CouchDB group 

```bash
sudo groupadd couchdb 
sudo usermod -aG couchdb $(whoami)
```

#### 1.13) Copy couchdb folder to default location

```bash
sudo cp -r "${SOURCE_ROOT}/couchdb/rel/couchdb" /opt/
```

#### 1.14) Add Permissions

```bash
sudo chown "$(whoami)":couchdb -R /opt/couchdb
sudo find /opt/couchdb -type d -exec chmod 0770 {} \;
chmod 0644 /opt/couchdb/etc/*
```


#### 1.15) Create Admin user

```bash
sed -i 's/;admin = mysecretpassword/admin = mysecretpassword/' /opt/couchdb/etc/local.ini
```
  

## Step 2: Testing (Optional)
#### 2.1) Run all test cases
* Reconfigure for testing. Make sure to append the correct spidermonkey version flag as well if needed.

```bash
cd $SOURCE_ROOT/couchdb
```
* Ubuntu 20.04

```
./configure --spidermonkey-version 68 
make check |& tee couchdb_test_results.log
```

* Ubuntu (22.04, 22.10)

```
./configure --spidermonkey-version 78 
make check |& tee couchdb_test_results.log
```

* RHEL (9.0, 9.1)

```
./configure --spidermonkey-version 78 
make check |& tee couchdb_test_results.log
```

* RHEL (8.4, 8.6, 8.7)

```
./configure --spidermonkey-version 60
make check |& tee couchdb_test_results.log
```
* Everything else

```
./configure 
make check |& tee couchdb_test_results.log
```

#### 2.2) Start the CouchDB server
```bash
/opt/couchdb/bin/couchdb &
```
_**Note:**_
        _In case of an error `/usr/bin/env: python3: No such file or directory` on RHEL run command as `sudo env PATH=$PATH /opt/couchdb/bin/couchdb &`_

#### 2.3) Make sure it's up and running
* Verify that the server is up and running by using the `curl http://127.0.0.1:5984/` command. The output should be similar to the following:
```bash
{"couchdb":"Welcome","version":"3.3.1-1fd50b8-dirty","git_sha":"1fd50b8","uuid":"2038e292ff8810eef7b9a7962b300a61","features":["access-ready","partitioned","pluggable-storage-engines","reshard","scheduler"],"vendor":{"name":"The Apache Software Foundation"}}
```
* To load Fauxton in your browser, visit:`http://127.0.0.1:5984/_utils/`
and log in with temporary credentials user:`admin` password:`mysecretpassword`.

 _**Note:**_
        _To Connect CouchDB From A Different Machine Stop your CouchDB server and edit the /opt/couchdb/etc/local.ini file. Change the bind_address from `127.0.0.1` to `0.0.0.0`_

### References:
- [CouchDB Latest Documentation](https://docs.couchdb.org/en/latest/)
