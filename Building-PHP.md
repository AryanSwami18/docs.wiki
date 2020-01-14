# Building PHP

Below versions of PHP are available in respective distributions at the time of creation of these build instructions:

* RHEL (6.10) has `5.3.3-49`
* RHEL (7.5, 7.6, 7.7) has `5.4.16-46`
* RHEL (8.0) has `7.2.11`
* SLES 12 SP4 has `7.0.7`
* SLES 15 SP1 has `7.2.5`
* Ubuntu (16.04) has `7.0.35`
* Ubuntu (18.04) has `7.2.60`
* Ubuntu (19.10) has `7.3.69`

The instructions provided below specify the steps to build PHP v7.3.10 on Linux on IBM Z for the following distributions:

* RHEL (6.10, 7.5, 7.6, 7.7, 8.0)
* SLES (12 SP4, 15 SP1)
* Ubuntu (16.04, 18.04, 19.10)

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Building and Installing PHP

### 1) Install dependencies

* RHEL (6.10)

    ```bash
    sudo yum install -y autoconf automake bison flex bzip2-devel curl-devel freetype-devel gcc gcc-c++ gdbm-devel git gmp-devel libdbi libjpeg-turbo-devel libpng-devel libtool libxml2-devel libXpm-devel libxslt-devel make mysql-devel net-snmp-devel openldap-devel openssl-devel pcre-devel pkgconfig postgresql-devel readline-devel unixODBC-devel vim wget tar patch
    ```

* RHEL (7.5, 7.6, 7.7)

    ```bash
    sudo yum install -y autoconf automake bison flex bzip2-devel curl-devel freetype-devel gcc gcc-c++ gdbm-devel git gmp-devel libdb-devel libjpeg-devel openldap-devel libpng-devel libtool libxml2-devel libXpm-devel libxslt-devel make mysql-devel net-snmp-devel openssl-devel pcre-devel pkgconfig postgresql-devel readline-devel unixODBC-devel vim wget tar patch
    ```

* RHEL (8.0)

    ```bash
    sudo yum install -y autoconf automake bison flex bzip2-devel curl-devel freetype-devel gcc gcc-c++ gdbm-devel git gmp-devel libdb-devel libjpeg-devel openldap-devel libpng-devel libtool libxml2-devel libXpm-devel libxslt-devel make mysql-devel net-snmp-devel openssl-devel pcre-devel pkgconfig postgresql-devel readline-devel unixODBC-devel vim wget tar patch cmake
    ```


* SLES (12 SP4, 15.1)

    ```bash
    sudo zypper install -y autoconf automake flex bison bzip2 cyrus-sasl-devel freetype2-devel gcc gcc-c++ gdbm-devel git gmp-devel libdb-4_8-devel libcurl-devel libjpeg62-devel libmysqlclient-devel libopenssl-devel libpng16-compat-devel libpng16-devel libpq5 libtool libxml2-devel libXpm-devel libxslt-devel make net-snmp-devel openldap2-devel pcre-devel pkg-config  postgresql-devel readline-devel unixODBC-devel vim wget tar gzip gawk glibc-locale cmake patch
    ```

* Ubuntu (16.04, 18.04, 19.10)

    ```bash
    sudo apt-get update && \
    sudo apt-get install -y autoconf automake bison flex gcc git libbz2-dev libcurl4-gnutls-dev libdb-dev libfreetype6-dev libgdbm-dev libgmp3-dev libjpeg-dev libldap2-dev libmysqlclient-dev libpcre3-dev libpng-dev libpq-dev libreadline-dev libsasl2-dev libsnmp-dev libssl-dev libtool-bin libxml2-dev libxpm-dev libxslt1-dev libzip-dev make openssl pkg-config re2c snmp-mibs-downloader unixodbc-dev vim ed patch cmake
    ```

