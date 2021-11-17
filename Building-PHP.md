# Building PHP

Below versions of PHP are available in respective distributions at the time of creation of these build instructions:

* RHEL (7.8, 7.9) has `5.4.16`
* RHEL (8.2, 8.4) has `7.2.24`
* SLES 12 SP5 has `7.0.7`
* SLES (15 SP2, 15 SP3) has `7.4.6`
* Ubuntu (18.04) has `7.2+60`
* Ubuntu (20.04) has `7.4+75`
* Ubuntu (21.04) has `7.4+76`
* Ubuntu (21.10) has `8.0+82`

The instructions provided below specify the steps to build PHP v8.0.11 on Linux on IBM Z for the following distributions:

* RHEL (7.8, 7.9, 8.2, 8.4)
* SLES (12 SP5, 15 SP2, 15 SP3)
* Ubuntu (18.04, 20.04, 21.04, 21.10)


_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._



## Step 1: Build using script

If you want to build PHP using manual steps, go to STEP 2.

Use the following commands to build PHP using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/PHP). Please make sure you have wget installed.

```
wget https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/PHP/8.0.11/build_php.sh

# Build PHP
bash build_php.sh   [Provide -t option for executing build with tests]
```

If the build completes successfully, go to Step 6. In case of error, check `logs` for more details or go to Step 2 to follow manual build steps.


## Step 2: Install prerequisites

```bash
    export SOURCE_ROOT=/<source_root>/

    PACKAGE_NAME="PHP"
    PACKAGE_VERSION="8.0.11"

    PHP_URL="https://www.php.net/distributions/php-${PACKAGE_VERSION}.tar.gz"

    PATCH_URL="https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/${PACKAGE_NAME}/${PACKAGE_VERSION}/patch"
```
### 2.1) Install the system dependencies

* RHEL (7.x)

    ```bash
    sudo yum install -y autoconf curl libcurl libcurl-devel libtool wget libxml2 libxml2-devel ncurses ncurses-devel libzip-devel libzip zlib-devel bzip2 git tar gcc gcc-c++ postgresql postgresql-devel pkgconfig patch make tcl
    ```

* RHEL (8.x)

    ```bash
    sudo yum install -y autoconf curl libtool openssl-devel libcurl libcurl-devel libxml2 libxml2-devel readline readline-devel libzip-devel libzip nginx openssl pkgconf zlib-devel sqlite-libs sqlite-devel oniguruma oniguruma-devel libpq-devel git curl tar make binutils gcc-toolset-10-gcc gcc-toolset-10-gcc-c++ patch binutils
    ```

* SLES (12 SP5)

    ```bash
    sudo zypper install -y autoconf libtool wget libxml2 libxml2-devel readline readline-devel libcurl4 libcurl-devel libreadline6 nginx libzip-devel libzip2 pkg-config oniguruma-devel git curl tar postgresql10-devel postgresql10 sqlite3-devel zlib-devel gcc10 gcc10-c++ make patch
    ```

* SLES (15 SP2, 15 SP3)

    ```bash
    sudo zypper install -y autoconf wget libtool openssl-devel libxml2 libxml2-devel readline readline-devel libcurl4 libcurl-devel libreadline7 openssl libzip-devel pkg-config oniguruma-devel git curl tar sqlite3-devel zlib-devel gcc10 gcc10-c++ libzip5 postgresql12 nginx postgresql12-server-devel patch make gzip gawk
    ```

* Ubuntu (18.04)

    ```bash
    sudo apt-get update

    sudo apt-get install -y software-properties-common
    sudo add-apt-repository -y ppa:ubuntu-toolchain-r/test
    sudo apt-get update

    sudo apt-get install -y locales language-pack-de autoconf build-essential curl libtool libssl-dev libcurl4-openssl-dev libxml2-dev libreadline7 libreadline-dev libzip-dev libzip4 nginx openssl pkg-config zlib1g-dev libsqlite3-dev libonig-dev libpq-dev git gcc-10 g++-10 curl tar make patch
    ```

