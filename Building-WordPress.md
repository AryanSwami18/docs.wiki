# Building WordPress

Below versions of WordPress are available in respective distributions at the time of creation of these build instructions:

*   Ubuntu 16.04 has `4.4.2`
*   Ubuntu 18.04 has `4.9.5`
*   Ubuntu 19.04 has `5.1.1`

The instructions provided below specify the steps to build WordPress version 5.2.2 on Linux on IBM Z for following distributions:

*   RHEL (6.10, 7.5, 7.6)
*   SLES (12 SP4, 15, 15 SP1)
*   Ubuntu (16.04, 18.04, 19.04)

_**General Notes:**_ 	 
*   _When following the steps below please use a standard permission user unless otherwise specified._
*   _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._


## Step 1: Building and Installing WordPress
#### 1.1) Install dependencies

*   RHEL 6.10
    ```sh
    sudo yum install -y git httpd mysql-server
    ```

*   RHEL (7.5, 7.6)
    ```sh
    sudo yum install -y git httpd mariadb-server
    ```

*   SLES (12 SP4, 15, 15 SP1)
    ```sh
    sudo zypper install -y apache2 apache2-mod_php7 git mariadb php7 php7-devel php7-mysql
    ```

*   Ubuntu (16.04, 18.04, 19.04)
    ```sh
    sudo apt-get update
    sudo apt-get install -y apache2 git libapache2-mod-php mysql-server php php-mysql
    ```
  
*   Build PHP (For RHEL only)  
    *   Instructions for building PHP can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-PHP).

#### 1.2) Make changes to apache configuration file.

*   RHEL 6.10

    *   Edit `/etc/httpd/conf/httpd.conf`:

        ```diff
        @@ -289,7 +289,7 @@
         # documents. By default, all requests are taken from this directory, but
         # symbolic links and aliases may be used to point to other locations.
         #
        -DocumentRoot "/var/www/html"
        +DocumentRoot "/var/www/html/WordPress"

         #
         # Each directory to which Apache has access can be configured with respect
        @@ -314,7 +314,7 @@
         #
         # This should be changed to whatever you set DocumentRoot to.
         #
        -<Directory "/var/www/html">
        +<Directory "/var/www/html/WordPress">

         #
         # Possible values for the Options directive are "None", "All",
        @@ -1007,3 +1007,10 @@
         #    ErrorLog logs/dummy-host.example.com-error_log
         #    CustomLog logs/dummy-host.example.com-access_log common
         #</VirtualHost>
        +ServerName localhost
        +<Directory />
        +     DirectoryIndex index.php
        +</Directory>
        +<FilesMatch \.php$>
        +     SetHandler application/x-httpd-php
        +</FilesMatch>
        ```

*   RHEL (7.5, 7.6)

    *   Edit `/etc/httpd/conf/httpd.conf`:

        ```diff
        @@ -116,7 +116,7 @@
         # documents. By default, all requests are taken from this directory, but
         # symbolic links and aliases may be used to point to other locations.
         #
        -DocumentRoot "/var/www/html"
        +DocumentRoot "/var/www/html/WordPress"

         #
         # Relax access to content within /var/www.
        @@ -128,7 +128,7 @@
         </Directory>

         # Further relax access to the default document root:
        -<Directory "/var/www/html">
        +<Directory "/var/www/html/WordPress">
             #
             # Possible values for the Options directive are "None", "All",
             # or any combination of:
        @@ -351,3 +351,10 @@
         #
         # Load config files in the "/etc/httpd/conf.d" directory, if any.
         IncludeOptional conf.d/*.conf
        +ServerName localhost
        +<Directory />
        +    DirectoryIndex index.php
        +</Directory>
        +<FilesMatch \.php$>
        +    SetHandler application/x-httpd-php
        +</FilesMatch>
        ```

