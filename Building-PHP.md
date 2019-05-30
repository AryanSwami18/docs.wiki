### Building PHP

Below versions of PHP are available in respective distributions at the time of creation of these build instructions:   

*  RHEL 6.10 has `5.3.3-49`
*  RHEL (7.4, 7.5, 7.6) has `5.4.16-42`
*  SLES 12 SP3 has `7.0.7`
*  SLES 15 has `7.2.5`
*  Ubuntu (16.04) has `7.0.35`
*  Ubuntu (18.04) has `7.2.15`

The instructions provided below specify the steps to build PHP v7.3.2 on Linux on IBM Z for the following distributions:

*	RHEL (6.10, 7.4, 7.5, 7.6)
*	SLES (12 SP3, 15)
*	Ubuntu (16.04, 18.04)

_**General Notes:**_ 	 

* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Building and Installing PHP
#### 1) Install dependencies
	
* RHEL 6.10
   ```
     sudo yum install autoconf automake bison flex bzip2-devel curl-devel freetype-devel gcc gcc-c++ gdbm-devel git gmp-devel libdbi libjpeg-turbo-devel libpng-devel libtool libxml2-devel libXpm-devel libxslt-devel make mysql-devel net-snmp-devel openldap-devel openssl-devel pcre-devel pkgconfig postgresql-devel readline-devel unixODBC-devel vim wget tar
    ```
   
* RHEL (7.4, 7.5, 7.6)
   ```
     sudo yum install autoconf automake bison flex bzip2-devel curl-devel freetype-devel gcc gcc-c++ gdbm-devel git gmp-devel libdb-devel libjpeg-devel openldap-devel libpng-devel libtool libxml2-devel libXpm-devel libxslt-devel make mysql-devel net-snmp-devel openssl-devel pcre-devel pkgconfig postgresql-devel readline-devel unixODBC-devel vim wget
    ```

   
* SLES 12 SP3 
   ```
     sudo zypper install autoconf automake flex bison bzip2 cyrus-sasl-devel freetype2-devel gcc gcc-c++ gdbm-devel git gmp-devel libdb-4_8-devel libcurl-devel libjpeg62-devel libmysqlclient-devel libopenssl-devel libpng16-compat-devel libpng16-devel libpq5 libtool libxml2-devel libXpm-devel libxslt-devel make net-snmp-devel openldap2-devel pcre-devel pkg-config  postgresql96-devel readline-devel unixODBC-devel vim wget
    ```
	
* SLES 15
   ```
     sudo zypper install autoconf automake flex bison bzip2 cyrus-sasl-devel freetype2-devel gcc gcc-c++ gdbm-devel git gmp-devel libdb-4_8-devel libcurl-devel libjpeg62-devel libmysqlclient-devel libopenssl-devel libpng16-compat-devel libpng16-devel libpq5 libtool libxml2-devel libXpm-devel libxslt-devel make net-snmp-devel openldap2-devel pcre-devel pkg-config  postgresql-devel readline-devel unixODBC-devel vim wget
    ```

* Ubuntu (16.04, 18.04)
   ```
     sudo apt-get update && \
     sudo apt-get install autoconf automake bison flex gcc git libbz2-dev libcurl4-gnutls-dev libdb-dev libfreetype6-dev libgdbm-dev libgmp3-dev libjpeg-dev libldap2-dev libmysqlclient-dev libpcre3-dev libpng-dev libpq-dev libreadline-dev libsasl2-dev libsnmp-dev libssl-dev libtool-bin libxml2-dev libxpm-dev libxslt1-dev libzip-dev make openssl pkg-config re2c snmp-mibs-downloader unixodbc-dev vim
    ```

