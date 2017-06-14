## Building Zabbix server

Below versions of Zabbix server are available in respective distributions at the time of this recipe creation:

*    Ubuntu 16.04 has `1:2.4.7+dfsg-2`
*    Ubuntu 16.10 has `1:3.0.4+dfsg-1`

The instructions provided below specify the steps to build Zabbix server version 3.2.6 on IBM z Systems for following distributions:
*    RHEL (6.9, 7.1, 7.2, 7.3)
*    SLES (11 SP4, 12, 12 SP1, 12 SP2)
*    Ubuntu (16.04, 16.10)
 
_**General Notes:**_                  

* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Install dependencies 
                          
 * RHEL 6.9

   ```shell
    sudo yum install -y tar wget curl vim gcc  pcre pcre-devel make net-snmp.s390x  net-snmp-devel.s390x  httpd-devel.s390 httpd-devel.s390x mysql.s390x mysql-server mysql-devel.s390x mysql-libs.s390x git httpd.s390x libcurl-devel.s390x libxml2-devel.s390x libjpeg-devel libpng-devel freetype freetype-devel
   ```
    
 * RHEL (7.1, 7.2, 7.3)
  
   ```shell
    sudo yum install -y wget tar curl vim gcc make net-snmp.s390x  net-snmp-devel.s390x mariadb mariadb-server.s390x mariadb-devel.s390x php-mysql.s390x mariadb-libs.s390x git httpd.s390x php php-mysql libcurl-devel.s390x libxml2-devel.s390x php-xml.s390x php-gd.s390x php-bcmath php-mbstring 
   ```
 * SLES 11 SP4
 
   ```shell
    sudo zypper install tar wget curl vim gcc make net-snmp net-snmp-devel mysql git apache2 apache2-devel libcurl-devel libxml2 libxml2-devel freetype2 freetype2-devel libtool pcre pcre-devel git-core autoconf libexpat-devel libjpeg-devel libpng-devel libmysqlclient-devel
   ```

 * SLES 12

   ```shell
    sudo zypper install -y wget tar curl vim gcc make net-snmp net-snmp-devel mariadb libmysqld-devel net-tools git apache2 apache2-devel apache2-mod_php5 php5 php5-mysql php5-xmlreader php5-xmlwriter php5-gd php5-bcmath php5-mbstring php5-ctype php5-sockets php5-gettext libcurl-devel libxml2  libxml2-devel 
   ```

 * SLES (12 SP1, 12 SP2)

   ```shell
    sudo zypper install -y wget tar curl vim gcc make net-snmp net-snmp-devel net-tools mariadb libmysqld-devel git apache2 apache2-devel libcurl-devel libxml2 libxml2-devel libtool pcre pcre-devel git-core autoconf libexpat-devel freetype freetype-devel libjpeg-devel libpng-devel freetype2 freetype2-devel
   ```
      
 * Ubuntu (16.04, 16.10) 
  
   ```shell
    sudo apt-get update 
    sudo apt-get -y install wget tar curl vim gcc make snmp snmptrapd ceph libmysqld-dev libmysqlclient-dev libxml2-dev libsnmp-dev libcurl3 libcurl4-openssl-dev git apache2 php php-mysql libapache2-mod-php mysql-server php7.0-xml php7.0-gd php-bcmath php-mbstring 
   ``` 


 * ####  Other dependencies    
         
    For RHEL 6.9, SLES (11 SP4, 12 SP1, 12 SP2), install following additional dependency:   

    * PHP-5.6.8 

       ```shell 
        cd /<source_root>/
        wget http://www.php.net/distributions/php-5.6.8.tar.gz  
        tar xvzf php-5.6.8.tar.gz 
        cd php-5.6.8
       ``` 
     
       * SLES (11 SP4, 12 SP1, 12 SP2)

         ```shell
           sudo ./configure --prefix=/usr/local/php --with-apxs2=/usr/sbin/apxs2 --with-config-file-path=/usr/local/php --with-mysql --with-gd --with-zlib  --with-gettext --enable-bcmath --enable-mbstring --enable-sockets  --with-jpeg-dir --with-png-dir --with-jpeg-dir=/usr/include/jpeglib.h --enable-gd-native-ttf --enable-ctype --with-mysqli --with-freetype-dir=/usr/lib  
         ```
       * RHEL 6.9

         ```shell
           sudo ./configure --prefix=/usr/local/php --with-apxs2=/usr/sbin/apxs --with-config-file-path=/usr/local/php --with-mysql --with-gd --with-zlib  --with-gettext --enable-bcmath --enable-mbstring --enable-sockets  --with-jpeg-dir --with-png-dir --with-jpeg-dir=/usr/include/jpeglib.h --enable-gd-native-ttf --enable-ctype --with-mysqli --with-freetype-dir=/usr/lib 
         ```
       ```shell
          make   
          sudo make install 
          sudo cp /<source_root>/php-5.6.8/php.ini-development /usr/local/php/php.ini   
       ```

