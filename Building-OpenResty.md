# Building OpenResty

The instructions provided below specify the steps to build OpenResty 1.17.8.1 on Linux on IBM Z for the following distributions:

* RHEL (7.6, 7.7, 7.8, 8.1, 8.2)
* SLES (12 SP5, 15 SP1)
* Ubuntu (18.04, 20.04)

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory /<source_root>/ will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Build and Install OpenResty

### Step 1: Build using script

If you want to build OpenResty using manual steps, go to Step 2.

Use the following commands to build OpenResty using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/OpenResty). Please make sure you have wget installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/OpenResty/1.17.8.1/build_openresty.sh
# Build OpenResty
bash build_openresty.sh   [Provide -t option for executing build with tests]
```

If the build completes successfully, go to STEP 8. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

### Step 2: Install the dependencies

```bash
export SOURCE_ROOT=/<source_root>/
```

* RHEL (7.6, 7.7, 8.1, 8.2)
  
  ```bash
  sudo yum install -y curl tar wget make gcc gcc-c++ unix2dos cpan perl postgresql-devel patch pcre-devel readline-devel openssl openssl-devel glibc-common
  ```

* RHEL (7.8)

  ```bash
  sudo yum downgrade -y glibc glibc-common
  sudo yum downgrade -y krb5-libs
  sudo yum downgrade -y libss e2fsprogs-libs e2fsprogs libcom_err
  sudo yum downgrade -y libselinux-utils libselinux-python libselinux
  sudo yum install -y curl tar wget make gcc gcc-c++ unix2dos cpan perl postgresql-devel patch pcre-devel readline-devel openssl openssl-devel
  ```

* SLES (12 SP5, 15 SP1)

  ```bash
  sudo zypper install -y curl tar wget make gcc gcc-c++ dos2unix perl postgresql10-devel patch pcre-devel readline-devel openssl libopenssl-devel aaa_base
  ```

* SLES 15 SP1

  ```bash
  sudo zypper install -y curl tar wget make gcc gcc-c++ unix2dos python-xml python-curses perl postgresql10-devel patch pcre-devel readline-devel openssl openssl-devel aaa_base gzip glibc-i18ndata glibc-locale
  sudo localedef -i en_US -f UTF-8 en_US.UTF-8
  ```
  
* Ubuntu (18.04, 20.04)

  ```bash
  sudo apt-get update
  sudo apt-get install -y curl tar wget make gcc dos2unix libreadline-dev patch libpcre3-dev libpcre3 libcurl4-openssl-dev libncursesada*-dev postgresql libpq-dev openssl libssl-dev perl zlib1g zlib1g-dev
  sudo ln -s make /usr/bin/gmake
  ```
  
* Install Openssl ( Ubuntu 20.04 only )  
  ```
  cd $SOURCE_ROOT
  wget https://www.openssl.org/source/old/1.1.1/openssl-1.1.1d.tar.gz
  tar xvf openssl-1.1.1d.tar.gz
  cd openssl-1.1.1d
  ./config --prefix=/usr/local --openssldir=/usr/local
  make
  sudo make install
  sudo ldconfig /usr/local/lib64
  echo ca-certificate=/etc/ssl/certs/ca-certificates.crt >> $HOME/.wgetrc
  export PATH=/usr/local/bin:$PATH
  ```
_**Note:** Set `/sbin` to your PATH environment variable if not already set. Example: `export PATH=$PATH:/sbin`_

### Step 3: Download the source code

```bash
cd $SOURCE_ROOT
wget https://openresty.org/download/openresty-1.17.8.1.tar.gz
tar -xvf openresty-1.17.8.1.tar.gz
```
  
### Step 4: Change the configure file for s390x

* Change file `$SOURCE_ROOT/openresty-1.17.8.1/configure` by executing the following command:

  ```bash
  sed -i '742,785s/.*/#&/;717,726s/.*/#&/' $SOURCE_ROOT/openresty-1.17.8.1/configure
  ```

_**Note:** -msse4.2 compilation option is not supported on s390x._

### Step 5: Build and Install OpenResty

```bash
cd $SOURCE_ROOT/openresty-1.17.8.1
./configure --without-http_redis2_module --with-http_iconv_module --with-http_postgres_module
make -j2
sudo make install
```

### Step 6: Testing (Optional)
#### 6.1) Install cpan modules

```bash
sudo PERL_MM_USE_DEFAULT=1 cpan Cwd IO::Socket::SSL IPC::Run3 Test::Base Test::LongString
```

_**Note:**_ _For options prompted please select the default option._
  
#### 6.2) Download files and modify to run sanity tests

```bash
mkdir $SOURCE_ROOT/openresty-1.17.8.1/t
cd $SOURCE_ROOT/openresty-1.17.8.1/t
wget https://raw.githubusercontent.com/openresty/openresty/v1.17.8.1/t/Config.pm
wget https://raw.githubusercontent.com/openresty/openresty/v1.17.8.1/t/000-sanity.t
```

  * Apply patch to file `$SOURCE_ROOT/openresty-1.17.8.1/t/Config.pm`

      ```bash
      PATCH_URL="https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/OpenResty/1.17.8.1/patch"
      curl -o "Config.pm.diff"  $PATCH_URL/Config.pm.diff
      patch -l $SOURCE_ROOT/openresty-1.17.8.1/t/Config.pm Config.pm.diff
      ```

  * Disable `-msse4.2` option in file `$SOURCE_ROOT/openresty-1.17.8.1/t/sanity.t` for all distributions

      ```bash
      cd $SOURCE_ROOT/openresty-1.17.8.1/t
      sed -i "/configure line 719/d" 000-sanity.t
      sed -i "/configure line 764/d" 000-sanity.t
      sed -i "/INFO: found -msse4.2 in cc./d" 000-sanity.t
      sed -i "/WARNING: -msse4.2/d" 000-sanity.t
      sed -i "s/ XCFLAGS='-msse4.2'//g" 000-sanity.t
      sed -i "s/ -msse4.2//g" 000-sanity.t
      sed -i "s/-msse4.2 -DLUAJIT_ENABLE_LUA52COMPAT/-DLUAJIT_ENABLE_LUA52COMPAT/g" 000-sanity.t
      ```

#### 6.3) Run test cases

```bash
export PERL5LIB=$SOURCE_ROOT/openresty-1.17.8.1 # For 15 SP1,  RHEL 8.1, 8.2 and Ubuntu 18.04, 20.04 only
cd $SOURCE_ROOT/openresty-1.17.8.1
prove -r t
```

### Step 7: Verify installed Openresty version

```bash
export PATH=/usr/local/openresty/bin:$PATH
resty -V
```

### References

<https://openresty.org/>
