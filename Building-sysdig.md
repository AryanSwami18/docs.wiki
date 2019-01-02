# Building Sysdig

Below versions of Sysdig are available in respective distributions at the time of creation of these build instructions:
* Ubuntu 16.04 has `0.8.0`
* Ubuntu 18.04 has `0.19.1`

The instructions provided below specify the steps to build Sysdig version 0.24.1 on Linux on IBM Z for following distributions:
*    RHEL (7.4, 7.5, 7.6)
*    SLES (12 SP3, 15)
*    Ubuntu (16.04, 18.04)
 
_**General Notes:**_
* _When following the steps below please use a root user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

### 1) Install dependencies

  * RHEL (7.4, 7.5, 7.6)
    ```sh
    yum install wget tar gcc cmake gcc-c++ make lua-devel.s390x kernel-devel patch elfutils-libelf-devel.s390x elfutils-libelf-devel-static.s390x
    ```

  * SLES (12 SP3, 15)
    ```sh
    zypper install wget tar gcc cmake make gcc-c++ lua51 lua51-devel kernel-default-devel patch libelf-devel
    ```

  * Ubuntu (16.04, 18.04)
    ```sh
	apt-get update
    apt-get install wget tar gcc cmake g++ lua5.1 lua5.1-dev linux-headers patch libelf-dev
    ```

_**Note:** For linux headers, multiple versions might be present, user can select latest version to install._

### 2) Download source code
```sh
cd /<source_root>/
wget https://github.com/draios/sysdig/archive/0.24.1.tar.gz
tar -xvzf 0.24.1.tar.gz
cd sysdig-0.24.1
mkdir build
```

### 3) Configure Sysdig
```sh
cd /<source_root>/sysdig-0.24.1/build
cmake -DUSE_BUNDLED_LUAJIT=OFF ..
```

_**Note:**_
* _Make sure that the  installed kernel-devel and the kernel available on your system (which is used to build sysdig) are of same version. User can use below command to install kernel-devel with same version as of kernel available on system._
  * RHEL (7.4, 7.5, 7.6)
    ```sh
	   yum -y install kernel-devel-$(uname -r)
	```
  * Ubuntu (16.04, 18.04)
    ```sh
	   apt-get -y install linux-headers-$(uname -r)
	```
	
* _`kernel_directory` is the one available in `/lib/modules/`. In case no `kernel_directory` is present in `/lib/modules` then create directory in `/lib/modules/` using `mkdir <dirname>`, dirname name should match with one which is present in `/usr/src` (SLES/Ubuntu) or `/usr/src/kernels` (RHEL). Once kernel directory is created in `/lib/modules/` perform the below softlink:_

  * RHEL (7.4, 7.5, 7.6)
    ```sh
    ln -s /usr/src/kernels/<kernel_directory> /lib/modules/<kernel_directory>/build
    ```

  * SLES (12 SP3, 15) and Ubuntu (16.04, 18.04)
    ```sh
    ln -s /usr/src/<kernel_directory> /lib/modules/<kernel_directory>/build
    ```

### 4) Build and Install Sysdig
```sh
cd /<source_root>/sysdig-0.24.1/build/
make
make install
```

### 5) Insert Sysdig driver module
```sh
cd /<source_root>/sysdig-0.24.1/build/driver/
insmod sysdig-probe.ko
```

## Reference:
http://www.sysdig.org/
