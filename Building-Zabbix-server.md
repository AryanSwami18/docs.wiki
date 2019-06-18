# Building Zabbix server

Below versions of Zabbix server are available in respective distributions at the time of creation of these build instructions:

*    Ubuntu 16.04 has `2.4.7`
*    Ubuntu 18.04 has `3.0.12`
*    Ubuntu 19.04 has `4.0.4`

The instructions provided below specify the steps to build Zabbix server version 4.2.2 on Linux on IBM Z for following distributions:
*    RHEL (6.10, 7.4, 7.5, 7.6)
*    SLES (12 SP4, 15)
*    Ubuntu (16.04, 18.04, 19.04)

_**General Notes:**_                  

* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Build using script

If you want to build zabbix server using manual steps, go to STEP 2.

Use the following commands to build zabbix server using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Zabbix). Please make sure you have wget installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Zabbix/4.2.2/build_zabbixserver.sh

# Build zabbix server
bash build_zabbixserver.sh
```
If the build completes successfully, go to STEP 5. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

## Step 2: Install dependencies
  ```bash
  export SOURCE_ROOT=/<source_root>/
  ```

 * RHEL 6.10

   ```
    sudo yum install -y tar wget curl vim gcc  pcre pcre-devel make net-snmp  net-snmp-devel httpd-devel mysql mysql-server mysql-devel mysql-libs git httpd libcurl-devel libxml2-devel libjpeg-devel libpng-devel freetype freetype-devel openldap openldap-devel libevent-devel pcre-devel
   ```

 * RHEL (7.4, 7.5, 7.6)

   ```
    sudo yum install -y httpd tar wget curl vim gcc make net-snmp net-snmp-devel mariadb mariadb-server mariadb-devel php-mysql mariadb-libs git httpd php php-mysql libcurl-devel libxml2-devel php-xml php-gd php-bcmath php-mbstring php-ldap libevent-devel pcre-devel
   ```

 * SLES 12 SP4

   ```
    sudo zypper install -y wget tar curl vim gcc make net-snmp net-snmp-devel mariadb libmysqld-devel  net-tools git apache2 apache2-devel apache2-mod_php5 php5 php5-mysql php5-xmlreader php5-xmlwriter php5-gd php5-bcmath php5-mbstring php5-ctype php5-sockets php5-gettext libcurl-devel libxml2  libxml2-devel openldap2-devel openldap2 php5-ldap libevent-devel pcre-devel
   ```
 * SLES 15

   ```
    sudo zypper install -y wget tar curl vim gcc make net-snmp net-snmp-devel mariadb libmysqld-devel  net-tools git apache2 apache2-devel apache2-mod_php7 php7 php7-mysql php7-xmlreader php7-xmlwriter php7-gd php7-bcmath php7-mbstring php7-ctype php7-sockets php7-gettext libcurl-devel libxml2  libxml2-devel openldap2-devel openldap2 php7-ldap libevent-devel pcre-devel awk
   ```


 * Ubuntu 16.04

   ```
    sudo apt-get update
    sudo apt-get -y install wget curl vim gcc make snmp snmptrapd ceph libmysqld-dev libmysqlclient-dev libxml2-dev libsnmp-dev libcurl3 libcurl4-openssl-dev git apache2 php php-mysql libapache2-mod-php mysql-server php7.0-xml php7.0-gd php-bcmath php-mbstring php7.0-ldap libevent-dev libpcre3-dev
   ```

* Ubuntu (18.04, 19.04)

   ```
    sudo apt-get update
    sudo apt-get -y install wget curl vim gcc make snmp snmptrapd ceph libmysqld-dev libmysqlclient-dev libxml2-dev libsnmp-dev libcurl4 libcurl4-openssl-dev git apache2 php php-mysql libapache2-mod-php mysql-server php7.2-xml php7.2-gd php-bcmath php-mbstring php7.2-ldap libevent-dev libpcre3-dev
   ```

 * ####  Other dependencies    

    For RHEL 6.10, install following additional dependency:   

    * PHP-5.6.8

       ```
        cd $SOURCE_ROOT
        wget https://www.php.net/distributions/php-5.6.8.tar.gz  
        tar xvzf php-5.6.8.tar.gz
        cd php-5.6.8
        ./configure --prefix=/usr/local/php --with-apxs2=/usr/sbin/apxs --with-config-file-path=/usr/local/php --with-mysql --with-gd --with-zlib --with-gettext --enable-bcmath --enable-mbstring --enable-sockets --with-jpeg-dir --with-png-dir --with-jpeg-dir=/usr/include/jpeglib.h --enable-gd-native-ttf --enable-ctype --with-mysqli --with-freetype-dir=/usr/lib --with-ldap --with-libdir=lib64      
        make   
        sudo make install
        sudo cp $SOURCE_ROOT/php-5.6.8/php.ini-development /usr/local/php/php.ini   
       ```

## Step 3: Enable PHP support by modifying Apache configuration file


 * RHEL 6.10

     * `/etc/httpd/conf/httpd.conf`

        ```diff
        @@ -1008,3 +1008,8 @@
         #    ErrorLog logs/dummy-host.example.com-error_log
         #    CustomLog logs/dummy-host.example.com-access_log common
         #</VirtualHost>
        +ServerName localhost
        +AddType application/x-httpd-php .php
        +<Directory />
        +DirectoryIndex index.php
        +</Directory>
        ```

 * RHEL (7.4, 7.5, 7.6)

     * `/etc/httpd/conf/httpd.conf`  

        ```diff
        @@ -351,3 +351,7 @@
         #
         # Load config files in the "/etc/httpd/conf.d" directory, if any.
         IncludeOptional conf.d/*.conf
        +ServerName localhost
        +<Directory />
        +DirectoryIndex index.php
        +</Directory>
       ```

 * SLES 12 SP4

     * `/etc/apache2/httpd.conf`

         ```diff
        @@ -226,3 +226,9 @@
         #       putting its name into APACHE_CONF_INCLUDE_FILES in
         #       /etc/sysconfig/apache2 -- this will make system updates
         #       easier :)
        +ServerName localhost
        +AddType application/x-httpd-php .php
        +<Directory />
        +DirectoryIndex index.php
        +</Directory>
        +LoadModule php5_module /usr/lib64/apache2/mod_php5.so
         ```


 * SLES 15

     * `/etc/apache2/httpd.conf`

         ```diff
        @@ -232,3 +232,9 @@
         #       putting its name into APACHE_CONF_INCLUDE_FILES in 
         #       /etc/sysconfig/apache2 -- this will make system updates 
         #       easier :) 
        +ServerName localhost
        +AddType application/x-httpd-php .php
        +<Directory />
        +DirectoryIndex index.php
        +</Directory>
        +LoadModule php7_module /usr/lib64/apache2/mod_php7.so
         ```


 * Ubuntu 16.04

     * `/etc/apache2/apache2.conf`

         ```diff
        @@ -219,3 +219,8 @@
         IncludeOptional sites-enabled/*.conf

         # vim: syntax=apache ts=4 sw=4 sts=4 sr noet
        +ServerName localhost
        +AddType application/x-httpd-php .php
        +<Directory />
        +DirectoryIndex index.php
        +</Directory>
         ```
  * Ubuntu (18.04, 19.04)

     * `/etc/apache2/apache2.conf`

         ```diff
        @@ -225,3 +225,8 @@
         IncludeOptional sites-enabled/*.conf

         # vim: syntax=apache ts=4 sw=4 sts=4 sr noet
        +ServerName localhost
        +AddType application/x-httpd-php .php
        +<Directory />
        +DirectoryIndex index.php
        +</Directory>
         ```



## Step 4: Download and install Zabbix server

 * Download Zabbix server

   ```
    cd $SOURCE_ROOT
    wget https://versaweb.dl.sourceforge.net/project/zabbix/ZABBIX%20Latest%20Stable/4.2.2/zabbix-4.2.2.tar.gz
    tar -xvf zabbix-4.2.2.tar.gz
   ```

 * Install Zabbix server

   ```
    cd $SOURCE_ROOT/zabbix-4.2.2
    ./configure --enable-server --with-mysql --enable-ipv6 --with-net-snmp --with-libcurl --with-libxml2
    make
    sudo make install
   ```

* Create a 'zabbix' user required to start Zabbix server daemon

  ```
  sudo /usr/sbin/groupadd zabbix
  sudo /usr/sbin/useradd -g zabbix zabbix
  ```

*  Installing Zabbix web interface

    * RHEL and Ubuntu 

        ```
        cd $SOURCE_ROOT/zabbix-4.2.2/frontends/php/
        sudo mkdir -p /var/www/html/zabbix
        sudo cp -rf * /var/www/html/zabbix/
        cd /var/www/html/zabbix
        sudo chown -R zabbix:zabbix conf
        ```

    * SLES 

        ```
        cd $SOURCE_ROOT/zabbix-4.2.2/frontends/php/
        sudo mkdir -p /srv/www/htdocs/zabbix  
        sudo cp -rf * /srv/www/htdocs/zabbix           
        cd /srv/www/htdocs/zabbix
        sudo chown -R zabbix:zabbix conf
        ```


## Step 5: Prerequisites to  start Zabbix server

*  Start httpd server

    * RHEL and SLES 

      ```
      sudo /usr/sbin/httpd -D BACKGROUND  
      ```
    * Ubuntu 

      ```
      sudo service apache2 start
      ```
* Start MySQL/MariaDB service in a directory with proper permissions.

   _**Note:**_ For reference, click [here](http://dev.mysql.com/doc/refman/5.7/en/postinstallation.html) for MySQL and [here](https://mariadb.com/kb/en/library/starting-and-stopping-mariadb/) for MariaDB.

* Create database and grant privileges to zabbix user

   _**Note:**_ First two commands will prompt for password. Press `Enter` if the password for root user is not set.  

  ``` 
   sudo /usr/bin/mysql -uroot -p -e "create database zabbix" && sudo /usr/bin/mysql -uroot -p -e "create user 'zabbix'@'localhost'"
   sudo /usr/bin/mysql -uroot -p -e "grant all privileges on zabbix.* to 'zabbix'@'localhost'"
     ```

   ```
    cd $SOURCE_ROOT/zabbix-4.2.2/database/mysql
    mysql -uzabbix zabbix < schema.sql
    mysql -uzabbix zabbix < images.sql
    mysql -uzabbix zabbix < data.sql
   ```

## Step 6: Change php.ini file

 * Ubuntu 16.04

     * `/etc/php/7.0/apache2/php.ini`

       ```diff
       @@ -365,7 +365,7 @@
        ; Maximum execution time of each script, in seconds
        ; http://php.net/max-execution-time
        ; Note: This directive is hardcoded to 0 for the CLI SAPI
       -max_execution_time = 30
       + max_execution_time = 300

        ; Maximum amount of time each script may spend parsing request data. It's a good
        ; idea to limit this time on productions servers in order to eliminate unexpectedly
       @@ -375,7 +375,7 @@
        ; Development Value: 60 (60 seconds)
        ; Production Value: 60 (60 seconds)
        ; http://php.net/max-input-time
       -max_input_time = 60
       +max_input_time = 300

        ; Maximum input variable nesting level
        ; http://php.net/max-input-nesting-level
       @@ -653,7 +653,7 @@
        ; Its value may be 0 to disable the limit. It is ignored if POST data reading
        ; is disabled through enable_post_data_reading.
        ; http://php.net/post-max-size
       -post_max_size = 8M
       + post_max_size = 16M

        ; Automatically add files before PHP document.
        ; http://php.net/auto-prepend-file
       @@ -921,7 +921,7 @@
        [Date]
        ; Defines the default timezone used by the date functions
        ; http://php.net/date.timezone
       -;date.timezone =
       + date.timezone = 'Asia/Kolkata'

        ; http://php.net/date.default-latitude
        ;date.default_latitude = 31.7667
       ```

 * Ubuntu (18.04, 19.04)

     * `/etc/php/7.2/apache2/php.ini`

       ```diff
       @@ -382,7 +382,7 @@
        ; Maximum execution time of each script, in seconds
        ; http://php.net/max-execution-time
        ; Note: This directive is hardcoded to 0 for the CLI SAPI
       -max_execution_time = 30
       +max_execution_time = 300

        ; Maximum amount of time each script may spend parsing request data. It's a good
        ; idea to limit this time on productions servers in order to eliminate unexpectedly
       @@ -392,7 +392,7 @@
        ; Development Value: 60 (60 seconds)
        ; Production Value: 60 (60 seconds)
        ; http://php.net/max-input-time
       -max_input_time = 60
       +max_input_time = 300

        ; Maximum input variable nesting level
        ; http://php.net/max-input-nesting-level
       @@ -671,7 +671,7 @@
        ; Its value may be 0 to disable the limit. It is ignored if POST data reading
        ; is disabled through enable_post_data_reading.
        ; http://php.net/post-max-size
       -post_max_size = 8M
       +post_max_size = 16M

        ; Automatically add files before PHP document.
        ; http://php.net/auto-prepend-file
       @@ -938,7 +938,7 @@
        [Date]
        ; Defines the default timezone used by the date functions
        ; http://php.net/date.timezone
       -;date.timezone =
       +date.timezone = 'Asia/Kolkata'

        ; http://php.net/date.default-latitude
        ;date.default_latitude = 31.7667

       ``` 

 * RHEL (7.4, 7.5, 7.6)

     * `/etc/php.ini`

       ```diff
       @@ -381,7 +381,7 @@
        ; Maximum execution time of each script, in seconds
        ; http://php.net/max-execution-time
        ; Note: This directive is hardcoded to 0 for the CLI SAPI
       -max_execution_time = 30
       +max_execution_time = 300

        ; Maximum amount of time each script may spend parsing request data. It's a good
        ; idea to limit this time on productions servers in order to eliminate unexpectedly
       @@ -391,7 +391,7 @@
        ; Development Value: 60 (60 seconds)
        ; Production Value: 60 (60 seconds)
        ; http://php.net/max-input-time
       -max_input_time = 60
       +max_input_time = 300

        ; Maximum input variable nesting level
        ; http://php.net/max-input-nesting-level
       @@ -669,7 +669,7 @@
        ; Its value may be 0 to disable the limit. It is ignored if POST data reading
        ; is disabled through enable_post_data_reading.
        ; http://php.net/post-max-size
       -post_max_size = 8M
       +post_max_size = 16M

        ; Automatically add files before PHP document.
        ; http://php.net/auto-prepend-file
       @@ -875,7 +875,7 @@
        [Date]
        ; Defines the default timezone used by the date functions
        ; http://php.net/date.timezone
       -;date.timezone =
       +date.timezone = 'Asia/Kolkata'

        ; http://php.net/date.default-latitude
        ;date.default_latitude = 31.7667
       ```

 * SLES 12 SP4

     * `/etc/php5/apache2/php.ini`   

       ```diff
       @@ -372,7 +372,7 @@
        ; Maximum execution time of each script, in seconds
        ; http://php.net/max-execution-time
        ; Note: This directive is hardcoded to 0 for the CLI SAPI
       -max_execution_time = 30
       +max_execution_time = 300

        ; Maximum amount of time each script may spend parsing request data. It's a good
        ; idea to limit this time on productions servers in order to eliminate unexpectedly
       @@ -382,7 +382,7 @@
        ; Development Value: 60 (60 seconds)
        ; Production Value: 60 (60 seconds)
        ; http://php.net/max-input-time
       -max_input_time = 60
       +max_input_time = 300

        ; Maximum input variable nesting level
        ; http://php.net/max-input-nesting-level
       @@ -660,7 +660,7 @@
        ; Its value may be 0 to disable the limit. It is ignored if POST data reading
        ; is disabled through enable_post_data_reading.
        ; http://php.net/post-max-size
       -post_max_size = 8M
       +post_max_size = 16M

        ; Automatically add files before PHP document.
        ; http://php.net/auto-prepend-file
       @@ -910,7 +910,7 @@
        [Date]
        ; Defines the default timezone used by the date functions
        ; http://php.net/date.timezone
       -date.timezone = 'UTC'
       +date.timezone = 'Asia/Kolkata'

        ; http://php.net/date.default-latitude
        ;date.default_latitude = 31.7667
         ```
* SLES 15

     * `/etc/php7/apache2/php.ini`   

        ```diff
        @@ -380,7 +380,7 @@ expose_php = On
         ; Maximum execution time of each script, in seconds
         ; http://php.net/max-execution-time
         ; Note: This directive is hardcoded to 0 for the CLI SAPI
        -max_execution_time = 30
        +max_execution_time = 300

         ; Maximum amount of time each script may spend parsing request data. It's a good
         ; idea to limit this time on productions servers in order to eliminate unexpectedly
        @@ -390,7 +390,7 @@ max_execution_time = 30
         ; Development Value: 60 (60 seconds)
         ; Production Value: 60 (60 seconds)
         ; http://php.net/max-input-time
        -max_input_time = 60
        +max_input_time = 300

         ; Maximum input variable nesting level
         ; http://php.net/max-input-nesting-level
        @@ -669,7 +669,7 @@ auto_globals_jit = On
         ; Its value may be 0 to disable the limit. It is ignored if POST data reading
         ; is disabled through enable_post_data_reading.
         ; http://php.net/post-max-size
        -post_max_size = 8M
        +post_max_size = 16M

         ; Automatically add files before PHP document.
         ; http://php.net/auto-prepend-file
        @@ -936,7 +936,7 @@ cli_server.color = On
         [Date]
         ; Defines the default timezone used by the date functions
         ; http://php.net/date.timezone
        -date.timezone = 'UTC'
        +date.timezone = 'Asia/Kolkata'

         ; http://php.net/date.default-latitude
         ;date.default_latitude = 31.7667
         ```

 * RHEL 6.10

     * `/usr/local/php/php.ini`

       ```diff
       @@ -369,7 +369,7 @@
        ; Maximum execution time of each script, in seconds
        ; http://php.net/max-execution-time
        ; Note: This directive is hardcoded to 0 for the CLI SAPI
       -max_execution_time = 30
       +max_execution_time = 300

        ; Maximum amount of time each script may spend parsing request data. It's a good
        ; idea to limit this time on productions servers in order to eliminate unexpectedly
       @@ -379,7 +379,7 @@
        ; Development Value: 60 (60 seconds)
        ; Production Value: 60 (60 seconds)
        ; http://php.net/max-input-time
       -max_input_time = 60
       +max_input_time = 300

        ; Maximum input variable nesting level
        ; http://php.net/max-input-nesting-level
       @@ -657,7 +657,7 @@
        ; Its value may be 0 to disable the limit. It is ignored if POST data reading
        ; is disabled through enable_post_data_reading.
        ; http://php.net/post-max-size
       -post_max_size = 8M
       +post_max_size = 16M

        ; Automatically add files before PHP document.
        ; http://php.net/auto-prepend-file
       @@ -701,7 +701,7 @@
        ; If post reading is disabled through enable_post_data_reading,
        ; $HTTP_RAW_POST_DATA is *NOT* populated.
        ; http://php.net/always-populate-raw-post-data
       -;always_populate_raw_post_data = -1
       +always_populate_raw_post_data = -1

        ;;;;;;;;;;;;;;;;;;;;;;;;;
        ; Paths and Directories ;
       @@ -924,7 +924,7 @@
        [Date]
        ; Defines the default timezone used by the date functions
        ; http://php.net/date.timezone
       -;date.timezone =
       +date.timezone = 'Asia/Kolkata'

        ; http://php.net/date.default-latitude
        ;date.default_latitude = 31.7667
       ```


## Step 7: Start Zabbix server                
*  Start Zabbix server and restart http service

    ```
     export PATH=$PATH:/usr/local/sbin/
     zabbix_server
    ```

    * RHEL and SLES 

      ```
       sudo httpd -k restart
      ```     

    * Ubuntu 

      ```
       sudo service apache2 restart  
      ```


*  Verify the installed Zabbix server version with the following command:

     ```
      zabbix_server -V
     ```

*  After starting Zabbix server, direct your Web browser to the Zabbix Console by using following URL:

     ```
      http://<HOST_IP>:80/zabbix
     ```
*  Follow below instruction to configure Zabbix

   *  Change `Database host` from `localhost` to `127.0.0.1` if you get the error "Error connecting to database: No such file or directory".
   *  Download configuration file manually if you get the error "Cannot create the configuration file" and save it in the path specified in Zabbix console.
   *  If you get an error 'DBType not set' after setup, click retry to reload config file. To avoid the error, wait 5 seconds before clicking 'finish' at the end.
   *  Since Zabbix 4.2.2, write permissions to the assets directory are required for the web server user. Change the permission of the assets directory to be 733. The location
        of the assets directory can be seen on the web interface.
        
   *  Login to Zabbix using below default credentials.

      ```
       User     : Admin
       Password : zabbix
      ```

#### Reference:
https://www.zabbix.com/documentation/4.2/manual/installation
