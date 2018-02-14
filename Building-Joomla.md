# Building Joomla

The instructions provided below specify the steps to build Joomla version 3.8.4 on Linux on IBM Z for following distributions:
* RHEL (6.9, 7.1, 7.2, 7.3, 7.4)
* SLES (11 SP4, 12, 12 SP1, 12 SP2, 12 SP3)
* Ubuntu (16.04, 17.10)


_**General Notes:**_
* _When following the steps below, please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions.  This is a temporary writable directory anywhere you'd like to place it._

## Step 1: Installing prerequisites
#### 1.1) Install dependencies
* RHEL 6.9
  ```
  sudo yum install httpd mysql mysql-server wget libjpeg-devel libpng-devel unzip tar gcc gcc-c++ make cmake httpd-devel libxml2 libxml2-devel
  ```

* RHEL (7.1, 7.2, 7.3, 7.4)
  ```
  sudo yum install wget httpd httpd-devel.s390x mariadb mariadb-server unzip tar make libxml2 libxml2-devel libpng libpng-devel gcc-c++
  ```

* SLES 11 SP4
  ```
  sudo zypper install apache2 apache2-devel tar wget gcc gcc-c++ libtool autoconf make pcre pcre-devel libxml2 libxml2-devel libexpat-devel mysql libjpeg-devel libpng-devel unzip net-tools
  ```

* SLES (12, 12 SP1, 12 SP2, 12 SP3)
  ```
  sudo zypper install apache2 apache2-devel tar wget mariadb gcc gcc-c++ libtool autoconf make pcre pcre-devel libxml2 libxml2-devel libexpat-devel wget libjpeg-devel libpng-devel unzip net-tools
  ```

* Ubuntu 16.04
  ```
  sudo apt-get update
  sudo apt-get install mysql-server wget apache2 php7.0 php7.0-mysql php7.0-mcrypt libapache2-mod-php7.0 libapache2-mod-perl2  php7.0-cli php7.0-common php7.0-curl php7.0-dev unzip curl
  ```
* Ubuntu 17.10
  ```
  sudo apt-get update
  sudo apt-get install mysql-server wget apache2 php7.1 php7.1-mysql php7.1-mcrypt libapache2-mod-php7.1 libapache2-mod-perl2  php7.1-cli php7.1-common php7.1-curl php7.1-dev unzip curl
  ```  
  

#### 1.2) Build and Install libmcrypt (For RHEL and SLES)
  ```bash
  cd /<source_root>/
  wget http://sourceforge.net/projects/mcrypt/files/Libmcrypt/2.5.8/libmcrypt-2.5.8.tar.gz --no-check-certificate #(For SLES 11-SP4 only)
  wget http://sourceforge.net/projects/mcrypt/files/Libmcrypt/2.5.8/libmcrypt-2.5.8.tar.gz                        #(For RHEL and SLES (12, 12 SP1, 12 SP2, 12 SP3))
  tar -xvzf libmcrypt-2.5.8.tar.gz
  cd libmcrypt-2.5.8
  ./configure
  make
  sudo make install
  ```

#### 1.3) Build and Install PHP (For RHEL and SLES)

* Download PHP source code
  ```bash
  cd /<source_root>/
  wget http://www.php.net/distributions/php-5.6.8.tar.gz 
  tar xvzf php-5.6.8.tar.gz
  ```

* Configure the source
  * RHEL 6.9
    ```bash
    cd /<source_root>/php-5.6.8
    ./configure --prefix=/usr/local/php --with-config-file-path=/usr/local/php --with-mysql --with-gd --with-zlib --with-mcrypt --with-apxs2=/usr/sbin/apxs
    ```

  * RHEL (7.1, 7.2, 7.3, 7.4)
    ```bash
    cd /<source_root>/php-5.6.8
    ./configure --prefix=/usr/local/php --with-config-file-path=/usr/local/php --with-mysql --with-gd --with-zlib --with-mcrypt --with-apxs2=/usr/bin/apxs
    ```

  * SLES (11 SP4, 12, 12 SP1, 12 SP2, 12 SP3)
    ```bash
    cd /<source_root>/php-5.6.8
    ./configure --prefix=/usr/local/php --with-apxs2=/usr/sbin/apxs2 --with-config-file-path=/usr/local/php --with-mysql --with-gd --with-zlib  --with-mcrypt 
    ```

