# Building Prow

**ATTENTION: Please note that the verified version of this package is currently using an older version of log4j which has the security vulnerabilities. Please see [here](https://logging.apache.org/log4j/2.x/security.html) for more details.**

The DRAFT instructions provided below specify the steps to build [Prow](https://github.com/kubernetes/test-infra/tree/master/prow) on Linux on IBM Z for the following distribution:

* Ubuntu 18.04

### _**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._  

## Step 1: Build using script

If you want to build Prow using manual steps, go to STEP 2.

Use the following commands to build Prow using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Prow). Please make sure you have wget installed.

```
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Prow/build_prow.sh

# Build Prow
bash build_prow.sh    [Provide -t option for executing build with tests]    
```

If the build completes successfully, go to STEP 4. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

## Step 2: Build Prow 

#### 2.1) Install dependencies

 ```shell  
 export SOURCE_ROOT=/<source_root>/ 
 ```

* Ubuntu 18.04
  ```shell 
  sudo apt-get update  
  sudo apt-get install -y zip tar unzip git vim wget make curl python2.7-dev python3.6-dev gcc g++ python3-distutils
  ```

  * Bazel v3.4.1 - Instructions for building Bazel are provided [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Bazel).

#### 2.2) Clone the source code

 ```shell  
 cd $SOURCE_ROOT
 git clone  https://github.com/linux-on-ibm-z/test-infra.git
 cd test-infra/
 git checkout s390x-prow-20201124
 ```
 **_Note:_** Branch `s390x-prow-20201124` has all the changes required for s390x and it is checked out from commit ID `492dae99ecd3e61f67379ae0fd2091dcd9ff392b` of [test-infra](https://github.com/kubernetes/test-infra) master branch.

#### 2.3) Build Prow

 ```
 cd $SOURCE_ROOT/test-infra/
 bazel --output_base=/tmp/bazel/output build "--host_javabase=@local_jdk//:jdk" //prow/...
 ```
 **_Note:_** _While running the above command, build fails with an error "unknown Go version: 1.15.2". Run the following commands to re-build Prow components. Go v1.15.2 is used to resolve the plugins test failure._
 
 ```
 cd $SOURCE_ROOT/test-infra/
 wget https://raw.githubusercontent.com/bazelbuild/rules_go/v0.24.3/go/private/sdk_list.bzl
 cp sdk_list.bzl /tmp/bazel/output/external/io_bazel_rules_go/go/private/sdk_list.bzl
 bazel --output_base=/tmp/bazel/output build "--host_javabase=@local_jdk//:jdk" //prow/...
 ```
 
 #### 2.4) Build Prow images
 ```
 cd $SOURCE_ROOT/test-infra/
 bazel --output_base=/tmp/bazel/output run //prow/cmd/hook:image
 bazel --output_base=/tmp/bazel/output run //prow/cmd/plank:image
 bazel --output_base=/tmp/bazel/output run //prow/cmd/horologium:image
 bazel --output_base=/tmp/bazel/output run //prow/cmd/sinker:image
 bazel --output_base=/tmp/bazel/output run //prow/cmd/crier:image
 bazel --output_base=/tmp/bazel/output run //prow/cmd/deck:image
 bazel --output_base=/tmp/bazel/output run //prow/cmd/tide:image
 bazel --output_base=/tmp/bazel/output run //prow/cmd/status-reconciler:image
 bazel --output_base=/tmp/bazel/output run //prow/cmd/prow-controller-manager:image
 bazel --output_base=/tmp/bazel/output run //prow/cmd/initupload:image
 bazel --output_base=/tmp/bazel/output run //prow/cmd/sidecar:image
 bazel --output_base=/tmp/bazel/output run //prow/cmd/clonerefs:image
 bazel --output_base=/tmp/bazel/output run //prow/cmd/entrypoint:image
 bazel --output_base=/tmp/bazel/output run //ghproxy:image
 ```
**_Note_**: _Above commands will create Docker images with `bazel/prow/cmd/<component_name>:image`._

## Step 3: Run the test cases (Optional)
 ```
 cd $SOURCE_ROOT/test-infra/
 bazel --output_base=/tmp/bazel/output test "--host_javabase=@local_jdk//:jdk" //prow/...
 ```

## Step 4: Deploy Prow

Prow deployment can be found at [Deploying Prow](https://github.com/kubernetes/test-infra/blob/master/prow/getting_started_deploy.md)

**_Note_**: _Before applying the starter-s3.yaml file, apply [patch_starter.diff](https://github.com/linux-on-ibm-z/test-infra/blob/s390x-prow-20201124/patch_starter.diff) patch to add s390x images in the yaml file._

## References:
https://github.com/kubernetes/test-infra/tree/master/prow/

https://github.com/kubernetes/test-infra/blob/master/prow/getting_started_deploy.md

