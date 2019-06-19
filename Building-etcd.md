# Building etcd

Below versions of etcd are available in respective distributions at the time of creation of these build instructions:

*    Ubuntu 16.04 has `2.2.5`
*    Ubuntu 18.04 has `3.2.17`
*    Ubuntu 19.04 has `3.2.18`
*    RHEL (7.4, 7.6) have `3.2.26`
*    RHEL 7.5 has `3.2.22`

The instructions provided below specify the steps to build [etcd](https://coreos.com/etcd/) version 3.3.13 on Linux on IBM Z for following distributions:

*	RHEL (7.4, 7.5, 7.6)  
*	SLES (12 SP4, 15)
*	Ubuntu (16.04, 18.04, 19.04)  


_**General Notes:**_ 	 
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

1. Build using script

   If you want to build etcd using manual steps, go to STEP 2.

   Use the following commands to build etcd using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/etcd). Please make sure you have wget installed.
    
   ```
   wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/etcd/3.3.13/build_etcd.sh

   # Build etcd
   bash build_etcd.sh   [Provide -t option for executing build with tests]
   ```	
	
If the build completes successfully, go to STEP 8. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

 
2. Install the build dependencies
    ```
    export SOURCE_ROOT=/<source_root>/
    ```

    * RHEL (7.4, 7.5, 7.6) 
    ```
    sudo yum install curl git wget tar gcc which golang
    ```

    * SLES (12 SP4 , 15)
    ```
    sudo zypper install curl git wget tar gcc which
    
    ```
    * Ubuntu (16.04, 18.04, 19.04)
    ```
    sudo apt-get update
    sudo apt-get install git curl wget tar gcc golang-1.10
    export PATH=/usr/lib/go-1.10/bin:$PATH
    ```

3. Install GO 1.10+ locally and Set Environment Variables (For RHEL and SLES)

	```
	cd $SOURCE_ROOT
	wget https://storage.googleapis.com/golang/go1.10.3.linux-s390x.tar.gz
	chmod ugo+r go1.10.3.linux-s390x.tar.gz
	sudo tar -C /usr/local -xzf go1.10.3.linux-s390x.tar.gz
	export PATH=$PATH:/usr/local/go/bin
	sudo ln /usr/bin/gcc /usr/bin/s390x-linux-gnu-gcc
	```
   _**Note:**_ Make sure to set `GOROOT` environment variable to point to GO Installation directory. 
 
4. Get etcd source code from github

    ```
    cd $SOURCE_ROOT
    mkdir -p $SOURCE_ROOT/src/github.com/coreos
    cd $SOURCE_ROOT/src/github.com/coreos
    git clone http://github.com/coreos/etcd
    cd etcd
    git checkout v3.3.13
    ```
5. Set GOPATH and ETCD_DATA_DIR
   
    ```
    export GOPATH=$SOURCE_ROOT
    mkdir -p $SOURCE_ROOT/etcd_temp
    export ETCD_DATA_DIR=$SOURCE_ROOT/etcd_temp
    ```
    
6. Build etcd

    ```
    cd $SOURCE_ROOT/src/github.com/coreos/etcd
    ./build
    sudo cp $GOPATH/src/github.com/coreos/etcd/bin/etcd /usr/bin/
    ```
7. Execute test suite
   ```
    cd $SOURCE_ROOT/src/github.com/coreos/etcd
    PASSES='bom dep build unit' ./test
   ```
   
    _**Note:**_ Skipping execution of `fmt` target due to known issue. Please check [issue-10474](https://github.com/etcd-io/etcd/issues/10474#issuecomment-467176150) for more information.

8. Test etcd service

    ```
	export ETCD_UNSUPPORTED_ARCH=s390x
	etcd &
    ```  
    
    This will bring up `etcd` listening on port 2379 for client communication and on port 2380 for server-to-server communication.
 
    Next, let's set a single key, and then retrieve it:

    ```
    curl -L http://127.0.0.1:2379/v2/keys/mykey -XPUT -d value="this is awesome"
    curl -L http://127.0.0.1:2379/v2/keys/mykey
    ```

    You have successfully started etcd and written a key to the store.
 
### References:
https://coreos.com/etcd/