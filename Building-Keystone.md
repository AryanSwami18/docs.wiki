# Building Keystone

Below versions of Keystone are available in respective distributions at the time of creation of these build instructions:  

  * Ubuntu 16.04 has `9.3.0`
  * Ubuntu 18.04 has `13.0.1`
  
The instructions provided below specify the steps to build Keystone stable/Rocky version 14.0.1 on Linux on IBM Z for following distributions:
*	RHEL (7.4, 7.5, 7.6)
*	SLES (12 SP4, 15)
*	Ubuntu (16.04, 18.04)

_**General notes:**_ 

* When following the steps below please use a standard permission user unless otherwise specified 
* A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it

### Step 1: Install the dependencies

* RHEL (7.4, 7.5, 7.6)

	```
	sudo yum install gcc git python-setuptools python-lxml curl python-ldap sqlite-devel openldap-devel python-devel libxslt-devel openssl-devel MySQL-python net-tools libffi-devel which openssl httpd httpd-devel memcached python-memcached mariadb mariadb-server postgresql-devel mariadb-devel bzip2-devel
    ```
	
    * Install Python3 
  -- Instructions for installing Python3 can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Python-3.x).
   After installing Python in /usr/local, set the newly installed Python as default.
   
    ```
	sudo /usr/sbin/update-alternatives --install /usr/bin/python python /usr/local/bin/python3 10
	sudo /usr/sbin/update-alternatives --display python
	python -V
    ```
	
    * Install required packages from Pip
    ```
    sudo ln -fs /usr/local/bin/pip3.7 /usr/bin/pip
	sudo pip install --upgrade pip setuptools
	sudo pip install tox cryptography mod_wsgi python-memcached python-openstackclient requests pika==0.10.0 mysqlclient
	```
        
	* Build mod_wsgi for Python3 
    ```
       cd /home/test
       git clone https://github.com/GrahamDumpleton/mod_wsgi.git
       cd mod_wsgi/ && git checkout 4.6.5
       ./configure && make && sudo make install
    ```

* SLES 12 SP4  

	```
	sudo zypper install gcc git-core python-setuptools python-lxml curl python-ldap openldap2-devel libffi-devel openssl-devel python-devel libxslt-devel python-mysql net-tools which openssl apache2 apache2-devel python-xml mariadb postgresql-devel make python3 python3-devel cyrus-sasl-devel libpcre1
	sudo ln -fs /usr/lib/libpq.so.5 /usr/lib/libpq.so
	sudo ln -fs /usr/lib64/libpq.so.5 /usr/lib64/libpq.so
	sudo easy_install pip   
	sudo pip install --upgrade setuptools
	sudo pip install tox cryptography mod_wsgi python-memcached functools32 python-openstackclient requests pika==0.10.0
	```

* SLES 15

	```
	sudo zypper install -y gcc git-core curl openldap2-devel libffi-devel python-devel libxslt-devel which apache2 apache2-devel python-xml mariadb postgresql-devel make python3 python3-devel cyrus-sasl-devel python-setuptools python-lxml openssl-devel libmariadb-devel
	sudo ln -fs /usr/lib/libpq.so.5 /usr/lib/libpq.so
	sudo ln -fs /usr/lib64/libpq.so.5 /usr/lib64/libpq.so
	sudo easy_install pip
	sudo pip install --upgrade setuptools
	sudo pip install python-ldap mysqlclient tox cryptography mod_wsgi python-memcached functools32 python-openstackclient requests pika==0.10.0
	```

* Ubuntu 16.04

	```
	sudo apt-get update 
	sudo apt-get install libpq-dev build-essential libncurses-dev git wget cmake gcc make tar libpcre3-dev bison scons libboost-dev libboost-program-options-dev openssl dh-autoreconf libssl-dev python-setuptools python-lxml curl python-ldap python-dev libxslt-dev net-tools libffi-dev apache2-dev python-mysqldb apache2 libapache2-mod-wsgi mysql-server python-pkgconfig python3-dev libsasl2-dev
    sudo easy_install pip  
	sudo pip install --upgrade setuptools
    sudo pip install tox cryptography mod_wsgi python-memcached functools32 python-openstackclient requests pika==0.10.0
	```

