# Building Terraform

Below versions of Terraform are available in respective distributions at the time creation of these build instructions:

* SLES 15 SP1 has `0.12.19`

The instructions provided below specify the steps to build [Terraform](https://www.terraform.io/) 0.14.2 on Linux on IBM Z for following distributions:

* RHEL (7.8, 7.9, 8.1, 8.2, 8.3)
* SLES (12 SP5, 15 SP1, 15 SP2)
* Ubuntu (18.04, 20.04, 20.10)

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## 1) Build using script

If you want to build terraform using manual steps, go to STEP 2.

Use the following commands to build terraform using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Terraform). Please make sure you have wget installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Terraform/0.14.2/build_terraform.sh

# Build terraform
bash build_terraform.sh  [Provide -t option for executing build with tests]
```

In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

## 2) Install dependencies

  ```bash
  export SOURCE_ROOT=/<source_root>/
  ```  

* RHEL (7.8, 7.9)

  ```bash
  sudo yum install -y git wget tar gcc
  ```

* RHEL (8.1, 8.2, 8.3)

  ```bash
  sudo yum install -y git wget tar gcc diffutils
  ```

* SLES (12 SP5, 15 SP1, 15 SP2)

  ```bash
  sudo zypper install -y git wget tar gcc zip
  ```

* Ubuntu (18.04, 20.04, 20.10)

  ```bash
  sudo apt-get update
  sudo apt-get install -y git wget tar gcc
  ```

* Install Go 1.15.3
  ```
  cd $SOURCE_ROOT
  wget https://golang.org/dl/go1.15.3.linux-s390x.tar.gz
  sudo tar -C /usr/local -xvzf go1.15.3.linux-s390x.tar.gz
  export PATH=/usr/local/go/bin:$PATH
  sudo ln -sf /usr/bin/gcc /usr/bin/s390x-linux-gnu-gcc    # For RHEL and SLES only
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
  git checkout v0.14.2
  go install .
```
The `terraform` binary will be created in folder `$GOPATH/bin/`

* Copying binary to /usr/bin

  ```bash
  sudo mv ${GOPATH}/bin/terraform /usr/bin/
  ```

## 4) Execute Test Cases(Optional)

```bash
go test ./...
```

_**Note:**_ Use below command to execute the test individually: 

  ```bash
  go test ./<failed_test_name>
  ``` 
  
## References
[Terraform Source Code](https://github.com/hashicorp/terraform)  
