# Building Hiredis

Below versions of Hiredis are available in respective distributions at the time of creation of these build instructions:
*    SLES 15 SP1 has  `0.13.3-bp151.3.1`
*    SLES 15 SP2 has `0.13.3-bp152.3.22`

The DRAFT instructions provided below specify the steps to build [Hiredis](https://github.com/redis/hiredis) version 1.0.0 on Linux on IBM Z for following distributions:  

*    RHEL (7.6, 7.7, 7.8, 8.1, 8.2)
*    SLES (12 SP5, 15 SP1, 15 SP2)
*    Ubuntu (18.04, 20.04)

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._


## Step 1: Build and Install Hiredis 
### 1.1) Build using script

If you want to build Hiredis using manual steps, go to STEP 1.2.

Use the following commands to build Hiredis using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Hiredis). Please make sure you have wget installed.

```
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Hiredis/1.0.0/build_hiredis.sh

# Build Hiredis
bash build_hiredis.sh   [Provide -t option for executing build with tests]
```	

In case of error, check `logs` for more details or go to STEP 1.2 to follow manual build steps.

### 1.2) Install dependencies
```
export SOURCE_ROOT=/<source_root>/
```

*    RHEL (7.6, 7.7, 7.8, 8.1, 8.2)
     ```shell
     sudo yum install -y git gcc make openssl-devel
     ```

*    SLES (12 SP5)
     ```shell
     sudo zypper install -y git gcc make libopenssl-devel
     ```

*    SLES (15 SP1, 15 SP2)
     ```shell
     sudo zypper install -y git gcc make libopenssl-devel gawk
     ```
    
*    Ubuntu (18.04, 20.04)
     ```shell
     sudo apt-get update
     sudo apt-get install -y git gcc g++ make libssl-dev

     ```

### 1.3) Build Hiredis
```shell
    cd $SOURCE_ROOT
    git clone https://github.com/redis/hiredis.git
    cd hiredis/
    git checkout v1.0.0
    make USE_SSL=1
```

## Step 2: Test Hiredis (Optional)
_**Note:**_ 
* Redis server should be running on port 6379, to run hiredis tests. If not, tests will fail with `Connection error: Connection refused`.Tests are executed against Unix socket connection as well, hence start the server with `--unixsocket /tmp/redis.sock` to listen on a unix socket.* 
* Steps to install redis server can be found [here](https://redis.io/topics/quickstart). GCC v7.5.0 is needed for building redis server on RHEL7.x and SLES 12-SP5.

```shell
cd $SOURCE_ROOT/hiredis
./hiredis-test
```

### References:
https://redislabs.com/lp/hiredis/