* Ubuntu 18.04

	```
	sudo apt-get update
	sudo apt-get install libpq-dev build-essential libncurses-dev git wget cmake gcc make tar libpcre3-dev bison scons libboost-dev libboost-program-options-dev openssl dh-autoreconf libssl-dev python-setuptools python-lxml curl python-ldap python-dev libxslt-dev net-tools libffi-dev apache2-dev python-mysqldb apache2 libapache2-mod-wsgi mysql-server python-pkgconfig python-pip python3-dev libsasl2-dev
	sudo pip install --upgrade setuptools
    sudo pip install tox cryptography mod_wsgi python-memcached functools32 python-openstackclient requests pika==0.10.0
	```

### Step 2: Configure and start MariaDB server

* Initialize MariaDB server

  * RHEL (7.4, 7.5, 7.6) and SLES (12 SP4, 15)
      ```
      sudo /usr/bin/mysql_install_db --user=mysql
      ```

  * Ubuntu (16.04, 18.04)
      ```
      sudo /usr/sbin/mysqld --initialize --user=mysql --datadir=/var/lib/mysql/data
      ```

* Configure Log folder SLES (12 SP4, 15) and Ubuntu (16.04, 18.04)
  ```
  sudo mkdir -p  /var/log/mysql 
  sudo mkdir /var/run/mysqld      #(For Ubuntu only)
  sudo chown -R mysql:mysql /var/run/mysqld  #(For Ubuntu only)
  ```
* Start MariaDB service  
  ```
  sudo /usr/bin/mysqld_safe --user=mysql & 
  ```
	
## Step 3: Create user and grant privileges on Keystone database

_**Note**_:   
*   ```<KEYSTONE_HOST_IP>```- IP of your machine where you are installing Keystone Service
*   ```<DB_HOST> ``` - IP or HostName of machine,where the MariaDB service is running eg 127.0.0.1
*   ```<KEYSTONE_DBPASS>``` -  database password for Keystone
*   ```<PASSWORD>``` - database password for root user

Follow below instruction to create Keystone database and grant required privileges:

* Connect to MySQL using your credentials  

	```
	mysql -u root -h <DB_HOST> -p 
	```
*  Create database, grant privileges to "keystone" user and exit  

	```
	CREATE DATABASE keystone;
	GRANT ALL PRIVILEGES ON keystone.* TO 'keystone'@'%' IDENTIFIED BY '<KEYSTONE_DBPASS>';
	GRANT ALL PRIVILEGES ON keystone.* TO 'keystone'@'localhost' IDENTIFIED BY '<KEYSTONE_DBPASS>';
	exit
	```  
	
## Step 4: Download source code and install Keystone
	
    cd /<source_root>/
    git clone https://github.com/openstack/keystone.git
    cd keystone/
    git checkout 14.0.1
    sudo pip install --ignore-installed -r requirements.txt
    sudo pip install --ignore-installed -r test-requirements.txt 
    sudo python setup.py install
    sudo tox -egenconfig
	
_**Note:** You may also use `sudo env PATH=$PATH <command>` if any command fails with `command not found` error._

## Step 5: Configure Keystone  

    sudo cp -r etc/ /etc/keystone
    cd /etc/keystone/
    sudo mv keystone.conf.sample keystone.conf
    sudo mv logging.conf.sample logging.conf
    export OS_KEYSTONE_CONFIG_DIR=/etc/keystone

* Edit `keystone.conf` file as shown below

    ```diff
	@@ -739,7 +739,7 @@
	 # Deprecated group/name - [DATABASE]/sql_connection
	 # Deprecated group/name - [sql]/connection
	 #connection = <None>
	-
	+connection = mysql://keystone:<KEYSTONE_DBPASS>@<DB_HOST>/keystone
	 # The SQLAlchemy connection string to use to connect to the slave database.
	 # (string value)
	 #slave_connection = <None>
	@@ -2825,7 +2825,7 @@
	 # `fernet` tokens do not need to be persisted at all, but require that you run
	 # `keystone-manage fernet_setup` (also see the `keystone-manage fernet_rotate`
	 # command). (string value)
	-#provider = fernet
	+provider = fernet

	 # Toggle for caching token creation and validation data. This has no effect
	 # unless global caching is enabled. (boolean value)
    ```         

