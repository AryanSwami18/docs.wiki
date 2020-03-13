# Building PhantomJS

**Note:** These build instructions will not be maintained.

PhantomJS version 2.1.1 is the final release since the project has been archived. For more details, click [here]( https://github.com/ariya/phantomjs/issues/15344).

Below versions of PhantomJS are available in respective distributions at the time of creation of these build instructions:

* Ubuntu (16.04, 18.04, 19.10) has `2.1.1`

The instructions provided below specify the steps to build PhantomJS version 2.1.1 on Linux on IBM Z for the following distributions:

* RHEL (7.5, 7.6, 7.7, 8.0)
* SLES (12 SP4, 15 SP1)

## *General Notes:*

* When following the steps below please use a standard permission user unless otherwise specified.
* A directory `<source_root>` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it.

## Requirements

### Hardware requirements

* **RAM:** at least 4GB (**Note:** this is critical, building will fail if the memory requirement is not met)
* **Disk space:** at least 3GB
* **CPU:** 1.8 GHz, 4 cores or more

**Note:** Building PhantomJS from source takes a long time (mainly due to thousands of files in the WebKit module). Estimated build time for a 4-core system is 30 minutes.

## Step 1: Building and Installing PhantomJS

### 1.1) Build using script

   If you want to build PhantomJS using manual steps, go to STEP 1.2.

   Use the following commands to build PhantomJS using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/PhantomJS). Please make sure you have wget installed.

   ```shell
   wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/PhantomJS/build_phantomjs.sh

   # Build PhantomJS
   bash build_phantomjs.sh   [Provide -t option for executing build with tests]
   ```

If the build completes successfully, go to STEP 1.6. In case of error, check `logs` for more details or go to STEP 1.2 to follow manual build steps.

### 1.2)  Install dependencies

  ```bash
  export SOURCE_ROOT=/<source_root>/
  ```  
  
* RHEL (7.5, 7.6, 7.7)

  ```bash
  sudo yum -y install gcc gcc-c++ make flex bison gperf ruby openssl-devel freetype-devel fontconfig-devel libicu-devel sqlite-devel libpng-devel libjpeg-devel libXfont.s390x libXfont-devel.s390x xorg-x11-utils.s390x xorg-x11-font-utils.s390x tzdata.noarch tzdata-java.noarch xorg-x11-fonts-Type1.noarch xorg-x11-font-utils.s390x python python-setuptools git wget tar
  ```

* RHEL 8.0

  ```bash
  sudo yum -y install gcc gcc-c++ make flex bison ruby openssl-devel freetype-devel fontconfig-devel libicu-devel sqlite-devel libpng-devel libjpeg-devel xorg-x11-utils.s390x xorg-x11-font-utils.s390x tzdata.noarch tzdata-java.noarch xorg-x11-fonts-Type1.noarch xorg-x11-font-utils.s390x python2 python2-setuptools git wget tar
  ```

  * Build and install gperf

    ```bash
    cd $SOURCE_ROOT
    wget http://ftp.gnu.org/pub/gnu/gperf/gperf-3.1.tar.gz
    tar xvf gperf-3.1.tar.gz
    cd gperf-3.1
    ./configure
    make
    sudo make install
    ```

  * Build OpenSSL 1.0.2
  
    ```bash
    cd $SOURCE_ROOT
    git clone git://github.com/openssl/openssl.git
    cd openssl
    git checkout OpenSSL_1_0_2l
    ./config --prefix=/usr --openssldir=/usr/local/openssl shared
    make
    sudo make install
    ```

  * Set python alias

    ```bash
    sudo ln -sf /usr/bin/python2 /usr/bin/python
    ```

* SLES 12 SP4

  ```bash
  sudo zypper install -y gcc gcc-c++ make flex bison gperf ruby openssl-devel freetype-devel fontconfig-devel libicu-devel sqlite-devel libpng-devel libjpeg-devel git xorg-x11-devel xorg-x11-essentials xorg-x11-fonts xorg-x11 xorg-x11-util-devel libXfont-devel libXfont1 python python-setuptools
  ```
  
