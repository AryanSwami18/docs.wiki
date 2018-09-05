# Building DPDK

The DRAFT instructions provided below specify the steps to build [DPDK](https://www.dpdk.org/) version 18.05 on Linux on IBM Z for following distributions:

*   Ubuntu 18.04


_**General Notes:**_ 	 
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._


1. Install the build dependencies

    * Ubuntu 18.04
    ```shell
        sudo apt-get update
        sudo apt-get install git build-essential make gcc gcc-multilib libnuma-dev python python-pip
        sudo apt-get install linux-headers-`uname -r`
        pip install pexpect
    ```

2. Build DPDK

    ```shell
    cd /<source_root>/
    git clone https://github.com/linux-on-ibm-z/dpdk.git
    cd dpdk
    git checkout s390x
    make install DESTDIR=/<source_root>/dpdk-install T=s390x-native-linuxapp-gcc
    ```

3. Run test cases (optional)

   ```shell
    echo 1024 > /sys/devices/system/node/node0/hugepages/hugepages-1024kB/nr_hugepages
    mkdir /mnt/huge
    mount -t hugetlbfs nodev /mnt/huge
    cd /<source_root>/dpdk/s390x-native-linuxapp-gcc
    make test
   ```


### References:
http://doc.dpdk.org/guides/linux_gsg/sys_reqs.html

http://doc.dpdk.org/guides/linux_gsg/build_dpdk.html