* Populate Keystone database  

	```
	keystone-manage db_sync 
	``` 
	
## Step 6: Initialize fernet key repository
_**Note:** Add a user `keystone` with home directory and group `keystone` before performing steps ahead._
  
	sudo mkdir /etc/keystone/fernet-keys
	sudo chown -R keystone:keystone fernet-keys
	sudo keystone-manage fernet_setup --keystone-user keystone --keystone-group keystone
	sudo keystone-manage credential_setup --keystone-user keystone --keystone-group keystone
	
## Step 7: Bootstrap the Identity service
	
	keystone-manage bootstrap --bootstrap-password ADMIN_PASS \
	--bootstrap-admin-url http://<KEYSTONE_HOST_IP>:35357/v3/ \
	--bootstrap-internal-url http://<KEYSTONE_HOST_IP>:5000/v3/ \
	--bootstrap-public-url http://<KEYSTONE_HOST_IP>:5000/v3/ \
	--bootstrap-region-id RegionOne

	
## Step 8: Start Keystone service

Follow below instructions to enable wsgi to serve Keystone requests

* #### Edit httpd.conf

  * RHEL (7.4, 7.5, 7.6)

	* Add below content at end of **/etc/httpd/conf/httpd.conf** file:
	
        ```
        ServerName <KEYSTONE_HOST_IP>
        Include /etc/httpd/sites-enabled/	
        ```                

  * SLES (12 SP4, 15)

	* Add below content at end of **/etc/apache2/httpd.conf** file:
	
        ```
        ServerName <KEYSTONE_HOST_IP>
        Include /etc/apache2/sites-enabled/
        LoadModule wsgi_module /usr/lib64/python2.7/site-packages/mod_wsgi/server/mod_wsgi-py27.so	
        ```        
	
    _**Note**_: Comment out the below line in **/etc/apache2/httpd.conf** file if it exist:

		Include /etc/apache2/sysconfig.d/include.conf

  * Ubuntu (16.04, 18.04)

    * Add below content at end of **/etc/apache2/apache2.conf** file:
    
        ```
        ServerName <KEYSTONE_HOST_IP>
        ```        

