# Building Xerces-C 3.2.2

**Note:** These build instructions will not be maintained.

There are no specific plans for next 3.x release. For more details, click [here]( https://xerces.apache.org/xerces-c/releases_plan.html).

Below versions of Xerces-C are available in respective distributions at the time of creation of these build instructions:

*    RHEL (7.5, 7.6, 7.7) have `3.1.1`
*    SLES 12 SP4 have `3.1.1`
*    SLES (15, 15 SP1) has `3.1.4`
*    Ubuntu 16.04 have `3.1.3`
*    Ubuntu 18.04 has `3.2.0`
*    Ubuntu 19.04 has `3.2.2`  

The instructions provided below specify the steps to build Xerces-C 3.2.2 on Linux on IBM Z for the following distributions:
*   RHEL (6.10, 7.5, 7.6, 7.7, 8.0) 
*   SLES (12 SP4, 15, 15 SP1)
*   Ubuntu (16.04, 18.04) 

_**General Notes:**_ 	

* _When following the steps below please use a standard permission user unless otherwise specified._
	 
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Building and installing Xerces-C

### 1.1) Install dependencies
	
*   RHEL (6.10, 7.5, 7.6, 7.7, 8.0)

    ```shell
    sudo yum install git automake libtool make gcc-c++ tar
    ```
	
*   SLES (12 SP4, 15, 15 SP1)
	
    ```shell
    sudo zypper install libtool automake gcc-c++ make git tar
    ```
	
*   Ubuntu (16.04, 18.04)
	
    ```shell
    sudo apt-get update
    sudo apt-get install libtool automake g++ make git locales tar
    ```	

### 1.3) Download Xerces-C 3.2.2 source code

   ```shell
        cd /<source_root>/
        git clone git://github.com/apache/xerces-c.git 
        cd xerces-c
        git checkout Xerces-C_3_2_2
   ```
### 1.4) Set Environment variables
  * RHEL (6.10, 7.5, 7.6, 7.7, 8.0)
	
   ```shell
        export LANG='en_US.UTF-8'
        export LC_ALL='en_US.UTF-8'
   ``` 
	

  * SLES (12 SP4, 15, 15 SP1)

   ```shell
        export LANG='en_US.UTF-8'
        export LANGUAGE='en_US.UTF-8'
   ```
	
  * Ubuntu (16.04, 18.04)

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
