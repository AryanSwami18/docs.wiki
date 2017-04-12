# Building Cloud Foundry PHP Buildpack

### _**General Note:**_
i) _When following the steps below please use a standard permission user unless otherwise specified._

ii) _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

This is an instruction to build Cloud Foundry PHP Buildpack on Ubuntu 16.04.

### Step 1 : Get the source code
```
cd /<source_root>
git clone https://github.com/cloudfoundry/php-buildpack.git
cd php-buildpack
git checkout v4.3.24
```

### Step 2 : Build necessary dependencies

#### 1. [Build warden root filesystems](https://github.com/linux-on-ibm-z/docs/wiki/Building-Cloud-Foundry#building-warden-root-filesystems)

#### 2. [Prepare Cloud Foundry Binary-Builder](https://github.com/linux-on-ibm-z/docs/wiki/Building-Cloud-Foundry-Ruby-Buildpack#2-prepare-cloud-foundry-binary-builder)

#### 3. NGINX

We use Cloud Foundry binary-builder to build NGINX.
```
cd /<source_root>/binary-builder
```

Run the binary-builder to build the binary:
```
cd /<source_root>/binary-builder
docker run -w /binary-builder -v `pwd`:/binary-builder -it cloudfoundry/cflinuxfs2 ./bin/binary-builder --name=nginx --version=1.11.4 --md5=92666d60410f429ddbdb10060369a480
cp nginx-1.11.4-linux-s390x.tgz /<source_root>/php-buildpack
```
    
Note the binary-builder will download the source code from `http://nginx.org/download/nginx-1.11.4.tar.gz`, so the MD5 hash code is provided in the command to provide authenticity and integrity of the downloaded package.


#### 4. Httpd

Install dependency,
```
apt-get install libldb-dev libldap2-dev
ln -s /usr/lib/s390x-linux-gnu/libldap.so /usr/lib/libldap.so && ln -s /usr/lib/s390x-linux-gnu/liblber.so /usr/lib/liblber.so
```
We use binary-builder to build Httpd,
```
cd /<source_root>/binary-builder
docker run -w /binary-builder -v `pwd`:/binary-builder -it cloudfoundry/cflinuxfs2 ./bin/binary-builder --name=httpd --version=2.4.23 --sha256=0c1694b2aad7765896faf92843452ee2555b9591ae10d4f19b245f2adfe85e58
```

Note if you encounter an error like `error: could not find an LDAP library`, do the following:

1. Start a docker container
  
  ```
  cd /<source_root>/binary-builder
  docker run -w /binary-builder -v `pwd`:/binary-builder -it cloudfoundry/cflinuxfs2 /bin/bash
  ```
2. Install dependency within container
  
  ```
  apt-get install libldb-dev libldap2-dev
  ```
3. Run binary-builder to build the binary within the container
  
  ```
  ./bin/binary-builder --name=httpd --version=2.4.23 --sha256=0c1694b2aad7765896faf92843452ee2555b9591ae10d4f19b245f2adfe85e58
  ```
  
4. Exit the container and copy the binary to the buildpack folder
  
  ```
  exit
  cp httpd-2.4.23-linux-s390x.tgz /<source_root>/php-buildpack
  ```

#### 5. Composer

Run the following commands:
```
apt-get install -y php
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
php -r "if (hash_file('SHA384', 'composer-setup.php') === 'aa96f26c2b67226a324c27919f1eb05f21c248b987e6195cad9690d5c1ff713d53020a02ac8c217dbf90a7eacc9d141d') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"
php composer-setup.php --version=1.2.1 --install-dir=/<source_root>/php-buildpack
php -r "unlink('composer-setup.php');"
```