* Build Additional Dependencies (RHEL and SLES only)
  * autoconf v2.69 ( RHEL 6.10 only)

    ```bash
    wget https://ftp.gnu.org/gnu/autoconf/autoconf-2.69.tar.gz
    tar xvf autoconf-2.69.tar.gz
    cd autoconf-2.69
    ./configure
    make && sudo make install
    ```

  * CMake 3.7.2 (RHEL 6.10, 7.5, 7.6, 7.7 Only)

    ```bash
    cd /<source_root>
    wget https://cmake.org/files/v3.7/cmake-3.7.2.tar.gz
    tar xzf cmake-3.7.2.tar.gz
    cd cmake-3.7.2
    ./configure --prefix=/usr/local
    make && sudo make install
    export PATH=/usr/local/bin:$PATH
    ```

  * libzip v1.4.0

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

### 2) Symlink LDAP libraries and GMP header

* RHEL (6.10, 7.5, 7.6, 7.7, 8.0)

    ```bash
    sudo ln -sf /usr/lib64/libldap.so /usr/lib/libldap.so
    sudo ln -sf /usr/lib64/liblber.so /usr/lib/liblber.so
    sudo ln -sf /usr/include/gmp-s390x.h /usr/include/gmp.h
    ```

* SLES (12 SP4, 15 SP1)

    ```bash
    sudo ln -sf /usr/lib64/libldap.so /usr/lib/libldap.so
    sudo ln -sf /usr/lib64/liblber.so /usr/lib/liblber.so
    ```

* Ubuntu (16.04, 18.04, 19.10)

    ```bash
    sudo ln -sf /usr/lib/s390x-linux-gnu/libldap.so /usr/lib/libldap.so
    sudo ln -sf /usr/lib/s390x-linux-gnu/liblber.so /usr/lib/liblber.so
    sudo ln -sf /usr/include/s390x-linux-gnu/gmp.h /usr/include/gmp.h
    ```

### 3) Get the source code

```bash
cd /<source_root>
git clone git://github.com/php/php-src.git
cd php-src
git checkout tags/php-7.3.10
```

### 4) Build PHP

* Edit ***</source_root/>/php-src/configure*** file for Ubuntu 19.10:
  * Generate configure file

    ```bash
    ./buildconf --force
    ```

  * Create a patch file `</source_root/>/php-src/configure.diff` with the following content:

    ```diff
	@@ -34508,6 +34508,10 @@
	         FREETYPE2_DIR=$i
	         FREETYPE2_CONFIG="$i/bin/freetype-config"
	         break
	+      elif test -f "$i/bin/pkg-config"; then
	+        FREETYPE2_DIR=$i
	+        FREETYPE2_CONFIG="$i/bin/pkg-config freetype2"
	+        break
	       fi
	     done

	@@ -36179,6 +36183,10 @@
	         FREETYPE2_DIR=$i
	         FREETYPE2_CONFIG="$i/bin/freetype-config"
	         break
	+      elif test -f "$i/bin/pkg-config"; then
	+        FREETYPE2_DIR=$i
	+        FREETYPE2_CONFIG="$i/bin/pkg-config freetype2"
	+        break
	       fi
	     done
    ```

  * Apply the patch

    ```bash
    patch configure configure.diff
    ```

* Apply patches to fix source code:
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

#### a. Without intl extensions

