
# Building CFSSL

Below versions of CFSSL are available in respective distributions at the time of creation of these build instructions:

* Ubuntu 17.10 has `1.2.0`
* Ubuntu 18.04 has `1.2.0`

The instructions provided below specify the steps to build CFSSL version 1.3.1 on Linux on IBM Z for the following distributions:

* RHEL (7.3, 7.4)
* SLES (12 SP2, 12 SP3)
* Ubuntu (16.04, 17.10, 18.04)

### Prerequisites
  * Go ( Only for RHEL and SLES )
  -- Instructions for installing Go can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go)

_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified_

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it_

#### Step 1: Install the Dependencies

* RHEL (7.3, 7.4)

        sudo yum install -y git gcc

* SLES (12 SP2, 12 SP3)

        sudo zypper install -y git gcc

* Ubuntu (16.04, 17.10, 18.04)

        sudo apt-get install -y git gcc golang-1.9
        export PATH=/usr/lib/go-1.9/bin:$PATH


#### Step 2: Build and install CFSSL

 * Setup Environment variable and source folder to build the package

        export GOPATH=/<source_root>/
        export PATH=$GOPATH/bin:$PATH
        mkdir -p /<source_root>/src/github.com/cloudflare/

 * Download CFSSL source code

        cd /<source_root>/src/github.com/cloudflare/
        git clone https://github.com/cloudflare/cfssl.git
        cd cfssl
        git checkout tags/1.3.1


* Build CFSSL

        cd /<source_root>/src/github.com/cloudflare/cfssl
        go install ./cmd/cfssl
        go install ./cmd/cfssljson

  The tools will be installed in `$GOPATH/bin`.

* Run test cases (Optional)

  Before running the tests, apply changes from this [commit](https://github.com/cloudflare/cfssl/commit/7bf99b4ecd36e862992619b6622d1557aad1fa79).   This will be fixed in a future release.
  
  To run the test:

        cd /<source_root>/src/github.com/cloudflare/cfssl
        ./test.sh

_**Note:**_

* _There is a Test failure  `github.com/cloudflare/cfssl/bundler` which can be ignored as it appears on x86 also._

#### References:
https://github.com/cloudflare/cfssl

https://github.com/cloudflare/cfssl/blob/master/BUILDING.md