#### 6. PHP
We need to rebuild the PHP directory for z, e.g., `/<source_root>/php_tmp`.
```
mkdir /<source_root>/php_tmp
``` 
* `/<source_root>/php_tmp/bin`
```
apt-get install php snmp-mibs-downloader php-pear php-dev
mkdir -p /<source_root>/php_tmp/bin
cp /usr/bin/{download-mibs,pear,peardev,pecl,phar,phar.phar,php,php-config,phpdbg,phpize,smistrip} /<source_root>/php_tmp/bin
```
* `/<source_root>/php_tmp/lib`
```
mkdir -p /<source_root>/php_tmp/lib
apt-get install libaspell-dev libmcrypt-dev libsnmp-dev libpspell-dev libuv-dev libc-client-dev libmemcached-dev librabbitmq-dev
cp -r /usr/lib/s390x-linux-gnu/{libaspell.so*,libnetsnmp.so*,libpspell.so*,libuv.so*,libmemcached.so*,librabbitmq.so*} /<source_root>/php_tmp/lib
cp -r /usr/lib/{libmcrypt.so*,libc-client.so*} /<source_root>/php_tmp/lib
```
You may need to relink `libuv.so` to `libuv.so.1.0.0` by
```
rm /<source_root>/php_tmp/lib/libuv.so
ln -s /<source_root>/php_tmp/lib/libuv.so.1.0.0 /<source_root>/php_tmp/lib/libuv.so
```

Get `libcassandr.so`,
```
cd /<source_root>
git clone https://github.com/datastax/php-driver.git
cd php-driver
git submodule update --init
cd ext
```
Make following changes on `/<source_root>/php-driver/lib/cpp-driver/src/uuids.cpp`
```diff
@@ -121,7 +121,7
-  static const char hex_to_half_byte[256] = {
+  static const signed char hex_to_half_byte[256] = {
```
Make changes on `/<source_root>/php-driver/ext/install.sh`
```diff
@@ -32,7 +32,7 @@ make
-rm -f build/lib/libcassandra.{dylib,so}
+#rm -f build/lib/libcassandra.{dylib,so}
@@ -45,4 +45,4 @@ LIBS="-lssl -lz -luv -lm -lstdc++" LDFLAGS="-L$builddir/lib" ./configure --with-
-rm -Rf /tmp/php-driver-installation
+#rm -Rf /tmp/php-driver-installation
```
Then
```
./install.sh
cp -r /tmp/php-driver-installation/build/lib/libcassandra.so* /<source_root>/php_tmp/lib
```

Get `/<source_root>/php_tmp/lib/php`,
```
cp -r /usr/shar/php /<source_root>/php_tmp/lib/php
mkdir -p ./lib/php/extensions/no-debut-non-zts-20151012
apt-get install php7.0-*
cp -rL /usr/lib/php/20151012/* ./lib/php/extensions/no-debut-non-zts-20151012
```

* `/<source_root>/php_tmp/var` and `/<source_root>/php_tmp/mibs`
```
cd /<source_root>/
wget https://buildpacks.cloudfoundry.org/concourse-binaries/php7/php7-7.0.9-linux-x64-1474039427.tgz
tar xzvf php7-7.0.9-linux-x64-1474039427.tgz
cp -r php/{var,mibs} /<source_root>/php_tmp
```

* `/<source_root>/php_tmp/sbin`
```
mkdir /<source_root>/php_tmp/sbin
cp /usr/sbin/php-fpm7.0 /<source_root>/php_tmp/sbin/php-fpm
```

Compress PHP directory:
```
cd /<source_root>/php_tmp
tar czf /<source_root>/php-buildpack/php7-7.0.8-linux-s390x.tgz ./*
```

