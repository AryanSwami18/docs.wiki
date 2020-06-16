# Building Weave

The instructions provided below specify the steps to build [Weave](https://github.com/weaveworks/weave) version 2.6.4 on Linux on IBM Z for following distributions:
*    RHEL (7.6, 7.7, 7.8, 8.1, 8.2)
*    SLES (12 SP4, 12 SP5, 15 SP1)
*    Ubuntu (16.04, 18.04, 20.04)


_**General Notes:**_ 	 
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

* _Docker-ce versions between 17.06 and 18.02 have a known [issue](https://github.com/docker/for-linux/issues/238) on IBM Z. This has been fixed in version 18.03, refer to docker release [link](https://github.com/docker/docker-ce/releases) for most up to date information on which another version might contain this fix._

## Step 1: Install dependencies 

* RHEL (7.6, 7.7, 7.8, 8.1, 8.2)
   ```shell
   sudo yum install git wget tar gcc make flex glibc-static.s390x patch.s390x byacc.s390x iptables-devel.s390x iptables-utils.s390x iptables.s390x 
   ```
  
* SLES (12 SP4, 12 SP5, 15 SP1)
   ```shell
   sudo zypper install docker tar gcc git wget make flex glibc-devel-static patch bison
    ```
      
* Ubuntu (16.04, 18.04, 20.04)
   ```shell
   sudo apt-get update
   sudo apt-get install tar gcc git wget make libpcap-dev patch
   ```
* Docker packages are provided for SLES, Ubuntu and RHEL (7.5 or higher) in their respective repositories. Instructions for installing Docker on RHEL(7.3) can be found [here](http://www.ibm.com/developerworks/linux/linux390/docker.html). You may use the same instructions for RHEL (7.6, 7.7, 7.8, 8.1, 8.2) as the binaries are expected to be compatible. More information about Docker CE can be found [here](https://docs.docker.com/install/).  

## Step 2: Install Go
* RHEL (8.1, 8.2)
   ```shell
   sudo yum install golang
   ```
    
* SLES (15 SP1)
   ```shell
   sudo zypper install go1.14
   export PATH=/usr/lib64/go/1.14/bin:$PATH
   ```
    
* Ubuntu (20.04)
   ```shell
   sudo apt-get install golang
   ```
   
* RHEL (7.6, 7.7, 7.8), SLES (12 SP4, 12 SP5), Ubuntu (16.04, 18.04)

   Instructions for building Go can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go).

## Step 3: Build Weave
* Build libpcap (RHEL/SLES):
   ```shell
   export GOPATH=/<source_root>/
   cd $GOPATH
   wget http://www.tcpdump.org/release/libpcap-1.5.3.tar.gz
   tar -xzvf libpcap-1.5.3.tar.gz
   cd libpcap-1.5.3
   ./configure
   make
   sudo make install
   sudo ln -s /usr/local/lib/libpcap.so /usr/lib64/libpcap.so.1
   ```

* Build
   ```shell
   git clone https://github.com/weaveworks/weave.git $GOPATH/src/github.com/weaveworks/weave
   cd $GOPATH/src/github.com/weaveworks/weave
   git checkout v2.6.4
   cd $GOPATH/src/github.com/weaveworks/weave
   make BUILD_IN_CONTAINER=false ARCH=s390x
   ```
  As part of build process following images can be seen:
   ```bash
   weaveworks/weave-s390x:latest
   weaveworks/weaveexec-s390x:latest
   weaveworks/weave-kube-s390x:latest
   weaveworks/weave-npc-s390x:latest
   weaveworks/weavedb:latest
   weaveworks/network-tester:latest
   ```

## Step 3: Run UnitTest (Optional)
   ```shell
       cd $GOPATH/src/github.com/weaveworks/weave
       make BUILD_IN_CONTAINER=false tests
   ```
 
## Step 4: Launch Weave Net

   ```shell
       export PATH=$GOPATH/src/github.com/weaveworks/weave:$PATH
       docker tag weaveworks/weave-s390x weaveworks/weave
       docker tag weaveworks/weaveexec-s390x weaveworks/weaveexec
       docker tag weaveworks/weave-kube-s390x weaveworks/weave-kube
       docker tag weaveworks/weave-npc-s390x weaveworks/weave-npc
       weave launch
   ```
  _**Note:**_ _Further information on launching weave net can be found [here](https://www.weave.works/docs/net/latest/install/using-weave/)_
    
### References:
https://github.com/weaveworks/weave/
