# Building PHP

Below versions of PHP are available in respective distributions at the time of creation of these build instructions:

* RHEL (7.6, 7.7) has `5.4.16-46`
* RHEL (8.1) has `7.2.24`
* SLES 12 SP4 has `7.0.7`
* SLES 15 SP1 has `7.2.5`
* Ubuntu (16.04) has `7.0.35`
* Ubuntu (18.04) has `7.2.60`

The instructions provided below specify the steps to build PHP v7.3.10 on Linux on IBM Z for the following distributions:

* RHEL (7.6, 7.7, 8.1)
* SLES (12 SP4, 15 SP1)
* Ubuntu (16.04, 18.04)

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Building and Installing PHP

### 1) Install dependencies

* RHEL (7.6, 7.7)

    ```bash
    sudo yum install -y autoconf automake bison flex bzip2-devel curl-devel freetype-devel gcc gcc-c++ gdbm-devel git gmp-devel libdb-devel libjpeg-devel openldap-devel libpng-devel libtool libxml2-devel libXpm-devel libxslt-devel make mysql-devel net-snmp-devel openssl-devel pcre-devel pkgconfig postgresql-devel readline-devel wget tar patch aspell-devel enchant-devel
    ```

* RHEL (8.1)

    ```bash
    sudo yum install -y autoconf automake bison flex bzip2-devel curl-devel freetype-devel gcc gcc-c++ gdbm-devel git gmp-devel libdb-devel libjpeg-devel openldap-devel libpng-devel libtool libxml2-devel libXpm-devel libxslt-devel make mysql-devel net-snmp-devel openssl-devel pcre-devel pkgconfig postgresql-devel readline-devel wget tar patch cmake glib2-devel glib2 aspell aspell-devel
    ```

* SLES (12 SP4)

    ```bash
    sudo zypper install -y autoconf automake flex bison bzip2 cyrus-sasl-devel freetype2-devel gcc gcc-c++ gdbm-devel git gmp-devel libdb-4_8-devel libcurl-devel libjpeg62-devel libmysqlclient-devel libopenssl-devel libpng16-compat-devel libpng16-devel libpq5 libtool libxml2-devel libXpm-devel libxslt-devel make net-snmp-devel openldap2-devel pcre-devel pkg-config readline-devel wget tar gzip gawk glibc-locale cmake patch which w3m enchant-devel postgresql10-devel aspell-devel
    ```

* SLES (15 SP1)

    ```bash
    sudo zypper install -y autoconf automake flex bison bzip2 cyrus-sasl-devel freetype2-devel gcc gcc-c++ gdbm-devel git gmp-devel libdb-4_8-devel libcurl-devel libjpeg62-devel libmysqlclient-devel libopenssl-devel libpng16-compat-devel libpng16-devel libpq5 libtool libxml2-devel libXpm-devel libxslt-devel make net-snmp-devel openldap2-devel pcre-devel pkg-config readline-devel wget tar gzip gawk glibc-locale cmake patch which w3m enchant-devel postgresql10-devel
    ```

* Ubuntu (16.04, 18.04)

    ```bash
    sudo apt-get update && \
    sudo apt-get install -y locales language-pack-de libgmp-dev libenchant-dev libaspell-dev librecode-dev  autoconf automake bison gcc git libbz2-dev  libcurl4-gnutls-dev libfreetype6-dev libjpeg-dev libmysqlclient-dev libsqlite3-dev libpng-dev libpq-dev libreadline-dev  libxml2-dev libxpm-dev libxslt1-dev libzip-dev make openssl pkg-config patch re2c libssl-dev libgdbm-dev libtidy-dev libaspell-dev postgresql libpspell-dev
    ```

