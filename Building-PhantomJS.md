# Building PhantomJS

Below versions of PhantomJS are available in respective distributions at the time of creation of these build instructions:

* Ubuntu (16.04, 16.10, 17.04, 17.10) has `2.1.1`

The instructions provided below specify the steps to build PhantomJS version 2.1.1 on Linux on IBM Z for the following distributions:

* RHEL (7.1, 7.2, 7.3, 7.4)
* SLES (12, 12 SP1, 12 SP2, 12 SP3)


### *General Notes:*
* When following the steps below please use a standard permission user unless otherwise specified.

* A directory `<source_root>` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it.

## Requirements 

### Hardware requirements
* **RAM:** at least 4GB (**Note:** this is critical, building will fail if the memory requirement is not met)
* **Disk space:** at least 3GB
* **CPU:** 1.8 GHz, 4 cores or more

**Note:** Building PhantomJS from source takes a long time (mainly due to thousands of files in the WebKit module). Estimated build time for a 4-core system is 30 minutes.

## Step 1: Building and Installing PhantomJS 
#### 1.1)  Install dependencies

* RHEL (7.1, 7.2, 7.3, 7.4)
 
  ```bash
     sudo yum -y install gcc gcc-c++ make flex bison gperf ruby openssl-devel freetype-devel fontconfig-devel libicu-devel sqlite-devel libpng-devel libjpeg-devel libXfont.s390x libXfont-devel.s390x xorg-x11-utils.s390x xorg-x11-font-utils.s390x tzdata.noarch tzdata-java.noarch xorg-x11-fonts-Type1.noarch  xorg-x11-font-utils.s390x python-setuptools git wget tar 
  ```
  * To install Python v2.7.9 see instructions [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Python-2.7.9)

* SLES (12, 12 SP1, 12 SP2)
   
  ```bash
     sudo zypper install -y gcc gcc-c++ make flex bison gperf ruby openssl-devel freetype-devel fontconfig-devel libicu-devel sqlite-devel libpng-devel libjpeg-devel python python-devel python-setuptools git xorg-x11-devel xorg-x11-essentials xorg-x11-fonts xorg-x11 xorg-x11-util-devel libXfont-devel libXfont1 python-pytz
  ```

* SLES 12 SP3
   
  ```bash
     sudo zypper install python=2.7.9
     sudo zypper install -y gcc gcc-c++ make flex bison gperf ruby openssl-devel freetype-devel fontconfig-devel libicu-devel sqlite-devel libpng-devel libjpeg-devel python-setuptools git xorg-x11-devel xorg-x11-essentials xorg-x11-fonts xorg-x11 xorg-x11-util-devel libXfont-devel libXfont1 python-pytz
  ```

* Install `argparse` module (RHEL, SLES)
    ```bash
      sudo easy_install argparse
    ```
**Note:** Python version 2.7.9 is required for running test suite.

#### 1.2) Retrieve PhantomJS source code
    
   ```bash
      cd /<source_root>/     
      git clone git://github.com/ariya/phantomjs.git
      cd phantomjs
      git checkout 2.1.1
   ```
   
#### 1.3) Compile and Link

   ```bash
      python build.py
   ``` 
   
   **Note:** Building process will take some time. Once it is completed, the executable will be available under the `<source_root>/phantomjs/bin` subdirectory

## Step 2: Testing (Optional)

#### 2.1) Run built-in test suite

   ```bash
      cd <source_root>/phantomjs/test
      python run-tests.py
   ```

#### 2.2) Test result

   ```bash
      203 passed
      4 passed unexpectedly
      12 failed as expected
      2 skipped
   ```

**Note**:The built-in test suite was run in a x86 machine as comparison, which shows the same test result.

## Reference
1. [PhantomJS Build Information](http://phantomjs.org/build.html)