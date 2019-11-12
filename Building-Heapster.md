
# Building Heapster

Heapster version 1.5.3 is the final release and will no longer be maintained.
For more details, click [here](https://github.com/kubernetes-retired/heapster/). 

The instructions provided below specify the steps to build Heapster version 1.5.3 on Linux on IBM Z for the following distributions:

* RHEL (7.4, 7.5, 7.6)
* SLES (12 SP4, 15)
* Ubuntu (16.04, 18.04)

_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified_

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it_

#### Step 1: Install the Dependencies

* RHEL (7.4, 7.5, 7.6)

        sudo yum install -y git make wget gcc tar

* SLES (12 SP4, 15)

        sudo zypper install -y git make wget gcc tar

* Ubuntu (16.04, 18.04)

        sudo apt-get update
        sudo apt-get install -y git make tar wget gcc golang-1.9
        export PATH=/usr/lib/go-1.9/bin:$PATH

#### Step 2: Install GO 1.9+ (For RHEL/SLES)

```
cd /<source_root>/
wget https://storage.googleapis.com/golang/go1.9.2.linux-s390x.tar.gz
chmod ugo+r go1.9.2.linux-s390x.tar.gz
sudo tar -C /usr/local -xzf go1.9.2.linux-s390x.tar.gz
export PATH=$PATH:/usr/local/go/bin
cd /usr/bin
sudo ln gcc s390x-linux-gnu-gcc
```

#### Step 3: Build and install Heapster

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
        git checkout tags/v1.5.3


* Build Heapster

        cd /<source_root>/src/k8s.io/heapster
        make ARCH=s390x

* Run test cases(Optional)

        cd /<source_root>/src/k8s.io/heapster
        make test-unit test-unit-cov ARCH=s390x

#### References:  
https://github.com/kubernetes/heapster
