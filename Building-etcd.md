# Building etcd

Below versions of etcd are available in respective distributions at the time of creation of these build instructions:

*    Ubuntu 16.04 has `2.2.5`
*    Ubuntu 18.04 has `3.2.17`
*    Ubuntu 20.04 has `3.2.26`
*    RHEL (7.6, 7.7, 7.8) have `3.2.28`

The instructions provided below specify the steps to build [etcd](https://coreos.com/etcd/) version 3.4.9 on Linux on IBM Z for following distributions:

*	RHEL (7.6, 7.7, 7.8, 8.1, 8.2)
*	SLES (12 SP4, 12 SP5, 15 SP1)
*	Ubuntu (16.04, 18.04, 20.04)


_**General Notes:**_ 	 
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

1. Build using script

   If you want to build etcd using manual steps, go to STEP 2.

   Use the following commands to build etcd using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/etcd). Please make sure you have wget installed.
    
   ```
   wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/etcd/3.4.9/build_etcd.sh

   # Build etcd
   bash build_etcd.sh   [Provide -t option for executing build with tests]
   ```	
	
If the build completes successfully, go to STEP 8. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

 
2. Install the build dependencies
    ```bash
    export SOURCE_ROOT=/<source_root>/    
    ```

    * RHEL (7.6, 7.7, 7.8)
    ```bash
	    sudo yum install curl git wget tar gcc which 
    ```
	
    * RHEL (8.1, 8.2)
    ```bash
	    sudo yum install curl git wget tar gcc which golang 
    ```

    * SLES (12 SP4, 12 SP5, 15 SP1)
    ```bash
	    sudo zypper install curl git wget tar gcc which gzip
    ```
    
    * Ubuntu (16.04, 18.04)
    ```bash
	    sudo apt-get update
	    sudo apt-get install git curl wget tar gcc
    ```
	
    * Ubuntu 20.04
    ```bash
	    sudo apt-get update
	    sudo apt-get install git curl wget tar gcc golang
    ```
	
3. Install GO 1.13.8 locally and Set Environment Variable (Except Ubuntu 20.04, RHEL 8.x)
	```bash
	cd $SOURCE_ROOT
	wget https://dl.google.com/go/go1.13.8.linux-s390x.tar.gz
	chmod ugo+r go1.13.8.linux-s390x.tar.gz
	sudo tar -C /usr/local -xzf go1.13.8.linux-s390x.tar.gz
	export PATH=$PATH:/usr/local/go/bin
	sudo ln /usr/bin/gcc /usr/bin/s390x-linux-gnu-gcc (For RHEL and SLES only)
	``` 
 
4. Get etcd source code from github
    ```bash
    cd $SOURCE_ROOT
    mkdir -p $SOURCE_ROOT/src/github.com/coreos
    cd $SOURCE_ROOT/src/github.com/coreos
    git clone http://github.com/coreos/etcd
    cd etcd
    git checkout v3.4.9
    ```
5. Set GOPATH and ETCD_DATA_DIR   
    ```bash
    export GOPATH=$SOURCE_ROOT
    mkdir -p $SOURCE_ROOT/etcd_temp
    export ETCD_DATA_DIR=$SOURCE_ROOT/etcd_temp
    ```
    
6. Build etcd
    ```bash
    cd $SOURCE_ROOT/src/github.com/coreos/etcd
    ./build
    sudo cp $GOPATH/src/github.com/coreos/etcd/bin/etcd* /usr/bin/
    sudo mkdir /etc/etcd/
    sudo cp ${GOPATH}/src/github.com/coreos/etcd/etcd.conf.yml.sample  /etc/etcd/etcd.conf.yml
    ```
7. Execute test suite
   ```bash
    cd $SOURCE_ROOT/src/github.com/coreos/etcd
    unset CPU; unset ETCD_DATA_DIR; PASSES='bom dep build unit' ./test
   ```
   
    _**Note:**_ Test case `TestCorruptedBackupFileCheck` is based on test data `clientv3/snapshot/testdata/corrupted_backup.db` generated for little-endian hence can be ignored failure on s390x.  Please check [issue-11306](https://github.com/etcd-io/etcd/issues/11306) for more information. 

8. Test etcd service

    ```bash
	export ETCD_UNSUPPORTED_ARCH=s390x
	etcd &
    ```  
     Command to use with config file 
    ```bash
    etcd --config-file=/etc/etcd/etcd.conf.yml &
    ``` 
    This will bring up `etcd` listening on port 2379 for client communication and on port 2380 for server-to-server communication.
 
    Next, let's set a single key, and then retrieve it:

    ```bash
    etcdctl put mykey "this is awesome"
    etcdctl get mykey
    ```

    You have successfully started etcd and written a key to the store.
 
### References:
https://coreos.com/etcd/
