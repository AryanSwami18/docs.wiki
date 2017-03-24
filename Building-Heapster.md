<!---PACKAGE:Heapster--->
<!---DISTRO:SLES 12.x:1.3.0--->
<!---DISTRO:RHEL 7.x:1.3.0--->
<!---DISTRO:Ubuntu 16.x:1.3.0--->

# Building Heapster

The instructions provided below specify the steps to build Heapster version 1.3.0 on IBM z Systems for following distributions:

* RHEL 7.1, 7.2, 7.3
* SLES 12, 12 SP1, 12 SP2
* Ubuntu 16.04, 16.10

### Prerequisites
  * Go (RHEL 7.1, 7.2, 7.3, SLES 12, 12 SP1, 12 SP2 and Ubuntu 16.04, 16.10)
  -- Instructions for building Go can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go-1.7)

_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified_

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it_

#### Step 1: Install the Dependencies

* RHEL 7.1, 7.2, 7.3

        sudo yum install -y git make wget gcc tar

* SLES 12, 12 SP1, 12 SP2

        sudo zypper install -y git make wget gcc tar

* Ubuntu 16.04, 16.10

		sudo apt-get install -y golang git make tar wget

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
        git checkout tags/v1.3.0


* Build Heapster

        cd /<source_root>/src/k8s.io/heapster
        make ARCH=s390x

* Run test cases(Optional)

        cd /<source_root>/src/k8s.io/heapster
        make test-unit test-unit-cov ARCH=s390x

#### References:  
https://github.com/kubernetes/heapster
