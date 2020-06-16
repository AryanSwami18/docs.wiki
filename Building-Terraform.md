# Building Terraform

Below versions of Terraform are available in respective distributions at the time creation of these build instructions:

* SLES 15 SP1 has `0.12.19`

The instructions provided below specify the steps to build [Terraform](https://www.terraform.io/) 0.12.26 on Linux on IBM Z for following distributions:

* RHEL (7.6, 7.7, 7.8, 8.1, 8.2)
* SLES (12 SP4, 12 SP5, 15 SP1)
* Ubuntu (16.04, 18.04, 20.04)

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## 1) Build using script

If you want to build terraform using manual steps, go to STEP 2.

Use the following commands to build terraform using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Terraform). Please make sure you have wget installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Terraform/0.12.26/build_terraform.sh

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

* SLES (12 SP4, 12 SP5, 15 SP1)

  ```bash
  sudo zypper install -y git wget make zip which gawk gzip tar gcc
  ```

* Ubuntu (16.04, 18.04, 20.04)

  ```bash
  sudo apt-get update
  sudo apt-get install -y git wget make zip tar gcc
  ```

* Install Go v1.14.3
  -- Instructions for building Go can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go)

## 3) Compile Terraform and Execute Test Cases

```bash
export GOPATH=$SOURCE_ROOT
export PATH=$GOPATH/bin:$PATH
export GO111MODULE=on
export GOPROXY=https://proxy.golang.org/
mkdir -p $GOPATH/src/github.com/hashicorp
cd $GOPATH/src/github.com/hashicorp
git clone -b v0.12.26 https://github.com/hashicorp/terraform.git
cd terraform/
make
```

The `make` command will compile the code and then run the tests.

_**Note:**_  Failures in `github.com/hashicorp/terraform/internal/getproviders` module can be ignored as they are seen on x86 also. This is due to using go version 1.14.x instead of 1.12.x, see this [issue](https://github.com/hashicorp/terraform/issues/24322) for more information.

## 4) Create Terraform binary

```bash
XC_OS=linux XC_ARCH=s390x make bin
```

The `terraform` binary will be created in folder `$GOPATH/src/github.com/hashicorp/terraform/pkg/linux_s390x/`

* Copying binary to /usr/bin

  ```bash
  sudo mv ${GOPATH}/src/github.com/hashicorp/terraform/pkg/linux_s390x/terraform /usr/bin/
  ```

## References

[Terraform Source Code](https://github.com/hashicorp/terraform)  
[gox](https://github.com/mitchellh/gox)