*   SLES (12 SP4, 15, 15 SP1)
  
    *   Edit `/etc/apache2/httpd.conf`:

        ```diff
        @@ -226,3 +226,8 @@
         #       putting its name into APACHE_CONF_INCLUDE_FILES in
         #       /etc/sysconfig/apache2 -- this will make system updates
         #       easier :)
        +AddType application/x-httpd-php .php
        +ServerName localhost
        +<Directory />
        +       DirectoryIndex index.php
        +</Directory>
        +LoadModule php7_module /usr/lib64/apache2/mod_php7.so
        ```

    *   Edit `/etc/apache2/default-server.conf`:

        ```diff
        @@ -3,12 +3,12 @@
         # deleted here, or overriden elswhere.
         #

        -DocumentRoot "/srv/www/htdocs"
        +DocumentRoot "/srv/www/htdocs/WordPress"

         #
         # Configure the DocumentRoot
         #
        -<Directory "/srv/www/htdocs">
        +<Directory "/srv/www/htdocs/WordPress">
                # Possible values for the Options directive are "None", "All",
                # or any combination of:
                #   Indexes Includes FollowSymLinks SymLinksifOwnerMatch ExecCGI MultiViews
        ```

*   Ubuntu (16.04, 18.04, 19.04)

    *   Edit `/etc/apache2/apache2.conf`:

        ```diff
        @@ -219,3 +219,8 @@
         IncludeOptional sites-enabled/*.conf

         # vim: syntax=apache ts=4 sw=4 sts=4 sr noet
        +AddType application/x-httpd-php .php
        +ServerName localhost
        +<Directory />
        +        DirectoryIndex index.php
        +</Directory>
        ```

    *   Edit `/etc/apache2/sites-available/000-default.conf`:

        ```diff
        @@ -9,7 +9,7 @@
                #ServerName www.example.com

                ServerAdmin webmaster@localhost
        -       DocumentRoot /var/www/html
        +       DocumentRoot /var/www/html/WordPress

                # Available loglevels: trace8, ..., trace1, debug, info, notice, warn,
                # error, crit, alert, emerg.
        ```

#### 1.3) Download and install WordPress

*   Download WordPress source code
    ```sh
    cd /var/www/html    # RHEL and Ubuntu
    cd /srv/www/htdocs  # SLES
    sudo git clone git://github.com/WordPress/WordPress.git
    cd WordPress
    sudo git checkout 5.2.2
    ```

*   Rename `wp-config-sample.php` as `wp-config.php` 
    ```sh
    sudo mv wp-config-sample.php wp-config.php
    ```

*   Set up WordPress configuration file in the `wp-config.php`:
    ```diff
    @@ -20,13 +20,13 @@

     // ** MySQL settings - You can get this info from your web host ** //
     /** The name of the database for WordPress */
    -define( 'DB_NAME', 'database_name_here' );
    +define( 'DB_NAME', 'wordpress' );

     /** MySQL database username */
    -define( 'DB_USER', 'username_here' );
    +define( 'DB_USER', 'wordpress' );

     /** MySQL database password */
    -define( 'DB_PASSWORD', 'password_here' );
    +define( 'DB_PASSWORD', 'password' );

     /** MySQL hostname */
     define( 'DB_HOST', 'localhost' );
    ```

#### 1.4) Prerequisites to start WordPress

*   Start MySQL service
    
    Use appropriate command to start either MySQL or MariaDB:
    ```
    sudo service mariadb start
    sudo service mysql start
    ```
    _**Note:**_ For more information regarding MySQL setup, visit [here](http://dev.mysql.com/doc/refman/5.7/en/postinstallation.html).
 
*   Create database, user and password for WordPress:

    ```sh
    CREATE DATABASE wordpress;
    CREATE USER 'wordpress'@'localhost' IDENTIFIED BY 'password';
    GRANT ALL ON wordpress.* TO 'wordpress'@'localhost';
    FLUSH PRIVILEGES;
    ```

*   Restart apache2 server:

    *   RHEL
        ```shell
        sudo service httpd restart
        ```

    *   SLES and Ubuntu
        ```shell
        sudo service apache2 restart
        ```
 
    _**Note:**_ After starting MySQL and Apache, direct your web browser to the WordPress Admin Console at `https://<HOST_IP>:<PORT>`.


## References
[https://wordpress.org/](https://wordpress.org/)  
[https://github.com/WordPress/WordPress](https://github.com/WordPress/WordPress)