* #### Add wsgi-keystone.conf

  * RHEL (7.4, 7.5, 7.6)

	```
	cd /etc/httpd/
	sudo mkdir sites-available
	sudo mkdir sites-enabled
	```

	Create file "wsgi-keystone.conf" under /etc/httpd/sites-available/ and add below contents to it:
	```
	Listen 5000
	Listen 35357

	<VirtualHost *:5000>
	  WSGIDaemonProcess keystone-public processes=5 threads=1 user=keystone group=keystone display-name=%{GROUP}
	  WSGIProcessGroup keystone-public
	  WSGIScriptAlias / /usr/local/bin/keystone-wsgi-public
	  WSGIApplicationGroup %{GLOBAL}
	  WSGIPassAuthorization On
	  LimitRequestBody 114688
	  <IfVersion >= 2.4>
		ErrorLogFormat "%{cu}t %M"
	  </IfVersion>
	  ErrorLog /var/log/httpd/keystone.log
	  CustomLog /var/log/httpd/keystone_access.log combined

	  <Directory /usr/local/bin>
		  <IfVersion >= 2.4>
			  Require all granted
		  </IfVersion>
		  <IfVersion < 2.4>
			  Order allow,deny
			  Allow from all
		  </IfVersion>
	  </Directory>
	</VirtualHost>

	<VirtualHost *:35357>
	  WSGIDaemonProcess keystone-admin processes=5 threads=1 user=keystone group=keystone display-name=%{GROUP}
	  WSGIProcessGroup keystone-admin
	  WSGIScriptAlias / /usr/local/bin/keystone-wsgi-admin
	  WSGIApplicationGroup %{GLOBAL}
	  WSGIPassAuthorization On
	  LimitRequestBody 114688
	  <IfVersion >= 2.4>
		ErrorLogFormat "%{cu}t %M"
	  </IfVersion>
	  ErrorLog /var/log/httpd/keystone.log
	  CustomLog /var/log/httpd/keystone_access.log combined

	  <Directory /usr/local/bin>
		  <IfVersion >= 2.4>
			  Require all granted
		  </IfVersion>
		  <IfVersion < 2.4>
			  Order allow,deny
			  Allow from all
		  </IfVersion>
	  </Directory>
	</VirtualHost>

	Alias /identity /usr/local/bin/keystone-wsgi-public
	<Location /identity>
	  SetHandler wsgi-script
	  Options +ExecCGI

	  WSGIProcessGroup keystone-public
	  WSGIApplicationGroup %{GLOBAL}
	  WSGIPassAuthorization On
	</Location>

	Alias /identity_admin /usr/local/bin/keystone-wsgi-admin
	<Location /identity_admin>
	  SetHandler wsgi-script
	  Options +ExecCGI

	  WSGIProcessGroup keystone-admin
	  WSGIApplicationGroup %{GLOBAL}
	  WSGIPassAuthorization On
	</Location>		
	```
  * SLES (12 SP4, 15)

	```
	cd /etc/apache2/
	sudo mkdir sites-available
	sudo mkdir sites-enabled
	```
	
	Create file "wsgi-keystone.conf" under /etc/apache2/sites-available/ and add below contents to it:
	```diff
	Listen 5000
	Listen 35357

	<VirtualHost *:5000>
	  WSGIDaemonProcess keystone-public processes=5 threads=1 user=keystone group=keystone display-name=%{GROUP}
	  WSGIProcessGroup keystone-public
	  WSGIScriptAlias / /usr/bin/keystone-wsgi-public
	  WSGIApplicationGroup %{GLOBAL}
	  WSGIPassAuthorization On
	  LimitRequestBody 114688
	  LoadModule version_module /usr/lib64/apache2/mod_version.so
	  <IfVersion >= 2.4>
		ErrorLogFormat "%{cu}t %M"
	  </IfVersion>
	  ErrorLog /var/log/apache2/keystone.log
	  CustomLog /var/log/apache2/keystone_access.log combined

	  <Directory /usr/bin>
		  <IfVersion >= 2.4>
			  Require all granted
		  </IfVersion>
		  <IfVersion < 2.4>
			  Order allow,deny
			  Allow from all
		  </IfVersion>
	  </Directory>
	</VirtualHost>

	<VirtualHost *:35357>
	  WSGIDaemonProcess keystone-admin processes=5 threads=1 user=keystone group=keystone display-name=%{GROUP}
	  WSGIProcessGroup keystone-admin
	  WSGIScriptAlias / /usr/bin/keystone-wsgi-admin
	  WSGIApplicationGroup %{GLOBAL}
	  WSGIPassAuthorization On
	  LimitRequestBody 114688
	  <IfVersion >= 2.4>
		ErrorLogFormat "%{cu}t %M"
	  </IfVersion>
	ErrorLog /var/log/apache2/keystone.log
	  CustomLog /var/log/apache2/keystone_access.log combined

	  <Directory /usr/bin>
		  <IfVersion >= 2.4>
			  Require all granted
		  </IfVersion>
		  <IfVersion < 2.4>
			  Order allow,deny
			  Allow from all
		  </IfVersion>
	  </Directory>
	</VirtualHost>

	Alias /identity /usr/bin/keystone-wsgi-public
	<Location /identity>
	  SetHandler wsgi-script
	  Options +ExecCGI

	  WSGIProcessGroup keystone-public
	  WSGIApplicationGroup %{GLOBAL}
	  WSGIPassAuthorization On
	</Location>

	Alias /identity_admin /usr/bin/keystone-wsgi-admin
	<Location /identity_admin>
	  SetHandler wsgi-script
	  Options +ExecCGI

	  WSGIProcessGroup keystone-admin
	  WSGIApplicationGroup %{GLOBAL}
	  WSGIPassAuthorization On
	</Location>
	```

  * Ubuntu (16.04, 18.04)

	```
	cd /etc/apache2/
	sudo mkdir -p sites-available
	sudo mkdir -p sites-enabled
	```
	
	Create file "wsgi-keystone.conf" under /etc/apache2/sites-available/ and add below contents to it:
	```diff

	 Listen 5000
	Listen 35357

	<VirtualHost *:5000>
	  WSGIDaemonProcess keystone-public processes=5 threads=1 user=keystone group=keystone display-name=%{GROUP}
	  WSGIProcessGroup keystone-public
	  WSGIScriptAlias / /usr/local/bin/keystone-wsgi-public
	  WSGIApplicationGroup %{GLOBAL}
	  WSGIPassAuthorization On
	  LimitRequestBody 114688
	  <IfVersion >= 2.4>
		ErrorLogFormat "%{cu}t %M"
	  </IfVersion>
	  ErrorLog /var/log/apache2/keystone.log
	  CustomLog /var/log/apache2/keystone_access.log combined

	  <Directory /usr/local/bin>
		  <IfVersion >= 2.4>
			  Require all granted
		  </IfVersion>
		  <IfVersion < 2.4>
			  Order allow,deny
			  Allow from all
		  </IfVersion>
	  </Directory>
	</VirtualHost>

	<VirtualHost *:35357>
	  WSGIDaemonProcess keystone-admin processes=5 threads=1 user=keystone group=keystone display-name=%{GROUP}
	  WSGIProcessGroup keystone-admin
	  WSGIScriptAlias / /usr/local/bin/keystone-wsgi-admin
	  WSGIApplicationGroup %{GLOBAL}
	  WSGIPassAuthorization On
	  LimitRequestBody 114688
	  <IfVersion >= 2.4>
		ErrorLogFormat "%{cu}t %M"
	  </IfVersion>
	  ErrorLog /var/log/apache2/keystone.log
	  CustomLog /var/log/apache2/keystone_access.log combined

	  <Directory /usr/local/bin>
		  <IfVersion >= 2.4>
			  Require all granted
		  </IfVersion>
		  <IfVersion < 2.4>
			  Order allow,deny
			  Allow from all
		  </IfVersion>
	  </Directory>
	</VirtualHost>

	Alias /identity /usr/local/bin/keystone-wsgi-public
	<Location /identity>
	  SetHandler wsgi-script
	  Options +ExecCGI

	  WSGIProcessGroup keystone-public
	  WSGIApplicationGroup %{GLOBAL}
	  WSGIPassAuthorization On
	</Location>

	Alias /identity_admin /usr/local/bin/keystone-wsgi-admin
	<Location /identity_admin>
	  SetHandler wsgi-script
	  Options +ExecCGI

	  WSGIProcessGroup keystone-admin
	  WSGIApplicationGroup %{GLOBAL}
	  WSGIPassAuthorization On
	</Location>

	```
	
