# Building PHP

Below versions of PHP are available in respective distributions at the time of creation of these build instructions:

- RHEL (7.8, 7.9) has `5.4.16`
- RHEL (8.6, 8.7, 8.8) have `7.2.24`
- RHEL (9.0, 9.1, 9.2) have `8.0.27`
- SLES 12 SP5 has `7.4.33`
- SLES (15 SP4, 15 SP5) have `8.0.29`
- Ubuntu 20.04 has `7.4.3`
- Ubuntu (22.04, 22.10, 23.04) have `8.1.7`

The instructions provided below specify the steps to build [PHP](https://www.php.net/) v8.2.7 on Linux on IBM Z for the following distributions:

- RHEL (7.8, 7.9, 8.46, 8.7, 8.8, 9.0, 9.1, 9.2)
- SLES (12 SP5, 15 SP4, 15 SP5)
- Ubuntu (20.04, 22.04, 22.10, 23.04)

_**General Notes:**_

- _When following the steps below please use a standard permission user unless otherwise specified._
- _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Build using script

If you want to build PHP using manual steps, go to STEP 2.

Use the following commands to build PHP using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/PHP). Please make sure you have wget installed.

```
wget https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/PHP/8.2.7/build_php.sh

# Build PHP
bash build_php.sh   [Provide -t option for executing build with tests]
```

If the build completes successfully, go to Step 6. In case of error, check `logs` for more details or go to Step 2 to follow manual build steps.

## Step 2: Install prerequisites

```bash
export SOURCE_ROOT=/<source_root>/
PACKAGE_NAME="PHP"
PACKAGE_VERSION="8.2.7"
PHP_URL="https://www.php.net/distributions/php-${PACKAGE_VERSION}.tar.gz"
```

### 2.1) Install the system dependencies

- RHEL (7.8, 7.9)

  ```bash
  sudo yum install -y autoconf curl libcurl libcurl-devel libtool wget libxml2 libxml2-devel ncurses ncurses-devel libzip-devel libzip zlib-devel bzip2 git tar gcc gcc-c++ postgresql postgresql-devel pkgconfig make tcl
  ```

- RHEL (8.6, 8.7, 8.8)

  ```bash
  sudo yum install -y autoconf curl libtool openssl-devel libcurl libcurl-devel libxml2 libxml2-devel readline readline-devel libzip-devel libzip nginx openssl pkgconf zlib-devel bzip2 sqlite-libs sqlite-devel oniguruma oniguruma-devel libpq-devel git curl tar make binutils gcc-toolset-10-gcc gcc-toolset-10-gcc-c++ binutils wget
  ```

- RHEL (9.0, 9.1, 9.2)

  ```bash
  sudo yum install -y autoconf curl libtool openssl-devel libcurl-minimal libcurl-devel libxml2 libxml2-devel readline readline-devel libzip-devel libzip nginx openssl pkgconf zlib-devel sqlite-libs sqlite-devel oniguruma oniguruma-devel libpq-devel git curl tar make binutils gcc gcc-g++ bzip2 binutils wget
  ```

- SLES 12 SP5

  ```bash
  sudo zypper install -y autoconf curl libtool libxml2 libxml2-devel readline readline-devel libcurl4 libcurl-devel libreadline6 nginx libzip-devel libzip2 pkg-config oniguruma-devel git tar postgresql10-devel postgresql10 sqlite3-devel zlib-devel gcc gcc-c++ make gmp-devel mpfr-devel mpc-devel bzip2 wget
  ```

- SLES (15 SP4, 15 SP5)

  ```bash
  sudo zypper install -y autoconf curl libtool openssl-devel libxml2 libxml2-devel readline readline-devel libcurl4 libcurl-devel libreadline7 openssl libzip-devel pkg-config oniguruma-devel git tar sqlite3-devel zlib-devel gcc gcc-c++ libzip5 postgresql14 nginx postgresql14-server-devel make gzip gawk gmp-devel mpfr-devel mpc-devel bzip2 wget
  ```

- Ubuntu (20.04, 22.04, 22.10, 23.04)

  ```bash
  sudo apt-get update
  sudo apt-get install -y locales language-pack-de autoconf build-essential curl libtool libssl-dev libcurl4-openssl-dev libxml2-dev libreadline8 libreadline-dev libzip-dev nginx openssl pkg-config zlib1g-dev libsqlite3-dev libonig-dev libpq-dev gcc-10 g++-10 git curl tar gcc make bzip2 wget
  ```

### 2.2) Set up GCC 10

- Build GCC 10.3.0 and update alternative for cc (On RHEL 7.x, SLES, UB 20.04)

  ```bash
  ver=10.3.0
    cd "$SOURCE_ROOT"
  wget https://ftp.gnu.org/gnu/gcc/gcc-${ver}/gcc-${ver}.tar.gz
  tar xvf gcc-${ver}.tar.gz
  cd gcc-${ver}
  ./contrib/download_prerequisites
  mkdir build-gcc; cd build-gcc
  ../configure --enable-languages=c,c++ --disable-multilib
  make -j$(nproc)
  sudo make install
  sudo update-alternatives --install /usr/bin/cc cc /usr/local/bin/gcc 40
  ```

