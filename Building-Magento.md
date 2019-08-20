## Building Magento

The instructions provided below specify the steps to build Magento 2.3.2 on on Linux on IBM Z for following distributions:
*    RHEL (6.10, 7.5, 7.6)
*    SLES (12 SP4, 15)
*    Ubuntu (16.04, 18.04, 19.04)

_**General Notes:**_  
*   _The solution has been built utilizing MySQL as the database layer without any storage or cache storage extensions._  
*   _When following the steps below please use a standard permission user unless otherwise specified._  
*   _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._  
 

## Step 1: Install dependencies
```
export SOURCE_ROOT=/<source_root>/
```

*   RHEL (6.10, 7.5, 7.6)
    ```shell
    sudo yum install -y curl freetype-devel gcc gcc-c++ git gzip httpd httpd-devel libcurl-devel libicu-devel libjpeg-turbo-devel libpng-devel libxml2-devel libxslt-devel lsof pkgconfig openssl-devel sed tar unzip wget zlib-devel
    ```
    
    *   MySQL -- Instructions to install MySQL 5.7 can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-MySQL).  
        **Note:** Magento requires that the MySQL environment be configured and initialized. For reference, click [here](http://dev.mysql.com/doc/refman/5.7/en/postinstallation.html).
    
*   SLES 12 SP4
    ```shell
    sudo zypper install -y apache2 curl git gzip libopenssl-1_0_0-devel lsof mariadb php72 php72-tokenizer php72-xmlwriter php72-bcmath php72-ctype php72-curl php72-dom php72-gd php72-iconv php72-intl php72-mbstring php72-mysql php72-openssl php72-phar php72-soap php72-xsl php72-zip php72-zlib sed tar unzip
    ```

*   SLES 15
    ```shell
    sudo zypper install -y apache2 curl git gzip libopenssl-1_1-devel lsof mariadb php7 php7-xmlwriter php7-tokenizer php7-bcmath php7-ctype php7-curl php7-dom php7-gd php7-iconv php7-intl php7-mbstring php7-mysql php7-openssl php7-phar php7-soap php7-xsl php7-zip php7-zlib sed tar unzip
    ```

*   Ubuntu 16.04  
    ```shell
    sudo apt-get update
    sudo apt-get install -y apache2 apache2-dev curl git gzip libcurl4-openssl-dev libfreetype6-dev libjpeg-dev libpng-dev libssl-dev libxml2-dev libxslt1-dev lsof mysql-server pkg-config sed tar unzip wget zlib1g-dev
    ```

*   Ubuntu (18.04, 19.04)
    ```shell
    sudo apt-get update 
    sudo apt-get install -y apache2 composer git gzip libapache2-mod-php libssl-dev lsof mysql-server php7.2 php7.2-bcmath php7.2-curl php7.2-gd php7.2-intl php7.2-mbstring php7.2-mysql php7.2-soap php7.2-xml php7.2-xsl php7.2-zip sed tar unzip
    ```

*   ###  Other dependencies

    *   PHP-7.2.11
    
        *   RHEL and Ubuntu 16.04

            ```shell
            cd $SOURCE_ROOT
            wget https://www.php.net/distributions/php-7.2.11.tar.gz
            tar xvzf php-7.2.11.tar.gz
            cd php-7.2.11
            ./configure --with-apxs2 --without-pcre-jit --enable-bcmath --with-curl --with-freetype-dir=/usr/include --with-gd --enable-intl --with-jpeg-dir=/usr/include --enable-mbstring --with-openssl --with-pdo-mysql --enable-soap --with-xsl --enable-zip --with-zlib
            make
            sudo make install
            sudo cp php.ini-development /usr/local/lib/php.ini
            php -v
            ```

    *   Composer

        *   RHEL, SLES and Ubuntu 16.04

            ```shell
            cd $SOURCE_ROOT
            curl -sS https://getcomposer.org/installer | php
            sudo mv composer.phar /usr/local/bin/composer
            composer -V
            ```

## Step 2: Update the configuration

*   RHEL 6.10

    *   Append config to ` /etc/httpd/conf/httpd.conf`.
        ```diff
         #    ErrorLog logs/dummy-host.example.com-error_log
         #    CustomLog logs/dummy-host.example.com-access_log common
         #</VirtualHost>
        +ServerName localhost
        +AddType application/x-httpd-php .php
        +LoadModule php7_module /usr/lib64/httpd/modules/libphp7.so
        +LoadModule rewrite_module /usr/lib64/httpd/modules/mod_rewrite.so
        +LoadModule version_module /usr/lib64/httpd/modules/mod_version.so
        +<Directory /var/www/html>
        +AllowOverride All
        +</Directory>
        ```

*   RHEL (7.5, 7.6)

    *   Append config to `/etc/httpd/conf/httpd.conf`.
        ```diff
         #
         # Load config files in the "/etc/httpd/conf.d" directory, if any.
         IncludeOptional conf.d/*.conf
        +ServerName localhost
        +AddType application/x-httpd-php .php
        +LoadModule php7_module /usr/lib64/httpd/modules/libphp7.so
        +LoadModule rewrite_module /usr/lib64/httpd/modules/mod_rewrite.so
        +LoadModule version_module /usr/lib64/httpd/modules/mod_version.so
        +<Directory /var/www/html>
        +AllowOverride All
        +</Directory>
        ```

*   SLES (12 SP4, 15)

    *   Append config to `/etc/apache2/httpd.conf`.
        ```diff
         #       putting its name into APACHE_CONF_INCLUDE_FILES in 
         #       /etc/sysconfig/apache2 -- this will make system updates 
         #       easier :) 
        +ServerName localhost
        +AddType application/x-httpd-php .php
        +<Directory /srv/www/htdocs>
        +AllowOverride  All
        +</Directory>
        ```

    *   Enable Apache modules
        ```shell
        sudo a2enmod rewrite
        sudo a2enmod version
        sudo a2enmod php7
        ```

*   Ubuntu 16.04

    *   Append config to `/etc/apache2/apache2.conf`.
        ```diff
         IncludeOptional sites-enabled/*.conf

         # vim: syntax=apache ts=4 sw=4 sts=4 sr noet
        +ServerName localhost
        +AddType application/x-httpd-php .php
        +<Directory "/var/www/html">
        +AllowOverride  All
        +</Directory>
        ```

    *   Enable Apache modules
        ```shell
        sudo a2enmod rewrite
        sudo a2enmod php7
        sudo a2dismod mpm_event
        sudo a2enmod mpm_prefork
        ```

*   Ubuntu (18.04, 19.04)

    *   Append config to `/etc/apache2/apache2.conf`.
        ```diff
         IncludeOptional sites-enabled/*.conf

         # vim: syntax=apache ts=4 sw=4 sts=4 sr noet
        +ServerName localhost
        +<Directory "/var/www/html">
        +AllowOverride  All
        +</Directory>
        ```      

    *   Enable Apache modules  
        ```shell
        sudo a2enmod rewrite
        sudo a2enmod php7.2
        ```
 _**Notes:**_
*   For more information regarding Apache configurations, please visit their Apache [documentation](https://devdocs.magento.com/guides/v2.3/install-gde/prereq/apache.html).


## Step 3: Configure the Magento database instance

*   Create a database instance named `magento` with username `magento` and grant privileges to the database.
 	
    For example:   
    ```shell   
    CREATE USER magento IDENTIFIED BY 'magento';
    CREATE DATABASE magento;
    GRANT ALL ON magento.* TO 'magento';
    FLUSH PRIVILEGES;
    ```
	 
## Step 4: Download and install Magento

```shell
cd /var/www/html     # For RHEL and Ubuntu
cd /srv/www/htdocs   # For SLES
git clone https://github.com/magento/magento2.git
cd magento2
git checkout 2.3.2
composer install
```
 _**Notes:**_
*   For more information regarding Magento ownership and permissions, please visit their overview [guide](https://devdocs.magento.com/guides/v2.3/install-gde/prereq/file-sys-perms-over.html).
	 
## Step 5: Install Magento CE

To install Magento CE, access the Setup Wizard at `http://<HOST_IP>/magento2/setup`. For more information, refer 
[here](https://devdocs.magento.com/guides/v2.3/install-gde/install/web/install-web.html).
    
 _**Notes:**_
*   If this Magento installation is for testing purposes, then it is recommended that you also install the sample data.  
    Refer [here](https://devdocs.magento.com/guides/v2.3/install-gde/install/web/install-web-sample-data.html) for more information regarding Magento sample data.
  
#### References:
[https://github.com/linux-on-ibm-z/docs/wiki/Building-MySQL](https://github.com/linux-on-ibm-z/docs/wiki/Building-MySQL)  
[https://devdocs.magento.com/guides/v2.3/install-gde/bk-install-guide.html](https://devdocs.magento.com/guides/v2.3/install-gde/bk-install-guide.html)  
[https://devdocs.magento.com/guides/v2.3/install-gde/install/web/install-web.html](https://devdocs.magento.com/guides/v2.3/install-gde/install/web/install-web.html)  