## Step 2: Enable PHP support by modifying Apache configuration file


 * RHEL 6.9

     * `/etc/httpd/conf/httpd.conf`

       ```diff
       @@ -1008,3 +1008,8 @@
        #    ErrorLog logs/dummy-host.example.com-error_log
        #    CustomLog logs/dummy-host.example.com-access_log common
        #</VirtualHost>
       + ServerName localhost
       + AddType application/x-httpd-php .php
       + <Directory />
       + DirectoryIndex index.php
       + </Directory>
       ```

 * RHEL (7.1, 7.2, 7.3)
 
     * `/etc/httpd/conf/httpd.conf`  

        ```diff
        @@ -351,3 +351,8 @@
        #
        # Load config files in the "/etc/httpd/conf.d" directory, if any.
        IncludeOptional conf.d/*.conf
       +
       + ServerName localhost
       + <Directory />
       + DirectoryIndex index.php
       + </Directory>       
       ```

 * SLES 11 SP4

     * `/etc/apache2/httpd.conf` 
  
       ```diff
       @@ -189,7 +189,7 @@
        # The file below is generated from /etc/sysconfig/apache2,
        # include arbitrary files as named in APACHE_CONF_INCLUDE_FILES and
        # APACHE_CONF_INCLUDE_DIRS
       -Include /etc/apache2/sysconfig.d/include.conf
       +


        ### Virtual server configuration ############################################
       @@ -214,3 +214,8 @@
        #       putting its name into APACHE_CONF_INCLUDE_FILES in
        #       /etc/sysconfig/apache2 -- this will make system updates
        #       easier :)
       + AddType application/x-httpd-php .php
       + <Directory />
       + DirectoryIndex index.php index.html
       + </Directory>
       + LoadModule php5_module /usr/lib64/apache2/libphp5.so
       ```
 	
 * SLES 12

     * `/etc/apache2/httpd.conf`   
	  
       ```diff
       @@ -204,7 +204,6 @@
        # The file below is generated from /etc/sysconfig/apache2,
        # include arbitrary files as named in APACHE_CONF_INCLUDE_FILES and
        # APACHE_CONF_INCLUDE_DIRS
       - Include /etc/apache2/sysconfig.d/include.conf


        ### Virtual server configuration ############################################
       @@ -229,3 +228,7 @@
        #       putting its name into APACHE_CONF_INCLUDE_FILES in
        #       /etc/sysconfig/apache2 -- this will make system updates
        #       easier :)
       + AddType application/x-httpd-php .php
       + <Directory />
       + DirectoryIndex index.php
       + </Directory
       ``` 
         
     * `/etc/apache2/sysconfig.d/loadmodule.conf`
 
       ```diff
       @@ -30,3 +30,4 @@
        LoadModule authz_core_module              /usr/lib64/apache2-prefork/mod_authz_core.so
        #

       +LoadModule php5_module /usr/lib64/apache2/mod_php5.so
       ```
	
     * Enable php module by the command 
    
       ```diff
       sudo a2enmod php
       ```

 * SLES (12 SP1, 12 SP2)
   
     * `/etc/apache2/httpd.conf` 
     
       ```diff
       @@ -226,3 +226,9 @@
        #       putting its name into APACHE_CONF_INCLUDE_FILES in
        #       /etc/sysconfig/apache2 -- this will make system updates
        #       easier :)
       + ServerName localhost
       + AddType application/x-httpd-php .php
       + <Directory />
       + DirectoryIndex index.php
       + </Directory>
       + LoadModule php5_module /usr/lib64/apache2/libphp5.so
       ```
 * Ubuntu (16.04, 16.10)

     * `/etc/apache2/apache2.conf` 

       ```diff  	 
       @@ -219,3 +219,10 @@
       IncludeOptional sites-enabled/*.conf

       # vim: syntax=apache ts=4 sw=4 sts=4 sr noet
       +
       + ServerName localhost
       + AddType application/x-httpd-php .php
       + <Directory />
       + DirectoryIndex index.php
       + </Directory>     
       ```


## Step 3: Download and install Zabbix server

 * Download Zabbix server

   ```shell
      cd /<source_root>/
      wget http://sourceforge.net/projects/zabbix/files/ZABBIX%20Latest%20Stable/3.2.6/zabbix-3.2.6.tar.gz/download
   ```

    * RHEL (6.9, 7.1, 7.2, 7.3), SLES (12, 12 SP1, 12 SP2) and Ubuntu (16.04, 16.10)

      ```shell
       tar -xvf download 
      ```

    * SLES 11 SP4

      ```shell   
       tar -xvf zabbix-3.2.6.tar.gz 
      ```

 * Install Zabbix server

   ```shell
    cd /<source_root>/zabbix-3.2.6
    ./configure --enable-server --with-mysql --enable-ipv6 --with-net-snmp --with-libcurl --with-libxml2
    make
    sudo make install
   ```

