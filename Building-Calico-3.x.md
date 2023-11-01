# Building Calico

The instructions specify the steps to build [Calico](https://www.tigera.io/project-calico/) version v3.26.1 on Linux on IBM Z for following distributions:

- RHEL (7.8, 7.9, 8.6, 8.8, 9.0, 9.2)
- SLES (12 SP5, 15 SP4, 15 SP5)
- Ubuntu (20.04, 22.04, 23.04)

_**General Notes:**_

- _When following the steps below please use a standard permission user unless otherwise specified._
- _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._
- _`<host_run_etcd_ip>` and `<host-ip>` will be referred to the IP address of the host where etcd service is run._
- _Please note that in case if any calico module build gets failed, make sure to run `make clean` before rerunning the build command._

## Step 1: Build environment set up

- Ensure the current user belongs to group `docker`:

Use the below command to add group `docker` if it does not exist:

```bash
sudo groupadd docker
```

Use the below command to add current user to group `docker` if it has not been done:

```bash
sudo usermod -aG docker $USER && newgrp docker
```

## Step 2: Build using script

If you want to build Calico using manual steps, go to STEP 3.

Use the following commands to build Calico using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Calico). Please make sure you have wget installed.

```bash
wget https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Calico/3.26.1/build_calico.sh

# Build Calico
bash build_calico.sh   [Provide -t option for executing build with tests]
```

If the build and tests complete successfully, go to STEP 7. In case of error, check logs at `<source_root>/logs/` for more details or go to STEP 3 to follow manual build steps.

In case build is successful but tests fail, run the following command to set Calico environment and go to STEP 6.3.

```bash
export SOURCE_ROOT=/<source_root>/
source $SOURCE_ROOT/setenv.sh    #Source environment file
```

## Step 3: Install the system dependencies

- RHEL (7.8, 7.9)

  ```bash
  sudo yum install -y yum-utils
  sudo yum-config-manager --add-repo https://download.docker.com/linux/rhel/docker-ce.repo
  sudo yum-config-manager --enable docker-ce-stable
  sudo yum install -y curl git wget tar gcc glibc-static.s390x docker-ce make which patch
  sudo wget -O /usr/local/bin/yq.v2 https://github.com/mikefarah/yq/releases/download/2.4.1/yq_linux_s390x
  sudo chmod 755 /usr/local/bin/yq.v2
  export CC=gcc
  ```

- RHEL (8.6, 8.8, 9.0, 9.2)

  ```bash
  sudo yum remove -y podman buildah
  sudo yum install -y yum-utils
  sudo yum-config-manager --add-repo https://download.docker.com/linux/rhel/docker-ce.repo
  sudo yum install -y curl git wget tar gcc glibc-static.s390x docker-ce docker-ce-cli containerd.io make which patch
  sudo wget -O /usr/local/bin/yq.v2 https://github.com/mikefarah/yq/releases/download/2.4.1/yq_linux_s390x
  sudo chmod 755 /usr/local/bin/yq.v2
  export CC=gcc
  ```

- SLES 12 SP5

  ```bash
  sudo zypper install -y curl git wget tar gcc glibc-devel-static make which patch docker libnghttp2-devel
  wget --no-check-certificate https://github.com/docker/buildx/releases/download/v0.6.1/buildx-v0.6.1.linux-s390x
  mkdir -p ~/.docker/cli-plugins
  mv buildx-v0.6.1.linux-s390x ~/.docker/cli-plugins/docker-buildx
  chmod a+x ~/.docker/cli-plugins/docker-buildx
  sudo wget -O /usr/local/bin/yq.v2 https://github.com/mikefarah/yq/releases/download/2.4.1/yq_linux_s390x
  sudo chmod 755 /usr/local/bin/yq.v2
  export CC=gcc
  ```

