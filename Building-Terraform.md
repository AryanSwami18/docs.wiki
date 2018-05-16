### Building Terraform

The instructions provided below specify the steps to build Terraform 0.11.7 on Linux on IBM Z for following distributions:  

*    RHEL (7.3, 7.4, 7.5)
*    SLES (12 SP2, 12 SP3)
*    Ubuntu (16.04, 17.10, 18.04)

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._


#### 1) Install dependencies

*    RHEL (7.3, 7.4, 7.5)

     ```
     sudo yum install -y git wget make zip which
     ```

*    SLES (12 SP2, 12 SP3)

     ```
     sudo zypper install -y git wget make zip which
     ```
    
*    Ubuntu (16.04, 17.10, 18.04)

     ```
     sudo apt-get update
     sudo apt-get install -y git wget make zip golang-1.10
     export PATH=/usr/lib/go-1.10/bin:$PATH 
     ```

* Go ( Only for RHEL and SLES )
  -- Instructions for building Go can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go)


#### 2) Compile Terraform and Execute Test Cases

```
export GOPATH=/<source_root>/
export PATH=$GOPATH/bin:$PATH
mkdir -p $GOPATH/src/github.com/hashicorp
cd $GOPATH/src/github.com/hashicorp
git clone https://github.com/hashicorp/terraform.git
cd terraform/
git checkout v0.11.7
make

```
The `make` command will compile the code and then run the tests.


#### 3) Create Terraform binary
```
XC_OS=linux XC_ARCH=s390x make bin
```
The `terraform` binary will be created in folder `$GOPATH/src/github.com/hashicorp/terraform/pkg/linux_s390x/`


### References:
  [Terraform Source Code](https://github.com/hashicorp/terraform)  
  [gox](https://github.com/mitchellh/gox)  