* CLI and CGI SAPIs only

  ```bash
  cd /<source_root>/php-src
  ./buildconf --force
  ./configure --datadir=/usr/local/share/php --localstatedir=/var --mandir=/usr/local/share/man --prefix=/usr/local --sysconfdir=/usr/local/etc --enable-bcmath --enable-calendar --enable-ctype --with-curl --enable-dba=shared --enable-exif --enable-filter --enable-flatfile --enable-fpm --enable-ftp  --enable-inifile --enable-mbstring --enable-mysqlnd --enable-opcache --enable-pcntl --enable-shmop --enable-simplexml --enable-sockets --enable-sysvsem --enable-sysvshm --enable-sysvmsg --enable-xmlreader --enable-xmlwriter --enable-zend-signals --enable-zip --disable-phpdbg --disable-phpdbg-webhelper --with-bz2 --with-config-file-path=/usr/local/etc --with-config-file-scan-dir=/usr/local/etc/conf.d --with-freetype-dir --with-gd --with-gdbm --with-gettext --with-gmp --with-iconv --with-jpeg-dir --with-kerberos --with-ldap --with-ldap-sasl --with-mysql-sock=/var/lib/mysql/mysql.sock --with-mysqli=mysqlnd --with-openssl --with-pcre-regex --with-pdo-mysql=mysqlnd --with-pdo-odbc=unixODBC,/usr --with-pdo-pgsql --with-pdo-sqlite --with-pgsql --with-png-dir --with-readline --with-snmp --with-sqlite3 --with-unixODBC=/usr --with-xpm-dir=/usr --with-xsl --with-zlib --without-pcre-jit
  make clean
  make -j$(cat /proc/cpuinfo | grep 'processor ' | wc -l)
  ```

* CLI, CGI SAPIs, and Apache HTTP Server
  1. Install Apache with development headers
     * RHEL (6.10, 7.5, 7.6, 7.7, 8.0)

       ```bash
       sudo yum install httpd httpd-devel
       ```

     * SLES (12 SP4, 15 SP1)

       ```bash
       sudo zypper install apache2 apache2-devel which w3m
       ```

     * Ubuntu (16.04, 18.04, 19.10)

       ```bash
       sudo apt-get install apache2 apache2-dev
       ```

  2. Build with apxs2

     ***Note:*** Replace `<user>` below with ***apache*** for RHEL, ***wwwrun*** for SLES, or ***www-data*** for Ubuntu

     ```bash
     cd /<source_root>/php-src
     ./buildconf --force
     USER=<user> ./configure --datadir=/usr/local/share/php --localstatedir=/var --mandir=/usr/local/share/man --prefix=/usr/local --sysconfdir=/usr/local/etc --enable-bcmath --enable-calendar --enable-ctype --with-curl --enable-dba=shared --enable-exif --enable-filter --enable-flatfile --enable-fpm --enable-ftp  --enable-inifile --enable-mbstring --enable-mysqlnd --enable-opcache --enable-pcntl --enable-shmop --enable-simplexml --enable-sockets --enable-sysvsem --enable-sysvshm --enable-sysvmsg --enable-xmlreader --enable-xmlwriter --enable-zend-signals --enable-zip --disable-phpdbg --disable-phpdbg-webhelper --with-apxs2 --with-bz2 --with-config-file-path=/usr/local/etc --with-config-file-scan-dir=/usr/local/etc/conf.d --with-fpm-group=$USER --with-fpm-user=$USER --with-freetype-dir --with-gd --with-gdbm --with-gettext --with-gmp --with-iconv --with-jpeg-dir --with-kerberos --with-ldap --with-ldap-sasl  --with-mysql-sock=/var/lib/mysql/mysql.sock --with-mysqli=mysqlnd --with-openssl --with-pcre-regex --with-pdo-mysql=mysqlnd --with-pdo-odbc=unixODBC,/usr --with-pdo-pgsql --with-pdo-sqlite --with-pgsql --with-png-dir --with-readline --with-snmp --with-sqlite3 --with-unixODBC=/usr --with-xpm-dir=/usr --with-xsl --with-zlib --without-pcre-jit
     make clean
     make -j$(cat /proc/cpuinfo | grep 'processor ' | wc -l)
     ```

#### b. With intl extensions (certain distributions may require to download and install third parties source packages)

* Install extensions dependencies
  * RHEL (6.10) and SLES (12 SP4, 15 SP1) Build ICU

    ```bash
    cd /<source_root>
    wget http://download.icu-project.org/files/icu4c/55.1/icu4c-55_1-src.tgz
    tar zxf icu4c-55_1-src.tgz
    cd icu/source
    test -f /usr/include/xlocale.h || sudo ln -sf /usr/include/locale.h /usr/include/xlocale.h
    ./configure --prefix=/usr/local && make
    sudo make install
    sudo ldconfig /usr/local/lib
    ```

  * RHEL (7.5, 7.6, 7.7, 8.0)

    ```bash
    sudo yum install libicu-devel icu
    ```

  * Ubuntu (16.04, 18.04, 19.10)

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

