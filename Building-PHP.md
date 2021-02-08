# Building PHP

Below versions of PHP are available in respective distributions at the time of creation of these build instructions:

* RHEL (7.7, 7.8, 7.9) has `5.4.16`
* RHEL (8.1) has `7.2.11`
* RHEL (8.2) has `7.2.24`
* SLES (12 SP5, 15 SP2) has `7.4.6`
* SLES (15 SP1) has `7.2.5`
* Ubuntu (18.04) has `7.2.24`
* Ubuntu (20.04) has `7.4.3`
* Ubuntu (20.10) has `7.4.9`

The instructions provided below specify the steps to build PHP v7.4.11 on Linux on IBM Z for the following distributions:

* RHEL (7.7, 7.8, 7.9, 8.1, 8.2)
* SLES (12 SP5, 15 SP1, 15 SP2)
* Ubuntu (18.04, 20.04, 20.10)


_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._



## Step 1: Build using script

If you want to build PHP using manual steps, go to STEP 2.

Use the following commands to build PHP using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/PHP). Please make sure you have wget installed.

```
wget https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/PHP/7.4.11/build_php.sh

# Build PHP
bash build_php.sh   [Provide -t option for executing build with tests]
```

If the build completes successfully, go to Step 6. In case of error, check `logs` for more details or go to Step 2 to follow manual build steps.


## Step 2: Install prerequisites

* Set Environment

  ```bash
    export SOURCE_ROOT=/<source_root>/

    PACKAGE_NAME="PHP"
    PACKAGE_VERSION="7.4.11"

    PHP_URL="https://www.php.net/distributions/php-${PACKAGE_VERSION}.tar.gz"

    PATCH_URL="https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/${PACKAGE_NAME}/${PACKAGE_VERSION}/patch"

    export PREFIX=/usr/local
    export PATH=${PREFIX}/bin${PATH:+:${PATH}}

    PKG_CONFIG_PATH=${PREFIX}/lib/pkgconfig${PKG_CONFIG_PATH:+:${PKG_CONFIG_PATH}}:${PREFIX}/lib64/pkgconfig
    export PKG_CONFIG_PATH

    LD_LIBRARY_PATH=${PREFIX}/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}:${PREFIX}/lib:/usr/lib64
    export LD_LIBRARY_PATH

    CMAKE=$PREFIX/bin/cmake

    IDIR=/usr
    ZLIB_DIR=${IDIR}
    TIDY_DIR=${IDIR}
    PSPELL_DIR=${IDIR}
    ENCHANT_DIR=${IDIR}
  ```

### 2.1) Install the system dependencies


* Downgrade libc (only on RHEL 7.8):

    ```bash
    sudo yum list installed glibc-2.17-307.el7.1.s390
    if [[ $? ]]; then
        sudo yum downgrade -y glibc glibc-common
        sudo yum downgrade -y krb5-libs
        sudo yum downgrade -y libss e2fsprogs-libs e2fsprogs libcom_err
        sudo yum downgrade -y libselinux-utils libselinux-python libselinux
    fi
    ```


* RHEL (7.x)

    ```bash
    sudo yum install -y bzip2-devel curl-devel enchant-devel freetype-devel gmp-devel libjpeg-devel krb5-devel libpng-devel postgresql-devel mysql-devel aspell-devel cyrus-sasl-devel sqlite-devel libxml2-devel libXpm-devel libxslt-devel recode-devel readline-devel openssl-devel gdbm-devel libdb-devel openldap-devel pcre-devel net-snmp-devel autoconf automake make patch curl git pkgconfig libtool gcc gcc-c++ bison openssl aspell
    ```

* RHEL (8.x)

    ```bash
    sudo yum install -y bzip2-devel curl-devel freetype-devel gmp-devel libicu-devel libjpeg-devel krb5-devel libpng-devel postgresql-devel mysql-devel aspell-devel cyrus-sasl-devel sqlite-devel libxml2-devel libXpm-devel libxslt-devel recode-devel readline-devel gdbm-devel libdb-devel glib2-devel glib2 openldap-devel pcre-devel net-snmp-devel autoconf automake make cmake patch curl git pkgconfig libtool gcc gcc-c++ bison icu aspell

    CMAKE=cmake
    ```

* SLES (12 SP5)

    ```bash
    sudo zypper install -y libcurl-devel enchant-devel freetype2-devel gmp-devel libjpeg62-devel libpng16-compat-devel libpng16-devel libpq5 postgresql10-devel libmysqlclient-devel sqlite3-devel cyrus-sasl-devel libxml2-devel libXpm-devel libxslt-devel readline-devel libopenssl-devel gdbm-devel libdb-4_8-devel openldap2-devel pcre-devel net-snmp-devel autoconf automake make patch curl git pkg-config libtool gcc gcc-c++ tar gzip gawk glibc-locale bzip2 bison krb5-devel aspell-devel aspell
    ```