* Ubuntu (20.04, 21.04, 21.10)

    ```bash
    sudo apt-get update

    sudo apt-get install -y locales language-pack-de autoconf build-essential curl libtool libssl-dev libcurl4-openssl-dev libxml2-dev libreadline8 libreadline-dev libzip-dev nginx openssl pkg-config zlib1g-dev libsqlite3-dev libonig-dev libpq-dev gcc-10 g++-10 git curl tar gcc make patch
    ```

### 2.2) Set up GCC 10
* Build GCC 10.3.0 and update alternative for cc (Only on RHEL 7.x)
```bash
    ver=10.3.0

    cd "$SOURCE_ROOT"
    wget http://ftp.mirrorservice.org/sites/sourceware.org/pub/gcc/releases/gcc-${ver}/gcc-${ver}.tar.gz
    tar xvf gcc-${ver}.tar.gz

    cd gcc-${ver}
    ./contrib/download_prerequisites
    mkdir build-gcc; cd build-gcc
    ../configure --enable-languages=c,c++ --disable-multilib
    make -j$(nproc)
    sudo make install

    sudo update-alternatives --install /usr/bin/cc cc /usr/local/bin/gcc 40
```
* Set up Env variables for GCC (Only on RHEL 8.x)
```bash
    source /opt/rh/gcc-toolset-10/enable
```
* Update alternatives for GCC (Only on SLES and Ubuntu 18.04, 20.04)
```bash
    sudo update-alternatives --install /usr/bin/cc cc /usr/bin/gcc-10 40
    sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-10 40
    sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-10 40
    sudo update-alternatives --install /usr/bin/c++ c++ /usr/bin/g++-10 40
```

### 2.3) Set up other Env variables:

* Set Environment (Only on RHEL 7.x and SLES)

  ```bash
    export PREFIX=/usr/local
    export PATH=${PREFIX}/bin${PATH:+:${PATH}}

    PKG_CONFIG_PATH=${PREFIX}/lib/pkgconfig:${PREFIX}/lib64/pkgconfig${PKG_CONFIG_PATH:+:${PKG_CONFIG_PATH}}
    export PKG_CONFIG_PATH

    LD_LIBRARY_PATH=${PREFIX}/lib:${PREFIX}/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
    export LD_LIBRARY_PATH

    LD_RUN_PATH=${PREFIX}/lib:${PREFIX}/lib64${LD_RUN_PATH:+:${LD_RUN_PATH}}
    export LD_RUN_PATH
  ```
* Set Environment (Only on RHEL 8.x and Ubuntu)

  ```bash
    export PREFIX=/usr/local
    export PATH=${PREFIX}/bin${PATH:+:${PATH}}
  ```
### 2.4) Build additional dependencies

  * Oniguruma (Only on RHEL 7.x)

    ```bash
      ver=v6.9.5

      cd $SOURCE_ROOT
      git clone https://github.com/kkos/oniguruma
      cd oniguruma
      git checkout ${ver}
      autoreconf -vfi
      ./configure --prefix=${PREFIX}
      make
      sudo make install
    ```

  * Readline (Only on RHEL 7.x)

    ```bash
      ver=8.1

      cd $SOURCE_ROOT
      curl ftp://ftp.cwru.edu/pub/bash/readline-${ver}.tar.gz -o readline-${ver}.tar.gz
      tar xvf readline-${ver}.tar.gz
      cd readline-${ver}
      ./configure --prefix=${PREFIX}
      make
      sudo make install
    ```
  
  * Openssl (Only on RHEL 7.x and SLES 12 SP5)

    ```bash
      ver=1.1.1g

      cd $SOURCE_ROOT
      wget https://www.openssl.org/source/old/1.1.1/openssl-${ver}.tar.gz
      tar xvf openssl-${ver}.tar.gz
      cd openssl-${ver}
      ./config --prefix=${PREFIX}
      make
      sudo make install

      sudo mkdir -p /usr/local/etc/openssl
      cd /usr/local/etc/openssl
      sudo wget https://curl.se/ca/cacert.pem

      export SSL_CERT_FILE=/usr/local/etc/openssl/cacert.pem
    ```
  
  * Sqlite3 (Only on RHEL 7.x)

    ```bash
      ver=version-3.35.0

      cd $SOURCE_ROOT
      git clone https://github.com/sqlite/sqlite.git
      cd sqlite
      git checkout ${ver}
      CFLAGS="-DSQLITE_ENABLE_COLUMN_METADATA=1" ./configure --prefix=${PREFIX}
      make
      sudo make install
    ```
  
  * Curl (Only on SLES)

    ```bash
      ver=7.60.0

      cd $SOURCE_ROOT
      wget https://github.com/curl/curl/releases/download/curl-7_60_0/curl-${ver}.tar.gz
      tar xvf curl-${ver}.tar.gz
      cd curl-${ver}
      ./configure --prefix=${PREFIX}
      make
      sudo make install
    ```