* Build with the extensions
  * CLI and CGI SAPIs only

    ```bash
    cd /<source_root>/php-src
    ./buildconf --force
    ./configure --datadir=/usr/local/share/php --localstatedir=/var --mandir=/usr/local/share/man --prefix=/usr/local --sysconfdir=/usr/local/etc --enable-bcmath --enable-calendar --enable-ctype --with-curl --enable-dba=shared --enable-exif --enable-filter --enable-flatfile --enable-fpm --enable-ftp  --enable-inifile --enable-intl --enable-mbstring --enable-mysqlnd --enable-opcache --enable-pcntl --enable-shmop --enable-simplexml --enable-sockets --enable-sysvsem --enable-sysvshm --enable-sysvmsg --enable-xmlreader --enable-xmlwriter --enable-zend-signals --enable-zip --disable-phpdbg --disable-phpdbg-webhelper --with-bz2 --with-config-file-path=/usr/local/etc --with-config-file-scan-dir=/usr/local/etc/conf.d --with-freetype-dir --with-gd --with-gdbm --with-gettext --with-gmp --with-iconv --with-jpeg-dir --with-kerberos --with-ldap --with-ldap-sasl  --with-mysql-sock=/var/lib/mysql/mysql.sock --with-mysqli=mysqlnd --with-openssl --with-pcre-regex --with-pdo-mysql=mysqlnd --with-pdo-odbc=unixODBC,/usr --with-pdo-pgsql --with-pdo-sqlite --with-pgsql --with-png-dir --with-readline --with-snmp --with-sqlite3 --with-unixODBC=/usr --with-xpm-dir=/usr --with-xsl --with-zlib --without-pcre-jit
    make clean
    make -j$(cat /proc/cpuinfo | grep 'processor ' | wc -l)
    ```

  * CLI, CGI SAPIs, and Apache HTTP Server
    1. Install Apache with development headers
       * RHEL (6.10, 7.5, 7.6, 7.7, 8.0)

         ```bash
         sudo yum install httpd httpd-devel
         ```

       * SLES (12 SP4, 15 SP1)

         ```bash
         sudo zypper install apache2 apache2-devel which w3m
         ```

       * Ubuntu (16.04, 18.04, 19.10)

         ```bash
         sudo apt-get install apache2 apache2-dev
         ```

    2. Build with apxs2

       ***Note:*** Replace `<user>` below with ***apache*** for RHEL, ***wwwrun*** for SLES, or ***www-data*** for Ubuntu

       ```bash
       cd /<source_root>/php-src
       ./buildconf --force
       USER=<user> ./configure --datadir=/usr/local/share/php --localstatedir=/var --mandir=/usr/local/share/man --prefix=/usr/local --sysconfdir=/usr/local/etc --enable-bcmath --enable-calendar --enable-ctype --with-curl --enable-dba=shared --enable-exif --enable-filter --enable-flatfile --enable-fpm --enable-ftp  --enable-inifile --enable-intl --enable-mbstring --enable-mysqlnd --enable-opcache --enable-pcntl --enable-shmop --enable-simplexml --enable-sockets --enable-sysvsem --enable-sysvshm --enable-sysvmsg --enable-xmlreader --enable-xmlwriter --enable-zend-signals --enable-zip --disable-phpdbg --disable-phpdbg-webhelper --with-apxs2 --with-bz2 --with-config-file-path=/usr/local/etc --with-config-file-scan-dir=/usr/local/etc/conf.d --with-fpm-group=$USER --with-fpm-user=$USER --with-freetype-dir --with-gd --with-gdbm --with-gettext --with-gmp --with-iconv --with-jpeg-dir --with-kerberos --with-ldap --with-ldap-sasl  --with-mysql-sock=/var/lib/mysql/mysql.sock --with-mysqli=mysqlnd --with-openssl --with-pcre-regex --with-pdo-mysql=mysqlnd --with-pdo-odbc=unixODBC,/usr --with-pdo-pgsql --with-pdo-sqlite --with-pgsql --with-png-dir --with-readline --with-snmp --with-sqlite3 --with-unixODBC=/usr --with-xpm-dir=/usr --with-xsl --with-zlib --without-pcre-jit
       make clean
       make -j$(cat /proc/cpuinfo | grep 'processor ' | wc -l)
       ```