* Build Additional Dependencies (RHEL and SELS only)
   
     * autoconf v2.69 ( RHEL 6.10 only)

        ```shell
        wget https://ftp.gnu.org/gnu/autoconf/autoconf-2.69.tar.gz
        tar xvf autoconf-2.69.tar.gz
        cd autoconf-2.69
        ./configure
        make && sudo make install
       ```
	* CMake 3.7.2 
   		
   		```
   		cd /<source_root>
		wget https://cmake.org/files/v3.7/cmake-3.7.2.tar.gz
		tar xzf cmake-3.7.2.tar.gz
		cd cmake-3.7.2
		./configure --prefix=/usr/local
		make && sudo make install
        export PATH=/usr/local/bin:$PATH
       ```

 	* libzip v1.4.0
   		
   		```
   		cd /<source_root> 
	    git clone https://github.com/nih-at/libzip
        cd  libzip
        git checkout rel-1-4-0
        mkdir build && cd build
        cmake ..
        make
        sudo make install


#### 2) Get the source code

```
cd /<source_root>
git clone git://github.com/php/php-src.git
cd php-src
git checkout tags/php-7.3.2
```
#####  Apply following patch to file `/<source_root>/ext/phar/util.c`

```diff
@@ -1829,7 +1829,7 @@ int phar_create_signature(phar_archive_data *phar, php_stream *fp, char **signat
                        return FAILURE;
 #endif
                case PHAR_SIG_OPENSSL: {
-                       size_t siglen;
+                       unsigned int siglen;
                        unsigned char *sigbuf;
 #ifdef PHAR_HAVE_OPENSSL
```

#####  Apply following patch to file `/<source_root>/ext/bcmath/libbcmath/src/num2long.c`  

```diff
@@ -54,13 +54,19 @@ bc_num2long (num)
   /* Extract the int value, ignore the fraction. */
   val = 0;
   nptr = num->n_value;
-  for (index=num->n_len; (index>0) && (val<=(LONG_MAX/BASE)); index--)
-    val = val*BASE + *nptr++;
+ for (index = num->n_len; index > 0; index--) {
+    char n = *nptr++;

-  /* Check for overflow.  If overflow, return zero. */
-  if (index>0) val = 0;
-  if (val < 0) val = 0;
+    if (val > LONG_MAX/BASE) {
+      return 0;
+    }
+    val *= BASE;

+    if (val > LONG_MAX - n) {
+      return 0;
+    }
+    val += n;
+}
   /* Return the value. */
```  


#### 3) Symlink LDAP libraries and GMP header

* RHEL (6.10, 7.4, 7.5, 7.6)
   
    ```
    sudo ln -sf /usr/lib64/libldap.so /usr/lib/libldap.so
    sudo ln -sf /usr/lib64/liblber.so /usr/lib/liblber.so
    sudo ln -sf /usr/include/gmp-s390x.h /usr/include/gmp.h
    ``` 

* SLES (12 SP3, 15)
   
    ```
    sudo ln -sf /usr/lib64/libldap.so /usr/lib/libldap.so
    sudo ln -sf /usr/lib64/liblber.so /usr/lib/liblber.so
    ``` 

* Ubuntu (16.04, 18.04)
   
    ```
    sudo ln -sf /usr/lib/s390x-linux-gnu/libldap.so /usr/lib/libldap.so
    sudo ln -sf /usr/lib/s390x-linux-gnu/liblber.so /usr/lib/liblber.so
    sudo ln -sf /usr/include/s390x-linux-gnu/gmp.h /usr/include/gmp.h
    ```

#### 4) Build PHP

#### a. Without  intl extensions:

  * CLI and CGI SAPIs only

   	```
   	cd /<source_root>/php-src
	./buildconf --force
	./configure --datadir=/usr/local/share/php --localstatedir=/var --mandir=/usr/local/share/man --prefix=/usr/local --sysconfdir=/usr/local/etc --enable-bcmath --enable-calendar --enable-ctype --with-curl --enable-dba=shared --enable-exif --enable-filter --enable-flatfile --enable-fpm --enable-ftp  --enable-inifile --enable-mbstring --enable-mysqlnd --enable-opcache --enable-pcntl --enable-shmop --enable-simplexml --enable-sockets --enable-sysvsem --enable-sysvshm --enable-sysvmsg --enable-xmlreader --enable-xmlwriter --enable-zend-signals --enable-zip --disable-phpdbg --disable-phpdbg-webhelper --with-bz2 --with-config-file-path=/usr/local/etc --with-config-file-scan-dir=/usr/local/etc/conf.d --with-freetype-dir --with-gd --with-gdbm --with-gettext --with-gmp --with-iconv --with-jpeg-dir --with-kerberos --with-ldap --with-ldap-sasl --with-mysql-sock=/var/lib/mysql/mysql.sock --with-mysqli=mysqlnd --with-openssl --with-pcre-regex --with-pdo-mysql=mysqlnd --with-pdo-odbc=unixODBC,/usr --with-pdo-pgsql --with-pdo-sqlite --with-pgsql --with-png-dir --with-readline --with-snmp --with-sqlite3 --with-unixODBC=/usr --with-xpm-dir=/usr --with-xsl --with-zlib --without-pcre-jit
	make clean
	make -j$(cat /proc/cpuinfo | grep processor | wc -l)
	```

  * CLI, CGI SAPIs, and Apache HTTP Server

	##### Install Apache with development headers

 	* RHEL (6.10, 7.4, 7.5, 7.6)
    
    	```
    	sudo yum install httpd httpd-devel
    	``` 
 	
 	* SLES (12 SP3, 15)
    
    	```
    	sudo zypper install apache2 apache2-devel which w3m
   	 	```
   
 	* Ubuntu (16.04, 18.04)
    
    	```
    	sudo apt-get install apache2 apache2-dev
    	```
		
    ##### Build with apxs2

 	_**Note:**_ In the ./configure command below, replace `<user>` with _**apache**_ for RHEL or with _**www-data**_ for SLES and Ubuntu

 	* RHEL (6.10, 7.4, 7.5, 7.6) and Ubuntu (16.04, 18.04)
   		
   		```
   		cd /<source_root>/php-src
   		./buildconf --force
   		./configure --datadir=/usr/local/share/php --localstatedir=/var --mandir=/usr/local/share/man --prefix=/usr/local --sysconfdir=/usr/local/etc --enable-bcmath --enable-calendar --enable-ctype --with-curl --enable-dba=shared --enable-exif --enable-filter --enable-flatfile --enable-fpm --enable-ftp  --enable-inifile --enable-mbstring --enable-mysqlnd --enable-opcache --enable-pcntl --enable-shmop --enable-simplexml --enable-sockets --enable-sysvsem --enable-sysvshm --enable-sysvmsg --enable-xmlreader --enable-xmlwriter --enable-zend-signals --enable-zip --disable-phpdbg --disable-phpdbg-webhelper --with-apxs2 --with-bz2 --with-config-file-path=/usr/local/etc --with-config-file-scan-dir=/usr/local/etc/conf.d --with-fpm-group=<user> --with-fpm-user=<user> --with-freetype-dir --with-gd --with-gdbm --with-gettext --with-gmp --with-iconv --with-jpeg-dir --with-kerberos --with-ldap --with-ldap-sasl --with-mysql-sock=/var/lib/mysql/mysql.sock --with-mysqli=mysqlnd --with-openssl --with-pcre-regex --with-pdo-mysql=mysqlnd --with-pdo-odbc=unixODBC,/usr --with-pdo-pgsql --with-pdo-sqlite --with-pgsql --with-png-dir --with-readline --with-snmp --with-sqlite3 --with-unixODBC=/usr --with-xpm-dir=/usr --with-xsl --with-zlib --without-pcre-jit
   		```
	
	
 	* SLES (12 SP3, 15)
   		
   		```
   		cd /<source_root>/php-src
   		./buildconf --force
   		./configure --datadir=/usr/local/share/php --localstatedir=/var --mandir=/usr/local/share/man --prefix=/usr/local --sysconfdir=/usr/local/etc --enable-bcmath --enable-calendar --enable-ctype --with-curl --enable-dba=shared --enable-exif --enable-filter --enable-flatfile --enable-fpm --enable-ftp  --enable-inifile --enable-mbstring --enable-mysqlnd --enable-opcache --enable-pcntl --enable-shmop --enable-simplexml --enable-sockets --enable-sysvsem --enable-sysvshm --enable-sysvmsg --enable-xmlreader --enable-xmlwriter --enable-zend-signals --enable-zip --disable-phpdbg --disable-phpdbg-webhelper --with-apxs2=/usr/bin/apxs2 --with-bz2 --with-config-file-path=/usr/local/etc --with-config-file-scan-dir=/usr/local/etc/conf.d --with-fpm-group=<user> --with-fpm-user=<user> --with-freetype-dir --with-gd --with-gdbm --with-gettext --with-gmp --with-iconv --with-jpeg-dir --with-kerberos --with-ldap --with-ldap-sasl --with-mysql-sock=/var/lib/mysql/mysql.sock --with-mysqli=mysqlnd --with-openssl --with-pcre-regex --with-pdo-mysql=mysqlnd --with-pdo-odbc=unixODBC,/usr --with-pdo-pgsql --with-pdo-sqlite --with-pgsql --with-png-dir --with-readline --with-snmp --with-sqlite3 --with-unixODBC=/usr --with-xpm-dir=/usr --with-xsl --with-zlib --without-pcre-jit
   		```
	
	* All Distributions
 	
 		```
   		make clean
   		make -j$(cat /proc/cpuinfo | grep processor | wc -l)
   		```

#### b. With intl extensions (certain distributions may require to download and install third parties source packages)
   	
* Install extensions dependencies

   	* RHEL (7.4, 7.5, 7.6)
   	
   		```
		sudo yum install libicu-devel
   		```
   	
   	* SLES (12 SP3, 15)
   	
   		```
		sudo zypper install libicu-devel
   		```
	
	* Ubuntu (16.04, 18.04)
   	
   		```
   		sudo apt-get install libicu-dev
   		```	

		
* Build ICU (RHEL 6.10)
   
   	```
   	cd /<source_root>
	wget http://download.icu-project.org/files/icu4c/58.2/icu4c-58_2-src.tgz
	tar zxf icu4c-58_2-src.tgz
	cd icu/source
	./configure --prefix=/usr/local && make
	sudo make install
   	```
   
* Build with the extensions
		
	* CLI and CGI SAPIs only
		
		```
   		cd /<source_root>/php-src
   		./buildconf --force
   		./configure --datadir=/usr/local/share/php --localstatedir=/var --mandir=/usr/local/share/man --prefix=/usr/local --sysconfdir=/usr/local/etc --enable-bcmath --enable-calendar --enable-ctype --with-curl --enable-dba=shared --enable-exif --enable-filter --enable-flatfile --enable-fpm --enable-ftp  --enable-inifile --enable-intl --enable-mbstring --enable-mysqlnd --enable-opcache --enable-pcntl --enable-shmop --enable-simplexml --enable-sockets --enable-sysvsem --enable-sysvshm --enable-sysvmsg --enable-xmlreader --enable-xmlwriter --enable-zend-signals --enable-zip --disable-phpdbg --disable-phpdbg-webhelper --with-bz2 --with-config-file-path=/usr/local/etc --with-config-file-scan-dir=/usr/local/etc/conf.d --with-freetype-dir --with-gd --with-gdbm --with-gettext --with-gmp --with-iconv --with-jpeg-dir --with-kerberos --with-ldap --with-ldap-sasl  --with-mysql-sock=/var/lib/mysql/mysql.sock --with-mysqli=mysqlnd --with-openssl --with-pcre-regex --with-pdo-mysql=mysqlnd --with-pdo-odbc=unixODBC,/usr --with-pdo-pgsql --with-pdo-sqlite --with-pgsql --with-png-dir --with-readline --with-snmp --with-sqlite3 --with-unixODBC=/usr --with-xpm-dir=/usr --with-xsl --with-zlib --without-pcre-jit
   		make clean
   		make -j$(cat /proc/cpuinfo | grep processor | wc -l)
   		```
		
	* CLI, CGI SAPIs, and Apache HTTP Server

	 	##### Install Apache with development headers

	 	* RHEL (6.10, 7.4, 7.5, 7.6)
	    
	    	```
	    	sudo yum install httpd httpd-devel
	    	```

	 	* SLES (12 SP3, 15)
	    
	    	```
	    	sudo zypper install apache2 apache2-devel which w3m
	    	```
   
	 	* Ubuntu (16.04, 18.04)
	    
	    	```
	    	sudo apt-get install apache2 apache2-dev
	    	```
			
		##### Build with apxs2

	 	_**Note:**_ In the ./configure command below, replace `<user>` with _**apache**_ for RHEL  or with _**www-data**_ for SLES and Ubuntu 

		* RHEL (6.10, 7.4, 7.5, 7.6) and Ubuntu (16.04, 18.04)
	   		
	   		```
	   		cd /<source_root>/php-src
	   		./buildconf --force
	   		./configure --datadir=/usr/local/share/php --localstatedir=/var --mandir=/usr/local/share/man --prefix=/usr/local --sysconfdir=/usr/local/etc --enable-bcmath --enable-calendar --enable-ctype --with-curl --enable-dba=shared --enable-exif --enable-filter --enable-flatfile --enable-fpm --enable-ftp  --enable-inifile --enable-intl --enable-mbstring --enable-mysqlnd --enable-opcache --enable-pcntl --enable-shmop --enable-simplexml --enable-sockets --enable-sysvsem --enable-sysvshm --enable-sysvmsg --enable-xmlreader --enable-xmlwriter --enable-zend-signals --enable-zip --disable-phpdbg --disable-phpdbg-webhelper --with-apxs2 --with-bz2 --with-config-file-path=/usr/local/etc --with-config-file-scan-dir=/usr/local/etc/conf.d --with-fpm-group=<user> --with-fpm-user=<user> --with-freetype-dir --with-gd --with-gdbm --with-gettext --with-gmp --with-iconv --with-jpeg-dir --with-kerberos --with-ldap --with-ldap-sasl  --with-mysql-sock=/var/lib/mysql/mysql.sock --with-mysqli=mysqlnd --with-openssl --with-pcre-regex --with-pdo-mysql=mysqlnd --with-pdo-odbc=unixODBC,/usr --with-pdo-pgsql --with-pdo-sqlite --with-pgsql --with-png-dir --with-readline --with-snmp --with-sqlite3 --with-unixODBC=/usr --with-xpm-dir=/usr --with-xsl --with-zlib --without-pcre-jit
	   		```
	
	 	* SLES (12 SP3, 15)
	   		
	   		```
	   		cd /<source_root>/php-src
	   		./buildconf --force
	   		./configure --datadir=/usr/local/share/php --localstatedir=/var --mandir=/usr/local/share/man --prefix=/usr/local --sysconfdir=/usr/local/etc --enable-bcmath --enable-calendar --enable-ctype --with-curl --enable-dba=shared --enable-exif --enable-filter --enable-flatfile --enable-fpm --enable-ftp  --enable-inifile --enable-intl --enable-mbstring --enable-mysqlnd --enable-opcache --enable-pcntl --enable-shmop --enable-simplexml --enable-sockets --enable-sysvsem --enable-sysvshm --enable-sysvmsg --enable-xmlreader --enable-xmlwriter --enable-zend-signals --enable-zip --disable-phpdbg --disable-phpdbg-webhelper --with-apxs2=/usr/bin/apxs2 --with-bz2 --with-config-file-path=/usr/local/etc --with-config-file-scan-dir=/usr/local/etc/conf.d --with-fpm-group=<user> --with-fpm-user=<user> --with-freetype-dir --with-gd --with-gdbm --with-gettext --with-gmp --with-iconv --with-jpeg-dir --with-kerberos --with-ldap --with-ldap-sasl  --with-mysql-sock=/var/lib/mysql/mysql.sock --with-mysqli=mysqlnd --with-openssl --with-pcre-regex --with-pdo-mysql=mysqlnd --with-pdo-odbc=unixODBC,/usr --with-pdo-pgsql --with-pdo-sqlite --with-pgsql --with-png-dir --with-readline --with-snmp --with-sqlite3 --with-unixODBC=/usr --with-xpm-dir=/usr --with-xsl --with-zlib --without-pcre-jit
	   		```
		
		* All Distributions
	 	
	 		```
	   		make clean
	   		make -j$(cat /proc/cpuinfo | grep processor | wc -l)
	   		```

#### 5) Run test cases (Optional)

```
make test
```

_**Note:**_ _There are  test case failures, most of which are also observed on Intel x86 platform.  There may be a few cases of `socket send/receive message` having different test results than the expected, but the function works well. These failures can be ignored._
	

#### 6) Install PHP

```
sudo make install
sudo install -m644 php.ini-production /usr/local/etc/php.ini
sudo sed -i 's@php/includes"@&\ninclude_path = ".:/usr/local/lib/php"@' /usr/local/etc/php.ini
```

#### 7) Verify install success
   
```
php -v
```


## Step 2: Configure PHP
#### 1) PHP-FPM
   	
* Modify the file /usr/local/etc/php-fpm.conf.default to set php-fpm pid:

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

   * RHEL 6.10

     * Modify the file /<source_root>/php-src/sapi/fpm/init.d.php-fpm.in to set php-fpm service environment variables:
			
		```diff
		@@ -10,12 +10,12 @@
		 # Description:       starts the PHP FastCGI Process Manager daemon
		 ### END INIT INFO
 
		- prefix=@prefix@
		- exec_prefix=@exec_prefix@
		+ prefix=/usr/local
		+ exec_prefix=/usr/local
 
		- php_fpm_BIN=@sbindir@/php-fpm
		- php_fpm_CONF=@sysconfdir@/php-fpm.conf
		- php_fpm_PID=@localstatedir@/run/php-fpm.pid
		+ php_fpm_BIN=/usr/local/sbin/php-fpm
		+ php_fpm_CONF=/usr/local/etc/php-fpm.conf
		+ php_fpm_PID=/var/run/php-fpm.pid
		```

     * Execute the following commands:

    	```
   		sudo cp /<source_root>/php-src/sapi/fpm/init.d.php-fpm.in /etc/init.d/php-fpm
		sudo chmod 755 /etc/init.d/php-fpm
   		sudo chkconfig --levels 235 php-fpm on
        sudo /etc/init.d/php-fpm start
 	    ```
   
   * RHEL (7.4, 7.5, 7.6), SLES (12 SP3, 15), and Ubuntu (16.04, 18.04)
	
      * Modify the file /<source_root>/php-src/sapi/fpm/php-fpm.service.in to set php-fpm service environment variables:
		
		```diff
		@@ -7,9 +7,9 @@ Description=The PHP FastCGI Process Manager
		 After=network.target
 
		 [Service]
		- Type=@php_fpm_systemd@
		- PIDFile=@EXPANDED_LOCALSTATEDIR@/run/php-fpm.pid
		- ExecStart=@EXPANDED_SBINDIR@/php-fpm --nodaemonize --fpm-config @EXPANDED_SYSCONFDIR@/php-fpm.conf
		+ Type=simple
		+ PIDFile=/var/run/php-fpm.pid
		+ ExecStart=/usr/local/sbin/php-fpm --nodaemonize --fpm-config /usr/local/etc/php-fpm.conf
		 ExecReload=/bin/kill -USR2 $MAINPID
		 PrivateTmp=true  
	
     * Execute the following commands:

		* RHEL (7.4, 7.5, 7.6) and Ubuntu (16.04, 18.04)
   			
   			```
   			sudo cp /<source_root>/php-src/sapi/fpm/php-fpm.service.in /lib/systemd/system/php-fpm.service
   			```
		
		* SLES (12 SP3, 15)
   			
   			```
   			sudo cp /<source_root>/php-src/sapi/fpm/php-fpm.service.in /usr/lib/systemd/system/php-fpm.service
   			```
		
		* RHEL (7.4, 7.5, 7.6), SLES (12 SP3, 15), and Ubuntu (16.04, 18.04)
   		
   			```
   	 		sudo systemctl enable php-fpm.service
   			sudo systemctl daemon-reload
   			sudo systemctl start php-fpm.service
   			```
	
#### 2) Zend OPcache
	
* Modify the file /usr/local/etc/php.ini to enable Zend OPcache:
   	
     ```diff
     @@ -1780,6 +1780,7 @@ ldap.max_links = -1
     [opcache]
     ; Determines if Zend OPCache is enabled
     ;opcache.enable=1
     + zend_extension=opcache.so
 
     ; Determines if Zend OPCache is enabled for the CLI version of PHP
     ;opcache.enable_cli=1
     ```		
   	
   _**Note:**_ Execute the command _**php -v**_ to notice the message **with Zend OPcache v7.3.2**


#### 3) Apache if built with PHP
   
   * RHEL and Ubuntu 

     * Open the file /etc/httpd/conf/httpd.conf on RHEL or the file /etc/apache2/apache2.conf on Ubuntu and add the following lines:
   
   		```
   		<FilesMatch \.php$>
   			SetHandler application/x-httpd-php
   		</FilesMatch>
   		```

     * Execute the following commands:

		* RHEL 6.10
		
			```
			sudo service httpd restart
			```
		
		* RHEL (7.4, 7.5, 7.6)
   		
   			```
   			sudo systemctl restart httpd
   			```
	
		* Ubuntu (16.04, 18.04)
   		
   			```
   			sudo a2dismod mpm_event
   			sudo a2enmod mpm_prefork
   			sudo systemctl restart apache2
   	 		```
    
   
   
   * SLES 

     * Open the file /etc/apache2/httpd.conf and add the following lines:
   
   		```
		LoadModule php7_module /usr/lib64/apache2/libphp7.so
   		<FilesMatch \.php$>
   			SetHandler application/x-httpd-php
   		</FilesMatch>
   	 	```

     * Execute the following commands:
	
	    ```
	    sudo a2enmod mpm_prefork
        sudo systemctl restart apache2
   	    ```
  

## Step 3: Verify if PHP works on Apache HTTP Server
   
* Create the file `info.php` inside the directory _**/var/www/html**_ for RHEL and Ubuntu or inside the directory _**/srv/www/htdocs**_ for SLES and add the following lines:
   
   	```
   	<?php
       phpinfo();
  	?>
   	```
   	
   * Execute the following commands:

     * RHEL 6.10
   	
   		```
   		sudo service httpd restart
   		```
	
     * RHEL (7.4, 7.5, 7.6)
   	
   		```
   		sudo systemctl restart httpd
  		```

     * SLES (12 SP3, 15) and Ubuntu (16.04, 18.04)
   	
   		```
   		sudo systemctl restart apache2
  		```
	
   * Access http://IP-address/info.php to see PHP and Apache HTTP Server information


### References: 

  [PHP Website](https://www.php.net/)  	
  [PHP Wiki](https://wiki.php.net)  
  [PHP Source Code](https://github.com/php/php-src)
