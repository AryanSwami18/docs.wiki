# Building Terraform

Below versions of Terraform are available in respective distributions at the time creation of these build instructions:

* SLES 15 SP1 has `0.12.19`

The instructions provided below specify the steps to build [Terraform](https://www.terraform.io/) 0.13.4 on Linux on IBM Z for following distributions:

* RHEL (7.6, 7.7, 7.8, 8.1, 8.2)
* SLES (12 SP5, 15 SP1, 15 SP2)
* Ubuntu (18.04, 20.04)

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## 1) Build using script

If you want to build terraform using manual steps, go to STEP 2.

Use the following commands to build terraform using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Terraform). Please make sure you have wget installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Terraform/0.13.4/build_terraform.sh

# Build terraform
bash build_terraform.sh
```

In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

## 2) Install dependencies

  ```bash
  export SOURCE_ROOT=/<source_root>/
  ```  

* RHEL (7.6, 7.7, 7.8)

  ```bash
  sudo yum install -y git wget make zip which tar gcc
  ```

* RHEL (8.1, 8.2)

  ```bash
  sudo yum install -y git wget make zip which diffutils tar gcc
  ```

* SLES (12 SP5, 15 SP1, 15 SP2)

  ```bash
  sudo zypper install -y git wget make zip which gawk gzip tar gcc
  ```

* Ubuntu (18.04, 20.04)

  ```bash
  sudo apt-get update
  sudo apt-get install -y git wget make zip tar gcc
  ```

* Install Go 1.14.7
  ```export SOURCE_ROOT=/<source_root>/
  export GOPATH=$SOURCE_ROOT
  export PATH=$PATH:$GOPATH/bin
  export GO_INSTALL_URL="https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Go/1.15/build_go.sh"
  cd $SOURCE_ROOT
  wget -O build_go.sh $GO_INSTALL_URL
  bash build_go.sh -v 1.14.7
  ```

## 3) Create Terraform binary 

```bash
#Download and install terraform
export CGO_ENABLED=0
export GOFLAGS="-mod=readonly"
export PATH=$GOPATH/bin:$PATH
#get gox
go get github.com/mitchellh/gox
export GO111MODULE=on
export GOPROXY=https://proxy.golang.org/
mkdir -p $GOPATH/src/github.com/hashicorp
cd $GOPATH/src/github.com/hashicorp
git clone -b v0.13.4 https://github.com/hashicorp/terraform.git
cd terraform/
go mod download
XC_OS="linux"
XC_ARCH="s390x"
gox \
  -os="${XC_OS}" \
  -arch="${XC_ARCH}" \
  -output "pkg/{{.OS}}_{{.Arch}}/terraform" \
  .
```
The `terraform` binary will be created in folder `$GOPATH/src/github.com/hashicorp/terraform/pkg/linux_s390x/`

* Copying binary to /usr/bin

  ```bash
  sudo mv ${GOPATH}/src/github.com/hashicorp/terraform/pkg/linux_s390x/terraform /usr/bin/
  ```

## 4) Execute Test Cases(Optional)

```bash
go test $TEST -mod=vendor -timeout=5m
```
The `go test` command will run the tests.

_**Note:**_ In case of unexpected test failures try running the test individually using command: 

  ```bash
  go test -v <package_name> -run <failed_test_name>
  ```        
## References

[Terraform Source Code](https://github.com/hashicorp/terraform)  
[gox](https://github.com/mitchellh/gox)
