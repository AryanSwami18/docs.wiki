# Building GlusterFS 

Below versions of GlusterFS are available in respective distributions at the time of creation of these build instructions:
* Ubuntu 16.04 - `3.7.0`

The instructions provided below specify the steps to build GlusterFS 3.10.6 on Linux on IBM Z for following distributions:
* RHEL (7.1, 7.2, 7.3, 7.4)
* Ubuntu (16.04, 17.04)

### _**General Note:**_
* _When following the steps below please use a super permission user unless otherwise specified_
* _A directory `/<source root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it_

## Building and Installing GlusterFS v3.10.6

### Step 1: Install the dependencies

* RHEL (7.1, 7.2, 7.3, 7.4)
  ```bash
  yum install wget git make autoconf autoheader automake libtool flex bison openssl-devel libacl-devel sqlite-devel libxml2-devel python-devel python
  ```
  
  * Building URCU
    ```bash
    git clone git://git.liburcu.org/userspace-rcu.git
    cd userspace-rcu
    ./bootstrap 
    ./configure
    make
    make install
    ldconfig
    ```

* Ubuntu (16.04, 17.04)
  ```bash
  apt-get update
  apt-get install make automake autoconf libtool flex bison pkg-config libssl-dev libxml2-dev python-dev libaio-dev libibverbs-dev librdmacm-dev libreadline-dev liblvm2-dev libglib2.0-dev liburcu-dev libcmocka-dev libsqlite3-dev libacl1-dev wget tar dbench git xfsprogs attr
  ```

### Step 2: Download , Configure and Build GlusterFS
* Download and configure source
  ```bash
  cd /<source_root>/
  wget https://github.com/gluster/glusterfs/archive/v3.10.6.tar.gz
  tar -xvzf v3.10.6.tar.gz
  cd  glusterfs-3.10.6
  ./autogen.sh
  ./configure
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


### Step 3: Run the GlusterFS Daemon
```bash
glusterd
```

### Step 4: Testing the GlusterFS volume (Optional)

Refer [this documentation](http://docs.gluster.org/en/latest/Quick-Start-Guide/Quickstart/#automatically-deploying-glusterfs-with-puppet-glustervagrant) for instructions.

## Reference
https://www.gluster.org/