* SLES (15 SP1, 15 SP2)

    ```bash
    sudo zypper install -y libcurl-devel enchant-devel freetype2-devel gmp-devel libjpeg62-devel libpng16-compat-devel libpng16-devel libpq5 postgresql10-devel libmysqlclient-devel sqlite3-devel cyrus-sasl-devel libxml2-devel libXpm-devel libxslt-devel readline-devel libopenssl-devel gdbm-devel libdb-4_8-devel openldap2-devel pcre-devel net-snmp-devel autoconf automake make patch curl git pkg-config libtool gcc gcc-c++ tar gzip gawk glibc-locale bzip2 bison libicu-devel krb5-devel
    ```

* Ubuntu (18.04)

    ```bash
    sudo apt-get update

    sudo apt-get install -y locales language-pack-de libaspell-dev libbz2-dev libcurl4-gnutls-dev libenchant-dev libfreetype6-dev libgmp-dev libicu-dev libjpeg-dev libkrb5-dev libonig-dev libpng-dev libpq-dev libpspell-dev libsasl2-dev libsqlite3-dev libsodium-dev libtidy-dev libxml2-dev libxpm-dev libxslt1-dev libzip-dev librecode-dev libreadline-dev libssl-dev libpq-dev libmysqlclient-dev libgdbm-dev autoconf automake make patch curl git pkg-config libtool gcc g++ openssl re2c
    ```

* Ubuntu (20.04, 20.10)

    ```bash
    sudo apt-get update

    sudo apt-get install -y locales language-pack-de libaspell-dev libbz2-dev libcurl4-gnutls-dev libenchant-dev libfreetype6-dev libgmp-dev libicu-dev libjpeg-dev libkrb5-dev libonig-dev libpng-dev libpq-dev libpspell-dev libsasl2-dev libsqlite3-dev libsodium-dev libtidy-dev libxml2-dev libxpm-dev libxslt1-dev libzip-dev librecode-dev libreadline-dev libpq-dev libmysqlclient-dev libgdbm-dev autoconf automake make patch curl git pkg-config libtool gcc g++ re2c
    ```

### 2.2) Build additional dependencies

  * OpenSSL (Only on Ubuntu 20.04, Ubuntu 20.10 and RHEL 8.x)
    ```bash
      # Ubuntu 20.04, 20.10: ver=1_1_1c
      # RHEL 8.x: ver=1_0_2l

      cd "$SOURCE_ROOT"
      git clone git://github.com/openssl/openssl.git
      cd openssl
      git checkout OpenSSL_${ver}
      ./config --prefix=$PREFIX shared
      make
      sudo make install
    ```

  * Bison (Only on Ubuntu)
    ```bash
      ver=3.6
      cd "$SOURCE_ROOT"
      url=https://ftp.gnu.org/gnu/bison/bison-${ver}.tar.gz
      curl -sSL $url | tar xzf -
      cd bison-${ver}
      ./configure --prefix=${PREFIX}
      make
      sudo make install
    ```


  * CMake (Only on RHEL 7.x and SLES)

    ```bash
      ver=3.12.4
      cd "$SOURCE_ROOT"
      url=https://github.com/Kitware/CMake/releases/download/v${ver}/cmake-${ver}.tar.gz
      curl -sSL $url | tar xzf -
      cd cmake-${ver}
      ./bootstrap
      make
      sudo make install
    ```

  * libzip (Only on RHEL and SLES)

    ```bash
      ver=rel-1-4-0

      cd "$SOURCE_ROOT"
      git clone https://github.com/nih-at/libzip
      cd libzip
      git checkout ${ver}
      mkdir build && cd build
      $CMAKE .. -DCMAKE_INSTALL_PREFIX=${PREFIX}
      make
      sudo make install

      ZLIB_DIR=${PREFIX}
    ```

  * tidy (Only on RHEL and SLES)

    ```bash
      ver=5.6.0

      cd "$SOURCE_ROOT"
      git clone https://github.com/htacg/tidy-html5.git
      cd tidy-html5/
      git checkout ${ver}
      cd build/cmake
      $CMAKE ../.. -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=${PREFIX}
      make
      sudo make install

      TIDY_DIR=${PREFIX}
    ```


  * Oniguruma (Only on RHEL and SLES)

    ```bash
      ver=v6.9.5

      cd "$SOURCE_ROOT"
      git clone https://github.com/kkos/oniguruma
      cd oniguruma
      git checkout ${ver}
      autoreconf -vfi
      ./configure --prefix=${PREFIX}
      make
      sudo make install
    ```

  * enchant (Only on RHEL 8.x, SLES 15 SP2)

    ```bash
      ver=1-5-0

      cd "$SOURCE_ROOT"
      url=https://github.com/AbiWord/enchant/archive/enchant-${ver}.tar.gz
      curl -sSL $url | tar xzf -

      cd enchant-enchant-${ver}
      ./autogen.sh
      make
      sudo make install

      ENCHANT_DIR=${PREFIX}
    ```


  * ICU (Only on RHEL 7.x, and SLES)

    ```bash
      ver=55-1

      cd "$SOURCE_ROOT"
      url=https://github.com/unicode-org/icu/archive/release-${ver}.tar.gz
      curl -sSL $url | tar xzf -
      cd icu-release-${ver}/icu4c/source

      ./configure --prefix=${PREFIX}
      CFLAGS=-D__USE_XOPEN2K8 CXXFLAGS=-D__USE_XOPEN2K8 make
      sudo make install
    ```

  * aspell (Only on SLES 15 SP1, SLES 15 SP2)
    ```bash
      ver=0.60.7

      cd "$SOURCE_ROOT"
      url=https://ftp.gnu.org/gnu/aspell/aspell-${ver}.tar.gz
      curl -sSL $url | tar xzf -
      cd aspell-${ver}
      ./configure --prefix=${PREFIX}
      make
      sudo make install

      PSPELL_DIR=${PREFIX}
    ```


