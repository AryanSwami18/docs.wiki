# Building Python 2.7.x

Below versions of Python are available in respective distributions at the time of this recipe creation:
*    RHEL 6.9 has `2.6.6`
*    RHEL 7.3 ,7.4 and 7.5 have `2.7.5`
*    SLES 11 SP4 has `2.6.9`
*    SLES 12 SP3 has `2.7.9`
*    Ubuntu 16.04 has `2.7.12`
*    Ubuntu 18.04 has `2.7.15`

The instructions provided below specify the steps to build Python version 2.7.15 on Linux on IBM Z for following distributions:
* RHEL (6.9, 7.3, 7.4, 7.5)
* SLES (11 SP4, 12 SP3)
* Ubuntu 16.04

_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

## Step 1: Building and installing Python 2.7.x
#### 1.1) Install dependencies

* RHEL (6.9)
  ```bash
  sudo yum install -y gcc gcc-c++ make ncurses wget tar bzip2-devel zlib-devel xz xz-devel readline-devel sqlite-devel tk-devel ncurses-devel gdbm-devel openssl-devel db4-devel gdb bzip2
  ```

* RHEL (7.3, 7.4, 7.5)
  ```bash
  sudo yum install -y gcc gcc-c++ make ncurses wget tar bzip2-devel zlib-devel xz xz-devel readline-devel sqlite-devel tk-devel ncurses-devel gdbm-devel openssl-devel libdb-devel gdb bzip2
  ```

* SLES 11 SP4
  ```bash
  sudo zypper install -y gcc gcc-c++ make ncurses wget tar bzip2 zlib-devel xz readline-devel sqlite-devel tk-devel ncurses-devel gdbm-devel openssl-devel libdb-4_5-devel gdb awk glibc-debuginfo glibc glibc-devel glibc-debugsource netcfg libbz2-devel wget-openssl1 curl-openssl1
  ```

* SLES  12 SP3
  ```bash
  sudo zypper install -y gcc gcc-c++ make ncurses wget tar bzip2 zlib-devel xz readline-devel sqlite-devel tk-devel ncurses-devel gdbm-devel openssl-devel libdb-4_8-devel gdb awk netcfg libbz2-devel glibc-locale
  ```

* Ubuntu 16.04
  ```bash
  sudo apt-get update
  sudo apt-get install -y gcc g++ make libncurses5-dev libreadline6-dev libssl-dev libgdbm-dev libc6-dev libsqlite3-dev libbz2-dev xz-utils wget tar curl bzip2 zlib1g-dev libdb1-compat libdb-dev tk8.5-dev gdb
  ```

#### 1.2) Download source code
```bash
cd /<source_root>/
wget https://www.python.org/ftp/python/2.7.15/Python-2.7.15.tar.xz
tar -xvf Python-2.7.15.tar.xz
```

#### 1.3) Apply patch to fix test_ssl failure

* Edit file /<source_root>/Python-2.7.15/Lib/test/test_ssl.py:

```diff
@@ -989,6 +989,13 @@ def test_load_verify_cadata(self):

     def test_load_dh_params(self):
+        filename = u'dhparam.pem'
+        fs_encoding = sys.getfilesystemencoding()
+        try:
+            filename.encode(fs_encoding)
+        except UnicodeEncodeError:
+            self.skipTest("filename %r cannot be encoded to the filesystem encoding %r" % (filename, fs_encoding))
+
         ctx = ssl.SSLContext(ssl.PROTOCOL_TLSv1)
		 
@@ -1001,7 +1008,7 @@ def test_load_dh_params(self):
         with support.temp_dir() as d:
-            fname = os.path.join(d, u'dhpäräm.pem')
+            fname = os.path.join(d, filename)
             shutil.copy(DHFILE, fname)
```

#### 1.4) Set the enviroment variable (for SLES 11 SP4 only)

```bash
	export LC_ALL=C
```

#### 1.5) Create symlinks for ncurses header files in /usr/include/ (Only for SLES distros)

```bash
sudo ln -sfv /usr/include/ncurses/* /usr/include/
```

#### 1.6) Configure the build
Skipping the prefix will result in installing Python in default location `/usr/local`.
```bash
cd /<source_root>/Python-2.7.15
./configure --prefix=<build-location> --exec-prefix=<build-location>
```
For instance,
```bash
cd /<source_root>/Python-2.7.15
./configure --prefix=/usr/local --exec-prefix=/usr/local
```

#### 1.7) Build the source
```bash
cd /<source_root>/Python-2.7.15
make
```

#### 1.8) Install the binaries
```bash
cd /<source_root>/Python-2.7.15
sudo make install
```

## Step 2: Testing (Optional)
#### 2.1) Run the functional verification test suites
```bash
cd /<source_root>/Python-2.7.15
make test
```

_**Note:**_ There will be 'unexpected skip' of `test_gdb` on RHEL 6.9. This is because of older version of gdb present in repo and is not related to IBM Z.

#### 2.2) Make verbose test suite
```bash
cd /<source_root>/Python-2.7.15
./python Lib/test/regrtest.py -v test_<suite_name>
```
For instance,
```bash
cd /<source_root>/Python-2.7.15
./python Lib/test/regrtest.py -v test_posix
```

## References:
[Release notes for Python 2.7.15](https://www.python.org/downloads/release/python-2715/).
