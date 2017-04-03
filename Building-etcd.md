<!---PACKAGE:etcd--->
<!---DISTRO:SLES 12.x:3.0.15--->
<!---DISTRO:RHEL 7.x:3.0.15--->
<!---DISTRO:Ubuntu 16.x:3.0.15--->

# Building etcd


The instructions provided below specify the steps to build [etcd](https://coreos.com/etcd/) version v3.1.2 on Linux on the IBM z Systems for following distributions:


*	RHEL (7.1, 7.2, 7.3)  
*	SLES (12, 12 SP1, 12 SP2)  
*	Ubuntu (16.04, 16.10)  


_**General Notes:**_ 	 
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

### Prerequisites
  * Go
  -- Instructions for building Go can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go-1.7).

### Building etcd
1. Install the build dependencies

    For RHEL (7.1, 7.2, 7.3) 
    ```shell
    sudo yum install curl git wget tar gcc which
    ```

    For SLES (12, 12 SP1, 12 SP2)
    ```shell
    sudo zypper install curl git wget tar gcc which
    
    ```
    For Ubuntu (16.04, 16.10)
    ```shell
    sudo apt-get update
    sudo apt-get install golang git curl
    ```
	
2. Get etcd v3.1.2 source code from github

    ```shell
    cd /<source_root>/
	mkdir -p /<source_root>/src/github.com/coreos
    cd /<source_root>/src/github.com/coreos
    git clone https://github.com/coreos/etcd
    cd etcd
    git checkout v3.1.2
    ```
3. Set GOPATH
   
    ```shell
	export GOPATH=/<source_root>/
	```
    
4. Check go version

    ```shell
    go version
    ```
5. Build etcd

    ```shell
    cd /<source_root>/src/github.com/coreos/etcd
    ./build
    ```
6. Execute test suite
   ```shell
    cd /<source_root>/src/github.com/coreos/etcd
    ./test
   ```


	
    _**Note:** Few test case failures seem intermittent and should pass on multiple run._

7. Test etcd service

    ```shell
    cd /<source_root>/src/github.com/coreos/etcd
    ./bin/etcd
    ```

    _**Note:** In case of error `etcdmain: etcd on unsupported platform without ETCD_UNSUPPORTED_ARCH=s390x set"`, set following environment variable and rerun the command:_
    
    ```shell
    export ETCD_UNSUPPORTED_ARCH=s390x
    ```
    This will bring up `etcd` listening on port 2379 for client communication and on port 2380 for server-to-server communication.
 
    Next, let's set a single key, and then retrieve it:

    ```shell
    curl -L http://127.0.0.1:2379/v2/keys/mykey -XPUT -d value="this is awesome"
    curl -L http://127.0.0.1:2379/v2/keys/mykey
    ```

    You have successfully started an etcd and written a key to the store.
 
### References:
https://coreos.com/etcd/
