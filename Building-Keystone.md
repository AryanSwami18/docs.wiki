# Building Keystone

Below versions of Keystone are available in respective distributions at the time of creation of these build instructions:

* Ubuntu 22.04 has `21.0.1`
* Ubuntu 24.04 has `25.0.0`
* Ubuntu 25.10 has `28.0.0`

The instructions provided below specify the steps to build [Keystone](https://docs.openstack.org/keystone/latest/) latest version on Linux on IBM Z for following distributions:

* RHEL (8.10, 9.4, 9.6, 9.7, 10.0, 10.1)
* SLES (15 SP7, 16.0)
* Ubuntu (22.04, 24.04)

_**General notes:**_

* When following the steps below please use a standard permission user unless otherwise specified

_**Note**:_ 
* _Keystone(v28.0.0) was verified at the time of creation of these instructions_

## 1. Build using script

If you want to build and install Keystone using manual steps, go to step 2.

Use the following commands to build Keystone using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Keystone). Please make sure you have wget installed.

```bash
wget https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Keystone/28.0.0/build_keystone.sh

# Run bash build_keystone.sh -h to see all available options
bash build_keystone.sh
```

## 2. Install the dependencies

```bash
export PACKAGE_NAME="keystone"
export PACKAGE_VERSION="28.0.0"
export ADMIN_PASS="${ADMIN_PASS:-changeme}"
export REGION="RegionOne"
export DB_URL="sqlite:////var/lib/keystone/keystone.db"
export PUBLIC_PORT=5000
export UWSGI_SOCK="/run/keystone/keystone-wsgi.sock"
export SOURCE_ROOT="$(pwd)"
```

* RHEL
  
  ```bash
  sudo sudo dnf install -y python3.12 python3.12-pip python3.12-devel gcc gcc-c++ make httpd rust cargo openssl-devel libffi-devel sqlite
  ```

* SLES

  ```bash
  sudo zypper -n in python313 python313-devel python313-pip gcc gcc-c++ make cmake git wget gawk apache2 libopenssl-devel libffi-devel rust cargo
  ```

* Ubuntu

   ```bash
  	sudo apt update && sudo apt-get install -y python3-pip python3-dev apache2 apache2-dev wget curl rustc cargo librust-openssl-dev
    sudo apt-get remove -y --ignore-missing python3-bcrypt
   ```
  
## 3. Install additional python packages

* RHEL

  ```bash
  python3.12 -m pip install -U pip setuptools wheel
  python3.12 -m pip install keystone==28.0.0 uwsgi python-openstackclient
  ```
* SLES

  ```bash
  python3.13 -m pip install -U pip setuptools wheel
  python3.13 -m pip install keystone==28.0.0 uwsgi python-openstackclient
  ```
* Ubuntu
  
  ```bash
  sudo -H python3 -m pip install --upgrade pip

  PIP_FLAGS=""
  if python3 -m pip install --help | grep -q "break-system-packages"; then
      PIP_FLAGS="--break-system-packages"
  fi

  sudo python3 -m pip install $PIP_FLAGS bcrypt==4.0.1 keystone==28.0.0 python-openstackclient uwsgi
  ```

## 4. Configure Libexpat (For SLES)

* Clone, Build and Install 

    ```bash
    mkdir -p /usr/local/src
    cd /usr/local/src
	git clone https://github.com/libexpat/libexpat.git
	cd libexpat/expat
	rm -rf build
	mkdir build
	cd build
	cmake .. -DCMAKE_INSTALL_PREFIX=/usr/local -DEXPAT_BUILD_TESTS=OFF -DEXPAT_BUILD_EXAMPLES=OFF
	make -j"$(nproc)"
	make install
	echo "/usr/local/lib64" >/etc/ld.so.conf.d/00-local-expat.conf
	ldconfig
	echo "/usr/local/lib64/libexpat.so.1" >/etc/ld.so.preload
   ```
  


## 5. Create user and grant privileges


```bash
if ! getent group keystone >/dev/null; then
  groupadd --system keystone
fi

if ! id keystone &>/dev/null; then
	useradd --system --gid keystone --home /var/lib/keystone --shell /sbin/nologin keystone
fi

mkdir -p /etc/keystone /var/lib/keystone /var/log/keystone /run/keystone

if id keystone &>/dev/null; then
	chown -R keystone:keystone /etc/keystone /var/lib/keystone /var/log/keystone /run/keystone
fi
 ```

## 6. Configure Keystone and Initialize fernet key repository

