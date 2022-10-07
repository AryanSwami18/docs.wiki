# Building Terraform

Below version of Terraform is available in respective distribution at the time of creation of these build instructions:

- SLES 15 SP4 have `0.13.4`

The instructions provided below specify the steps to build [Terraform](https://www.terraform.io/) 1.3.0 on Linux on IBM Z for following distributions:

- RHEL (7.8, 7.9, 8.4, 8.6, 9.0)
- SLES (12 SP5, 15 SP3, 15 SP4)
- Ubuntu (18.04, 20.04, 22.04)

_**General Notes:**_

- _When following the steps below please use a standard permission user unless otherwise specified._
- _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## 1) Build using script

If you want to build terraform using manual steps, go to STEP 2.

Use the following commands to build terraform using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Terraform). Please make sure you have wget installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Terraform/1.3.0/build_terraform.sh

# Build terraform
bash build_terraform.sh  [Provide -t option for executing build with tests]
```

In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

## 2) Install dependencies

```bash
export SOURCE_ROOT=/<source_root>/
```

- RHEL (7.8, 7.9)

  ```bash
  sudo yum install -y git wget tar gcc diffutils rh-git227-git.s390x
  
  #Enable git 2.27.0
  source /opt/rh/rh-git227/enable
  ```
  
  - RHEL (8.4, 8.6, 9.0)

  ```bash
  sudo yum install -y git wget tar gcc diffutils
  ```

- SLES (12 SP5, 15 SP3, 15 SP4)

  ```bash
  sudo zypper install -y git-core wget tar gcc gzip
  ```

- Ubuntu (18.04, 20.04, 22.04)

  ```bash
  sudo apt-get update
  sudo apt-get install -y git wget tar gcc
  ```

* Install Go version `1.19.1`
  ```bash
  cd $SOURCE_ROOT
  wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Go/1.18.4/build_go.sh
  bash build_go.sh -v 1.19.1
  ```

## 3) Create Terraform binary

```bash
  #Download and install terraform
  export GOPATH=$SOURCE_ROOT
  export PATH=$GOPATH/bin:$PATH
  mkdir -p $GOPATH/src/github.com/hashicorp
  cd $GOPATH/src/github.com/hashicorp
  git clone https://github.com/hashicorp/terraform.git
  cd terraform
  git checkout v1.3.0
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

_**Note:**_ In case of unexpected test failures, please try re-running the test individually. Use below command to execute the test individually:
  ```bash
  go test -v <package_name> -run <failed_test_name>
  ```

## References

- [Terraform Source Code](https://github.com/hashicorp/terraform)