### Step 3 : Change the following files:
`/<source_root>/php-buildpack/manifest.yml`. This change is mainly to keep our buildpack to have all dependencies it needs, with the versions that s390x supports. In this change, we have only kept PHP version 7.0.8 which is supported by the distro repository. You can also provide other versions of PHP if needed.
```diff
@@ -14,19 +14,14 @@ exclude_files:
 - php_buildpack-*v*
 default_versions:
 - name: php
-  version: 5.5.38
+  version: 7.0.8
 - name: httpd
   version: 2.4.23
-- name: newrelic
-  version: 6.3.0.161
 - name: composer
-  version: 1.2.2
+  version: 1.2.1
 - name: nginx
-  version: 1.11.6
+  version: 1.11.4
 url_to_dependency_map:
-- match: newrelic-php5-(\d+\.\d+\.\d+\.\d+)-linux
-  name: newrelic
-  version: "$1"
 - match: "([^\\/]*)-(\\d+\\.\\d+\\.\\d+)"
   name: "$1"
   version: "$2"
@@ -34,95 +29,20 @@ url_to_dependency_map:
   name: composer
   version: "$1"
 dependencies:
-- name: newrelic
-  version: 6.3.0.161
-  uri: https://download.newrelic.com/php_agent/archive/6.3.0.161/newrelic-php5-6.3.0.161-linux.tar.gz
-  cf_stacks:
-  - cflinuxfs2
-  md5: 3640d3cad6b5199f54a6b54a627235d6
 - name: httpd
   version: 2.4.23
-  uri: https://buildpacks.cloudfoundry.org/dependencies/httpd/httpd-2.4.23-linux-x64.tgz
+  uri: file:///<source_root>/php-buildpack/httpd-2.4.23-linux-s390x.tgz
   cf_stacks:
   - cflinuxfs2
-  md5: 426f5e5c8993cb1135d2b5a6536cc9e0
-- name: php
-  version: 5.5.37
-  uri: https://buildpacks.cloudfoundry.org/dependencies/php/php-5.5.37-linux-x64-1479851079.tgz
-  md5: 6f65166f9bcd07c8c414acb5fb146f4a
-  cf_stacks:
-  - cflinuxfs2
-  modules:
-  - amqp
-  - apcu
-  - bz2
-  - cassandra
-  - curl
-  - dba
-  - exif
-  - fileinfo
-  - ftp
-  - gd
-  - gearman
-  - gettext
-  - gmp
-  - igbinary
-  - imagick
-  - imap
-  - ioncube
-  - ldap
-  - lua
-  - mailparse
-  - mbstring
-  - mcrypt
-  - memcache
-  - memcached
-  - mongo
-  - mongodb
-  - msgpack
-  - mssql
-  - mysql
-  - mysqli
-  - opcache
-  - openssl
-  - pcntl
-  - pdo
-  - pdo_dblib
-  - pdo_mysql
-  - pdo_pgsql
-  - pdo_sqlite
-  - pgsql
-  - phalcon
-  - phpiredis
-  - protobuf
-  - protocolbuffers
-  - pspell
-  - rdkafka
-  - readline
-  - redis
-  - snmp
-  - soap
-  - sockets
-  - solr
-  - suhosin
-  - sundown
-  - twig
-  - xcache
-  - xdebug
-  - xhprof
-  - xsl
-  - yaf
-  - zip
-  - zlib
+  md5: 2ff715b61cc8c7026c3d9f3f31378a84
 - name: php
-  version: 5.5.38
-  uri: https://buildpacks.cloudfoundry.org/dependencies/php/php-5.5.38-linux-x64-1479852231.tgz
-  md5: d3dab0ff49358fc671e10d5662405b4b
+  version: 7.0.8
+  uri: file:///<source_root>/php-buildpack/php7-7.0.8-linux-s390x.tgz
+  md5: a66bf1c57a6e4eae4eb3718720b671f8
   cf_stacks:
   - cflinuxfs2
   modules:
   - amqp
-  - apcu
   - bz2
   - cassandra
   - curl
@@ -131,312 +51,45 @@ dependencies:
   - fileinfo
   - ftp
   - gd
-  - gearman
   - gettext
   - gmp
-  - igbinary
   - imagick
   - imap
-  - ioncube
   - ldap
   - lua
   - mailparse
   - mbstring
   - mcrypt
-  - memcache
-  - memcached
-  - mongo
   - mongodb
   - msgpack
-  - mssql
-  - mysql
   - mysqli
   - opcache
   - openssl
   - pcntl
   - pdo
-  - pdo_dblib
   - pdo_mysql
   - pdo_pgsql
   - pdo_sqlite
   - pgsql
   - phalcon
-  - phpiredis
-  - protobuf
-  - protocolbuffers
   - pspell
-  - rdkafka
-  - readline
-  - redis
   - snmp
   - soap
   - sockets
   - solr
-  - suhosin
-  - sundown
-  - twig
-  - xcache
   - xdebug
-  - xhprof
   - xsl
   - yaf
   - zip
-  - zlib
-- name: php
-  version: 5.6.27
-  uri: https://buildpacks.cloudfoundry.org/dependencies/php/php-5.6.27-linux-x64-1479853758.tgz
-  md5: 18da2a3d62fb3e86b1869d3f3df72c6a
-  cf_stacks:
-  - cflinuxfs2
-  modules:
-  - amqp
-  - apcu
-  - bz2
-  - cassandra
-  - curl
-  - dba
-  - exif
-  - fileinfo
-  - ftp
-  - gd
-  - gearman
-  - gettext
-  - gmp
-  - igbinary
-  - imagick
-  - imap
-  - ioncube
-  - ldap
-  - lua
-  - mailparse
-  - mbstring
-  - mcrypt
-  - memcache
-  - memcached
-  - mongo
-  - mongodb
-  - msgpack
-  - mssql
-  - mysql
-  - mysqli
-  - opcache
-  - openssl
-  - pcntl
-  - pdo
-  - pdo_dblib
-  - pdo_mysql
-  - pdo_pgsql
-  - pdo_sqlite
-  - pgsql
-  - phalcon
-  - phpiredis
-  - protobuf
-  - protocolbuffers
-  - pspell
-  - rdkafka
-  - readline
-  - redis
-  - snmp
-  - soap
-  - sockets
-  - solr
-  - suhosin
-  - sundown
-  - twig
-  - xcache
-  - xdebug
-  - xhprof
-  - xsl
-  - yaf
-  - zip
-  - zlib
-- name: php
-  version: 5.6.28
-  uri: https://buildpacks.cloudfoundry.org/dependencies/php/php-5.6.28-linux-x64-1479855033.tgz
-  md5: 12faee7424592a53dc6875cd58e1efd9
-  cf_stacks:
-  - cflinuxfs2
-  modules:
-  - amqp
-  - apcu
-  - bz2
-  - cassandra
-  - curl
-  - dba
-  - exif
-  - fileinfo
-  - ftp
-  - gd
-  - gearman
-  - gettext
-  - gmp
-  - igbinary
-  - imagick
-  - imap
-  - ioncube
-  - ldap
-  - lua
-  - mailparse
-  - mbstring
-  - mcrypt
-  - memcache
-  - memcached
-  - mongo
-  - mongodb
-  - msgpack
-  - mssql
-  - mysql
-  - mysqli
-  - opcache
-  - openssl
-  - pcntl
-  - pdo
-  - pdo_dblib
-  - pdo_mysql
-  - pdo_pgsql
-  - pdo_sqlite
-  - pgsql
-  - phalcon
-  - phpiredis
-  - protobuf
-  - protocolbuffers
-  - pspell
-  - rdkafka
-  - readline
-  - redis
-  - snmp
-  - soap
-  - sockets
-  - solr
-  - suhosin
-  - sundown
-  - twig
-  - xcache
-  - xdebug
-  - xhprof
-  - xsl
-  - yaf
-  - zip
-  - zlib
-- name: php
-  version: 7.0.12
-  uri: https://buildpacks.cloudfoundry.org/dependencies/php7/php7-7.0.12-linux-x64-1479852420.tgz
-  md5: bb1cf6a8fb1de3263ac2ae293c97e7ba
-  cf_stacks:
-  - cflinuxfs2
-  modules:
-  - amqp
-  - apcu
-  - bz2
-  - cassandra
-  - curl
-  - dba
-  - exif
-  - fileinfo
-  - ftp
-  - gd
-  - gettext
-  - gmp
-  - imagick
-  - imap
-  - ioncube
-  - ldap
-  - lua
-  - mailparse
-  - mbstring
-  - mcrypt
-  - mongodb
-  - msgpack
-  - mysqli
-  - opcache
-  - openssl
-  - pcntl
-  - pdo
-  - pdo_mysql
-  - pdo_pgsql
-  - pdo_sqlite
-  - pgsql
-  - phalcon
-  - phpiredis
-  - pspell
-  - rdkafka
-  - redis
-  - snmp
-  - soap
-  - sockets
-  - solr
-  - xdebug
-  - xsl
-  - yaf
-  - zip
-  - zlib
-- name: php
-  version: 7.0.13
-  uri: https://buildpacks.cloudfoundry.org/dependencies/php7/php7-7.0.13-linux-x64-1479850467.tgz
-  md5: e0c33a576827a4c553cd3309000b68b9
-  cf_stacks:
-  - cflinuxfs2
-  modules:
-  - amqp
-  - apcu
-  - bz2
-  - cassandra
-  - curl
-  - dba
-  - exif
-  - fileinfo
-  - ftp
-  - gd
-  - gettext
-  - gmp
-  - imagick
-  - imap
-  - ioncube
-  - ldap
-  - lua
-  - mailparse
-  - mbstring
-  - mcrypt
-  - mongodb
-  - msgpack
-  - mysqli
-  - opcache
-  - openssl
-  - pcntl
-  - pdo
-  - pdo_mysql
-  - pdo_pgsql
-  - pdo_sqlite
-  - pgsql
-  - phalcon
-  - phpiredis
-  - pspell
-  - rdkafka
-  - redis
-  - snmp
-  - soap
-  - sockets
-  - solr
-  - xdebug
-  - xsl
-  - yaf
-  - zip
-  - zlib
 - name: nginx
-  version: 1.10.2
-  uri: https://buildpacks.cloudfoundry.org/dependencies/nginx/nginx-1.10.2-linux-x64.tgz
-  md5: eb5c05946e2ae64b5dfae09ef221d9f9
+  version: 1.11.4
+  uri: file:///<source_root>/php-buildpack/nginx-1.11.4-linux-s390x.tgz
   cf_stacks:
   - cflinuxfs2
+  md5: fc9b3db31ba00f1a3dfe94f6a3290a85
 - name: composer
-  version: 1.2.2
-  uri: https://buildpacks.cloudfoundry.org/dependencies/php/binaries/trusty/composer/1.2.2/composer.phar
-  md5: 6d0a8f0db40db8567996dc590ddf5a74
-  cf_stacks:
-  - cflinuxfs2
-- name: nginx
-  version: 1.11.6
-  uri: https://buildpacks.cloudfoundry.org/dependencies/nginx/nginx-1.11.6-linux-x64.tgz
-  md5: f26f0a1cff9276987444f48cf0606207
+  version: 1.2.1
+  uri: file:///<source_root>/php-buildpack/composer.phar
+  md5: 2e232b14055952d1c4e026fdec5ed882
   cf_stacks:
   - cflinuxfs2
```

### Step 4 : Build PHP Builpack
After all the changes, build the buildpack:
```
git submodule update --init
BUNDLE_GEMFILE=cf.Gemfile bundle
BUNDLE_GEMFILE=cf.Gemfile bundle exec buildpack-packager --cached
```
The dependency cached buildpack will be built as a zip file. To use it in your cloud foundry, after login to your cloud foundry instance, 
```
cf create-buildpack custom_php_buildpack php_buildpack-cached-custom.zip 1
cd /path_to_your_php_app
cf push php_app -b custom_php_buildpack
```