* Build Additional Dependencies (RHEL and SLES only)

  * CMake 3.7.2 (RHEL 7.6, 7.7 Only)

    ```bash
    cd /<source_root>
    wget https://cmake.org/files/v3.7/cmake-3.7.2.tar.gz
    tar xzf cmake-3.7.2.tar.gz
    cd cmake-3.7.2
    ./configure --prefix=/usr/local
    make && sudo make install
    export PATH=/usr/local/bin:$PATH
    ```

  * libzip v1.4.0 (RHEL 7.6, 7.7 and SLES Only)

    ```bash
    cd /<source_root>
    git clone https://github.com/nih-at/libzip
    cd  libzip
    git checkout rel-1-4-0
    mkdir build && cd build
    cmake ..
    make
    sudo make install
    ```
	
  * tidy 5.6.0
    
    ```bash
    cd /<source_root>
    git clone https://github.com/htacg/tidy-html5.git
    cd tidy-html5/
    git checkout 5.6.0
    cd build/cmake
    cmake ../.. -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr
    make
    sudo make install
    sudo ldconfig /usr/local/lib
    ```

  * enchant 1.5.0 (RHEL 8.1 only)
    
    ```bash
    cd /<source_root>
    wget https://github.com/AbiWord/enchant/archive/enchant-1-5-0.tar.gz
    tar xfz enchant-1-5-0.tar.gz
    cd enchant-enchant-1-5-0/
    ./autogen.sh
    make
    sudo make install
    sudo ldconfig /usr/local/lib
    ```

  * aspell 0.60.7 (SLES 15 SP1 only)
    ```bash
    cd /<source_root>
    wget https://ftp.gnu.org/gnu/aspell/aspell-0.60.7.tar.gz
    tar xzf aspell-0.60.7.tar.gz
    cd aspell-0.60.7
    ./configure
    make
    sudo make install
    sudo ldconfig /usr/local/lib
    ```

	
### 2) Get the source code

```bash
cd /<source_root>
git clone git://github.com/php/php-src.git
cd php-src
git checkout tags/php-7.3.10
```

### 3) Build PHP

* Apply below required patches ( All distros )
  * Create a patch file `</source_root/>/php-src/msgformat_helpers.cpp.diff` with the following content:

    ```diff
    @@ -191,10 +191,10 @@ static HashTable *umsg_parse_format(MessageFormatter_object *mfo,

             if (name_part.getType() == UMSGPAT_PART_TYPE_ARG_NAME) {
                 UnicodeString argName = mp.getSubstring(name_part);
    -                if ((storedType = (Formattable::Type*)zend_hash_str_find_ptr(ret, (char*)argName.getBuffer(), argName.length())) == NULL) {
    +                    if ((storedType = (Formattable::Type*)zend_hash_str_find_ptr(ret, (char*)argName.getBuffer(), argName.length() * sizeof(UChar))) == NULL) {
                             /* not found already; create new entry in HT */
                             Formattable::Type bogusType = Formattable::kObject;
    -                        storedType = (Formattable::Type*)zend_hash_str_update_mem(ret, (char*)argName.getBuffer(), argName.length(),
    +                        storedType = (Formattable::Type*)zend_hash_str_update_mem(ret, (char*)argName.getBuffer(), argName.length() * sizeof(UChar),
                                             (void*)&bogusType, sizeof(bogusType));
                         }
                     } else if (name_part.getType() == UMSGPAT_PART_TYPE_ARG_NUMBER) {
    @@ -450,7 +450,7 @@ U_CFUNC void umsg_format_helper(MessageFormatter_object *mfo,
                     continue;
                 }

    -            storedArgType = (Formattable::Type*)zend_hash_str_find_ptr(types, (char*)key.getBuffer(), key.length());
    +            storedArgType = (Formattable::Type*)zend_hash_str_find_ptr(types, (char*)key.getBuffer(), key.length() * sizeof(UChar));
             }

             if (storedArgType != NULL) {
    ```

  * Create a patch file `</source_root/>/php-src/sendrecvmsg.c.diff` with the following content:

    ```diff
    @@ -106,7 +106,7 @@ static void init_ancillary_registry(void)
         entry.to_array          = to; \rm 
         key.cmsg_level          = level; \
         key.cmsg_type           = type; \
    -    zend_hash_str_update_mem(&ancillary_registry.ht, (char*)&key, sizeof(key) - 1, (void*)&entry, sizeof(entry))
    +    zend_hash_str_update_mem(&ancillary_registry.ht, (char*)&key, sizeof(key), (void*)&entry, sizeof(entry))

     #if defined(IPV6_PKTINFO) && HAVE_IPV6
         PUT_ENTRY(sizeof(struct in6_pktinfo), 0, 0, from_zval_write_in6_pktinfo,
    @@ -156,7 +156,7 @@ ancillary_reg_entry *get_ancillary_reg_entry(int cmsg_level, int msg_type)
         tsrm_mutex_unlock(ancillary_mutex);
     #endif

    -    if ((entry = zend_hash_str_find_ptr(&ancillary_registry.ht, (char*)&key, sizeof(key) - 1)) != NULL) {
    +    if ((entry = zend_hash_str_find_ptr(&ancillary_registry.ht, (char*)&key, sizeof(key))) != NULL) {
                 return entry;
         } else {
                 return NULL;
    ```

  * Apply the patches:

    ```bash
    patch --ignore-whitespace ext/intl/msgformat/msgformat_helpers.cpp msgformat_helpers.cpp.diff
    patch --ignore-whitespace ext/sockets/sendrecvmsg.c sendrecvmsg.c.diff
    ```


