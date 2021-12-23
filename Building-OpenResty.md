# Building OpenResty

The instructions provided below specify the steps to build OpenResty 1.19.9.1 on Linux on IBM Z for the following distributions:

* RHEL (7.8, 7.9, 8.2, 8.4, 8.5)
* SLES (12 SP5, 15 SP2, 15 SP3)
* Ubuntu (18.04, 20.04, 21.04, 21.10)

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory /<source_root>/ will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Build and Install OpenResty

### Step 1: Build using script

If you want to build OpenResty using manual steps, go to Step 2.

Use the following commands to build OpenResty using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/OpenResty). Please make sure you have wget installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/OpenResty/1.19.9.1/build_openresty.sh
# Build OpenResty
bash build_openresty.sh   [Provide -t option for executing build with tests]
```

If the build completes successfully, go to STEP 8. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

### Step 2: Install the dependencies

```bash
export SOURCE_ROOT=/<source_root>/
```
  
* RHEL (7.8, 7.9, 8.2, 8.4, 8.5)

  ```bash
  sudo yum install -y curl tar wget make gcc dos2unix cpan perl postgresql-devel patch pcre-devel openssl-devel
  ```
  
* SLES (12 SP5, 15 SP2, 15 SP3)

  ```bash
  sudo zypper install -y curl tar wget make gcc dos2unix perl postgresql10-devel patch pcre-devel openssl libopenssl-devel gzip
  ```

* Ubuntu (18.04, 20.04, 21.04, 21.10)

  ```bash
  sudo apt-get update
  sudo apt-get install -y curl tar wget make gcc build-essential dos2unix patch libpcre3-dev libpq-dev openssl libssl-dev perl zlib1g-dev
  sudo ln -s make /usr/bin/gmake 
  ```

_**Note:** Set `/sbin` to your PATH environment variable if not already set. Example: `export PATH=$PATH:/sbin`_

### Step 3: Download the source code

```bash
cd $SOURCE_ROOT
wget https://openresty.org/download/openresty-1.19.9.1.tar.gz
tar -xvf openresty-1.19.9.1.tar.gz
```

  * Patch the configure file for older GCC (RHEL 7.x and SLES 12 SP5 only)

      ```bash
      PATCH_URL="https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/OpenResty/1.19.9.1/patch"
      curl -o "configure.diff" $PATCH_URL/configure.diff
      patch -l $SOURCE_ROOT/openresty-1.19.9.1/configure configure.diff
      ```  
  
### Step 4: Replace source luajit2 with latest luajit2

```bash
rm -rf $SOURCE_ROOT/openresty-${PACKAGE_VERSION}/bundle/LuaJIT-2.1-20210510
mkdir $SOURCE_ROOT/openresty-${PACKAGE_VERSION}/bundle/LuaJIT-2.1-20210510
wget https://github.com/openresty/luajit2/archive/refs/tags/v2.1-20211210.tar.gz
tar -xvzf v2.1-20211210.tar.gz
mv luajit2-2.1-20211210/* openresty-${PACKAGE_VERSION}/bundle/LuaJIT-2.1-20210510/
```

### Step 5: Build and Install OpenResty

```bash
cd $SOURCE_ROOT/openresty-1.19.9.1
./configure --with-pcre-jit \
            --with-ipv6 \
            --without-http_redis2_module \
            --with-http_iconv_module \
            --with-http_postgres_module
make -j2
sudo make install
export PATH=/usr/local/openresty/nginx/sbin:/usr/local/openresty/bin:$PATH
```

### Step 6: Testing (Optional)
#### 6.1) Install cpan modules

```bash
sudo PERL_MM_USE_DEFAULT=1 cpan Cwd IPC::Run3 Test::Base Test::Nginx
```

_**Note:**_ _For options prompted please select the default option._

#### 6.2) Download files and modify to run sanity tests

```bash
cd $SOURCE_ROOT/openresty-1.19.9.1
mkdir t && cd t
wget https://raw.githubusercontent.com/openresty/openresty/v${PACKAGE_VERSION}/t/Config.pm
wget https://raw.githubusercontent.com/openresty/openresty/v${PACKAGE_VERSION}/t/000-sanity.t
```

  * Apply patch to file `$SOURCE_ROOT/openresty-1.19.9.1/t/Config.pm`

      ```bash
      cd $SOURCE_ROOT/openresty-1.19.9.1
      curl -o "Config.pm.diff"  $PATCH_URL/Config.pm.diff
      patch -l $SOURCE_ROOT/openresty-1.19.9.1/t/Config.pm Config.pm.diff
      ```

  * Revert the patch for `configure` file (RHEL 7.x and SLES 12 SP5 only)

      ```bash
      cd $SOURCE_ROOT/openresty-1.19.9.1
      curl -o "configure.diff" $PATCH_URL/configure.diff
      patch -l -R $SOURCE_ROOT/openresty-1.19.9.1/configure configure.diff
      ```

#### 6.3) Run test cases

```bash
cd $SOURCE_ROOT/openresty-1.19.9.1
prove -r t
```

### Step 7: Verify installed Openresty version

```bash
resty -V
resty -e 'print("hello, world")'
```

### References

<https://openresty.org/>
