# Building Hiredis

Below versions of Hiredis are available in respective distributions at the time of creation of these build instructions:
*    SLES (15 SP1, 15 SP2) has `0.13.3-bp152.3.22`

The DRAFT instructions provided below specify the steps to build [Hiredis](https://github.com/redis/hiredis) version 1.0.0 on Linux on IBM Z for following distributions:  

*    RHEL (7.6, 7.7, 7.8, 8.1, 8.2)
*    SLES (12 SP5, 15 SP1, 15 SP2)
*    Ubuntu (18.04, 20.04)

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._


## Step 1: Build and Install Hiredis 

### 1.1) Install dependencies
```
export SOURCE_ROOT=/<source_root>/
```

*    RHEL (7.6, 7.7, 7.8, 8.1, 8.2)
     ```shell
     sudo yum install -y git gcc make openssl-devel
     ```

*    SLES (12 SP5)
     ```shell
     sudo zypper install -y git gcc make openssl-devel
     ```

*    SLES (15 SP1, 15 SP2)
     ```shell
     sudo zypper install -y git gcc make openssl-devel gawk
     ```
    
*    Ubuntu (18.04, 20.04)
     ```shell
     sudo apt-get update
     sudo apt-get install -y git gcc g++ make libssl-dev

     ```

### 1.2) Build Hiredis
    ```shell
    cd $SOURCE_ROOT
    git clone https://github.com/redis/hiredis.git
    cd hiredis/
    git checkout v1.0.0
    make USE_SSL=1
    ```

## Step 2: Test Hiredis (Optional)

```shell
cd $SOURCE_ROOT/hiredis
./hiredis-test
```

### References:
[Hiredis Source Code](https://github.com/redis/hiredis)  
