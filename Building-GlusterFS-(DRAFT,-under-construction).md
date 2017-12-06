# Building GlusterFS 

Below versions of GlusterFS are available in respective distributions at the time of creation of these build instructions:
* Ubuntu 16.04 - `3.7.6`
* Ubuntu 17.04 - `3.8.7`
* Ubuntu 17.10 - `3.11.2`

The instructions provided below specify the steps to build GlusterFS 3.12.3 on Linux on IBM Z for following distributions:
* RHEL (7.1, 7.2, 7.3, 7.4)
* Ubuntu (16.04, 17.04, 17.10)

### _**General Note:**_
* _When following the steps below please use a super user unless otherwise specified_
* _A directory `/<source root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it_

## Building and Installing GlusterFS

### Step 1: Install the dependencies

* RHEL (7.1, 7.2, 7.3, 7.4)
  ```bash
  yum install wget git make gcc-c++ libaio-devel boost-devel expat-devel autoconf autoheader automake libtool flex bison openssl-devel libacl-devel sqlite-devel libxml2-devel python-devel python attr yajl nfs-utils xfsprogs popt-static sysvinit-tools psmisc bc
  ```
  
  * Building URCU
    ```bash
	cd /<source_root>/
    git clone git://git.liburcu.org/userspace-rcu.git
    cd userspace-rcu
    ./bootstrap 
    ./configure
    make
    make install
    ldconfig
    ```

  * Building thin-provisioning-tools
    ```bash
    cd /<source_root>/
    git clone https://github.com/jthornber/thin-provisioning-tools
    cd thin-provisioning-tools
    autoreconf
    ./configure
    make
    make install
    ```

* Ubuntu (16.04, 17.04, 17.10)
  ```bash
  apt-get update
  apt-get install make automake autoconf libtool flex bison pkg-config libssl-dev libxml2-dev python-dev libaio-dev libibverbs-dev librdmacm-dev libreadline-dev liblvm2-dev libglib2.0-dev liburcu-dev libcmocka-dev libsqlite3-dev libacl1-dev wget tar dbench git xfsprogs attr nfs-common yajl-tools sqlite3 libxml2-utils thin-provisioning-tools bc
  ```

### Step 2: Download , Configure and Build GlusterFS
* Download and configure source
  ```bash
  cd /<source_root>/
  git clone https://github.com/gluster/glusterfs
  cd glusterfs
  git checkout v3.12.3
  ./autogen.sh
  ./configure --enable-gnfs
  ```

* Update `rculist-extra.h` (**Only for RHEL**)
  ```bash
  rm contrib/userspace-rcu/rculist-extra.h
  cp /usr/local/include/urcu/rculist.h contrib/userspace-rcu/rculist-extra.h
  ```
  
* Build and install
  ```bash
  make
  make install
  ```

* Set environment variables
  ```bash
  export LD_LIBRARY_PATH=/usr/local/lib:$LD_LIBRARY_PATH
  ldconfig
  ```

### Step 3: Run the test cases (optional)

* Building dbench (**Only for RHEL**)
    ```bash
    cd /<source_root>/
    git clone https://github.com/sahlberg/dbench
    cd dbench
    ./autogen.sh
    ./configure
    make
    make install
    ```

* Run the test cases
  ```bash
  cd /<source_root>/glusterfs
  ./run-tests.sh
  ```

_**Note:** Additional information on GlusterFS test can be found [here](https://github.com/gluster/glusterfs/tree/master/tests#regression-tests-framework-for-glusterfs)._

### Step 4: Run the GlusterFS Daemon (Optional)
```bash
glusterd
```

### Step 5: Testing the GlusterFS volume (Optional)

Refer [Documentation](http://docs.gluster.org/en/latest/Quick-Start-Guide/Quickstart/#automatically-deploying-glusterfs-with-puppet-glustervagrant) for instructions.

## Reference
https://www.gluster.org/   
https://github.com/gluster/glusterfs   
http://docs.gluster.org/en/latest/Developer-guide/Building-GlusterFS/