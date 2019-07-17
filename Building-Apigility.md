# **Building Apigility**

The instructions provided below specify the steps to build Apigility v1.5.2 on Linux on IBM Z  for

* RHEL (6.10, 7.4, 7.5, 7.6, 8.0)
* SLES (12 SP4, 15) 
* Ubuntu (16.04, 18.04, 19.04) 

_**General notes:**_ 

* When following the steps below please use a standard permission user unless otherwise specified.  
* A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it

## Step 1: Build using script

If you want to build apigility using manual steps, go to STEP 2.

Use the following commands to build apigility using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Apigility). Please make sure you have wget installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Apigility/1.5.2/build_apigility.sh

# Build Apigility
bash build_apigility.sh
```
If the build completes successfully, go to STEP 3. In case of error, check logs for more details or go to STEP 2 to follow manual build steps.

## Step 2: Building Apigility  

#### 2.1) Install dependencies

* For RHEL 6.10/7.x and SLES :

    Install Apache Http Server from [here.](https://github.com/linux-on-ibm-z/docs/wiki/Building-Apache-HTTP-Server)
    
* Other dependencies
	
	* RHEL (6.10, 7.4, 7.5, 7.6)
	  ```
	  sudo yum install -y curl openssl openssl-devel git wget gcc tar libtool autoconf make pcre pcre-devel libxml2 libxml2-devel libexpat-devel
	  ```
	  
	* RHEL (8.0)
	  ```
	  sudo yum install -y curl openssl openssl-devel git wget gcc tar libtool autoconf make pcre pcre-devel libxml2 libxml2-devel php.s390x php-devel.s390x php-json.s390x expat.s390x php-mbstring.s390x  php-xml.s390x hostname httpd-devel.s390x httpd.s390x
	  ```

	* SLES 12 SP4
	  ```
	  sudo zypper install -y curl openssl openssl-devel git wget gcc tar libtool autoconf make pcre pcre-devel libxml2 libxml2-devel libexpat-devel
	  ```  
	  
	* SLES 15
      ```sh
      sudo zypper install -y curl openssl libopenssl-devel git wget gcc tar libtool autoconf make libpcre1 pcre-devel libxml2-tools libxml2-devel libexpat-devel  
      ```   
    
	* Ubuntu
	  ```
	  sudo apt-get update
	  sudo apt-get install git apache2 curl openssl make wget tar gcc libssl-dev libxml2 libxml2-dev libxml-parser-perl pkg-config
	  ```
#### 2.2) Install PHP (For RHEL 6.10/7.x and SLES)

  * For SLES 15 :
  
    * Uninstall the built-in PHP 7
      ```
      sudo zypper rm php
      ```

    * Intall OpenSSL 1.0.2
      ```
      cd /source_root/
      git clone git://github.com/openssl/openssl.git
      cd openssl
      git checkout OpenSSL_1_0_2l
      ./config --prefix=/usr --openssldir=/usr/local/openssl shared
      make
      sudo make install
      ```
      _**Note:** The built-in OpenSSL in SLES 15 is 1.1.0, which is not supported by PHP 5.6.8. A lower version (1.0.2) of OpenSSL needs to be installed manually._

  * Download PHP
    ```
    cd /<source_root>/
    wget https://www.php.net/distributions/php-5.6.8.tar.gz 
    tar xvzf php-5.6.8.tar.gz && cd php-5.6.8
    ```

  * Configure PHP with Openssl
	  ```
    ./configure --prefix=/usr/local/php --with-apxs2=/usr/local/apache2/bin/apxs --with-config-file-path=/usr/local/php --with-mysql --with-openssl --enable-mbstring --enable-xml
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

#### 2.3) Get the source for Apigility
  ```
  cd /<source_root>/
  git clone https://github.com/zfcampus/zf-apigility-skeleton.git 
  cd zf-apigility-skeleton 
  git checkout 1.5.2
  ```

#### 2.4) Install composer
  ```
  curl -s https://getcomposer.org/installer | php --
  ./composer.phar -n update
  ./composer.phar -n install
  ```

#### 2.5) Put the `skeleton/app` in development mode
  ```
  ./vendor/bin/zf-development-mode enable
  ```

## Step 3: Start the Apigility application
  
*  Start the Http Server
  ```
  sudo /<build-location-of-http>/bin/apachectl -k start  # For RHEL 6.10/7.x and SLES
  sudo httpd -k start				 	# For RHEL 8.0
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
