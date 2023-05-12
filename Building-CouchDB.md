# Building CouchDB

The instructions provided below specify the steps to build [CouchDB](https://couchdb.apache.org/) version 3.3.1 on Linux on IBM Z for the following distributions:
* RHEL (7.8, 7.9, 8.6, 8.7, 9.0, 9.1)
* Ubuntu (20.04, 22.04, 22.10)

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
  sudo yum install -y libicu-devel libcurl-devel wget tar m4 pkgconfig make libtool which gcc-c++ gcc openssl openssl-devel patch js-devel java-11-openjdk-devel perl-devel gettext-devel unixODBC-devel python3-devel ncurses-devel procps-ng
  ```
       
* RHEL (8.6, 8.7)
  ```bash
  sudo yum install -y autoconf flex flex-devel gawk gzip hostname libxml2-devel libxslt libicu-devel libcurl-devel wget tar m4 pkgconfig make libtool which gcc-c++ gcc openssl openssl-devel patch mozjs60-devel java-11-openjdk-devel perl-devel gettext-devel unixODBC-devel python38 python38-devel git ncurses-devel glibc-common procps-ng
  ```
  _**Note:**_
  * _Make sure to install at least mozjs60-devel-60.9.0-4 otherwise some of the tests will fail due to some bugs on s390x in earlier releases._
  
* RHEL (9.0, 9.1)
  ```bash
  sudo yum install -y autoconf flex flex-devel gawk gzip hostname libxml2-devel libxslt libicu-devel libcurl-devel wget tar m4 pkgconfig make libtool which gcc-c++ gcc openssl openssl-devel patch mozjs78-devel java-11-openjdk-devel perl-devel gettext-devel unixODBC-devel python3 python3-devel git ncurses-devel glibc-common procps-ng
  ```
  
* Ubuntu 20.04
  ```bash
  sudo apt-get update
  sudo apt-get install -y build-essential pkg-config ncurses-base python3 python3-pip python3-venv hostname curl git patch wget tar make zip libicu-dev libcurl4-openssl-dev libncurses5-dev locales libssl-dev unixodbc-dev libwxgtk3.0-gtk3-dev openjdk-11-jdk xsltproc libxml2-utils libmozjs-68-dev
  ```

* Ubuntu (22.04, 22.10)
  ```bash
  sudo apt-get update
  sudo apt-get install -y build-essential pkg-config ncurses-base python3 python3-pip python3-venv hostname curl git patch wget tar make zip libicu-dev libcurl4-openssl-dev libncurses5-dev locales libssl-dev unixodbc-dev libwxgtk3.0-gtk3-dev openjdk-11-jdk xsltproc libxml2-utils libmozjs-78-dev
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

#### 1.4) Install needed python packages
```bash
sudo pip3 install --upgrade wheel sphinx==5.3.0 sphinx_rtd_theme docutils==0.17 nose requests hypothesis virtualenv jinja2
```

#### 1.5) Install Erlang

  ```bash
  cd $SOURCE_ROOT
  wget https://github.com/erlang/otp/releases/download/OTP-24.3.4.10/otp_src_24.3.4.10.tar.gz
  tar zxf otp_src_24.3.4.10.tar.gz
  cd otp_src_24.3.4.10
  export ERL_TOP=$SOURCE_ROOT/otp_src_24.3.4.10
  ./configure --prefix=/usr
  make
  sudo make install
  ```
 #### 1.6) Install elixir 
 
  ```bash
  cd $SOURCE_ROOT
  git clone https://github.com/elixir-lang/elixir.git
  cd elixir
  git checkout v1.13.4
  export LANG=en_US.UTF-8 
  sudo locale-gen en_US.UTF-8  # for Ubuntu
  make
  sudo make install
  elixir -v
  ```

#### 1.7) Install node and npm
  
  ```bash
  cd $SOURCE_ROOT
  sudo mkdir -p /usr/local/lib/nodejs
  wget https://nodejs.org/dist/v14.21.3/node-v14.21.3-linux-s390x.tar.gz
  sudo tar xzvf node-v14.21.3-linux-s390x.tar.gz -C /usr/local/lib/nodejs
  sudo ln -s /usr/local/lib/nodejs/node-v14.21.3-linux-s390x/bin/* /usr/bin/  
  node -v
  npm -v
  ```

#### 1.8) Build Chromedriver

  ```bash
  npm install @testim/chrome-version@^1.1.2 axios@^0.27.2 tcp-port-used@^1.0.1 del@^6.0.0 extract-zip@^2.0.1 https-proxy-agent@^5.0.0 proxy-from-env@^1.1.0
  cd $SOURCE_ROOT
  git clone -b 105.0.0 https://github.com/giggio/node-chromedriver.git
  cd node-chromedriver
  sed -i "s#process.arch === 'arm64' || process.arch === 'x64'#process.arch === 'arm64' || process.arch === 's390x' || process.arch === 'x64'#g" install.js
  npm pack
  ```

#### 1.9) Download the CouchDB source code
  ```bash
  cd $SOURCE_ROOT
  git clone https://github.com/apache/couchdb.git
  cd couchdb
  git checkout 3.3.1
  ```

#### 1.10) Build CouchDB

  ```bash
  export LD_LIBRARY_PATH=/usr/lib:$LD_LIBRARY_PATH
  cd $SOURCE_ROOT/couchdb
  ```

* Ubuntu 20.04
    ```bash
    ./configure  --spidermonkey-version 68
    ```
* Ubuntu (22.04, 22.10)
    ```bash
    ./configure  --spidermonkey-version 78
    ```
* RHEL (8.6, 8.7)
    ```bash
    ./configure  --spidermonkey-version 60
    ```
* RHEL (9.0, 9.1)
    ```bash
    ./configure  --spidermonkey-version 78
    ```
* RHEL (7.8, 7.9)
    ```bash
    ./configure   
    ```
```bash   
  cd src/fauxton/
  npm i $CURDIR/node-chromedriver/chromedriver-105.0.0.tgz
	
  cd $SOURCE_ROOT/couchdb
  make release
```

#### 1.11) Add user to CouchDB group 

```bash
sudo groupadd couchdb 
sudo usermod -aG couchdb $(whoami)
```

#### 1.12) Copy couchdb folder to default location

```bash
sudo cp -r "${SOURCE_ROOT}/couchdb/rel/couchdb" /opt/
```

#### 1.13) Add Permissions

```bash
sudo chown "$(whoami)":couchdb -R /opt/couchdb
sudo find /opt/couchdb -type d -exec chmod 0770 {} \;
chmod 0644 /opt/couchdb/etc/*
```


#### 1.14) Create Admin user

```bash
sed -i 's/;admin = mysecretpassword/admin = mysecretpassword/' /opt/couchdb/etc/local.ini
```
  

## Step 2: Testing (Optional)
#### 2.1) Run all test cases
```bash
cd $SOURCE_ROOT/couchdb
make check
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
