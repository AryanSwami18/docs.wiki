# Building CouchDB

The instructions provided below specify the steps to build [CouchDB](https://couchdb.apache.org/) version 3.3.2 on Linux on IBM Z for the following distributions:
* RHEL (7.8, 7.9, 8.6, 8.7, 9.0, 9.1)
* Ubuntu (22.04, 23.04)

On Ubuntu 20.04, the `.deb` binary for CouchDB version 3.3.2 can be downloaded from [here](https://apache.jfrog.io/artifactory/couchdb-deb/pool/C/CouchDB/couchdb_3.3.2~focal_s390x.deb) and installed via `apt-get install` command. Step 2.3 below has been used to verify the pre-built binary. Please replace the credentials metioned in Step 2.3 with the ones which you specify during installation.

### _**General Note:**_
 * _When following the steps below please use a standard permission user unless otherwise specified._
 * _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1 : Build CouchDB

#### 1.1) Build using script

   If you'd like to build CouchDB using the manual steps, please go to STEP 1.2.

   Use the following commands to build CouchDB using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/CouchDB). Please make sure you have wget installed.

   ```shell
   wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/CouchDB/3.3.2/build_couchdb.sh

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
  sudo yum install -y libicu-devel libcurl-devel wget tar m4 pkgconfig make libtool which rh-git227-git.s390x gcc-c++ gcc openssl-devel patch js-devel java-11-openjdk-devel perl-devel gettext-devel unixODBC-devel python3-devel ncurses-devel procps-ng
  #Enable git 2.27
  source /opt/rh/rh-git227/enable
  ```
       
* RHEL (8.6, 8.7)
  ```bash
  sudo yum install -y autoconf flex-devel gawk gzip hostname libxml2-devel libxslt libicu-devel libcurl-devel wget tar m4 pkgconfig make libtool which gcc-c++ gcc openssl-devel patch mozjs60-devel java-11-openjdk-devel perl-devel gettext-devel unixODBC-devel python38-devel git ncurses-devel procps-ng
  ```

* RHEL (9.0, 9.1)
  ```bash
  sudo yum install -y autoconf flex-devel gawk gzip hostname libxml2-devel libxslt libicu-devel libcurl-devel wget tar m4 pkgconfig make libtool which gcc-c++ gcc openssl-devel patch mozjs78-devel java-11-openjdk-devel perl-devel gettext-devel unixODBC-devel python3-devel git ncurses-devel procps-ng
  ```

* Ubuntu 22.04
  ```bash
  sudo apt-get update
  sudo apt-get install -y build-essential pkg-config python-is-python3 python3 python3-pip python3-venv hostname curl git patch wget tar make zip libicu-dev libcurl4-openssl-dev libncurses5-dev locales libssl-dev unixodbc-dev libwxgtk3.0-gtk3-dev openjdk-11-jdk xsltproc libxml2-utils libmozjs-91-dev
  ```

* Ubuntu 23.04
  ```bash
  sudo apt-get update
  sudo apt-get install -y build-essential pkg-config python-is-python3 python3 python3-pip python3-venv python3-wheel python3-sphinx python3-docutils python3-nose python3-requests python3-hypothesis python3-jinja2 hostname curl git patch wget tar make zip libicu-dev libcurl4-openssl-dev libncurses5-dev locales libssl-dev unixodbc-dev libwxgtk3.2-dev openjdk-11-jdk xsltproc libxml2-utils libmozjs-78-dev
  ```

#### 1.3) Install needed python packages (Only on RHEL (7.x, 8.x, 9.x) and Ubuntu 22.04)
```bash
sudo pip3 install --upgrade wheel sphinx==5.3.0 sphinx_rtd_theme docutils==0.17 nose requests hypothesis virtualenv jinja2
```

#### 1.4) Install Erlang

```bash
cd $SOURCE_ROOT
wget https://github.com/erlang/otp/releases/download/OTP-24.3.4.10/otp_src_24.3.4.10.tar.gz
tar zxf otp_src_24.3.4.10.tar.gz
cd otp_src_24.3.4.10
export ERL_TOP="${SOURCE_ROOT}/otp_src_24.3.4.10"
./configure --prefix=/usr
make
sudo make install
```
 #### 1.5) Install Elixir 
 
  ```bash
  cd $SOURCE_ROOT
  git clone https://github.com/elixir-lang/elixir.git
  cd elixir
  git checkout v1.13.4
  export LANG=en_US.UTF-8 
  sudo locale-gen en_US.UTF-8  # Only on Ubuntu
  make
  sudo make install
  elixir -v
  ```

#### 1.6) Install Node.js and NPM
  
  ```bash
  cd $SOURCE_ROOT
  sudo mkdir -p /usr/local/lib/nodejs
  wget https://nodejs.org/dist/v14.21.3/node-v14.21.3-linux-s390x.tar.gz
  sudo tar xzvf node-v14.21.3-linux-s390x.tar.gz -C /usr/local/lib/nodejs
  sudo ln -s /usr/local/lib/nodejs/node-v14.21.3-linux-s390x/bin/* /usr/bin/
  node -v
  npm -v
  ```

#### 1.7) Install chromedriver v105.0.0

  ```bash
  cd $SOURCE_ROOT
  git clone -b 105.0.0 https://github.com/giggio/node-chromedriver.git
  cd node-chromedriver
  sed -i "s#process.arch === 'arm64' || process.arch === 'x64'#process.arch === 'arm64' || process.arch === 's390x' || process.arch === 'x64'#g" install.js
  npm ci
  npm pack
  ```

#### 1.8) Download the CouchDB source code
```bash
cd $SOURCE_ROOT
git clone -b 3.3.2 https://github.com/apache/couchdb.git
```

#### 1.9) Build CouchDB

```bash
cd $SOURCE_ROOT/couchdb
export LD_LIBRARY_PATH=/usr/lib${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
```
Run `configure` with the appropriate spidermonkey version:
* Ubuntu 22.04
    ```bash
    ./configure  --spidermonkey-version 91
    ```
* RHEL (8.6, 8.7)
    ```bash
    ./configure  --spidermonkey-version 60
    ```
* RHEL (9.0, 9.1) and Ubuntu 23.04
    ```bash
    ./configure  --spidermonkey-version 78
    ```
* RHEL (7.8, 7.9)
    ```bash
    ./configure
    ```
Build CouchDB binary:
```bash
cd src/fauxton/
npm i $SOURCE_ROOT/node-chromedriver/chromedriver-105.0.0.tgz
cd ../../
make release
```
#### 1.10) Add user to CouchDB group 

```bash
sudo groupadd couchdb 
sudo usermod -aG couchdb $(whoami)
```

#### 1.11) Copy couchdb folder to default location

```bash
sudo cp -r "${SOURCE_ROOT}/couchdb/rel/couchdb" /opt/
```

#### 1.12) Add Permissions

```bash
sudo chown "$(whoami)":couchdb -R /opt/couchdb
sudo find /opt/couchdb -type d -exec chmod 0770 {} \;
chmod 0644 /opt/couchdb/etc/*
```


#### 1.13) Create Admin user

```bash
sed -i 's/;admin = mysecretpassword/admin = mysecretpassword/' /opt/couchdb/etc/local.ini
```
  

## Step 2: Testing (Optional)
#### 2.1) Run all test cases
```bash
cd "${SOURCE_ROOT}"/couchdb
make check
```
All tests should pass.

#### 2.2) Start the CouchDB server
```bash
/opt/couchdb/bin/couchdb &
```

#### 2.3) Make sure it's up and running
* Verify that the server is up and running by using the `curl http://127.0.0.1:5984/` command. The output should be similar to the following:
```bash
{"couchdb":"Welcome","version":"3.3.2","git_sha":"11a2340","uuid":"7045707035526a2da1d93cc9328850d8","features":["access-ready","partitioned","pluggable-storage-engines","reshard","scheduler"],"vendor":{"name":"The Apache Software Foundation"}}
```
* To load Fauxton web UI in your browser, visit `http://127.0.0.1:5984/_utils/`
and log in with temporary credentials user:`admin` password:`mysecretpassword`.

 _**Note:**_
        _To connect to CouchDB from a different Machine, stop your CouchDB server and edit the `/opt/couchdb/etc/local.ini` file. Change the `bind_address` from `127.0.0.1` to `0.0.0.0`._

### References:
- [CouchDB Latest Documentation](https://docs.couchdb.org/en/latest/)