* Build PHP
  ```bash
  cd /<source_root>/php-5.6.8
  make  
  sudo make install
  export PATH=/usr/local/php/bin/:$PATH       
  sudo ln -s -f /usr/local/php/bin/phar.phar /usr/local/php/bin/phar   #(RHEL (7.1, 7.2, 7.3, 7.4))
  ```

#### 1.4) Make Changes in the configuration files

_(You should be root to do the below changes.)_


* RHEL 6.9

  * `/etc/httpd/conf/httpd.conf`

     ```diff
	@@ -1008,3 +1008,7 @@
	 #    ErrorLog logs/dummy-host.example.com-error_log
	 #    CustomLog logs/dummy-host.example.com-access_log common
	 #</VirtualHost>
	+AddType application/x-httpd-php .php
	+<Directory />
	+ DirectoryIndex index.php 
	+</Directory>
    ```
* RHEL (7.1, 7.2, 7.3, 7.4)

  * `/etc/httpd/conf/httpd.conf`

     ```diff
	@@ -352,3 +352,7 @@
	 #
 	# Load config files in the "/etc/httpd/conf.d" directory, if any.
	 IncludeOptional conf.d/*.conf
	+AddType application/x-httpd-php .php
	+<Directory />
	+ DirectoryIndex index.php 
	+</Directory>
    ```
* SLES 11 SP4

  * `/etc/apache2/httpd.conf`

    ```diff
	@@ -189,7 +189,6 @@
	 # The file below is generated from /etc/sysconfig/apache2,
	 # include arbitrary files as named in APACHE_CONF_INCLUDE_FILES and
	 # APACHE_CONF_INCLUDE_DIRS
	-Include /etc/apache2/sysconfig.d/include.conf
	 
	 
	 ### Virtual server configuration ############################################
	@@ -214,3 +213,8 @@
	 #       putting its name into APACHE_CONF_INCLUDE_FILES in 
	 #       /etc/sysconfig/apache2 -- this will make system updates 
	 #       easier :) 
	+AddType application/x-httpd-php .php
	+<Directory />
	+ DirectoryIndex index.php 
	+</Directory>
	+LoadModule php5_module /usr/lib64/apache2/libphp5.so
    ```
	
* SLES 12

  * `/etc/apache2/httpd.conf`

    ```diff
	@@ -204,7 +204,6 @@
	 # The file below is generated from /etc/sysconfig/apache2,
	 # include arbitrary files as named in APACHE_CONF_INCLUDE_FILES and
	 # APACHE_CONF_INCLUDE_DIRS
	-Include /etc/apache2/sysconfig.d/include.conf
	 
	 
	 ### Virtual server configuration ############################################
	@@ -229,3 +228,8 @@
	 #       putting its name into APACHE_CONF_INCLUDE_FILES in 
	 #       /etc/sysconfig/apache2 -- this will make system updates 
	 #       easier :) 
	+AddType application/x-httpd-php .php
	+<Directory />
	+ DirectoryIndex index.php 
	+</Directory>
	+LoadModule php5_module /usr/lib64/apache2/libphp5.so
    ```

* SLES (12 SP1, 12 SP2, 12 SP3)

  * `/etc/apache2/httpd.conf`

    ```diff
	@@ -226,3 +226,8 @@
	 #       putting its name into APACHE_CONF_INCLUDE_FILES in 
	 #       /etc/sysconfig/apache2 -- this will make system updates 
	 #       easier :) 
	+AddType application/x-httpd-php .php
	+<Directory />
	+ DirectoryIndex index.php 
	+</Directory>
	+LoadModule php5_module /usr/lib64/apache2/libphp5.so
    ```
	
* Ubuntu 16.04

  * `/etc/apache2/apache2.conf`

    ```diff
	@@ -219,3 +219,8 @@
	 IncludeOptional sites-enabled/*.conf
	 
	 # vim: syntax=apache ts=4 sw=4 sts=4 sr noet
	+AddType application/x-httpd-php .php
	+ServerName localhost
	+<Directory />
	+ DirectoryIndex index.php 
	+</Directory>
    ```
	
