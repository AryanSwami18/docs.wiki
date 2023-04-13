# Building librdkafka

Below versions of librdkafka are available in respective distributions at the time of creation of these build instructions:

*   RHEL 7.8, 7.9 has `0.11.4-1.el7`
*   RHEL 8.4, 8.6, 8.7 has `0.11.4-3.el8`
*   RHEL 9.0, 9.1 has `1.6.1-102.el9`
*   Ubuntu 18.04 has `0.11.3-1build1`
*   Ubuntu 22.04, 22.10 has `1.8.0-1build1`
*   Ubuntu 20.04 has `1.2.1-1ubuntu1`
*   SLES 12 SP5, 15 SP4 has `0.11.6-1.3.1`

The instructions provided below specify the steps to build librdkafka version 2.0.2 on Linux on IBM Z for following distributions:
*   RHEL (7.8, 7.9, 8.4, 8.6, 8.7, 9.0, 9.1)
*   SLES (12 SP5, 15 SP4)
*   Ubuntu (18.04, 20.04, 22.04, 22.10)

_**General Notes:**_ 	 
*   _When following the steps below please use a standard permission user unless otherwise specified._
*   _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._ 

## Step 1: Build and Install librdkafka 

#### 1.1) Build using script

If you want to build librdkafka using manual steps, go to STEP 1.2.

Use the following commands to build librdkafka using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/librdkafka). Please make sure you have wget installed.

```
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/librdkafka/2.0.2/build_librdkafka.sh

# Build librdkafka
bash build_librdkafka.sh   [Provide -t option for executing build with tests]
```	

If the build completes successfully, go to STEP 2. In case of error, check `logs` for more details or go to STEP 1.2 to follow manual build steps.

#### 1.2) Install the build dependencies
```
export SOURCE_ROOT=/<source_root>/
```
 
*   RHEL (7.8, 7.9, 8.4, 8.6, 8.7, 9.0, 9.1)
	
    ```
    sudo yum update
    sudo yum install -y git openssl-devel cyrus-sasl-devel python3
    sudo yum groupinstall "Development Tools"
    ```
  
*   SLES (12 SP5, 15 SP4)
    
    ```bash
    sudo zypper update
    sudo zypper install -y binutils gcc make libz1 zlib-devel git gcc-c++ openssl-devel
    ```

*   Ubuntu (18.04, 20.04, 22.04, 22.10)
    
    ```bash
    sudo apt-get update
    sudo apt-get install -y git build-essential make zlib1g-dev libpthread-stubs0-dev libssl-dev libsasl2-dev libzstd-dev libcurl4-openssl-dev
    ```

#### 1.3) Download, configure and install librdkafka

*   Download source
	```bash
	cd $SOURCE_ROOT
	git clone  https://github.com/edenhill/librdkafka.git
	cd librdkafka/
	git checkout v2.0.2
	```

*   Configure
	```bash
	./configure --install-deps
	```

*   Build and install
    ```bash
	make
	sudo make install
    ```

## Step 2: Testing
#### 2.1) Run the unit and integration tests (Optional)

```
cd $SOURCE_ROOT/librdkafka
make -C tests run_local_quick
```
 
## References:
[https://github.com/confluentinc/librdkafka#documentation)