- SLES 15 SP4

  ```bash
  opensuse_repo="https://download.opensuse.org/repositories/security:SELinux/15.4/security:SELinux.repo"
  sudo zypper addrepo $opensuse_repo
  sudo zypper addrepo https://download.docker.com/linux/sles/docker-ce.repo
  sudo zypper --gpg-auto-import-keys ref
  sudo zypper install -y curl git wget tar gcc glibc-devel-static make which patch docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
  sudo wget -O /usr/local/bin/yq.v2 https://github.com/mikefarah/yq/releases/download/2.4.1/yq_linux_s390x
  sudo chmod 755 /usr/local/bin/yq.v2
  export CC=gcc
  ```
  
- SLES 15 SP5

  ```bash
  sudo zypper install -y curl git wget tar gcc glibc-devel-static make which patch docker containerd docker-buildx
  sudo wget -O /usr/local/bin/yq.v2 https://github.com/mikefarah/yq/releases/download/2.4.1/yq_linux_s390x
  sudo chmod 755 /usr/local/bin/yq.v2
  export CC=gcc
  ```

- Ubuntu (20.04, 22.04, 23.04)

  ```bash
  sudo apt-get update
  sudo apt-get install -y ca-certificates curl gnupg
  sudo install -m 0755 -d /etc/apt/keyrings
  curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
  sudo chmod a+r /etc/apt/keyrings/docker.gpg
  echo \
      "deb [arch="$(dpkg --print-architecture)" signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  "$(. /etc/os-release && echo "$VERSION_CODENAME")" stable" |
     sudo tee /etc/apt/sources.list.d/docker.list >/dev/null
  sudo apt-get update
  sudo apt-get install -y patch git curl tar gcc wget make docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin clang
  sudo wget -O /usr/local/bin/yq.v2 https://github.com/mikefarah/yq/releases/download/2.4.1/yq_linux_s390x
  sudo chmod 755 /usr/local/bin/yq.v2
  ```

## Step 4: Install prerequisites

### 4.1) Export Environment Variable

```bash
export SOURCE_ROOT=/<source_root>/
export PATCH_URL=https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Calico/3.26.1/patch
```

### 4.2) Install Go 1.20.5

