# Building Terraform

The instructions provided below specify the steps to build [Terraform](https://www.terraform.io/) 1.1.3 on Linux on IBM Z for following distributions:

- RHEL (7.8, 7.9, 8.2, 8.4, 8.5)
- SLES (12 SP5, 15 SP3)
- Ubuntu (18.04, 20.04, 21.04, 21.10)

_**General Notes:**_

- _When following the steps below please use a standard permission user unless otherwise specified._
- _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## 1) Build using script

If you want to build terraform using manual steps, go to STEP 2.

Use the following commands to build terraform using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Terraform). Please make sure you have wget installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Terraform/1.1.3/build_terraform.sh

# Build terraform
bash build_terraform.sh  [Provide -t option for executing build with tests]
```

In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

## 2) Install dependencies

```bash
export SOURCE_ROOT=/<source_root>/
```

- RHEL (7.8, 7.9, 8.2, 8.4, 8.5)

  ```bash
  sudo yum install -y git wget tar gcc
  ```

- SLES (12 SP5, 15 SP3)

  ```bash
  sudo zypper install -y git-core wget tar gcc gzip
  ```

- Ubuntu (18.04, 20.04, 21.04, 21.10)

  ```bash
  sudo apt-get update
  sudo apt-get install -y git wget tar gcc
  ```

- Install git version greater than 2.3.0 (only for rhel 7.x)
  ```
  sudo yum install -y make curl-devel expat-devel gettext-devel openssl-devel zlib-devel  perl-ExtUtils-MakeMaker 
  sudo yum remove -y git
  wget https://mirrors.edge.kernel.org/pub/software/scm/git/git-2.9.5.tar.gz
  gunzip git-2.9.5.tar.gz
  tar -xvf git-2.9.5.tar
  cd git-2.9.5
  sudo make prefix=/usr/local/git all
  sudo make prefix=/usr/local/git install
  export PATH=$PATH:/usr/local/git/bin
  ```

- Install Go version `1.17.5`

  - Instructions for building Go can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go)

## 3) Create Terraform binary

```bash
  #Download and install terraform
  export GOPATH=$SOURCE_ROOT
  export PATH=$GOPATH/bin:$PATH
  mkdir -p $GOPATH/src/github.com/hashicorp
  cd $GOPATH/src/github.com/hashicorp
  git clone https://github.com/hashicorp/terraform.git
  cd terraform
  git checkout v1.1.3
  go install .
```

The `terraform` binary will be created in folder `$GOPATH/bin/`

- Copying binary to /usr/bin and verify installation

  ```bash
  sudo cp $GOPATH/bin/terraform /usr/bin/
  terraform -version
  terraform -help
  ```

## 4) Execute Test Cases(Optional)

```bash
cd $GOPATH/src/github.com/hashicorp
go test ./...
```

_**Note:**_
  _1. `TestFileExists` under `github.com/hashicorp/terraform/internal/lang/funcs` is failing on s390x and x86. Changing permission to the below folders could make the test pass.  For example:_
  ```bash
  chmod g-w internal/lang/funcs/
  chmod g-w internal/lang/funcs/testdata/
  ```
  _2. In case of unexpected test failures, please try re-running the test individually. Use below command to execute the test individually:
  ```bash
  go test -v <package_name> -run <failed_test_name>
  ```

## References

- [Terraform Source Code](https://github.com/hashicorp/terraform)
