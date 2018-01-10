
# Building Heapster

The instructions provided below specify the steps to build Heapster version 1.5.0 on Linux on IBM Z for the following distributions:

* RHEL (7.1, 7.2, 7.3, 7.4)
* SLES (12, 12 SP1, 12 SP2, 12 SP3)
* Ubuntu (16.04, 17.04, 17.10)

### Prerequisites
  * Go ( Only for RHEL and SLES )
  -- Instructions for building Go can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go)

_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified_

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it_

#### Step 1: Install the Dependencies

* RHEL (7.1, 7.2, 7.3, 7.4)

        sudo yum install -y git make wget gcc tar

* SLES (12, 12 SP1, 12 SP2, 12 SP3)

        sudo zypper install -y git make wget gcc tar

* Ubuntu (16.04, 17.04, 17.10)    

        sudo apt-get install -y git make tar wget gcc golang-1.9
        export PATH=/usr/lib/go-1.9/bin:$PATH
		

#### Step 2: Build and install Heapster

 * Setup Environment variable and source folder to build the package

        export GOPATH=/<source_root>/
        export PATH=$GOPATH/bin:$PATH
        mkdir -p /<source_root>/src/k8s.io/

 * Install godep

        go get github.com/tools/godep

 * Download Heapster source code

        cd /<source_root>/src/k8s.io/
        git clone https://github.com/kubernetes/heapster.git
        cd heapster
        git checkout tags/v1.5.0


* Build Heapster

        cd /<source_root>/src/k8s.io/heapster
        make ARCH=s390x

* Run test cases(Optional)

        cd /<source_root>/src/k8s.io/heapster
        make test-unit test-unit-cov ARCH=s390x

#### References:  
https://github.com/kubernetes/heapster
