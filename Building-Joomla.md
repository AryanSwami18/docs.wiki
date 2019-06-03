# Building Joomla

The instructions provided below specify the steps to build Joomla version 3.9.6 on Linux on IBM Z for following distributions:
* RHEL (6.10, 7.4, 7.5, 7.6)
* SLES (12 SP4, 15)
* Ubuntu (16.04, 18.04, 19.04)

_**General Notes:**_
* _When following the steps below, please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions.  This is a temporary writable directory anywhere you'd like to place it._

## Step 1: Installing prerequisites
#### 1.1) Install dependencies
* RHEL 6.10
  ```
  sudo yum install wget httpd httpd-devel mysql mysql-server wget libjpeg-devel libpng-devel unzip tar gcc gcc-c++ make cmake libxml2 libxml2-devel patch
  ```
  	 * Build and install libmcrypt
	  	```
		cd /<source_root>/
  		wget http://sourceforge.net/projects/mcrypt/files/Libmcrypt/2.5.8/libmcrypt-2.5.8.tar.gz                        
  		tar -xvzf libmcrypt-2.5.8.tar.gz
  		cd libmcrypt-2.5.8
  		./configure
  		make
  		sudo make install
		```
		
	* Build and install PHP
	   ```
	   cd /<source_root>/
  	   wget https://www.php.net/distributions/php-5.6.8.tar.gz 
  	   tar xvzf php-5.6.8.tar.gz
	   cd php-5.6.8
  	   ./configure --prefix=/usr/local/php --with-config-file-path=/usr/local/php --with-mysql --with-gd --with-zlib --with-mcrypt --with-apxs2=/usr/sbin/apxs
	   make
  	   sudo make install
  	   export PATH=/usr/local/php/bin/:$PATH
	   ```
	
* RHEL (7.4, 7.5, 7.6)
  ```
  sudo yum install wget httpd httpd-devel php php-devel php-mysql mariadb mariadb-server unzip tar make libxml2 libxml2-devel libpng libpng-devel gcc-c++ patch
  ```

* SLES 12 SP4
  ```
  sudo zypper install apache2 apache2-devel php7 php7-devel php7-mcrypt php7-mysql php7-json apache2-mod_php7 tar wget mariadb gcc gcc-c++ libtool autoconf make pcre pcre-devel libxml2 libxml2-devel libexpat-devel wget libjpeg-devel libpng-devel unzip net-tools patch
  ```
  
* SLES 15
  ```
  sudo zypper install apache2 apache2-devel php7 php7-devel php7-mysql php7-json apache2-mod_php7 tar wget mariadb gcc gcc-c++ libtool autoconf make libpcre1 pcre-devel libxml2-tools libxml2-devel libexpat-devel wget libpng16-compat-devel unzip net-tools patch
  ```
  
* Ubuntu 16.04
  ```
  sudo apt-get update
  sudo apt-get install mysql-server wget apache2 php7.0 php7.0-mysql php7.0-mcrypt libapache2-mod-php7.0 libapache2-mod-perl2  php7.0-cli php7.0-common php7.0-curl php7.0-dev unzip curl patch
  ```
  
* Ubuntu (18.04, 19.04)
  ```
  sudo apt-get update
  sudo apt-get install mysql-server wget apache2 php7.2 php7.2-mysql libapache2-mod-php7.2 libapache2-mod-perl2  php7.2-cli php7.2-common php7.2-curl php7.2-dev unzip curl patch
  ```  

#### 1.2) Make Changes in the configuration files
  ```bash
  cd /<source_root>/
  ```
* RHEL 6.10

  * Create a patch file `patch_rhel6.diff` with the following contents: 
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

       Apply patch using command mentioned below:
       ```
       sudo patch /etc/httpd/conf/httpd.conf < patch_rhel6.diff
       ``` 