Instructions for installing Go can be found [here](https://go.dev/dl/)

```bash
mkdir $SOURCE_ROOT/go
export GOPATH=$SOURCE_ROOT/go
```

### 4.3) Download ETCD v3.5.1 binary

```bash
cd $SOURCE_ROOT
wget --no-check-certificate https://github.com/etcd-io/etcd/releases/download/v3.5.1/etcd-v3.5.1-linux-s390x.tar.gz
tar xvf etcd-v3.5.1-linux-s390x.tar.gz
sudo cp -f etcd-v3.5.1-linux-s390x/etcd /usr/local/bin
```

## Step 5: Build required components and images

### 5.1) Start docker service

```bash
sudo service docker start
```

Next, install `buildx` for docker (Only on SLES 12.5):

```bash
cd $SOURCE_ROOT
wget https://github.com/docker/buildx/releases/download/v0.6.1/buildx-v0.6.1.linux-s390x
mkdir -p ~/.docker/cli-plugins
mv buildx-v0.6.1.linux-s390x ~/.docker/cli-plugins/docker-buildx
chmod a+x ~/.docker/cli-plugins/docker-buildx
```

### 5.2) Build bpftool image

This builds a docker image `calico/bpftool:v5.3-s390x`. Certain components require the binary provided in this image.

Clone the `projectcalico/bpftool` github repository:

```bash
git clone https://github.com/projectcalico/bpftool $GOPATH/src/github.com/projectcalico/bpftool
cd $GOPATH/src/github.com/projectcalico/bpftool
sed -i 's,buster-slim,bullseye-slim,g' Dockerfile.s390x
sed -i 's,libgcc-8-dev,libgcc-10-dev,g' Dockerfile.s390x
```

Then build the `calico/bpftool:v5.3-s390x` image:

```bash
ARCH=s390x VERSION=v5.3 make image
```

### 5.3) Build go-build

This builds a docker image `calico/go-build` that is used to build other components

Clone the `projectcalico/go-build` github repository.

```bash
rm -rf $GOPATH/src/github.com/projectcalico/go-build
git clone -b v0.85 https://github.com/projectcalico/go-build $GOPATH/src/github.com/projectcalico/go-build
cd $GOPATH/src/github.com/projectcalico/go-build
curl -s $PATCH_URL/go-build.patch | patch -p1
```

Then build`calico/go-build:v0.85` image:

```bash
ARCH=s390x VERSION=v0.85 ARCHIMAGE='$(DEFAULTIMAGE)' make image
docker tag calico/go-build:v0.85 calico/go-build:v0.85-s390x
```

### 5.4) Build BIRD

```
mkdir $GOPATH/tmp
cd $GOPATH/tmp
wget -O bird.tar.gz https://github.com/projectcalico/bird/tarball/v0.3.3-202-g7a77fb7
tar xvfz bird.tar.gz
cd projectcalico-bird-7a77fb7/
./build.sh
make image -f Makefile.calico
docker tag calico/bird:latest-s390x calico/bird:v0.3.3-202-g7a77fb73-s390x
cd $GOPATH
sudo rm -rf $GOPATH/tmp
```

### 5.5) Download Calico source code and apply patches

```bash
git clone -b v3.26.1 https://github.com/projectcalico/calico $GOPATH/src/github.com/projectcalico/calico
cd $GOPATH/src/github.com/projectcalico/calico
curl -s $PATCH_URL/calico.patch | patch -p1
```

### 5.6) Build Calico images and binaries

```bash
cd $GOPATH/src/github.com/projectcalico/calico
ARCH=s390x make image
ARCH=s390x make -C felix image
ARCH=s390x make -C api build
ARCH=s390x make bin/helm
```

### 5.7) Apply docker tags

Apply docker tags to label images with the version.

```bash
docker tag calico/node:latest-s390x calico/node:v3.26.1
docker tag calico/felix:latest-s390x calico/felix:v3.26.1
docker tag calico/typha:latest-s390x calico/typha:master-s390x
docker tag calico/typha:latest-s390x calico/typha:v3.26.1
docker tag calico/ctl:latest-s390x calico/ctl:v3.26.1
docker tag calico/cni:latest-s390x calico/cni:v3.26.1
docker tag calico/apiserver:latest-s390x docker.io/calico/apiserver:v3.26.1
docker tag calico/pod2daemon-flexvol:latest-s390x calico/pod2daemon:latest-s390x
docker tag calico/pod2daemon:latest-s390x calico/pod2daemon:v3.26.1
docker tag calico/pod2daemon-flexvol:latest-s390x calico/pod2daemon-flexvol:v3.26.1
docker tag calico/kube-controllers:latest-s390x calico/kube-controllers:v3.26.1
docker tag calico/dikastes:latest-s390x calico/dikastes:v3.26.1
docker tag calico/flannel-migration-controller:latest-s390x calico/flannel-migration-controller:v3.26.1
```

Verify that following docker images with respective tags are created:

```txt
REPOSITORY                                  TAG
calico/felix                          latest-s390x                 64898797f5e3   4 minutes ago    146MB
calico/felix                          v3.26.1                      64898797f5e3   4 minutes ago    146MB
felix                                 latest-s390x                 64898797f5e3   4 minutes ago    146MB
calico/node                           latest-s390x                 93b21b490973   5 minutes ago    247MB
calico/node                           v3.26.1                      93b21b490973   5 minutes ago    247MB
node                                  latest-s390x                 93b21b490973   5 minutes ago    247MB
calico/typha                          latest-s390x                 351d1a73b450   8 minutes ago    67.4MB
calico/typha                          master-s390x                 351d1a73b450   8 minutes ago    67.4MB
calico/typha                          v3.26.1                      351d1a73b450   8 minutes ago    67.4MB
typha                                 latest-s390x                 351d1a73b450   8 minutes ago    67.4MB
calico/dikastes                       latest-s390x                 600fd3be7027   9 minutes ago    38.1MB
calico/dikastes                       v3.26.1                      600fd3be7027   9 minutes ago    38.1MB
dikastes                              latest-s390x                 600fd3be7027   9 minutes ago    38.1MB
calico/flannel-migration-controller   latest-s390x                 079f3f00ef7c   10 minutes ago   123MB
calico/flannel-migration-controller   v3.26.1                      079f3f00ef7c   10 minutes ago   123MB
flannel-migration-controller          latest-s390x                 079f3f00ef7c   10 minutes ago   123MB
calico/kube-controllers               latest-s390x                 7508bcfe9d25   10 minutes ago   77.8MB
calico/kube-controllers               v3.26.1                      7508bcfe9d25   10 minutes ago   77.8MB
kube-controllers                      latest-s390x                 7508bcfe9d25   10 minutes ago   77.8MB
calico/apiserver                      latest-s390x                 5ecb5cff75d5   10 minutes ago   151MB
calico/apiserver                      v3.26.1                      5ecb5cff75d5   10 minutes ago   151MB
apiserver                             latest-s390x                 5ecb5cff75d5   10 minutes ago   151MB
calico/cni                            latest-s390x                 cd251942805f   13 minutes ago   217MB
calico/cni                            v3.26.1                      cd251942805f   13 minutes ago   217MB
cni                                   latest-s390x                 cd251942805f   13 minutes ago   217MB
calico/ctl                            latest-s390x                 dc6d0f5c79e8   13 minutes ago   80.8MB
calico/ctl                            v3.26.1                      dc6d0f5c79e8   13 minutes ago   80.8MB
ctl                                   latest-s390x                 dc6d0f5c79e8   13 minutes ago   80.8MB
calico/node-driver-registrar          latest-s390x                 faae308c7633   18 minutes ago   25MB
node-driver-registrar                 latest-s390x                 faae308c7633   18 minutes ago   25MB
calico/csi                            latest-s390x                 e58909618770   19 minutes ago   20.1MB
csi                                   latest-s390x                 e58909618770   19 minutes ago   20.1MB
calico/pod2daemon-flexvol             latest-s390x                 a1ec2ff771ab   19 minutes ago   11.3MB
calico/pod2daemon-flexvol             v3.26.1                      a1ec2ff771ab   19 minutes ago   11.3MB
calico/pod2daemon                     latest-s390x                 a1ec2ff771ab   19 minutes ago   11.3MB
calico/pod2daemon                     v3.26.1                      a1ec2ff771ab   19 minutes ago   11.3MB
pod2daemon-flexvol                    latest-s390x                 a1ec2ff771ab   19 minutes ago   11.3MB
calico/bird                           latest-s390x                 5c5649bbf8ab   46 minutes ago   5.95MB
calico/bird                           v0.3.3-202-g7a77fb73-s390x   5c5649bbf8ab   46 minutes ago   5.95MB
birdbuild-s390x                       latest                       631cdf4dec05   48 minutes ago   287MB
calico/go-build                       v0.85                        ffd4bd0f4526   53 minutes ago   5.22GB
calico/go-build                       v0.85-s390x                  ffd4bd0f4526   53 minutes ago   5.22GB
calico/bpftool                        v5.3-s390x                   369a48abfa1a   2 hours ago      1.17MB
```

### 5.8) Test Calico node

- First start `etcd` in background that is required for running `calico/node`

  ```bash
  etcd --listen-client-urls=http://127.0.0.1:2379 --advertise-client-urls=http://127.0.0.1:2379 &
  ```

- Start `calico/node`

  ```bash
  cd $GOPATH/src/github.com/projectcalico/calico/calicoctl
  sudo ETCD_ENDPOINTS=http://127.0.0.1:2379 bin/calicoctl-linux-s390x node run --node-image=calico/node:latest-s390x
  ```

Check the output and confirm that `calico/node` is successfully started.

## Step 6: Calico testcases (Optional)

### 6.1) Build calico/dind

- Clone the `projectcalico/dind` github repository

  ```bash
  git clone https://github.com/projectcalico/dind $GOPATH/src/github.com/projectcalico/dind
  cd $GOPATH/src/github.com/projectcalico/dind
  ```

- Build the dind image

  ```bash
  docker build -t calico/dind -f Dockerfile-s390x .
  ```

### 6.2) Copy ETCD artifact

```bash
cd $GOPATH/src/github.com/projectcalico/calico/node
mkdir -p calico_test/pkg
cp $SOURCE_ROOT/etcd-v3.5.1-linux-s390x.tar.gz calico_test/pkg
```

### 6.3) Execute Calico Tests

_**Note:**_ While running below command for running tests, make sure `etcd` and `calico-node` are not running already. Kill `etcd` process and stop `calico-node` container using following commands:

```bash
sudo pkill etcd
docker rm -f calico-node
```

Execute test cases for Calico components

```bash
cd $GOPATH/src/github.com/projectcalico/calico/node
ARCH=s390x CALICOCTL_VER=latest CNI_VER=latest-s390x make test_image
docker tag calico/test:latest-s390x calico/test:latest
ARCH=s390x CALICOCTL_VER=latest CNI_VER=latest-s390x make st

cd $GOPATH/src/github.com/projectcalico/calico/felix
ARCH=s390x make ut

cd $GOPATH/src/github.com/projectcalico/calico/kube-controllers
ARCH=s390x make fv

cd $GOPATH/src/github.com/projectcalico/calico/calicoctl
ARCH=s390x make test

cd $GOPATH/src/github.com/projectcalico/calico/cni-plugin
ARCH=s390x make ut

cd $GOPATH/src/github.com/projectcalico/calico/confd
ARCH=s390x make ut

cd $GOPATH/src/github.com/projectcalico/calico/app-policy
ARCH=s390x make ut

cd $GOPATH/src/github.com/projectcalico/calico/apiserver
ARCH=s390x make test

cd $GOPATH/src/github.com/projectcalico/calico/api
ARCH=s390x make test

cd $GOPATH/src/github.com/projectcalico/calico/typha
ARCH=s390x make ut

cd $GOPATH/src/github.com/projectcalico/calico/pod2daemon
ARCH=s390x make test

cd $GOPATH/src/github.com/projectcalico/calico/libcalico-go
ARCH=s390x make ut
```

### 6.4) Verify test results

Test results for individual components can be found in their respective repository under `report` folder.

Following example shows how to rerun a failing test cases in `Node` module:

```bash
cd $GOPATH/src/github.com/projectcalico/calico/node
ARCH=s390x CALICOCTL_VER=latest CNI_VER=latest-s390x make st ST_TO_RUN="tests/st/bgp/test_ipip.py:TestIPIP.test_gce_rr_1"
```

For example, expected output for a successful `Node` test case result:

```log
----------------------------------------------------------------------
XML: /code/report/nosetests.xml
[success] 100.00% tests.st.bgp.test_single_route_reflector.TestSingleRouteReflector.test_bird_single_route_reflector: 90.3319s
----------------------------------------------------------------------
Ran 1 test in 90.601s

OK
make stop-etcd
make[1]: Entering directory '/home/test/go/src/github.com/projectcalico/calico/node'
calico-etcd
make[1]: Leaving directory '/home/test/go/src/github.com/projectcalico/calico/node'
```

_**Note:**_

- `tests.st.bgp.test_ipip.TestIPIP.test_issue_1584_0_bird` of `Node` component fails for both `s390x` and `x86` on some distros.
- Many of `tests.st.bgp.test_*` and `nose.suite` tests of `Node` component fails for both `s390x` and `x86` on `RHEL 9.x,7.8 and Ubuntu 22/23.x`. There are because of cgroup not being mounted.
- There are intermittent test failures in `Node` component. To run a subset of failed tests, you can refer [here](https://github.com/projectcalico/calico/tree/master/node#how-can-i-run-a-subset-of-the-tests) for more information.
- Some intermittent test failures in `Typha` component are observed in `fv-tests/server_test.go` which can be addressed by re-running the testcase and/or using `systemd` `Cgroup Driver` for Docker.
- Increase `open files` `ulimit` setting if test fails with `too many open files` error.

## 7. Calico Integration

Please refer to [Calico with Kubernetes](https://github.com/linux-on-ibm-z/docs/wiki/Building-Calico-with-Kubernetes) for more information.

## References

- https://github.com/projectcalico
