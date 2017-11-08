### Building Ceph

Below versions of ceph are available in respective distributions at the time of creation of these build instructions:

*    Ubuntu 16.04 & 17.04 have `10.2.7`

The instructions provided below specify the steps to build Ceph 10.2.7 on Linux on IBM Z for following distributions:
* RHEL 7.3  

_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

### Step 1: Install the Dependencies

  ```
  sudo yum install -y gcc git make
```       

### Step 2: Build following dependencies from source
  1. **fcgi**  

   ```
      cd /<source_root>/
      git clone https://github.com/LuaDist/fcgi
      cd fcgi
      ./configure --prefix=/usr && make && sudo make install
   ```

  2. **Additional dependencies**  
   ```
      sudo yum install -y wget make tar which libtool Cython python-config python-devel snappy-devel libblkid-devel libudev-devel expat-devel keyutils-libs-devel nss nss-devel fuse-devel.s390x fuse.s390x fuse-libs.s390x libaio-devel libatomic.s390x  libatomic-static.s390x gcc-c++ python-setuptools zlib-devel boost boost-devel openldap-devel gettext curl curl-devel openssl openssl-devel 

      sudo /usr/bin/easy_install pip
      sudo pip install virtualenv
   ```

  3. **leveldb**

   ```
      cd /<source_root>/
      git clone https://github.com/google/leveldb 
      cd leveldb
      git checkout v1.20
      make
      sudo cp out-shared/libleveldb.* /usr/lib/
      sudo cp -r include/leveldb /usr/local/include/
   ```

  4. **gperftools** 

   ```
      cd /<source_root>/
      git clone https://github.com/gperftools/gperftools 
      cd gperftools/ 
      git checkout gperftools-2.6.1
      ./autogen.sh
      ./configure
      make && sudo make install
   ```
 
  5. **xfsprogs**

   ```
      sudo yum install -y readline-devel readline
      cd /<source_root>/ 
      wget https://www.kernel.org/pub/linux/utils/fs/xfs/xfsprogs/xfsprogs-4.12.0.tar.xz 
      tar -xvf xfsprogs-4.12.0.tar.xz && cd xfsprogs-4.12.0 

      make DEBUG=-DNDEBUG INSTALL_USER=root INSTALL_GROUP=root LOCAL_CONFIGURE_OPTIONS="--enable-readline"
      sudo make PKG_DOC_DIR=/usr/share/doc/xfsprogs-4.12.0 install
      sudo make PKG_DOC_DIR=/usr/share/doc/xfsprogs-4.12.0 install-dev 

      sudo ln -sfv /xfsprogs-4.12.0/libhandle/.libs/libhandle.so.1 /usr/lib/libhandle.so
      sudo ln -s /usr/lib64/libhandle.la /usr/lib/libhandle.la
      sudo sed -i "s@libdir='/lib@libdir='/usr/lib@" /usr/lib/libhandle.la
   ```

  6. **libatomic_ops**

   ```
      cd /<source_root>/
      git clone https://github.com/ivmai/libatomic_ops
      cd libatomic_ops/ && git checkout v7.4.6 
      ./autogen.sh && ./configure LDFLAGS="-L/usr/lib -Wl,-rpath-link,/usr" --prefix=/usr 
      make && sudo make install
      export LD_LIBRARY_PATH=/usr/lib
   ```

### Step 3: Get Ceph source code

```
cd /<source_root>/
git clone https://github.com/ceph/ceph
cd ceph/
git checkout v10.2.7
git submodule update --init --recursive
```

Modify `/<source_root>/ceph/install-deps.sh` to remove step of adding fedora repositories

```diff
@@ -60,12 +60,12 @@ case $ID in
                 MAJOR_VERSION=$(lsb_release -rs | cut -f1 -d.)
                 if test $(lsb_release -si) = RedHatEnterpriseServer ; then
                     $SUDO yum install subscription-manager
-                    $SUDO subscription-manager repos --enable=rhel-$MAJOR_VERSION-server-optional-rpms
                 fi
-                $SUDO yum-config-manager --add-repo https://dl.fedoraproject.org/pub/epel/$MAJOR_VERSION/x86_64/
-                $SUDO yum install --nogpgcheck -y epel-release
-                $SUDO rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-EPEL-$MAJOR_VERSION
-                $SUDO rm -f /etc/yum.repos.d/dl.fedoraproject.org*
                 if test $(lsb_release -si) = CentOS -a $MAJOR_VERSION = 7 ; then
                     $SUDO yum-config-manager --enable cr
                 fi

```

Run `install-deps.sh`

```
sudo ./install-deps.sh
```

Modify file `/<source_root>/ceph/src/rocksdb/build_tools/build_detect_platform` to remove `-march=native` flag

```diff
@@ -359,7 +359,7 @@ if test "$USE_SSE"; then
# if Intel SSE instruction set is supported, set USE_SSE=1
COMMON_FLAGS="$COMMON_FLAGS -msse -msse4.2 "
elif test -z "$PORTABLE"; then
-  COMMON_FLAGS="$COMMON_FLAGS -march=native "
+  COMMON_FLAGS="$COMMON_FLAGS "
fi
```

### Step 4: Build and install Ceph

```
cd /<source_root>/ceph
./autogen.sh
./configure LDFLAGS="-L/usr/lib -Wl,-rpath-link,/usr/lib" --prefix=/usr --with-radosgw
make
sudo make install
```
_**Note:** While configuring --with-radosgw option is enabled to resolve a failing test related to `radosgw-admin` from `cli-tests` module._

### Step 5: Testing(Optional)

```
cd /<source_root>/ceph
make check
```
_**Note:** Few test cases may fail from `src/test/cli` module which get resolved on manually running `src/test/run-cli-tests` command._

### Step 6: Verify Ceph

```
ceph --version
ceph --help
```

_**Note:** `ceph --version` command should show installed Ceph version._  

### Step 7: Build ceph-deploy

```
cd /<source_root>/
git clone https://github.com/ceph/ceph-deploy
cd ceph-deploy
git checkout v1.5.39
./bootstrap
sudo cp /<source_root>/ceph-deploy/virtualenv/bin/ceph-deploy /usr/bin/
export LD_LIBRARY_PATH=/usr/lib  
```  

_**Note:** Set _PYTHONPATH_ to `/<source_root>/ceph/src/pybind/` if required._


### References  
http://ceph.com
http://docs.ceph.com/docs/master/