## Step 3: Build PHP

* Get the source code
  ```bash
    cd "$SOURCE_ROOT"

    curl -sSL $PHP_URL | tar xzf -
  ```

* Apply required patches

  ```bash
    cd "$SOURCE_ROOT/php-${PACKAGE_VERSION}"
    curl -sSL ${PATCH_URL}/nan.diff | patch -p1
    curl -sSL ${PATCH_URL}/infinity.diff | patch -p1
    curl -sSL ${PATCH_URL}/reflection.diff | patch -p1
  ```

* Convert resource bundles to correct format

  ```bash
    cd "$SOURCE_ROOT/php-${PACKAGE_VERSION}"
    icupkg -tb ext/intl/tests/_files/resourcebundle/root.res
    icupkg -tb ext/intl/tests/_files/resourcebundle/es.res
    icupkg -tb ext/intl/tests/_files/resourcebundle/res_index.res
  ```

  ***Note***: If `icupkg` command is not found, make sure `/usr/local/sbin` is in the `PATH` environment variable, you can add it via `export PATH=$PATH:/usr/local/sbin`

* Configure and build

  ***Note***: Add `PG_CONFIG=/usr/lib/postgresql10/bin/pg_config` before configuration(Only on SLES 15 SP2)

  ```bash
    cd "$SOURCE_ROOT/php-${PACKAGE_VERSION}"
    ./configure --prefix=${PREFIX} \
      --without-pcre-jit --without-pear \
      --with-pdo-mysql=mysqlnd --with-mysqli=mysqlnd \
      --with-pgsql --with-pdo-pgsql --with-pdo-sqlite \
      --with-readline --with-gettext \
      --enable-gd --with-jpeg --with-freetype --with-xpm \
      --with-kerberos --with-openssl \
      --with-xsl --with-xmlrpc --with-bz2 --with-gmp --with-zip \
      --with-mhash --disable-inline-optimization \
      --enable-intl --enable-fpm --enable-exif \
      --enable-xmlreader --enable-sockets \
      --enable-sysvsem --enable-sysvshm --enable-sysvmsg --enable-shmop \
      --enable-pcntl --enable-mbstring --enable-soap \
      --enable-bcmath --enable-calendar --enable-ftp \
      --enable-zend-test=shared \
      --with-curl=${IDIR} \
      --with-zlib --with-zlib-dir=${ZLIB_DIR} \
      --with-tidy=${TIDY_DIR} \
      --with-pspell=${PSPELL_DIR} \
      --with-enchant=${ENCHANT_DIR}

    make -j 8
  ```



