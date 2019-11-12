## Building UCARP

UCARP version 1.5.2 is the final release and will no longer be maintained. For more details, click [here]( https://github.com/jedisct1/UCarp).

Below versions of UCARP are available in respective distributions at the time creation of these build instructions:

*    Ubuntu (16.04, 18.04, 19.04) has `1.5.2`


The instructions provided below specify the steps to build UCARP version 1.5.2 on Linux on IBM Z for the following distributions:
*	RHEL (7.4, 7.5, 7.6)
*	SLES (12 SP4, 15)

More information on UCARP is available at http://ucarp.org and the source code can be downloaded from https://github.com/jedisct1/UCarp.git .

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

## Building UCARP

#### Step 1: Install the Dependencies


* RHEL (7.4, 7.5, 7.6)
  ```shell
  sudo yum install -y git libpcap.s390x libpcap-devel.s390x make gcc wget tar
  ```
  
* SLES (12 SP4, 15)
  ```shell
  sudo zypper install -y git make wget tar gcc libpcap.s390x libpcap-devel.s390x
  ```

#### Step 2: Download and Install UCARP

 * Download UCARP binary

        cd /<source_root>/
        wget https://download.pureftpd.org/pub/ucarp/ucarp-1.5.2.tar.gz
        tar -xvf ucarp-1.5.2.tar.gz


* Install UCARP

        cd ucarp-1.5.2
        ./configure
        make ARCH=s390x install-strip

* Verify UCARP

        /usr/local/sbin/ucarp -h


### _[Optional]_ Clean up

Remove the ` /<source_root>/` directory to tidy up.

```shell
cd /<source_root>/
cd ..
sudo rm -rf /<source_root>/
```

### References:

https://github.com/jedisct1/UCarp.git