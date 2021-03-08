# Building PHP

Below versions of PHP are available in respective distributions at the time of creation of these build instructions:

* RHEL (7.8, 7.9) has `5.4.16`
* RHEL (8.1, 8.2, 8.3) has `7.2.24`
* SLES (12 SP5, 15 SP2) has `7.4.6`
* Ubuntu (18.04) has `7.2+60`
* Ubuntu (20.04) has `7.4+75`
* Ubuntu (20.10) has `7.4+76`

The instructions provided below specify the steps to build PHP v8.0.2 on Linux on IBM Z for the following distributions:

* RHEL (7.8, 7.9, 8.1, 8.2, 8.3)
* SLES (12 SP5, 15 SP2)
* Ubuntu (18.04, 20.04, 20.10)


_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._



## Step 1: Build using script

If you want to build PHP using manual steps, go to STEP 2.

Use the following commands to build PHP using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/PHP). Please make sure you have wget installed.

```
wget https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/PHP/8.0.2/build_php.sh

# Build PHP
bash build_php.sh   [Provide -t option for executing build with tests]
```

If the build completes successfully, go to Step 6. In case of error, check `logs` for more details or go to Step 2 to follow manual build steps.


## Step 2: Install prerequisites

* Set Environment

  ```bash
    export SOURCE_ROOT=/<source_root>/

    PACKAGE_NAME="PHP"
    PACKAGE_VERSION="8.0.2"

    PHP_URL="https://www.php.net/distributions/php-${PACKAGE_VERSION}.tar.gz"

    PATCH_URL="https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/${PACKAGE_NAME}/${PACKAGE_VERSION}/patch"

    export PREFIX=/usr/local
    export PATH=${PREFIX}/bin${PATH:+:${PATH}}

    PKG_CONFIG_PATH=${PREFIX}/lib/pkgconfig${PKG_CONFIG_PATH:+:${PKG_CONFIG_PATH}}:${PREFIX}/lib64/pkgconfig
    export PKG_CONFIG_PATH

    LD_LIBRARY_PATH=${PREFIX}/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}:${PREFIX}/lib:/usr/lib64
    export LD_LIBRARY_PATH

    LD_RUN_PATH=${PREFIX}/lib${LD_RUN_PATH:+:${LD_RUN_PATH}}
    export LD_RUN_PATH
  ```

### 2.1) Install the system dependencies


* RHEL (7.x)

    ```bash
    sudo yum install -y autoconf curl libtool openssl-devel libcurl libcurl-devel libxml2 libxml2-devel readline readline-devel libzip-devel libzip openssl zlib-devel sqlite-devel git curl tar postgresql postgresql-devel pkgconfig patch gcc make
    ```

* RHEL (8.x)

    ```bash
    sudo yum install -y autoconf curl libtool openssl-devel libcurl libcurl-devel libxml2 libxml2-devel readline readline-devel libzip-devel libzip nginx openssl pkgconf zlib-devel sqlite-libs sqlite-devel oniguruma oniguruma-devel libpq-devel git curl tar make binutils gcc-toolset-10-gcc gcc-toolset-10-gcc-c++
    ```

* SLES (12 SP5)

    ```bash
    sudo zypper install -y autoconf curl libtool openssl-devel libxml2 libxml2-devel readline readline-devel libcurl4 libcurl-devel libreadline6 nginx openssl libzip-devel libzip2 pkg-config oniguruma-devel git curl tar postgresql10-devel postgresql10 sqlite3-devel zlib-devel gcc10 gcc10-c++ make patch
    ```

* SLES (15 SP2)

    ```bash
    sudo zypper install -y autoconf curl libtool openssl-devel libxml2 libxml2-devel readline readline-devel libcurl4 libcurl-devel libreadline7 openssl libzip-devel pkg-config oniguruma-devel git curl tar sqlite3-devel zlib-devel gcc10 gcc10-c++ libzip5 postgresql12 nginx postgresql12-server-devel patch make gzip gawk
    ```

* Ubuntu (18.04)

    ```bash
    sudo apt-get update

    sudo apt-get install -y locales language-pack-de autoconf build-essential curl libtool libssl-dev libcurl4-openssl-dev libxml2-dev libreadline7 libreadline-dev libzip-dev libzip4 nginx openssl pkg-config zlib1g-dev libsqlite3-dev libonig-dev libpq-dev gcc-8 g++-8 git curl tar make patch
    ```