- Set up Env variables for GCC (Only on RHEL 8.x)

  ```bash
  source /opt/rh/gcc-toolset-10/enable
  ```
- Install Wget (Only on Ubuntu 18.04)

  ```bash
  cd $HOME
  wget https://ftp.gnu.org/gnu/wget/wget-1.20.3.tar.gz
  tar -xzf  wget-1.20.3.tar.gz
  cd wget-1.20.3
  ./configure
  make
  sudo make install
  export PATH=/usr/local/bin:$PATH
  ```

### 2.3) Set up other Env variables:

- Set Environment (Only on RHEL 7.x and SLES)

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

- Set Environment (Only on RHEL (8.x, 9.x) and Ubuntu)

  ```bash
  export PREFIX=/usr/local
  export PATH=${PREFIX}/bin${PATH:+:${PATH}}
  ```

### 2.4) Build additional dependencies

- Oniguruma (Only on RHEL 7.x)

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

- Readline (Only on RHEL 7.x)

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

- Openssl (Only on RHEL 7.x and SLES 12 SP5)

  ```bash
  ver=1.1.1g
  cd $SOURCE_ROOT
  wget --no-check-certificate https://www.openssl.org/source/old/1.1.1/openssl-${ver}.tar.gz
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

- Sqlite3 (Only on RHEL 7.x)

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

- Curl (Only on SLES)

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

- Get the source code

    ```bash
    cd "$SOURCE_ROOT"
    wget -qO- $PHP_URL | tar xzf -
    ```

- Configure and build
  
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

- Run tests (on all distros):

    ```bash
    cd "$SOURCE_ROOT/php-${PACKAGE_VERSION}"
    rm ./ext/opcache/tests/log_verbosity_bug.phpt
    make test
    ```

- _Following Test Cases will fail on s390x:_
  - Tests `stream_isatty`: Pass on re-run.
  
- _Following Test Cases will fail on both s390x and intel:_
  - RHEL 9.x, SLES 12 SP5: `ext/standard/tests/strings/setlocale_variation2.phpt`
  - RHEL 7.x : `ext/curl/tests/curl_copy_handle_xferinfo.phpt`
  - RHEL 8.x, 9.x:  
     ```
     ext/curl/tests/curl_upkeep_001.phpt
     ext/openssl/tests/openssl_x509_verify.php
     ext/openssl/tests/session_meta_capture.phpt
     ext/openssl/tests/stream_crypto_flags_001.phpt
     ext/openssl/tests/stream_crypto_flags_002.phpt  
     ext/openssl/tests/stream_crypto_flags_003.phpt 
     ext/openssl/tests/stream_crypto_flags_004.phpt  
     ext/openssl/tests/tls_min_v1.0_max_v1.1_wrapper.phpt
     ext/openssl/tests/tls_wrapper.phpt
     ext/openssl/tests/tls_wrapper_with_tls_v1.3.phpt
     ext/openssl/tests/tlsv1.0_wrapper.phpt
     ext/openssl/tests/tlsv1.1_wrapper.phpt  
     ext/phar/tests/phar_setsignaturealgo2.phpt
     ext/phar/tests/tar/phar_setsignaturealgo2.phpt
     ext/phar/tests/tar/tar_openssl_hash.phpt
     ext/phar/tests/test_signaturealgos.phpt
     ext/phar/tests/zip/phar_setsignaturealgo2.phpt
     ext/iconv/tests/bug52211.phpt
     ext/iconv/tests/bug79200.phpt
     ext/iconv/tests/eucjp2iso2022jp.phpt
     ext/iconv/tests/eucjp2sjis.phpt
     ext/iconv/tests/eucjp2utf8.phpt
     ext/iconv/tests/gh7980.phpt
     ext/iconv/tests/iconv_basic.phpt
     ext/iconv/tests/iconv_mime_decode.phpt
     ext/iconv/tests/iconv_mime_encode.phpt
     ext/iconv/tests/iconv_stream_filter.phpt
     ext/iconv/tests/iconv_stream_filter_delimiter.phpt
     ext/iconv/tests/iconv_strlen.phpt
     ext/iconv/tests/iconv_strpos.phpt
     ext/iconv/tests/iconv_strrpos.phpt
     ext/iconv/tests/iconv_substr.phpt
     ext/iconv/tests/ob_iconv_handler.phpt
     ```

  _**Note:**_

  - _For the execution of `ext/pdo_mysql`,`ext/mysqli` and `ext/pdo_pgsql` test case modules, Mysql and Postgresql server needs to be up and running. Also should have a test database and needed environment variables set._
  - _To run individual test, you can execute the following command to execute the test by testname:_
    ```
    make test TESTS=xxx
    ```
    For example, if test stream_isatty_err.phpt fails, you can execute the individual test by:
    ```
    make test TESTS=tests/output/stream_isatty_err.phpt
    ```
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
PHP 8.2.7 (cli) (built: Jun  9 2023 13:18:11) (NTS)
Copyright (c) The PHP Group
Zend Engine v4.2.7, Copyright (c) Zend Technologies
```

### References:

- [PHP Website](https://www.php.net/)
- [PHP Wiki](https://wiki.php.net)
- [PHP Source Code](https://github.com/php/php-src)
- [PHP Installation Guide](https://www.php.net/manual/en/install.unix.debian.php)