* Install extensions dependencies
  * Build ICU ( SLES 12 SP4, 15 SP1)

    ```bash
    cd /<source_root>
    wget https://github.com/unicode-org/icu/archive/release-55-1.tar.gz
    tar zxf release-55-1.tar.gz
    cd icu-release-55-1/icu4c/source
    test -f /usr/include/xlocale.h || sudo ln -sf /usr/include/locale.h /usr/include/xlocale.h
    ./configure --prefix=/usr/local && make
    sudo make install
    sudo ldconfig /usr/local/lib
    ```

  * RHEL (7.6, 7.7, 8.1)

    ```bash
    sudo yum install libicu-devel icu
    ```

  * Ubuntu (16.04, 18.04)

    ```bash
    sudo apt-get install libicu-dev
    ```

* Convert resource bundles to correct format

  ```bash
  cd /<source_root>/php-src
  icupkg -tb ext/intl/tests/_files/resourcebundle/root.res
  icupkg -tb ext/intl/tests/_files/resourcebundle/es.res
  icupkg -tb ext/intl/tests/_files/resourcebundle/res_index.res
  ```

  ***Note***: If `icupkg` command is not found, make sure `/usr/local/sbin` is in the `PATH` environment variable, you can add it via `export PATH=$PATH:/usr/local/sbin`

  ```bash
  cd /<source_root>/php-src
  ./buildconf --force
  ./configure --prefix=/usr/local --enable-phpdbg --enable-fpm --with-pdo-mysql=mysqlnd --with-mysqli=mysqlnd --with-pgsql --with-pdo-pgsql --with-pdo-sqlite --enable-intl --without-pear --with-gd --with-jpeg-dir=/usr --with-png-dir=/usr --enable-exif --enable-zip --without-libzip --with-zlib --with-zlib-dir=/usr --enable-soap --enable-xmlreader --with-xsl --with-curl=/usr --with-xmlrpc --enable-sysvsem --enable-sysvshm --enable-shmop --enable-pcntl --with-readline --enable-mbstring --with-curl --with-gettext --enable-sockets --with-bz2 --with-openssl --with-gmp --enable-bcmath --enable-calendar --enable-ftp --with-enchant=/usr --enable-wddx --with-freetype-dir=/usr --with-xpm-dir=/usr --with-kerberos --enable-sysvmsg --enable-zend-test=shared --without-pcre-jit --with-tidy --with-pspell=/usr
  make clean
  make -j$(cat /proc/cpuinfo | grep 'processor ' | wc -l)
  ```


  _**Note:**_

  * _Replace flag `--with-enchant=/usr` with `--with-enchant=/usr/local` in the above `./configure` command for RHEL 8.1 only._
  * _Replace flag `--with-pspell=/usr` with `--with-pspell=/usr/local` in the above `./configure` command for SLES 15 SP1 only._  

#### 4) Run test cases (Optional)

```bash
mv ext/opcache/tests/log_verbosity_bug.phpt ext/opcache/tests/backlog_verbosity_bug.phptback
./sapi/cli/php run-tests.php -P -d extension=`pwd`/modules/zend_test.so -g "FAIL,XFAIL,BORK,WARN,LEAK,SKIP" --offline 
```
_**Note:**_

* _For `./ext/soap/tests/bugs/bug76348.phpt` test case: This failure appear on x86_64 and s390x_
* _For `ext/enchant/tests/dict_suggest.phpt` test case: This test failure is fixed in later release , refer to this [issue](https://bugs.php.net/bug.php?id=79311) for details._  
* _For the execution of `ext/pdo_mysql`,`ext/mysqli` and `ext/pdo_pgsql` test case modules, Mysql and Postgresql server needs to be up and running. Also should have a test database._   

#### 5) Install PHP

```bash
sudo make install
sudo install -m644 php.ini-production /usr/local/etc/php.ini
sudo sed -i 's@php/includes"@&\ninclude_path = ".:/usr/local/lib/php"@' /usr/local/etc/php.ini
```

#### 6) Verify install success

```bash
php -v
```

### References:

[PHP Website](https://www.php.net/)  
[PHP Wiki](https://wiki.php.net)  
[PHP Source Code](https://github.com/php/php-src)  
