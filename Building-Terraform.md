### Building Terraform

The instructions provided below specify the steps to build Terraform 0.11.11 on Linux on IBM Z for following distributions:  

*    RHEL (7.4, 7.5, 7.6)
*    SLES (12 SP3, 15)
*    Ubuntu (16.04, 18.04)

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

#### 1) Build using script

If you want to build terraform using manual steps, go to STEP 2.

Use the following commands to build terraform using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Terraform). Please make sure you have wget installed.

```
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Terraform/build_terraform.sh

# Build terraform, skipping test cases
bash build_terraform.sh 
```
In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

#### 2) Install dependencies

*    RHEL (7.4, 7.5, 7.6)
     ```
     sudo yum install -y git wget make zip which
     ```

*    SLES (12 SP3, 15)
     ```
     sudo zypper install -y git wget make zip which
     ```
    
*    Ubuntu (16.04, 18.04)
     ```
     sudo apt-get update
     sudo apt-get install -y git wget make zip 
     ```

* Install Go 
  -- Instructions for building Go can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go)


#### 3) Compile Terraform and Execute Test Cases
```
export GOPATH=/<source_root>/
export PATH=$GOPATH/bin:$PATH
mkdir -p $GOPATH/src/github.com/hashicorp
cd $GOPATH/src/github.com/hashicorp
git clone https://github.com/hashicorp/terraform.git
cd terraform/
git checkout v0.11.11
make tools
make
```
The `make` command will compile the code and then run the tests.


#### 4) Create Terraform binary
```
XC_OS=linux XC_ARCH=s390x make bin
```
The `terraform` binary will be created in folder `$GOPATH/src/github.com/hashicorp/terraform/pkg/linux_s390x/`

 * Copying binary to /usr/bin 
 ```
  sudo mv "${GOPATH}/src/github.com/hashicorp/terraform/pkg/linux_s390x/terraform" "/usr/bin/terraform"
 ```

### References:
  [Terraform Source Code](https://github.com/hashicorp/terraform)  
  [gox](https://github.com/mitchellh/gox)  