* SLES 15 SP1

  ```bash
  sudo zypper install -y gcc gcc-c++ make flex bison gperf ruby freetype2-devel fontconfig-devel libicu-devel sqlite3-devel libpng16-compat-devel libjpeg8-devel python2 python2-setuptools git xorg-x11-devel xorg-x11-essentials xorg-x11-fonts xorg-x11 xorg-x11-util-devel libXfont-devel libXfont1 autoconf automake libtool wget
  ```

  * Build OpenSSL 1.0.2
  
    ```bash
    cd $SOURCE_ROOT
    git clone git://github.com/openssl/openssl.git
    cd openssl
    git checkout OpenSSL_1_0_2l
    ./config --prefix=/usr --openssldir=/usr/local/openssl shared
    make
    sudo make install
    ```

  * Build cURL 7.52.1

    ```bash
    cd $SOURCE_ROOT
    git clone git://github.com/curl/curl.git
    cd curl
    git checkout curl-7_52_1
    ./buildconf 
    ./configure --prefix=/usr/local --with-ssl --disable-shared
    make && sudo make install
    export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/lib64
    export PATH=/usr/local/bin:$PATH
    ```

  * Generate ca-bundle.crt for curl

    ```bash
    echo insecure >> $HOME/.curlrc
    wget https://raw.githubusercontent.com/curl/curl/curl-7_53_0/lib/mk-ca-bundle.pl
    perl mk-ca-bundle.pl -k
    export SSL_CERT_FILE=`pwd`/ca-bundle.crt
    rm $HOME/.curlrc
    ```

    **Note:** The changes from OpenSSL 1.0.x to 1.1.x has broken Qt5 which PhantomJS relies on. SLES 15 and SLES 15 SP1 comes with OpenSSL 1.1.0 so to successfully build PhantomJS, we will need    to replace with OpenSSL 1.0.x. References to the OpenSSL changes are [here](https://wiki.openssl.org/index.php/OpenSSL_1.1.0_Changes).

### 1.3) Retrieve PhantomJS source code

```bash
cd $SOURCE_ROOT
git clone git://github.com/ariya/phantomjs.git
cd phantomjs
git checkout 2.1.1
git submodule init
git submodule update
```

### 1.4) Edit `$SOURCE_ROOT/phantomjs/src/qt/qtwebkit/Source/JavaScriptCore/API/JSStringRef.h` (Only for SLES 15 SP1 and RHEL 8.0)

```diff
@@ -27,6 +27,7 @@
 #define JSStringRef_h

 #include <JavaScriptCore/JSValueRef.h>
+#include <uchar.h>

 #ifndef __cplusplus
 #include <stdbool.h>
@@ -43,7 +44,7 @@
 @typedef JSChar
 @abstract A Unicode character.
 */
-    typedef unsigned short JSChar;
+    typedef char16_t JSChar;
 #else
    typedef wchar_t JSChar;
 #endif
```

### 1.5) Edit $SOURCE_ROOT/phantomjs/build.py (Only for RHEL 8.0)

```diff
@@ -199,7 +199,8 @@ class PhantomJSBuilder(object):
                 "-no-evdev",
                 "-no-pulseaudio",
                 "-no-alsa",
-                "-no-feature-PRINTPREVIEWWIDGET"
+                "-no-feature-PRINTPREVIEWWIDGET",
+                "-no-pch"
             ]

             if self.options.silent:
```

**Note**: [Here](https://bugs.webkit.org/show_bug.cgi?id=101179) is an explanation of the bug that happens with SLES 15 SP1 and RHEL 8.0. References for the patch are [here](https://bugs.gentoo.org/621532#c37).

### 1.6) Compile and Link

```bash
python build.py
```

* Copy Phantomjs to /usr/bin

  ```bash
  sudo cp "$SOURCE_ROOT/phantomjs/bin/phantomjs" /usr/bin/
  ```

#### 1.7) Run Phantomjs

```bash
phantomjs &
```

## Step 2: Testing (Optional)

### 2.1) Run built-in test suite

```bash
cd $SOURCE_ROOT/phantomjs/test
python run-tests.py
```

### 2.2) Test result

```bash
203 passed
4 passed unexpectedly
12 failed as expected
2 skipped
```

**Note**: The built-in test suite was run in a x86 machine as comparison, which shows the same test result.

## Reference

1. [PhantomJS Build Information](http://phantomjs.org/build.html)