* Ubuntu 17.10

  * `/etc/apache2/apache2.conf`

    ```diff
	@@ -225,3 +225,8 @@
	 IncludeOptional sites-enabled/*.conf
	 
	 # vim: syntax=apache ts=4 sw=4 sts=4 sr noet
	+AddType application/x-httpd-php .php
	+ServerName localhost
	+<Directory />
	+ DirectoryIndex index.php 
	+</Directory>
    ```


## Step 2: Building and Installing Joomla

#### 2.1) Download and install Joomla

* RHEL and Ubuntu 
  ```bash
  cd /var/www/html
  sudo mkdir Joomla
  cd Joomla  
  sudo wget https://github.com/joomla/joomla-cms/releases/download/3.8.4/Joomla_3.8.4-Stable-Full_Package.zip
  sudo unzip Joomla_3.8.4-Stable-Full_Package.zip  
  sudo chmod a+w /var/www/html/Joomla/
  ```

* SLES 
  ```bash	
  cd /srv/www/htdocs
  sudo mkdir Joomla
  cd Joomla
  sudo wget -O Joomla_3.8.4-Stable-Full_Package.zip https://github.com/joomla/joomla-cms/releases/download/3.8.4/Joomla_3.8.4-Stable-Full_Package.zip
  sudo unzip Joomla_3.8.4-Stable-Full_Package.zip
  sudo chmod a+w /srv/www/htdocs/Joomla/
  ```

#### 2.2) Rename configuration.php-dist as configuration.php 
```bash
sudo mv installation/configuration.php-dist installation/configuration.php 
```

#### 2.3) Start Apache HTTP Server and MySQL Sever

* Initialize MySQL server 
  ```bash
  sudo /usr/bin/mysql_install_db --user=mysql                                    #(For RHEL and SLES) 
  sudo /usr/sbin/mysqld --initialize --user=mysql --datadir=/var/lib/mysql/data  #(For Ubuntu)
  ```

* Start MySQL server
  ```bash
  sudo mkdir -p /var/log/mysql              #(For SLES (11 SP4, 12) only)
  sudo /usr/bin/mysqld_safe --user=mysql &  #(For RHEL and SLES)
  sudo service mysql start                  #(For Ubuntu)
  ```

* Grant privileges
  ```bash
  sudo /usr/bin/mysql -h <DB_HOST> -uroot -p -e "create database Joomla"
  sudo /usr/bin/mysql -h <DB_HOST> -uroot -p -e "create user 'user'@'localhost' identified by 'password'"
  sudo /usr/bin/mysql -h <DB_HOST> -uroot -p -e "GRANT ALL PRIVILEGES ON *.* TO 'user'@'localhost' identified by 'password'"
  ```

* Start Apache http server
  ```bash
  sudo /usr/sbin/httpd -D BACKGROUND   #(For RHEL and SLES (12 SP1, 12 SP2, 12 SP3))
  sudo /usr/sbin/httpd2 -D BACKGROUND  #(For SLES (11 SP4, 12))
  sudo /usr/sbin/apachectl -k start    #(For Ubuntu)
  ```

#### 2.4) Access the Joomla 3.8.4
Access the Joomla install file using a browser
  ```bash
  http://<host-ip>:<port>/Joomla/installation/index.php        
  ```

_**Note:** If you get an error like "Forbidden You don't have permission to access / on this server" you may need to update the permissions of the parent directory where you installed Apache HTTP Server, for example `sudo chmod o+x <user parent directory>`_

## Step 3: Post installation Setup and Testing (Optional)
#### 3.1) To Manage the site content visit the index file at 
```bash
http://<host-ip>:<port>/Joomla/index.php         
```

#### 3.2) Clean up  

Remove the ` /<source_root>/` directory to tidy up  

```shell
sudo rm -rf /<source_root>/
sudo rm /<http_build_location>/Joomla_3.8.4-Stable-Full_Package.zip
```
 
## References:  
http://php.net/manual/en/install.unix.apache2.php    
https://docs.joomla.org/J3.x:Installing_Joomla#cite_note-PHPFileHandler-3