#### 5) Run test cases (Optional)

```bash
mv ext/opcache/tests/log_verbosity_bug.phpt ext/opcache/tests/backlog_verbosity_bug.phptback
make test
```

_**Note:**_ _There are test case failures, most of which are also observed on Intel x86 platform. These failures can be ignored._

#### 6) Install PHP

```bash
sudo make install
sudo install -m644 php.ini-production /usr/local/etc/php.ini
sudo sed -i 's@php/includes"@&\ninclude_path = ".:/usr/local/lib/php"@' /usr/local/etc/php.ini
```

#### 7) Verify install success

```bash
php -v
```

## Step 2: Configure PHP

### 1) PHP-FPM

* Modify the file /usr/local/etc/php-fpm.conf.default to set php-fpm pid:

  ```bash
  sudo sed -E -i 's/^;(pid.*)/\1/g' /usr/local/etc/php-fpm.conf.default
  ```

  ```diff
  @@ -14,7 +14,7 @@
  ; Pid file
  ; Note: the default prefix is @EXPANDED_LOCALSTATEDIR@
  ; Default Value: none
  - ;pid = run/php-fpm.pid
  + pid = run/php-fpm.pid

  ; Error log file
  ; If it's set to "syslog", log is sent to syslogd instead of being written
  ```

* Execute the following commands:

  ```bash
  sudo mv /usr/local/etc/php-fpm.conf.default /usr/local/etc/php-fpm.conf
  sudo mv /usr/local/etc/php-fpm.d/www.conf.default /usr/local/etc/php-fpm.d/www.conf
  ```

  * RHEL (6.10)
    * Modify the file /<source_root>/php-src/sapi/fpm/init.d.php-fpm.in to set php-fpm service environment variables:

      ```diff
      @@ -10,12 +10,12 @@
       # Description:       starts the PHP FastCGI Process Manager daemon
       ### END INIT INFO

      -prefix=@prefix@
      -exec_prefix=@exec_prefix@
      +prefix=/usr/local
      +exec_prefix=/usr/local

      -php_fpm_BIN=@sbindir@/php-fpm
      -php_fpm_CONF=@sysconfdir@/php-fpm.conf
      -php_fpm_PID=@localstatedir@/run/php-fpm.pid
      +php_fpm_BIN=/usr/local/sbin/php-fpm
      +php_fpm_CONF=/usr/local/etc/php-fpm.conf
      +php_fpm_PID=/var/run/php-fpm.pid


       php_opts="--fpm-config $php_fpm_CONF --pid $php_fpm_PID"
      ```

    * Execute the following commands:

      ```bash
      sudo cp /<source_root>/php-src/sapi/fpm/init.d.php-fpm.in /etc/init.d/php-fpm
      sudo chmod 755 /etc/init.d/php-fpm
      sudo chkconfig --levels 235 php-fpm on
      sudo /etc/init.d/php-fpm start
      ```

  * RHEL (7.5, 7.6, 7.7. 8.0), SLES and Ubuntu
    * Modify the file /<source_root>/php-src/sapi/fpm/php-fpm.service.in to set php-fpm service environment variables:

      ```diff
      @@ -8,7 +8,7 @@ After=network.target

       [Service]
      -Type=@php_fpm_systemd@
      -PIDFile=@EXPANDED_LOCALSTATEDIR@/run/php-fpm.pid
      -ExecStart=@EXPANDED_SBINDIR@/php-fpm --nodaemonize --fpm-config @EXPANDED_SYSCONFDIR@/php-fpm.conf
      +Type=simple
      +PIDFile=/var/run/php-fpm.pid
      +ExecStart=/usr/local/sbin/php-fpm --nodaemonize --fpm-config /usr/local/etc/php-fpm.conf
       ExecReload=/bin/kill -USR2 $MAINPID
       PrivateTmp=true
      ```

    * Execute the following commands:
      * RHEL (7.5, 7.6, 7.7, 8.0) and Ubuntu (16.04, 18.04, 19.10)

        ```bash
        sudo cp /<source_root>/php-src/sapi/fpm/php-fpm.service.in /lib/systemd/system/php-fpm.service
        ```

      * SLES (12 SP4, 15 SP1)

        ```bash
        sudo cp /<source_root>/php-src/sapi/fpm/php-fpm.service.in /usr/lib/systemd/system/php-fpm.service
        ```

      * RHEL (7.5, 7.6, 7.7, 8.0), SLES (12 SP4, 15 SP1), and Ubuntu (16.04, 18.04, 19.10)

        ```bash
        sudo systemctl enable php-fpm.service
        sudo systemctl daemon-reload
        sudo systemctl start php-fpm.service
        ```