* Ubuntu (20.04, 20.10)

    ```bash
    sudo apt-get update

    sudo apt-get install -y locales language-pack-de autoconf build-essential curl libtool libssl-dev libcurl4-openssl-dev libxml2-dev libreadline8 libreadline-dev libzip-dev libzip5 nginx openssl pkg-config zlib1g-dev libsqlite3-dev libonig-dev libpq-dev gcc-10 g++-10 git curl tar gcc make patch
    ```

### 2.2) Build additional dependencies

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

  * gcc (Only on RHEL 7.x)

    ```bash
      ver=10.2.0

      cd $SOURCE_ROOT
      wget http://ftp.mirrorservice.org/sites/sourceware.org/pub/gcc/releases/gcc-${ver}/gcc-${ver}.tar.gz
      tar -zxvf gcc-${ver}.tar.gz
      cd gcc-${ver}
      mkdir build-gcc && cd build-gcc
      ../configure --enable-languages=c,c++ --disable-multilib
      make -j$(nproc)
      sudo make install
      sudo ln -s ${PREFIX}/bin/gcc /usr/bin/cc
      export PATH=${PREFIX}/bin:$PATH
      export LD_LIBRARY_PATH=${PREFIX}/lib64:$LD_LIBRARY_PATH
    ```


## Step 3: Build PHP

* Get the source code
  ```bash
    cd "$SOURCE_ROOT"

    curl -sSL $PHP_URL | tar xzf -
  ```

* Point cc to required compiler version
  
  * For Ubuntu (18.04, 20.04, 20.10) and SLES (12SP5, 15SP2)
  ```bash
     sudo ln -s /usr/bin/gcc-10 /usr/bin/gcc
     sudo ln -s /usr/bin/g++-10 /usr/bin/g++
     sudo ln -s /usr/bin/gcc /usr/bin/cc

     cc --version
  ```  
  
    * For Ubuntu 18.04
  ```bash
     sudo ln -s /usr/bin/gcc-8 /usr/bin/gcc
     sudo ln -s /usr/bin/g++-8 /usr/bin/g++
     sudo ln -s /usr/bin/gcc /usr/bin/cc

     cc --version
  ```

  * For RHEL (8.1, 8.2, 8.3)
  ```bash
     sudo ln -s /opt/rh/gcc-toolset-10/root/bin/gcc /usr/bin/gcc
     sudo ln -s /opt/rh/gcc-toolset-10/root/bin/g++ /usr/bin/g++
     sudo ln -s /opt/rh/gcc-toolset-10/root/bin/cc /usr/bin/cc
  ```

* Configure and build

  ```bash
    cd "$SOURCE_ROOT/php-${PACKAGE_VERSION}"
    ./configure --prefix=${PREFIX} \
      --without-pcre-jit --without-pear \
      --enable-mysqlnd --with-pdo-mysql  --with-pdo-mysql=mysqlnd \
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

  * Apply test patch (only on RHEL 7.x)

    ```bash
        cd "$SOURCE_ROOT/php-${PACKAGE_VERSION}"
        curl -sSL ${PATCH_URL}/rhel7-test.diff | patch -p1
    ```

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

* _Following Test Case will fail on s390x:_

  * Test stream_isatty fails, run the tests again and it will pass. For more [info](https://bugs.php.net/bug.php?id=75864).
  * Test ext/sockets/tests/mcast_ipv6_recv.phpt might fail. For this Test case to pass, make sure firewall is not blocking mcast ipv6 traffic.
    Firewall can be disabled using:
    ```bash
     sudo systemctl stop firewalld
     sudo systemctl disable firewalld
     sudo systemctl mask --now firewalld
    ```
  * Test socket_export_stream-3.phpt, bug80067.phpt might fail on RHEL 8.x. To fix this, patch can be used:
    ```bash
      cd "$SOURCE_ROOT/php-${PACKAGE_VERSION}"
      curl -sSL ${PATCH_URL}/rhel8-test.diff | patch -p1
    ```
  * Test bug73594.phpt is a known issue. For more [info](https://bugs.php.net/bug.php?id=80792).

* _Following Test Cases will fail on both s390x and intel:_

  * SLES(12sp5): Test setlocale_variation2.phpt
  * SLES(15SP2): Test setlocale_variation2.phpt<br />Test bug76675.phpt
  * RHEL(7.7, 7.8): Test bug77812-readline.phpt<br />Test readline_callback_handler_install_001.phpt<br />Test readline_without_input.phpt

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

### References:

[PHP Website](https://www.php.net/)  
[PHP Wiki](https://wiki.php.net)  
[PHP Source Code](https://github.com/php/php-src)
[PHP Installation Guide] (https://www.php.net/manual/en/install.unix.debian.php)