* Create a 'zabbix' user required to start Zabbix server daemon

  ```shell
    sudo /usr/sbin/groupadd zabbix
    sudo /usr/sbin/useradd -g zabbix zabbix
  ```

*  Installing Zabbix web interface
      
    * RHEL (6.9, 7.1, 7.2, 7.3) and Ubuntu (16.04, 16.10)
       
        ```shell
        cd /<source_root>/zabbix-3.2.6/frontends/php/
        sudo mkdir -p /var/www/html/zabbix
        sudo cp -rf * /var/www/html/zabbix/
        cd /var/www/html/zabbix
        sudo chown -R zabbix:zabbix conf 
        ```
                
    * SLES (11 SP4, 12, 12 SP1, 12 SP2)
       
        ```shell
        cd /<source_root>/zabbix-3.2.6/frontends/php/
        sudo mkdir -p /srv/www/htdocs/zabbix  
        sudo cp -rf * /srv/www/htdocs/zabbix           
        cd /srv/www/htdocs/zabbix
        sudo chown -R zabbix:zabbix conf 
        ``` 
   

## Step 4: Prerequisites to  start Zabbix server

*  Start httpd server 

    * RHEL (6.9, 7.1, 7.2, 7.3) and SLES (12 SP1, 12 SP2)

      ```shell    
      sudo /usr/sbin/httpd -D BACKGROUND  
      ```
    * SLES (11 SP4, 12)

      ```shell   
      sudo /usr/sbin/httpd2 -D BACKGROUND 
      ```

    * Ubuntu (16.04, 16.10)

      ```shell
      sudo service apache2 start          
      ```
* Start MySQL service  

   _**Note:**_ For reference, click [here](http://dev.mysql.com/doc/refman/5.7/en/postinstallation.html) 

* Create database and grant privileges to zabbix user
                 
   _**Note:**_ First two commands will prompt for password. Press `Enter` if the password for root user is not set.  
      
  ```shell   
   sudo /usr/bin/mysql -uroot -p -e "create database zabbix" && sudo /usr/bin/mysql -uroot -p -e "create user 'zabbix'@'localhost'"
   sudo /usr/bin/mysql -uroot -p -e "grant all privileges on zabbix.* to 'zabbix'@'localhost'"
     ```
      
 * RHEL (6.9, 7.1, 7.2, 7.3), SLES (12, 12 SP1, 12 SP2) and Ubuntu (16.04, 16.10)
   ```shell
    cd /<source_root>/zabbix-3.2.6/database/mysql
    mysql -uzabbix zabbix < schema.sql
    mysql -uzabbix zabbix < images.sql
    mysql -uzabbix zabbix < data.sql
   ```

 * SLES 11 SP4
   ```shell 
    cd /<source_root>/zabbix-3.2.6/database/mysql
    sudo chmod -R 766 /var/lib/mysql
    sudo mysql -uzabbix zabbix < schema.sql
    sudo mysql -uzabbix zabbix < images.sql
    sudo mysql -uzabbix zabbix < data.sql
   ```

## Step 5: Change php.ini file

 * Ubuntu (16.04, 16.10)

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

 * RHEL (7.1, 7.2, 7.3)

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

 * SLES 12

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

 * RHEL 6.9 and SLES (11 SP4, 12 SP1, 12 SP2)
 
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

## Step 6: Start Zabbix server                
*  Start Zabbix server and restart http service
                
    ```shell
     export PATH=$PATH:/usr/local/sbin/
     zabbix_server
    ```
 
    * RHEL (6.9, 7.1, 7.2, 7.3) and SLES (12 SP1, 12 SP2)   
   
      ```shell
       sudo httpd -k restart           
      ```     

    * SLES (11 SP4, 12)
     
      ```shell
       sudo httpd2 -k restart        
      ```

    * Ubuntu (16.04, 16.10)
     
      ```shell
       sudo service apache2 restart  
      ``` 
                

*  Verify the installed Zabbix server version with the following command:
  
     ```shell
      zabbix_server -V
     ```

*  After starting Zabbix server, direct your Web browser to the Zabbix Console by using following URL:
  
     ```shell
      http://<HOST_IP>:<PORT>/zabbix     
     ```
*  Follow below instruction to configure Zabbix

   *  Change `Database host` from `localhost` to `127.0.0.1` if you get the error "Error connecting to database: No such file or directory". 
   *  Download configuration file manually if you get the error "Cannot create the configuration file" and save it in the path specified in Zabbix console.

   *  Login to Zabbix using below default credentials.
  
      ```shell
       User     : Admin
       Password : zabbix
      ```
        
#### Reference:
https://www.zabbix.com/documentation/3.2/manual/installation/