* #### Enable the Identity service virtual host

  * RHEL (7.4, 7.5, 7.6)

	```
	sudo ln -s /etc/httpd/sites-available/wsgi-keystone.conf /etc/httpd/sites-enabled 
	```

  * SLES (12 SP4, 15) and Ubuntu (16.04, 18.04)

	```
	sudo ln -s /etc/apache2/sites-available/wsgi-keystone.conf /etc/apache2/sites-enabled
	```
	
* #### Start apache service 

  * RHEL (7.4, 7.5, 7.6) and SLES (12 SP4, 15)

	```
	sudo /usr/sbin/httpd 
	```
  	
  * Ubuntu (16.04, 18.04)

	```
	sudo service apache2 start 
	```
	
_**Note**_: 

* This command internally starts Keystone service  
* Comment ulimit section if required, in file `/usr/sbin/apache2ctl` and restart apache
  
### Step 9: Verify Keystone installation  

* Set variables
	```
	export OS_USERNAME=admin 
	export OS_PASSWORD=ADMIN_PASS 
	export OS_PROJECT_NAME=admin
	export OS_USER_DOMAIN_NAME=Default 
	export OS_PROJECT_DOMAIN_NAME=Default 
	export OS_AUTH_URL=http://<KEYSTONE_HOST_IP>:35357/v3 
	export OS_IDENTITY_API_VERSION=3 
	```
	
	Run any Keystone command and check if it succeeds. For example 
	```
	openstack service list   
	openstack token issue
	```
### References:
https://docs.openstack.org/project-install-guide/ocata/   
http://docs.openstack.org/developer/keystone/installing.html