#### 2) Zend OPcache

* Modify the file /usr/local/etc/php.ini to enable Zend OPcache:

  ```diff
  @@ -1798,6 +1798,7 @@ ldap.max_links = -1
   [opcache]
   ; Determines if Zend OPCache is enabled
   ;opcache.enable=1
  + zend_extension=opcache.so

   ; Determines if Zend OPCache is enabled for the CLI version of PHP
   ;opcache.enable_cli=1
  ```

   ***Note:*** Execute the command `php -v` to notice the message **with Zend OPcache v7.3.10**

#### 3) Apache if built with PHP

* RHEL and Ubuntu
  * Open the file /etc/httpd/conf/httpd.conf on RHEL or the file /etc/apache2/apache2.conf on Ubuntu and add the following lines:

    ```apache
    <FilesMatch \.php$>
        SetHandler application/x-httpd-php
    </FilesMatch>
    ```

  * Execute the following commands:
    * RHEL (6.10)

      ```bash
      sudo service httpd restart
      ```

    * RHEL (7.5, 7.6, 7.7, 8.0)

      ```bash
      sudo systemctl restart httpd
      ```

    * Ubuntu (16.04, 18.04, 19.10)

      ```bash
      sudo a2dismod mpm_event
      sudo a2enmod mpm_prefork
      sudo systemctl restart apache2
      ```

* SLES
  * Open the file ***/etc/apache2/httpd.conf*** and add the following lines:

    ```apache
    LoadModule php7_module /usr/lib64/apache2/libphp7.so
    <FilesMatch \.php$>
        SetHandler application/x-httpd-php
    </FilesMatch>
    ```

  * Execute the following commands:

    ```bash
    sudo a2enmod mpm_prefork
    sudo systemctl restart apache2
    ```

## Step 3: Verify if PHP works on Apache HTTP Server

* Create the file `info.php` inside the directory ***/var/www/html*** for RHEL and Ubuntu or inside the directory ***/srv/www/htdocs*** for SLES and add the following lines:

  ```php
  <?php
      phpinfo();
  ?>
  ```

* Execute the following commands:
  * RHEL (6.10)

    ```bash
    sudo service httpd restart
    ```

  * RHEL (7.5, 7.6, 7.7, 8.0)

    ```bash
    sudo systemctl restart httpd
    ```

  * SLES (12 SP4, 15 SP1) and Ubuntu (16.04, 18.04, 19.10)

    ```bash
    sudo systemctl restart apache2
    ```

* Access <http://IP-address/info.php> to see PHP and Apache HTTP Server information

### References:

[PHP Website](https://www.php.net/)  
[PHP Wiki](https://wiki.php.net)  
[PHP Source Code](https://github.com/php/php-src)  