## Step 4: Run test cases (Optional)

  * Apply test patch (only on RHEL 7.x)

    ```bash
        cd "$SOURCE_ROOT/php-${PACKAGE_VERSION}"
        curl -sSL ${PATCH_URL}/rhel7-test.diff | patch -p1
    ```

  * Apply test patch (only on RHEL 8.x)

    ```bash
        cd "$SOURCE_ROOT/php-${PACKAGE_VERSION}"
        curl -sSL ${PATCH_URL}/rhel8-test.diff | patch -p1
    ```

  * Apply test patch (only on SLES)

    ```bash
        cd "$SOURCE_ROOT/php-${PACKAGE_VERSION}"
        curl -sSL ${PATCH_URL}/sles-test.diff | patch -p1
    ```

  * Run tests (on all distros):

    ```bash
        cd "$SOURCE_ROOT/php-${PACKAGE_VERSION}"
        rm ./ext/opcache/tests/log_verbosity_bug.phpt

        TERM=vt100 ./sapi/cli/php run-tests.php -P -q \
          -d zend_extension=$SOURCE_ROOT/php-${PACKAGE_VERSION}/modules/opcache.so \
          -d extension=$SOURCE_ROOT/php-${PACKAGE_VERSION}/modules/zend_test.so \
          -g "FAIL,XFAIL,BORK,WARN,LEAK,SKIP" --offline
    ```

_**Note:**_

* _Following Test Case will fail on s390x:_

* Test stream_isatty fails, run the tests again and it will pass. For more [info](https://bugs.php.net/bug.php?id=75864).

* _Following Test Cases will fail on both s390x and intel:_

*  Ubuntu(18.04, 20.04): Bug #61948(CURLOPT_COOKIEFILE '' raises open_basedir restriction)<br />Bug #41655(open_basedir bypass via glob())<br />Test session_module_name() function : variation [ext/session/tests/session_module_name_variation4.phpt]<br />Test session_module_name() function : variation [ext/session/tests/session_module_name_variation4.phpt]

*  SLES(12sp5, 15sp1, 15sp2): Bug #61948 (CURLOPT_COOKIEFILE '' raises open_basedir restriction) [ext/curl/tests/bug61948-unix.phpt]<br />sendmsg()/recvmsg(): test ability to receive multiple messages (WIN32) [ext/sockets/tests/socket_sendrecvmsg_multi_msg.phpt]<br />Bug #41655 (open_basedir bypass via glob()) 1/2 [ext/standard/tests/file/bug41655_1.phpt]<br />Test disk_free_space and its alias diskfreespace() functions : basic functionality [ext/standard/tests/file/disk_free_space_basic.phpt]<br />Test glob() function: ensure no platform difference, variation 3 [ext/standard/tests/file/glob_variation5.phpt]<br />Test setlocale() function : usage variations - Setting all available locales in the platform [ext/standard/tests/strings/setlocale_variation2.phpt]

* RHEL(7.6, 7.7, 7.8, 8.1, 8.2): Bug #61948 (CURLOPT_COOKIEFILE '' raises open_basedir restriction) [ext/curl/tests/bug61948-unix.phpt]<br />pcntl_unshare() with CLONE_NEWUSER [ext/pcntl/tests/pcntl_unshare_01.phpt], pcntl_unshare() with CLONE_NEWPID [ext/pcntl/tests/pcntl_unshare_02.phpt]<br />Bug #41655 (open_basedir bypass via glob()) 1/2 [ext/standard/tests/file/bug41655_1.phpt]<br />Test glob() function: ensure no platform difference, variation 3 [ext/standard/tests/file/glob_variation5.phpt]


* _For the execution of `ext/pdo_mysql`,`ext/mysqli` and `ext/pdo_pgsql` test case modules, Mysql and Postgresql server needs to be up and running. Also should have a test database and needed environment variables set._

## Step 5: Install PHP

  ```bash
      cd "$SOURCE_ROOT/php-${PACKAGE_VERSION}"
      sudo make install

      sudo install -m644 php.ini-production ${PREFIX}/lib/php.ini
      sudo sed -i "s@php/includes\"@&\ninclude_path = \".:$PREFIX/lib/php\"@" ${PREFIX}/lib/php.ini

      sudo sed -i "s/;mysqli.allow_local_infile = On/mysqli.allow_local_infile = On/" ${PREFIX}/lib/php.ini

      sudo sed -i "s/;opcache.enable=1/opcache.enable=1/" ${PREFIX}/lib/php.ini
      sudo sed -i "s/;opcache.enable_cli=0/opcache.enable_cli=1/" ${PREFIX}/lib/php.ini
  ```

## Step 6: Verify installation

  ```bash
    /usr/local/bin/php -v
  ```

### References:

[PHP Website](https://www.php.net/)  
[PHP Wiki](https://wiki.php.net)  
[PHP Source Code](https://github.com/php/php-src)