```bash
cat >/etc/keystone/keystone.conf <<EOF
[DEFAULT]
log_dir = /var/log/keystone
[database]
connection = ${DB_URL}
[token]
provider = fernet
EOF

chown keystone:keystone /etc/keystone/keystone.conf
chmod 640 /etc/keystone/keystone.conf

if [[ "${DB_URL}" == sqlite:* ]]; then
  touch /var/lib/keystone/keystone.db
	chown keystone:keystone /var/lib/keystone/keystone.db
	chmod 600 /var/lib/keystone/keystone.db
fi

keystone-manage db_sync
keystone-manage fernet_setup --keystone-user keystone --keystone-group keystone
keystone-manage credential_setup --keystone-user keystone --keystone-group keystone

cat >/etc/keystone/keystone-uwsgi.ini <<EOF
[uwsgi]
module = keystone.wsgi.api:application
uid = keystone
gid = keystone
chdir = /var/lib/keystone
env = OSLO_CONFIG_DIR=/etc/keystone
env = OSLO_CONFIG_FILE=/etc/keystone/keystone.conf
socket = ${UWSGI_SOCK}
chmod-socket = 666
vacuum = true
master = true
processes = 4
threads = 2
enable-threads = true
logto = /var/log/keystone/uwsgi.log
EOF
  ```


## 7. Start Keystone service

Follow below instructions to configure Keystone

 ### 7.1. Edit httpd.conf
  
  * RHEL

    ```bash
    cat >/etc/httpd/conf.d/uwsgi-keystone.conf <<EOF
    Listen ${PUBLIC_PORT}
    <VirtualHost *:${PUBLIC_PORT}>
    ProxyPass / unix:${UWSGI_SOCK}|uwsgi://localhost/
    </VirtualHost>
    EOF
    ```    
  
  * SLES 

      ```bash
    mkdir -p /etc/apache2/vhosts.d
	APACHE_CONF=/etc/apache2/httpd.conf
	grep -q '^ServerName' "$APACHE_CONF" || echo "ServerName localhost" >>"$APACHE_CONF"
	for m in proxy proxy_http proxy_uwsgi; do
		grep -q "${m}_module" "$APACHE_CONF" ||
			echo "LoadModule ${m}_module /usr/lib64/apache2/mod_${m}.so" >>"$APACHE_CONF"
	done
	cat >/etc/apache2/vhosts.d/keystone.conf <<EOF
    Listen ${PUBLIC_PORT}
    <VirtualHost *:${PUBLIC_PORT}>
    ServerName localhost
    ProxyPreserveHost On
    ProxyRequests Off
    ProxyPass / unix:${UWSGI_SOCK}|uwsgi://localhost/
    ErrorLog /var/log/keystone/apache_error.log
    CustomLog /var/log/keystone/apache_access.log combined
    </VirtualHost>
    EOF
  * Ubuntu 

      ```bash
      a2enmod proxy proxy_http proxy_uwsgi headers >/dev/null
      cat >/etc/apache2/sites-available/keystone.conf <<EOF
      Listen ${PUBLIC_PORT}
      <VirtualHost *:${PUBLIC_PORT}>
      ProxyPass / unix:${UWSGI_SOCK}|uwsgi://localhost/
      </VirtualHost>
      EOF
	  a2ensite keystone >/dev/null
    EOF
    ```


 ### 7.2. Start keystone service

  * RHEL 

    ```bash
    killall -9 uwsgi httpd 2>/dev/null || true
    nohup uwsgi --ini /etc/keystone/keystone-uwsgi.ini >/var/log/keystone/uwsgi.nohup.log 2>&1 &
    
    for i in {1..10}; do
        [ -S "${UWSGI_SOCK}" ] && break
        log "Waiting for uWSGI socket..."
        sleep 1
    done

    nohup /usr/sbin/httpd -DFOREGROUND >/var/log/httpd/httpd.nohup.log 2>&1 &
    ```

  * SLES

    ```bash
    pkill -9 uwsgi httpd 2>/dev/null || true
    uwsgi --ini /etc/keystone/keystone-uwsgi.ini &
    httpd -DFOREGROUND &
    ```

  * Ubuntu 

    ```bash
    pkill -9 uwsgi apache2 2>/dev/null || true
    uwsgi --ini /etc/keystone/keystone-uwsgi.ini &
    apache2ctl -DFOREGROUND &    
    ```

## 8. Bootstrap the Identity service

```bash
keystone-manage bootstrap \
	--bootstrap-password "${ADMIN_PASS}" \
	--bootstrap-admin-url "http://localhost:${PUBLIC_PORT}/v3/" \
	--bootstrap-internal-url "http://localhost:${PUBLIC_PORT}/v3/" \
	--bootstrap-public-url "http://localhost:${PUBLIC_PORT}/v3/" \
	--bootstrap-region-id "${REGION}"
```


## 9. Verify Keystone installation

* Set variables
  
  ```bash
  export OS_AUTH_URL=http://localhost:5000/v3
  export OS_IDENTITY_API_VERSION=3
  export OS_USERNAME=admin
  export OS_PASSWORD="${ADMIN_PASS}"
  export OS_PROJECT_NAME=admin
  export OS_USER_DOMAIN_NAME=Default
  export OS_PROJECT_DOMAIN_NAME=Default
  ```
  
* Run any Keystone command and check if it succeeds. For example
  
   ```bash
  openstack service list
  openstack token issue
   ```

### References:
- https://docs.openstack.org/keystone/latest/