* RHEL (7.4, 7.5, 7.6)

  * Create a patch file `patch_rhel7.diff` with the following contents: 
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

       Apply patch using command mentioned below:
       ```
       sudo patch /etc/httpd/conf/httpd.conf < patch_rhel7.diff
       ``` 
	
* SLES (12 SP4, 15)

  * Create a patch file `patch_sles.diff` with the following contents:
    ```diff
	@@ -226,3 +226,9 @@
	 #       putting its name into APACHE_CONF_INCLUDE_FILES in 
	 #       /etc/sysconfig/apache2 -- this will make system updates 
	 #       easier :) 
	+AddType application/x-httpd-php .php
	+ServerName localhost
	+<Directory />
	+ DirectoryIndex index.php 
	+</Directory>
	+LoadModule php7_module /usr/lib64/apache2/mod_php7.so
    ```
       Apply patch using command mentioned below:
       ```
       sudo patch /etc/apache2/httpd.conf < patch_sles.diff
       ``` 
	 
* Ubuntu 16.04

  * Create a patch file `patch_ub16.diff` with the following contents:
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
       Apply patch using command mentioned below:
       ```
       sudo patch /etc/apache2/apache2.conf < patch_ub16.diff
       ``` 
	
* Ubuntu (18.04, 19.04)

  * Create a patch file `patch_ub18.diff ` with the following contents:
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
       Apply patch using command mentioned below:
       ```
       sudo patch /etc/apache2/apache2.conf < patch_ub18.diff
       ``` 
## Step 2: Building and Installing Joomla

#### 2.1) Download and install Joomla

  ```bash
  cd /var/www/html		# For RHEL and Ubuntu
  cd /srv/www/htdocs		# For SLES
  sudo mkdir Joomla
  cd Joomla  
  sudo wget https://github.com/joomla/joomla-cms/releases/download/3.9.6/Joomla_3.9.6-Stable-Full_Package.zip
  sudo unzip Joomla_3.9.6-Stable-Full_Package.zip 
  sudo chmod a+w .
  ```

#### 2.2) Rename configuration.php-dist as configuration.php 
```bash
sudo mv installation/configuration.php-dist installation/configuration.php
```

#### 2.3) Change owner of installation folder
```bash
sudo chown -R apache:apache ./installation         # For RHEL
sudo chown -R wwwrun:www ./installation            # For SLES
sudo chown -R www-data:www-data ./installation     # For Ubuntu
```

#### 2.4) Start Apache HTTP Server and MySQL Sever

* Initialize MySQL server 
  ```bash
  sudo /usr/bin/mysql_install_db --user=mysql                                    # For RHEL and SLES 
  sudo /usr/sbin/mysqld --initialize --user=mysql --datadir=/var/lib/mysql/data  # For Ubuntu
  ```

* Start MySQL server
  ```bash
  sudo /usr/bin/mysqld_safe --user=mysql &  # For RHEL and SLES
  sudo service mysql start                  # For Ubuntu
  ```

* Grant privileges
  ```bash
  sudo /usr/bin/mysql -h <DB_HOST> -uroot -p -e "create database Joomla"
  sudo /usr/bin/mysql -h <DB_HOST> -uroot -p -e "create user 'user'@'localhost' identified by 'password'"
  sudo /usr/bin/mysql -h <DB_HOST> -uroot -p -e "GRANT ALL PRIVILEGES ON *.* TO 'user'@'localhost' identified by 'password'"
  ```

* Start Apache http server
  ```bash
  sudo /usr/sbin/httpd -D BACKGROUND   # For RHEL and SLES 
  sudo /usr/sbin/apachectl -k start    # For Ubuntu
  ```

#### 2.5) Access the Joomla 3.9.6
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
sudo rm /<http_build_location>/Joomla_3.9.6-Stable-Full_Package.zip
sudo rm -rf /<http_build_location>/Joomla/installation/
```
 
## References:  
https://php.net/manual/en/install.unix.apache2.php    
https://docs.joomla.org/J3.x:Installing_Joomla#cite_note-PHPFileHandler-3
