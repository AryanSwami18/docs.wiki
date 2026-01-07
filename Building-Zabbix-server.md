# Building Zabbix server

Below versions of [Zabbix](https://www.zabbix.com/) server are available in respective distributions at the time of creation of these build instructions:

*   RHEL (8.10, 9.4, 9.6, 9.7, 10.0) have `7.0.22`
*   SLES 15 SP7 has `6.0.33`
*   Ubuntu 22.04 has `5.0.17`

The instructions provided below specify the steps to build Zabbix server version 7.0.22 on Linux on IBM Z for following distributions:
*    SLES 15 SP7
*    Ubuntu (22.04, 24.04)

### **_General Notes:_**

* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## 1. Build using script

If you want to build Zabbix server using manual steps, go to STEP 2.

Use the following commands to build Zabbix server using the [build script](https://github.com/linux-on-ibm-z/scripts/tree/master/Zabbix). Please make sure you have `wget` installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Zabbix/7.0.22/build_zabbixserver.sh

# Build Zabbix server
bash build_zabbixserver.sh
```
If the build completes successfully, go to STEP 7. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

## 2. Install dependencies

  ```bash
  export SOURCE_ROOT=/<source_root>/
  cd $SOURCE_ROOT
  ```

### 2.1. Install Basic Dependencies

* SLES 15 SP7

    ```bash
    sudo zypper install -y wget tar curl vim gcc make net-snmp net-snmp-devel net-tools git apache2 apache2-devel mariadb \
        libmariadbd-devel apache2-mod_php8 php8 php8-mysql php8-xmlreader php8-xmlwriter php8-gd php8-bcmath php8-mbstring \
        php8-ctype php8-sockets php8-gettext libcurl-devel libxml2-2 libxml2-devel openldap2-devel php8-ldap unixODBC-devel \ 
        libevent-devel pcre-devel pcre2-devel awk gzip automake cmake libyaml-devel perl-YAML-LibYAML perl-Path-Tiny perl-IPC-Run3 \
        glibc-locale
    export LC_CTYPE="en_US.UTF-8"
    ```

* Ubuntu 22.04

    ```bash
    sudo apt-get update
    sudo apt-get -y install wget curl vim gcc make pkg-config snmp snmptrapd ceph locales libmariadbd-dev libxml2-dev \
        libsnmp-dev libcurl4 libcurl4-openssl-dev git apache2 php php-mysql libapache2-mod-php mysql-server php8.1-xml php8.1-gd \
        php-bcmath php-mbstring php8.1-ldap libevent-dev libpcre3-dev libpcre2-dev automake pkg-config libcmocka-dev unixodbc-dev \
        libyaml-dev libyaml-libyaml-perl libpath-tiny-perl libipc-run3-perl build-essential
    ```

* Ubuntu 24.04

    ```bash
    sudo apt-get update
    sudo apt-get -y install wget curl vim gcc make pkg-config snmp snmptrapd ceph locales libmariadbd-dev libxml2-dev libsnmp-dev \
        libcurl4 libcurl4-openssl-dev git apache2 php php-mysql libapache2-mod-php mysql-server php8.3-xml php8.3-gd php-bcmath \
        php-mbstring php8.3-ldap libevent-dev libpcre3-dev libpcre2-dev automake pkg-config libcmocka-dev unixodbc-dev \
        libyaml-dev libyaml-libyaml-perl libpath-tiny-perl libipc-run3-perl build-essential
    ```

### 2.2. Set locale (Ubuntu Only)

```bash
sudo locale-gen en_US en_US.UTF-8
sudo dpkg-reconfigure -f noninteractive locales  
export LANG='en_US.UTF-8'
export LANGUAGE='en_US.UTF-8'
```

### 2.3.  Build and install cmocka (SLES 15.x)

```bash
cd "$SOURCE_ROOT"
git clone -b cmocka-1.1.7 https://gitlab.com/cmocka/cmocka.git
cd cmocka
mkdir -p build
cd build
cmake -DCMAKE_INSTALL_PREFIX=/usr ..
sudo make install
``` 

## 3. Enable PHP support by modifying Apache configuration file

* SLES

    * `/etc/apache2/httpd.conf`

        ```bash
       cd /etc/apache2/
       sudo chmod 766 httpd.conf

       cat <<EOF >> httpd.conf
        ServerName localhost
        AddType application/x-httpd-php .php
        <Directory />
            DirectoryIndex index.php
        </Directory>
        LoadModule php_module /usr/lib64/apache2/mod_php8.so
       EOF
       
       sudo chmod 644 httpd.conf
        ```

 * Ubuntu

    * `/etc/apache2/apache2.conf`

        ```bash
       cd /etc/apache2/
       sudo chmod 766 apache2.conf

       cat <<EOF >> apache2.conf
        ServerName localhost
        AddType application/x-httpd-php .php
        <Directory />
            DirectoryIndex index.php
        </Directory>
       EOF

       sudo chmod 644 apache2.conf
        ```

## 4. Download and install Zabbix server

 * Create a `zabbix` user required to start Zabbix server daemon

    * SLES
      ```bash
      sudo groupadd --system zabbix
      sudo useradd --system -g zabbix -d /usr/lib/zabbix -s /sbin/nologin -c "Zabbix Monitoring System" zabbix
      ```

    * Ubuntu
      ```bash
      sudo addgroup --system --quiet zabbix
      sudo adduser --quiet --system --disabled-login --ingroup zabbix --home /var/lib/zabbix --no-create-home zabbix
      ```

 * Download Zabbix server

    ```bash
    cd $SOURCE_ROOT
    git clone -b 7.0.22 --depth 1 https://github.com/zabbix/zabbix.git
    cd zabbix
    export CFLAGS="-std=gnu99"
    ./bootstrap.sh tests
    ```

 * Build and install Zabbix server

    ```bash
    cd $SOURCE_ROOT/zabbix
    ./configure --enable-server --enable-agent --enable-proxy --with-mysql --with-unixodbc --enable-ipv6 --with-net-snmp --with-libcurl --with-libxml2 --with-libpcre2
    make -j$(nproc)
    make dbschema -j$(nproc)
    sudo make install
    ```

 * Run Tests (optional)
    ```bash
    cd $SOURCE_ROOT/zabbix
    make tests
    ```
_**Note:** Following Test Case `zbx_mock_test_entry` for `macro_functions` might fail since these tests are written for Europe/Riga time zone. Run the following command to make the test case pass - `TZ=Europe/Riga tests/tests_run.pl --suite macro_functions`._


*  Install Zabbix web interface

    * SLES

        ```bash
        cd $SOURCE_ROOT/zabbix/ui/
        sudo mkdir -p /srv/www/htdocs/zabbix
        sudo cp -rf * /srv/www/htdocs/zabbix
        sudo chown -R wwwrun:www /srv/www/htdocs/zabbix/conf
        ```

   * Ubuntu

        ```bash
        cd $SOURCE_ROOT/zabbix/ui/
        sudo mkdir -p /var/www/html/zabbix
        sudo cp -rf * /var/www/html/zabbix/
        sudo chown -R www-data:www-data /var/www/html/zabbix/conf
        ```

## 5. Prerequisites to start Zabbix server

* Start `httpd` and `mysql or mariadb` servers

    * SLES
      ```bash
      sudo service apache2 restart
      sudo service mariadb restart      # (SLES 15.x)
      ```

    * Ubuntu

      ```bash
      sudo service apache2 start
      sudo service mysql stop
      sudo usermod -d /var/lib/mysql/ mysql
      sudo service mysql start
      ```

* Create database and grant privileges to `zabbix` user

    ```bash
    sudo mysql -e "create user 'zabbix'@'localhost'"
    sudo mysql -e "create database zabbix character set utf8 collate utf8_bin"
    sudo mysql -e "grant all privileges on zabbix.* to 'zabbix'@'localhost'"
    ```

 * Populate database with initial load

    ```bash
    cd $SOURCE_ROOT/zabbix/database/mysql
    sudo mysql -e "SET GLOBAL log_bin_trust_function_creators = 1"  # (Ubuntu)
    sudo mysql -uzabbix zabbix < schema.sql
    sudo mysql -uzabbix zabbix < images.sql
    sudo mysql -uzabbix zabbix < data.sql
    ```

## 6. Change php.ini file

 *  SLES (15 SP7)

    * `/etc/php8/apache2/php.ini`

        ```bash
        sudo sed -i 's/max_execution_time = 30/max_execution_time = 300/g' /etc/php8/apache2/php.ini
        sudo sed -i 's/max_input_time = 60/max_input_time = 300/g' /etc/php8/apache2/php.ini
        sudo sed -i 's/post_max_size = 8M/post_max_size = 16M/g' /etc/php8/apache2/php.ini
        ```
        
* Ubuntu 22.04

    * `/etc/php/8.1/apache2/php.ini`

        ```bash
        sudo sed -i 's/max_execution_time = 30/max_execution_time = 300/g' /etc/php/8.1/apache2/php.ini
        sudo sed -i 's/max_input_time = 60/max_input_time = 300/g' /etc/php/8.1/apache2/php.ini
        sudo sed -i 's/post_max_size = 8M/post_max_size = 16M/g' /etc/php/8.1/apache2/php.ini
        sudo sed -i 's/;date.timezone =/date.timezone = Asia\/Kolkata/g' /etc/php/8.1/apache2/php.ini
        ```

* Ubuntu (24.04)

    * `/etc/php/8.3/apache2/php.ini`

        ```bash
        sudo sed -i 's/max_execution_time = 30/max_execution_time = 300/g' /etc/php/8.3/apache2/php.ini
        sudo sed -i 's/max_input_time = 60/max_input_time = 300/g' /etc/php/8.3/apache2/php.ini
        sudo sed -i 's/post_max_size = 8M/post_max_size = 16M/g' /etc/php/8.3/apache2/php.ini
        sudo sed -i 's/;date.timezone =/date.timezone = Asia\/Kolkata/g' /etc/php/8.3/apache2/php.ini
        ```
        
## 7. Start Zabbix server                
* Please edit `/usr/local/etc/zabbix_server.conf` and add the appropriate location depending on where the mysql or mariadb installation creates the socket.
    ``` bash
    DBSocket=/<mysql_sock_location>/  # (e.g. DBSocket=/tmp/mysql.sock)
    ```

* Restart http service and start Zabbix server

    * SLES
        ```bash
        sudo service apache2 restart
        PATH=$PATH:/usr/local/sbin/ zabbix_server
        ```

    * Ubuntu

        ```bash
        sudo service apache2 restart
        zabbix_server
        ```

## 8. Configure through online console

* After starting Zabbix server, direct your Web browser to the Zabbix Console by using the following URL:

     ```
     http://<HOST_IP>/zabbix
     ```
   
* Follow the prompts to finish configuration. Please take note of the following caveats.
    
    *  Change `Database host` from `localhost` to `127.0.0.1` if you get the error "Error connecting to database: No such file or directory".
    
    *  If you get an error 'DBType not set' after setup, click retry to reload config file. To avoid the error, wait 5 seconds before clicking 'finish' at the end.
    
    *  Login to Zabbix using below default credentials.
    
          ```
           User     : Admin
           Password : zabbix
          ```

## References:
- https://www.zabbix.com/documentation/7.0/manual/installation
