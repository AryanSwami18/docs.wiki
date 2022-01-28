# Building Calico

The instructions specify the steps to build `Calico` version [v3.21.2](https://projectcalico.docs.tigera.io/archive/v3.21/about/about-calico) on Linux on IBM Z for following distributions:

* RHEL (7.8, 7.9, 8.2, 8.4, 8.5)
* SLES (12 SP5, 15 SP3)
* Ubuntu (18.04, 20.04)

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._
* _`<host_run_etcd_ip>` and `<host-ip>` will be referred to the IP address of the host where etcd service is run._
* _Please note that in case if any calico module build gets failed, make sure to run `make clean` before rerunning the build command._
* _Instructions to install Docker can be found [here](https://docs.docker.com/engine/install/#server)._
* _You may need to manage docker as a non-root user in order to build Calico. See [here](https://docs.docker.com/engine/install/linux-postinstall/) for instructions if needed._

## Step 1: Build using script

If you want to build Calico using manual steps, go to STEP 2.

Use the following commands to build Calico using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Calico). Please make sure you have wget and Docker installed.

```bash
wget https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Calico/3.21.2/build_calico.sh

# Build Calico
bash build_calico.sh   [Provide -t option for executing build with tests]
```

If the build and tests complete successfully, go to STEP 6. In case of error, check logs at `$HOME/calico-v3.21.2/logs/` for more details or go to STEP 2 to follow manual build steps.

In case build is successful but tests fail, run the following command to set Calico environment and go to STEP 4.15

```bash
source $HOME/setenv.sh    #Source environment file
```

## Step 2: Install the system dependencies

* RHEL (7.8, 7.9, 8.2, 8.4, 8.5)

  ```bash
  sudo yum install -y curl git wget tar gcc glibc-static.s390x make which patch
  sudo wget -O /usr/local/bin/yq.v2 https://github.com/mikefarah/yq/releases/download/2.4.1/yq_linux_s390x
  sudo chmod 755 /usr/local/bin/yq.v2
  export CC=gcc
  ```

* SLES (12 SP5, 15 SP3)

  ```bash
  sudo zypper install -y curl git wget tar gcc glibc-devel-static make which patch
  sudo wget -O /usr/local/bin/yq.v2 https://github.com/mikefarah/yq/releases/download/2.4.1/yq_linux_s390x
  sudo chmod 755 /usr/local/bin/yq.v2
  export CC=gcc
  ```

* Ubuntu (18.04, 20.04, 21.04)

  ```bash
  sudo apt-get update
  sudo apt-get install -y patch git curl tar gcc wget make clang
  sudo wget -O /usr/local/bin/yq.v2 https://github.com/mikefarah/yq/releases/download/2.4.1/yq_linux_s390x
  sudo chmod 755 /usr/local/bin/yq.v2
  ```

## Step 3: Install prerequisites

* Export Environment Variable
  ```bash
  export PATCH_URL=https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Calico/3.21.2/patch
  ```

### 3.1) Install Go 1.15.2

Instructions for building Go can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go)

### 3.2) Install etcd v3.3.7

Set environment variables

```bash
cd $SOURCE_ROOT
export GOPATH=$SOURCE_ROOT
export PATH=$GOPATH/bin:$PATH
export ETCD_UNSUPPORTED_ARCH=s390x
```

Clone the `coreos/etcd` github repository:

```bash
mkdir -p $SOURCE_ROOT/src/github.com/coreos
cd $SOURCE_ROOT/src/github.com/coreos
git clone -b v3.3.7 git://github.com/coreos/etcd
cd etcd
```

Download `Dockerfile-release.s390x`:

```bash
curl -o "Dockerfile-release.s390x" $PATCH_URL/Dockerfile-release.s390x
```

Build etcd binaries and image using following commands:

```bash
./build
BINARYDIR=./bin TAG=quay.io/coreos/etcd ./scripts/build-docker v3.3.7
```

Create tarball for calico testing.

```bash
tar -zcvf etcd-v3.3.7-linux-s390x.tar.gz -C bin etcd etcdctl
```

## Step 4: Build required components and images

### 4.1) Build bpftool image

* This builds a docker image `calico/bpftool:v5.3-s390x`. Certain components require the binary provided in this image.

  Clone the `projectcalico/bpftool` github repository:

  ```bash
  git clone https://github.com/projectcalico/bpftool $GOPATH/src/github.com/projectcalico/bpftool
  cd $GOPATH/src/github.com/projectcalico/bpftool
  ```

  Then build the `calico/bpftool:v5.3-s390x` image:

  ```bash
  ARCH=s390x make image
  docker tag calico/bpftool:v5.3 calico/bpftool:v5.3-s390x
  ```

### 4.2) Build go-build

* This builds a docker image `calico/go-build` that is used to build other components

  *  `calico/go-build:v0.59`

      Clone the `projectcalico/go-build` github repository.

  		```bash
      rm -rf $GOPATH/src/github.com/projectcalico/go-build
      git clone -b v0.59 https://github.com/projectcalico/go-build $GOPATH/src/github.com/projectcalico/go-build
      cd $GOPATH/src/github.com/projectcalico/go-build
      curl -s $PATCH_URL/go-build.patch | git apply
  		```
  		Then build `calico/go-build:v0.59` image:

  		```bash
  		ARCH=s390x VERSION=v0.59 ARCHIMAGE='$(DEFAULTIMAGE)' make image
  		```
### 4.3) Build Protobuf

```
mkdir $GOPATH/tmp
cd $GOPATH/tmp
wget https://raw.githubusercontent.com/projectcalico/docker-protobuf/master/Dockerfile-s390x
docker build -t calico/protoc:v0.1-s390x -f Dockerfile-s390x .
cd $GOPATH
rm -rf $GOPATH/tmp
```

### 4.4) Build calicoctl

* Clone the `libcalico-go` and `confd` source code.

  ```bash
  git clone -b v3.21.2 https://github.com/projectcalico/libcalico-go $GOPATH/src/github.com/projectcalico/libcalico-go
  git clone -b release-v3.21 https://github.com/projectcalico/confd $GOPATH/src/github.com/projectcalico/confd
  ```

* Clone the `projectcalico/calicoctl` github repository.

  ```bash
  git clone -b v3.21.2 https://github.com/projectcalico/calicoctl $GOPATH/src/github.com/projectcalico/calicoctl
  cd $GOPATH/src/github.com/projectcalico/calicoctl
  curl -s $PATCH_URL/calicoctl.patch | git apply -
  ```

* Build the binaries and docker image for `calicoctl`

  ```bash
  ARCH=s390x EXTRA_DOCKER_ARGS="-v `pwd`/../:/go/src/github.com/projectcalico" make image
  ```

### 4.5) Build Typha

* Clone the `projectcalico/typha` github repository.

  ```bash
  git clone -b v3.21.2 https://github.com/projectcalico/typha $GOPATH/src/github.com/projectcalico/typha
  cd $GOPATH/src/github.com/projectcalico/typha
  ```

* Patch `typha` components

  ```bash
  curl -s $PATCH_URL/typha.patch | git apply -
  ```

* Build the binaries and docker image for `typha`

  ```bash
  ARCH=s390x EXTRA_DOCKER_ARGS="-v `pwd`/../:/go/src/github.com/projectcalico" make image
  ```

### 4.6) Build Felix

* Clone the `projectcalico/felix` github repository.

  ```bash
  git clone -b v3.21.2 https://github.com/projectcalico/felix.git $GOPATH/src/github.com/projectcalico/felix
  cd $GOPATH/src/github.com/projectcalico/felix
  ```

* Patch `felix` components

  ```bash
  curl -s $PATCH_URL/felix.patch | git apply -
  wget $PATCH_URL/Dockerfile.test.s390x -P $GOPATH/src/github.com/projectcalico/felix/fv
  cp $GOPATH/src/github.com/projectcalico/felix/fv/Dockerfile.wgtool.amd64 $GOPATH/src/github.com/projectcalico/felix/fv/Dockerfile.wgtool.s390x
  ```

* Build the binaries and docker image for `felix`

  ```bash
  ARCH=s390x EXTRA_DOCKER_ARGS="-v `pwd`/../:/go/src/github.com/projectcalico" make image
  ```

### 4.7) Build cni-plugin

* Clone the `projectcalico/cni-plugin` github repository.

  ```bash
  git clone -b v3.21.2 https://github.com/projectcalico/cni-plugin.git $GOPATH/src/github.com/projectcalico/cni-plugin
  cd $GOPATH/src/github.com/projectcalico/cni-plugin
  curl -s $PATCH_URL/cni.patch | git apply -
  ```

* Build the binaries and docker image for `cni`

  ```bash
  ARCH=s390x CALICOCTL_VER=latest CNI_VER=latest-s390x EXTRA_DOCKER_ARGS="-v `pwd`/../:/go/src/github.com/projectcalico" make image
  ```

### 4.8) Build Node

* Clone the `projectcalico/node` github repository.

  ```bash
  git clone -b v3.21.2 https://github.com/projectcalico/node.git $GOPATH/src/github.com/projectcalico/node
  cd $GOPATH/src/github.com/projectcalico/node
  ```

* Patch `node` components

  ```bash
  curl -s $PATCH_URL/node.patch | git apply -
  ```

* Build `node`
  * Creating filesystem/bin and dist directories for keeping binaries

     ```bash
     cd $GOPATH/src/github.com/projectcalico/node
     mkdir -p filesystem/bin
     mkdir -p dist
     cp ../felix/bin/calico-felix-s390x ./filesystem/bin/calico-felix
     cp ../calicoctl/bin/calicoctl-linux-s390x ./dist/calicoctl
     ```

  * Build the binaries and docker image for `node`

    ```bash
    ARCH=s390x CALICOCTL_VER=latest CNI_VER=latest-s390x EXTRA_DOCKER_ARGS="-v `pwd`/../:/go/src/github.com/projectcalico" make image
    ```

### 4.9) Build Kube-controllers

* Clone the `projectcalico/kube-controllers` github repository.

  ```bash
  git clone -b v3.21.2 https://github.com/projectcalico/kube-controllers $GOPATH/src/github.com/projectcalico/kube-controllers
  cd $GOPATH/src/github.com/projectcalico/kube-controllers
  ```

* Build the binaries and docker image for `kube-controllers`

  ```bash
  ARCH=s390x CALICOCTL_VER=latest CNI_VER=latest-s390x EXTRA_DOCKER_ARGS="-v `pwd`/../:/go/src/github.com/projectcalico" make image
  ```

### 4.10) Build apiserver

* Clone the `projectcalico/apiserver` github repository.

  ```bash
  git clone -b v3.21.2 https://github.com/projectcalico/apiserver $GOPATH/src/github.com/projectcalico/apiserver
  cd $GOPATH/src/github.com/projectcalico/apiserver
  curl -s $PATCH_URL/apiserver.patch | git apply -
  cp docker-image/Dockerfile.amd64 docker-image/Dockerfile.s390x
  ```

* Build the docker image for `apiserver`

  ```bash
  ARCH=s390x CALICOCTL_VER=latest CNI_VER=latest-s390x EXTRA_DOCKER_ARGS="-v `pwd`/../:/go/src/github.com/projectcalico" make image
  ```
### 4.11) Build App-Policy

* Clone the `projectcalico/app-policy` github repository.

  ```bash
  git clone -b v3.21.2 https://github.com/projectcalico/app-policy $GOPATH/src/github.com/projectcalico/app-policy
  cd $GOPATH/src/github.com/projectcalico/app-policy
  ```

* Patch `app-policy` components

  ```bash
  curl -s $PATCH_URL/app-policy.patch | git apply -
  ```

* Build the binaries and docker image for `app-policy`

  ```bash
  ARCH=s390x CALICOCTL_VER=latest CNI_VER=latest-s390x EXTRA_DOCKER_ARGS="-v `pwd`/../:/go/src/github.com/projectcalico" make image
  ```

### 4.12) Build Pod2Daemon

* Clone the `projectcalico/pod2daemon` github repository.

  ```bash
  sudo rm -rf $GOPATH/src/github.com/projectcalico/pod2daemon
  git clone -b v3.21.2 https://github.com/projectcalico/pod2daemon $GOPATH/src/github.com/projectcalico/pod2daemon
  cd $GOPATH/src/github.com/projectcalico/pod2daemon
  curl -s $PATCH_URL/pod2daemon.patch | git apply -
  ```
* Build the binaries and docker image for `pod2daemon`

  ```bash
  ARCH=s390x CALICOCTL_VER=latest CNI_VER=latest-s390x EXTRA_DOCKER_ARGS="-v `pwd`/../:/go/src/github.com/projectcalico" make image
  docker tag calico/pod2daemon-flexvol:latest-s390x calico/pod2daemon:latest-s390x
  ```

### 4.13) Build Api

* Clone the `projectcalico/api` github repository.

  ```bash
  git clone -b release-v3.21 https://github.com/projectcalico/api $GOPATH/src/github.com/projectcalico/api
  cd $GOPATH/src/github.com/projectcalico/api
  ```
* Build `api`

  ```bash
  ARCH=s390x CALICOCTL_VER=latest CNI_VER=latest-s390x EXTRA_DOCKER_ARGS="-v `pwd`/../:/go/src/github.com/projectcalico" make build
  ```

### 4.14) Build Calico

* Modify `Makefile.common` for following modules.

  ```bash
  sed -i '806s/docker/-docker/' $GOPATH/src/github.com/projectcalico/typha/Makefile.common
  sed -i '806s/docker/-docker/' $GOPATH/src/github.com/projectcalico/kube-controllers/Makefile.common
  sed -i '806s/docker/-docker/' $GOPATH/src/github.com/projectcalico/calicoctl/Makefile.common
  sed -i '806s/docker/-docker/' $GOPATH/src/github.com/projectcalico/cni-plugin/Makefile.common
  sed -i '806s/docker/-docker/' $GOPATH/src/github.com/projectcalico/app-policy/Makefile.common
  sed -i '806s/docker/-docker/' $GOPATH/src/github.com/projectcalico/pod2daemon/Makefile.common
  sed -i '806s/docker/-docker/' $GOPATH/src/github.com/projectcalico/node/Makefile.common
  ```

* Clone the `projectcalico/calico` github repository.

  ```bash
  git clone -b v3.21.2 https://github.com/projectcalico/calico $GOPATH/src/github.com/projectcalico/calico
  cd $GOPATH/src/github.com/projectcalico/calico
  ```

* Patch `calico` components

  ```bash
  curl -s $PATCH_URL/calico.patch | git apply -
  ```

* Build the binaries and docker image for `calico`

  ```bash
  ARCH=s390x CALICOCTL_VER=latest CNI_VER=latest-s390x EXTRA_DOCKER_ARGS="-v `pwd`/../:/go/src/github.com/projectcalico" make dev-image
  ```

### 4.15) Apply docker tags

Apply docker tags to label images with the version.

```bash
docker tag calico/node:latest-s390x calico/node:v3.21.2
docker tag calico/felix:latest-s390x calico/felix:v3.21.2
docker tag calico/typha:latest-s390x calico/typha:master-s390x
docker tag calico/typha:latest-s390x calico/typha:v3.21.2
docker tag calico/ctl:latest-s390x calico/ctl:v3.21.2
docker tag calico/cni:latest-s390x calico/cni:v3.21.2
docker tag calico/apiserver:latest-s390x docker.io/calico/apiserver:v3.21.2
```

Verify that following docker images with respective tags are created:

```txt
REPOSITORY                  TAG
quay.io/coreos/etcd         v3.3.7-s390x
calico/node                 latest-s390x
calico/cni                  latest-s390x
calico/felix                latest-s390x
calico/typha                latest-s390x
calico/ctl                  latest-s390x
calico/node                 v3.21.2
calico/cni                  v3.21.2
calico/felix                v3.21.2
calico/typha                v3.21.2
calico/ctl                  v3.21.2
calico/go-build             v0.59
calico/apiserver            v3.21.2
```

### 4.16) Test node

* First start `etcd` in background that is required for running `calico/node`

  ```bash
  cd $GOPATH/src/github.com/coreos/etcd
  ./bin/etcd --listen-client-urls=http://<host-ip>:2379 --advertise-client-urls=http://<host-ip>:2379 &
  ```

* Start `calico/node`

  ```bash
  cd $GOPATH/src/github.com/projectcalico/node
  sudo ETCD_ENDPOINTS=http://<host_run_etcd_ip>:2379 dist/calicoctl node run --node-image=calico/node:latest-s390x
  ```

Check the output and confirm that `calico/node` is  successfully started.

## Step 5: Calico testcases (Optional)

### 5.1) Build calico/dind

* Clone the `projectcalico/dind` github repository

  ```bash
  git clone https://github.com/projectcalico/dind $GOPATH/src/github.com/projectcalico/dind
  cd $GOPATH/src/github.com/projectcalico/dind
  ```

* Build the dind

  ```bash
  docker build -t calico/dind -f Dockerfile-s390x .
  ```

### 5.2) Modify Dockerfile for calico/test

* Copy over `etcd-v3.3.7-linux-s390x.tar.gz`

  ```bash
  cd $GOPATH/src/github.com/projectcalico/node
  mkdir -p calico_test/pkg
  cp $GOPATH/src/github.com/coreos/etcd/etcd-v3.3.7-linux-s390x.tar.gz calico_test/pkg
  ```

### 5.3) Execute Calico Tests

_**Note:**_ While running below command for running tests, make sure `etcd` and `calico-node` are not running already. Kill `etcd` process and Stop `calico-node` container using following commands:

  ```bash
  sudo pkill etcd
  docker rm -f calico-node
  ```

  Execute test cases for Calico components

  ```bash
  cd $GOPATH/src/github.com/projectcalico/node
  ARCH=s390x CALICOCTL_VER=latest CNI_VER=latest-s390x EXTRA_DOCKER_ARGS="-v `pwd`/../:/go/src/github.com/projectcalico" make test_image 2>&1 | tee -a "$TEST_NODE_LOG"
  docker tag calico/test:latest-s390x calico/test:latest
  ARCH=s390x CALICOCTL_VER=latest CNI_VER=latest-s390x EXTRA_DOCKER_ARGS="-v `pwd`/../:/go/src/github.com/projectcalico" make st

  cd $GOPATH/src/github.com/projectcalico/felix
  ARCH=s390x CALICOCTL_VER=latest CNI_VER=latest-s390x EXTRA_DOCKER_ARGS="-v `pwd`/../:/go/src/github.com/projectcalico" make ut

  cd $GOPATH/src/github.com/projectcalico/kube-controllers
  ARCH=s390x CALICOCTL_VER=latest CNI_VER=latest-s390x EXTRA_DOCKER_ARGS="-v `pwd`/../:/go/src/github.com/projectcalico" make test

  cd $GOPATH/src/github.com/projectcalico/calicoctl
  ARCH=s390x CALICOCTL_VER=latest CNI_VER=latest-s390x EXTRA_DOCKER_ARGS="-v `pwd`/../:/go/src/github.com/projectcalico" make test

  cd $GOPATH/src/github.com/projectcalico/cni-plugin
  ARCH=s390x CALICOCTL_VER=latest CNI_VER=latest-s390x EXTRA_DOCKER_ARGS="-v `pwd`/../:/go/src/github.com/projectcalico" make test

  cd $GOPATH/src/github.com/projectcalico/app-policy
  ARCH=s390x CALICOCTL_VER=latest CNI_VER=latest-s390x EXTRA_DOCKER_ARGS="-v `pwd`/../:/go/src/github.com/projectcalico" make test
  
  cd $GOPATH/src/github.com/projectcalico/apiserver
  ARCH=s390x CALICOCTL_VER=latest CNI_VER=latest-s390x EXTRA_DOCKER_ARGS="-v `pwd`/../:/go/src/github.com/projectcalico" make test
  ```

### 5.4) Verify test results

Test results for individual components can be found in their respective repository under `report` folder.

For example, expected output for successful `Node` test case results:

```log
XML: /code/report/nosetests.xml
[success] 6.49% tests.st.bgp.test_ipip.TestIPIP.test_gce_rr_1:[31m198.0244s]
[success] 6.25% tests.st.bgp.test_ipip.TestIPIP.test_gce_rr_0:[31m190.6957s]
...
[success] 0.01% tests.st.calicoctl.test_node_status.TestNodeStatus.test_node_status_fails:[32m0.2085s]
----------------------------------------------------------------------
Ran 104 tests in 3161.275s

OK (SKIP=9)
make stop-etcd
make[1]: Entering directory '../go/src/github.com/projectcalico/node'
which: no ghr in (/usr/local/go/bin:/root/bin:/usr/local/bin:/usr/bin:/bin:/usr/bin/X11:/usr/games:/usr/local/bin)
"Build dependency versions"
BIRD_VERSION          = v0.3.3-167-g0a2f8d2d
"Test dependency versions"
CNI_VER               = latest-s390x
"Calico git version"
GIT_VERSION           = v3.21.2-dirty
calico-etcd
make[1]: Leaving directory '../go/src/github.com/projectcalico/node'
```

_**Note:**_

* `tests.st.bgp.test_ipip.TestIPIP.test_issue_1584_0_bird` of `Node` component fails for both s390x and x86 with Ubuntu 20.04.
* There are intermittent test failures in `Node` component. To run a subset of failed tests, you can refer [here](https://github.com/projectcalico/node#how-can-i-run-a-subset-of-the-tests) for more information.
* Increase `open files` `ulimit` setting if test fails with `too many open files` error.
* There are handful of intermittent `Felix` failures across all distros which appear to work following a rerun.

## 6. Calico Integration

Please refer to [Calico with Kubernetes](https://github.com/linux-on-ibm-z/docs/wiki/Building-Calico-with-Kubernetes) for more information.

## References

- https://github.com/projectcalico
