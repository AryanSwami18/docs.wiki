# Building htop

Below versions of htop are available in respective distributions at the time of the creation of these build instructions:

*    RHEL 8.x has `3.0.4` available in the EPEL
*    SLES 12 SP5 has `2.0.2-9.1`
*    SLES 15.x has `2.2.2`
*    Ubuntu 18.04 has `2.1.0`
*    Ubuntu 20.04 has `2.2.0`
*    Ubuntu 20.10 has `3.0.2`

The instructions provided below specify the steps to build htop v3.0.5 on Linux on IBM Z for following distributions:
*    RHEL (7.8, 7.9, 8.1, 8.2, 8.3)
*    SLES (12 SP5, 15 SP2)
*    Ubuntu (18.04, 20.04, 20.10)

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Build using script

If you want to build htop using manual steps, go to STEP 2.

Use the following commands to build htop using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Htop). Please make sure you have wget installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Htop/3.0.5/build_htop.sh

# Build htop
bash build_htop.sh
```
If the build completes successfully, go to STEP 7. In case of error, check logs for more details or go to STEP 2 to follow manual build steps.

### 2.   Install the dependencies 

* RHEL (7.8, 7.9)
    
  ```sh
   sudo yum install ncurses ncurses-devel gcc make wget tar automake
  ```
  
* RHEL (8.1, 8.2, 8.3)
    
  ```sh
   sudo yum install ncurses ncurses-devel gcc make wget tar automake
  ```

* SLES (12 SP5, 15 SP1, 15 SP2)
    
  ```sh
   sudo zypper install ncurses ncurses-devel gcc make wget tar awk automake
  ```

* Ubuntu (18.04, 20.04, 20.10)
    
  ```sh
   sudo apt-get install gcc make wget tar libncursesw5 libcunit1-ncurses libncursesw5-dev automake
  ```

### 3. Download and unpack the htop 3.0.2 source code
```
    cd /<source_root>/
    wget https://github.com/htop-dev/htop/archive/3.0.5.tar.gz
    tar xvzf 3.0.5.tar.gz
```
### 4. Configure and build htop-3.0.5
```
    cd /<source_root>/htop-3.0.5
    bash autogen.sh
    ./configure
    make
```

### 5. Install htop
```
    sudo  make install
```

### 6. Launch htop to monitor system
```
    htop 
```
  _**Note:** For a list of supported key commands see the manual page `man htop` on ubuntu._
  
### References:
* https://htop.dev/
