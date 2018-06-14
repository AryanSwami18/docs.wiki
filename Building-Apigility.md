# **Building Apigility**

The instructions provided below specify the steps to build Apigility v1.5.0 on Linux on IBM Z  for

* RHEL (6.9, 7.3, 7.4, 7.5)
* SLES (11 SP4, 12 SP2, 12 SP3) 
* Ubuntu (16.04, 18.04) 

_**General notes:**_ 

* When following the steps below please use a standard permission user unless otherwise specified.  
* A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it

## Step 1: Building Apigility  

#### 1.1) Install dependencies

* For RHEL and SLES :

    Install Apache Http Server from [here.](https://github.com/linux-on-ibm-z/docs/wiki/Building-Apache-HTTP-Server)
    
* Other dependencies

	* RHEL 6.9
	  ```
	  sudo yum install -y curl openssl openssl-devel git wget gcc tar libtool autoconf make pcre pcre-devel libxml2 libxml2-devel libexpat-devel
	  ```
	
	* RHEL (7.3, 7.4, 7.5)
	  ```
	  sudo yum install -y curl openssl openssl-devel git wget gcc tar libtool autoconf make pcre pcre-devel libxml2 libxml2-devel libexpat-devel  
	  ```
	
	* SLES 11 SP4
	  ```
	  sudo zypper install -y git gcc libtool autoconf make pcre pcre-devel libxml2 libxml2-devel libexpat-devel wget tar awk curl-openssl1 libldapcpp-devel libopenssl-devel
	  ```

	* SLES (12 SP2, 12 SP3)
	  ```
	  sudo zypper install -y curl openssl openssl-devel git wget gcc tar libtool autoconf make pcre pcre-devel libxml2 libxml2-devel libexpat-devel
	  ```
    
	* Ubuntu
	  ```
	  sudo apt-get update
	  sudo apt-get install git apache2 curl openssl make wget tar gcc libssl-dev libxml2 libxml2-dev libxml-parser-perl pkg-config
	  ```
#### 1.2) Install PHP

* For RHEL and SLES :
  * Download PHP
    ```
    cd /<source_root>/
    wget http://www.php.net/distributions/php-5.6.8.tar.gz 
    tar xvzf php-5.6.8.tar.gz && cd php-5.6.8
    ```

  * Configure PHP with Openssl
	
    * RHEL and SLES (12 SP2, 12 SP3)
	  ```
      ./configure --prefix=/usr/local/php --with-apxs2=/usr/local/apache2/bin/apxs --with-config-file-path=/usr/local/php --with-mysql --with-openssl --enable-mbstring --enable-xml
      ```
	
    * SLES 11 SP4
      ```
      ./configure --prefix=/usr/local/php --with-apxs2=/usr/local/apache2/bin/apxs --with-config-file-path=/usr/local/php --with-mysql --with-openssl --enable-opcache --with-ldap --with-libdir=lib64 --enable-mbstring --enable-xml
      ```

  * Install PHP
    ```
    make
    sudo make install
    ```

  * Set environment path for the PHP
    ```
    export PATH=/usr/local/php/bin:$PATH
    ```
* For Ubuntu :
    ```
    sudo apt-get install php php-mbstring php-xml
    ```

#### 1.3) Get the source for Apigility
  ```
  cd /<source_root>/
  git config --global url."git://github.com/".insteadOf "https://github.com/"   (SLES11 SP4 only)
  git clone https://github.com/zfcampus/zf-apigility-skeleton.git 
  cd zf-apigility-skeleton 
  git checkout 1.5.0
  ```

#### 1.4) Install composer
  ```
  curl -s https://getcomposer.org/installer | php --
  ./composer.phar -n update
  ./composer.phar -n install
  ```

#### 1.5) Put the `skeleton/app` in development mode
  ```
  ./vendor/bin/zf-development-mode enable
  ```

## Step 2: Start the Apigility application
  
*  Start the Http Server
  ```
  sudo /<build-location-of-http>/bin/apachectl -k start  # For RHEL and SLES
  sudo apache2ctl start				 	# For Ubuntu
  ```
  
*  Start Apigility Server  
  ```
  export IP=$(hostname -i)
  cd /<source_root>/zf-apigility-skeleton
  php -S $IP:8080 -t public -f public/index.php
  ```
  
## References:

https://github.com/zfcampus/zf-apigility-skeleton
