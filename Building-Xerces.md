# Building Xerces-C 3.2.1

Below versions of Xerces-C are available in respective distributions at the time of creation of these build instructions:

*    RHEL (7.3, 7.4) have `3.1.1`
*    SLES 11 SP4  has `2.8.0`
*    SLES (12 SP2, 12SP3) have `3.1.1`
*    Ubuntu 16.04 have `3.1.3`
*    Ubuntu 17.10 has `3.1.4`
*    Ubuntu 18.04 has `3.2.0`

The instructions provided below specify the steps to build Xerces-C 3.2.1 on Linux on IBM Z for the following distributions:
*   RHEL (6.9, 7.3, 7.4) 
*   SLES (11 SP4, 12 SP2, 12 SP3)
*   Ubuntu (16.04, 17.10, 18.04) 

_**General Notes:**_ 	

* _When following the steps below please use a standard permission user unless otherwise specified._
	 
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Building and installing Xerces-C

### 1.1) Install dependencies
	
*   RHEL (6.9, 7.3, 7.4)

    ```shell
    sudo yum install git automake libtool make gcc-c++ tar
    ```
	
*   SLES 11 SP4
	
    ```shell
    sudo zypper install gcc-c++ make git wget m4 awk tar
    ```
	
*   SLES (12 SP2, 12 SP3)
	
    ```shell
    sudo zypper install libtool automake gcc-c++ make git tar
    ```
	
*   Ubuntu (16.04, 17.10, 18.04)
	
    ```shell
    sudo apt-get update
    sudo apt-get install libtool automake g++ make git locales tar
    ```	
    
   
### 1.2) Dependency Builds: libtool, autoconf, and automake - For SLES11 SP4 only 
_**Note:** These Dependency Builds for later/latest versions must be carried out in the order given in this recipe._

#### libtool 2.4.6
	 
   ```shell
        cd /<source_root>/
        wget http://ftpmirror.gnu.org/libtool/libtool-2.4.6.tar.gz
        tar -xvf libtool-2.4.6.tar.gz
        cd libtool-2.4.6
        ./configure
        make
        sudo make install
   ```
	
#### autoconf 2.69 

   ```shell
        cd /<source_root>/
        wget http://ftpmirror.gnu.org/autoconf/autoconf-2.69.tar.gz  
        tar -xvf autoconf-2.69.tar.gz  
        cd autoconf-2.69
        ./configure
        make
        sudo make install
        export PATH=/usr/local/bin/:$PATH
   ```

#### automake 1.15.1 

   ```shell
        cd /<source_root>/
        wget http://ftpmirror.gnu.org/automake/automake-1.15.1.tar.gz   
        tar -xvf automake-1.15.1.tar.gz   
        cd automake-1.15.1
        ./configure
        make
        sudo make install
   ```

### 1.3) Download Xerces-C 3.2.1 source code

   ```shell
        cd /<source_root>/
        git clone git://github.com/apache/xerces-c.git 
        cd xerces-c
        git checkout Xerces-C_3_2_1
   ```
### 1.4) Set Environment variables
  * RHEL (6.9, 7.3, 7.4)
	
   ```shell
        export LANG='en_US.UTF-8'
        export LC_ALL='en_US.UTF-8'
   ``` 
	

  * SLES (11 SP4, 12 SP2, 12 SP3)

   ```shell
        export LANG='en_US.UTF-8'
        export LANGUAGE='en_US.UTF-8'
   ```
	
  * Ubuntu (16.04, 17.10, 18.04)

   ```shell
        sudo locale-gen en_US en_US.UTF-8
        sudo dpkg-reconfigure locales  
        export LANG='en_US.UTF-8'
        export LANGUAGE='en_US.UTF-8'
   ```
	
### 1.5) Configure, make and install

   ```shell
        cd /<source_root>/xerces-c
        ./reconf
        ./configure
        make
        sudo make install    
   ```
## Step 2: Testing (optional)
   ```shell
        cd /<source_root>/xerces-c
        make check    
   ```

   It generates test-results.log,the output of smoketest which is compared with an expected results log under `./scripts/sanityTest_ExpectedResult.log`. If both match, it indicates that the testing passed.
	
   Under /usr/local/lib path you can find libs like libxerces-c-3.2.so, libxerces-c.a, libxerces-c.la, libxerces-c.so and directory pkgconfig. Under /usr/local/include/xercesc the following folders would be present
	`dom  framework  internal  parsers  sax  sax2  util  validators  xinclude`
	
	
### References:

https://xerces.apache.org/xerces-c/
