### Building Terraform

The instructions provided below specify the steps to build Terraform 0.11.2 on Linux on IBM Z for following distributions:  

*    RHEL (7.1, 7.2, 7.3, 7.4)
*    SLES (12, 12 SP1, 12 SP2, 12 SP3)
*    Ubuntu (16.04, 17.10)

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._


#### 1) Install dependencies

*    RHEL (7.1, 7.2, 7.3, 7.4)

     ```
     sudo yum install -y git wget make zip which
     ```

*    SLES (12, 12 SP1, 12 SP2, 12 SP3)

     ```
     sudo zypper install -y git wget make zip which
     ```
    
*    Ubuntu (16.04, 17.10)

     ```
     sudo apt-get update
     sudo apt-get install -y git wget make zip golang-1.9
     export PATH=/usr/lib/go-1.9/bin:$PATH 
     ```

* Go ( Only for RHEL and SLES )
  -- Instructions for building Go can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go)


#### 2) Compile Terraform

```
export GOPATH=/<source_root>/
export PATH=$GOPATH/bin:$PATH
mkdir -p $GOPATH/src/github.com/hashicorp
cd $GOPATH/src/github.com/hashicorp
git clone https://github.com/hashicorp/terraform.git
cd terraform/
git checkout v0.11.2
make
go get github.com/mitchellh/gox
```
The `make` command will compile the code and then run the tests.

#### 3) Apply below git patch to add `s390x` support to `$GOPATH/src/github.com/mitchellh/gox` tool

```
cd $GOPATH/src/github.com/mitchellh/gox
git checkout v0.4.0
wget https://github.com/mitchellh/gox/pull/85.patch
git am 85.patch
```

#### 4) Reinstall `gox` tool

```
cd $GOPATH/src/github.com/mitchellh/
go get github.com/mitchellh/iochan
go install ./... 
```

#### 5) Create Terraform binary

```
cd $GOPATH/src/github.com/hashicorp/terraform/
XC_OS=linux XC_ARCH=s390x make bin
```
The `terraform` binary will be created in folder `$GOPATH/src/github.com/hashicorp/terraform/pkg/linux_s390x/`


### References:
  [Terraform Source Code](https://github.com/hashicorp/terraform)  
  [gox](https://github.com/mitchellh/gox)  