## Step 3: Build PHP

* Get the source code
  ```bash
    cd "$SOURCE_ROOT"

    curl -sSL $PHP_URL | tar xzf -
  ```

* Configure and build

  ```bash
    cd "$SOURCE_ROOT/php-${PACKAGE_VERSION}"

    ./configure --prefix=${PREFIX} \
      --without-pcre-jit --without-pear \
      --enable-mysqlnd --with-pdo-mysql \
      --with-pdo-pgsql=/usr/bin/pg_config \
      --enable-bcmath --enable-fpm --enable-mbstring \
      --enable-phpdbg --enable-shmop \
      --enable-sockets --enable-sysvmsg \
      --enable-sysvsem --enable-sysvshm \
      --with-zlib --with-curl --with-openssl \
      --enable-pcntl --with-readline

    make -j 8
  ```


## Step 4: Run test cases (Optional)

  * Apply test patch (only on SLES)

    ```bash
        cd "$SOURCE_ROOT/php-${PACKAGE_VERSION}"
        curl -sSL ${PATCH_URL}/sles-test.diff | patch -p1
    ```

  * Run tests (on all distros):

    ```bash
        cd "$SOURCE_ROOT/php-${PACKAGE_VERSION}"
	      curl -sSL ${PATCH_URL}/range-test.diff | patch -p1
        rm ./ext/opcache/tests/log_verbosity_bug.phpt

	  make test
    ```

* _Following Test Cases will fail on s390x:_

  * Test stream_isatty fails, run the tests again and it will pass. For more [info](https://bugs.php.net/bug.php?id=75864).
  * Test ext/sockets/tests/mcast_ipv6_recv.phpt might fail. For this Test case to pass, make sure firewall is not blocking mcast ipv6 traffic.
    Firewall can be disabled using:
    ```bash
     sudo systemctl stop firewalld
     sudo systemctl disable firewalld
     sudo systemctl mask --now firewalld
    ```
  * Test socket_import_stream-3.phpt, socket_export_stream-3.phpt, bug80067.phpt, bug64267 fail intermittently on RHEL 8.x, rerun the tests and they will pass.

  * Test bug73594.phpt is a known issue. For more [info](https://bugs.php.net/bug.php?id=80792).

* _Following Test Cases will fail on both s390x and intel:_

  * SLES(12 SP5, 15 SP2): Test setlocale_variation2.phpt
  * RHEL 7.x: Test bug76815.phpt

  _**Note:**_
  * _For the execution of `ext/pdo_mysql`,`ext/mysqli` and `ext/pdo_pgsql` test case modules, Mysql and Postgresql server needs to be up and running. Also should have a test database and needed environment variables set._

## Step 5: Install PHP

  ```bash
      cd "$SOURCE_ROOT/php-${PACKAGE_VERSION}"
      sudo make install

      sudo cp php.ini-development $PREFIX/lib/
  ```

## Step 6: Verify installation

  ```bash
    /usr/local/bin/php -v
  ```
  The output should be similar to:
  ```bash
    PHP 8.0.11 (cli) (built: Oct 21 2021 17:04:06) ( NTS )
    Copyright (c) The PHP Group
    Zend Engine v4.0.11, Copyright (c) Zend Technologies
  ```
### References:

- [PHP Website](https://www.php.net/)
- [PHP Wiki](https://wiki.php.net)
- [PHP Source Code](https://github.com/php/php-src)
- [PHP Installation Guide](https://www.php.net/manual/en/install.unix.debian.php)
