# Building Calico

The instructions specify the steps to build [Calico](https://www.tigera.io/project-calico/) version v3.31.4 on Linux on IBM Z for following distributions:

- RHEL (8.10, 9.6, 9.7, 10.0)
- SLES (15 SP7)
- Ubuntu (22.04, 24.04, 25.10)

### **_General Notes:_**

- _When following the steps below please use a standard permission user unless otherwise specified._
- _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._
- _`<host_run_etcd_ip>` and `<host-ip>` will be referred to the IP address of the host where etcd service is run._
- _Please note that in case if any calico module build gets failed, make sure to run `make clean` before rerunning the build command._

## 1. Build environment set up

- Ensure the current user belongs to group `docker`:

Use the below command to add group `docker` if it does not exist:

```bash
sudo groupadd docker
```

Use the below command to add current user to group `docker` if it has not been done:

```bash
sudo usermod -aG docker $USER && newgrp docker
```

## 2. Build using script

If you want to build Calico using manual steps, go to STEP 3.

Use the following commands to build Calico using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Calico). Please make sure you have wget installed.

```bash
wget https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Calico/3.31.4/build_calico.sh

# Build Calico
bash build_calico.sh   [Provide -t option for executing build with tests]
```

If the build and tests complete successfully, go to STEP 7. In case of error, check logs at `<source_root>/logs/` for more details or go to STEP 3 to follow manual build steps.

In case build is successful but tests fail, run the following command to set Calico environment and go to STEP 6.4.


## 3. Install Dependencies

```bash
export SOURCE_ROOT=/<source_root>/
export PATCH_URL="https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Calico/3.31.4/patch"
```

### 3.1.  Install Basic Dependencies

* RHEL (8.10, 9.6, 9.7)

  ```bash
  sudo yum remove -y podman buildah
  sudo yum install -y yum-utils
  sudo yum-config-manager --add-repo https://download.docker.com/linux/rhel/docker-ce.repo
  sudo yum install -y curl git wget tar gcc glibc.s390x docker-ce docker-ce-cli containerd.io make which patch iproute-devel
  export CC=gcc
  ```

* RHEL 10.0

  ```bash
  sudo rm -f /etc/yum.repos.d/docker*.repo
  sudo dnf clean all
  sudo dnf remove -y podman buildah
  sudo dnf install -y dnf-plugins-core
  sudo dnf config-manager --add-repo https://download.docker.com/linux/rhel/docker-ce.repo
  sudo dnf install -y --allowerasing curl git wget tar gcc glibc.s390x docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin make which patch iproute-devel 2>&1 | tee -a "$LOG_FILE"
  export CC=gcc
  ```

* SLES (15 SP7)

  ```bash
  sudo zypper install -y curl git wget tar gcc glibc-devel-static make which patch docker containerd docker-buildx iproute2
  export CC=gcc
  ```

* Ubuntu (22.04, 24.04, 25.10)

  ```bash
  sudo apt-get update
  sudo apt-get install -y ca-certificates curl gnupg iproute2
  
  if [[ $DISTRO == "ubuntu-24.04" ]]; then 
      sudo apt-get install -y software-properties-common
      sudo add-apt-repository -y universe
      sudo apt-get update
  fi
      
  sudo install -m 0755 -d /etc/apt/keyrings
  curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
  sudo chmod a+r /etc/apt/keyrings/docker.gpg
  echo \
      "deb [arch="$(dpkg --print-architecture)" signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  "$(. /etc/os-release && echo "$VERSION_CODENAME")" stable" |
     sudo tee /etc/apt/sources.list.d/docker.list >/dev/null
  sudo apt-get update
  sudo apt-get install -y patch git curl tar gcc wget make docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

  if [[ $DISTRO == "ubuntu-24.04" ]]; then
      sudo apt-get install -y libclang1-18 2>&1 | tee -a "$LOG_FILE"
  else
      sudo apt-get install -y clang 2>&1 | tee -a "$LOG_FILE"
  fi 
  ```

## 4. Install prerequisites

### 4.1. Install Go 1.24.11

```bash
cd $SOURCE_ROOT
export GO_VERSION="1.24.13"
wget -q  https://go.dev/dl/go"$GO_VERSION".linux-s390x.tar.gz
chmod ugo+r go"$GO_VERSION".linux-s390x.tar.gz
sudo tar -C /usr/local -xzf go"$GO_VERSION".linux-s390x.tar.gz
sudo ln -sf /usr/local/go/bin/go /usr/bin/
sudo ln -sf /usr/local/go/bin/gofmt /usr/bin/
sudo ln -sf /usr/bin/gcc /usr/bin/s390x-linux-gnu-gcc # (Only on RHEL and SLES)
go version
```
### 4.2. Export Go path
```bash
mkdir $SOURCE_ROOT/go
export GOPATH=$SOURCE_ROOT/go
```

### 4.3. Download ETCD v3.5.6 binary

```bash
cd $SOURCE_ROOT
wget -q --no-check-certificate https://github.com/etcd-io/etcd/releases/download/v3.5.6/etcd-v3.5.6-linux-s390x.tar.gz
tar xvf etcd-v3.5.6-linux-s390x.tar.gz
sudo cp -f etcd-v3.5.6-linux-s390x/etcd /usr/local/bin
```

## 5. Build required components and images

### 5.1. Start docker service

```bash
sudo service docker start
```
### 5.2. Get calico/go-build

```bash
GOBUILD_VERSION="1.24.13-llvm18.1.8-k8s1.32.13"
docker pull calico/go-build:${GOBUILD_VERSION}
```

### 5.3. Download Calico source code and apply patches

```bash
git clone -b v3.31.4 --depth 1 https://github.com/projectcalico/calico $GOPATH/src/github.com/projectcalico/calico
cd $GOPATH/src/github.com/projectcalico/calico
curl -s $PATCH_URL/calico.patch | git apply --ignore-whitespace -
```

### 5.4. Build Calico images and binaries

```bash
cd $GOPATH/src/github.com/projectcalico/calico
export SKIP_FIX_CHANGED=true # (Only on Ubuntu 25.10 and Ubuntu 24.04)
ARCH=s390x SKIP_PROTOBUF=true make image
ARCH=s390x make -C goldmane image
ARCH=s390x make -C whisker-backend image
ARCH=s390x make -C felix image
ARCH=s390x make -C api build
ARCH=s390x make bin/helm
```

### 5.5. Apply docker tags

Apply docker tags to label images with the version.

```bash
docker tag calico/node:latest-s390x quay.io/calico/node:v3.31.4
docker tag calico/typha:latest-s390x quay.io/calico/typha:v3.31.4
docker tag calico/ctl:latest-s390x quay.io/calico/ctl:v3.31.4
docker tag calico/cni:latest-s390x quay.io/calico/cni:v3.31.4
docker tag calico/apiserver:latest-s390x quay.io/calico/apiserver:v3.31.4
docker tag calico/pod2daemon-flexvol:latest-s390x quay.io/calico/pod2daemon-flexvol:v3.31.4
docker tag calico/node-driver-registrar:latest-s390x quay.io/calico/node-driver-registrar:v3.31.4
docker tag calico/csi:latest-s390x quay.io/calico/csi:v3.31.4
docker tag calico/kube-controllers:latest-s390x quay.io/calico/kube-controllers:v3.31.4
docker tag calico/dikastes:latest-s390x quay.io/calico/dikastes:v3.31.4
docker tag calico/flannel-migration-controller:latest-s390x quay.io/calico/flannel-migration-controller:v3.31.4
docker tag calico/goldmane:latest-s390x quay.io/calico/goldmane:v3.31.4
docker tag calico/whisker-backend:latest-s390x quay.io/calico/whisker-backend:v3.31.4
```

Verify that following docker images with respective tags are created:

```txt
REPOSITORY                                      TAG
calico/felix-test                               latest-s390x
calico/whisker-backend                          latest-s390x
whisker-backend                                 latest-s390x
quay.io/calico/whisker-backend                  v3.31.4
calico/goldmane                                 latest-s390x
goldmane                                        latest-s390x
quay.io/calico/goldmane                         v3.31.4
calico/node                                     latest-s390x
quay.io/calico/node                             v3.31.4
node                                            latest-s390x
calico/typha                                    latest-s390x
quay.io/calico/typha                            v3.31.4
typha                                           latest-s390x
calico/dikastes                                 latest-s390x
quay.io/calico/dikastes                         v3.31.4
dikastes                                        latest-s390x
calico/flannel-migration-controller             latest-s390x
quay.io/calico/flannel-migration-controller     v3.31.4
flannel-migration-controller                    latest-s390x
calico/kube-controllers                         latest-s390x
quay.io/calico/kube-controllers                 v3.31.4
kube-controllers                                latest-s390x
calico/apiserver                                latest-s390x
quay.io/calico/apiserver                        v3.31.4
apiserver                                       latest-s390x
calico/cni                                      latest-s390x
quay.io/calico/cni                              v3.31.4
cni                                             latest-s390x
calico/ctl                                      latest-s390x
quay.io/calico/ctl                              v3.31.4
ctl                                             latest-s390x
calico/node-driver-registrar                    latest-s390x
quay.io/calico/node-driver-registrar            v3.31.4
node-driver-registrar                           latest-s390x
calico/csi                                      latest-s390x
quay.io/calico/csi                              v3.31.4
csi                                             latest-s390x
calico/pod2daemon-flexvol                       latest-s390x
quay.io/calico/pod2daemon-flexvol               v3.31.4
pod2daemon-flexvol                              latest-s390x
calico/go-build                                 1.24.13-llvm18.1.8-k8s1.32.8

### 5.6. Test Calico node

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

## 6. Calico testcases (Optional)

### 6.1. Build rancher/kubectl:1.33.3

  ```bash
  cd $SOURCE_ROOT
  wget --no-check-certificate $PATCH_URL/Dockerfile
  docker build -t rancher/kubectl:1.33.3 .
  ```

### 6.2. Build calico/dind

- Clone the `projectcalico/dind` github repository

  ```bash
  git clone https://github.com/projectcalico/dind $GOPATH/src/github.com/projectcalico/dind
  cd $GOPATH/src/github.com/projectcalico/dind
  ```

- Build the dind image

  ```bash
  docker build -t calico/dind -f Dockerfile-s390x .
  ```

### 6.3. Copy ETCD artifact

```bash
cd $GOPATH/src/github.com/projectcalico/calico/node
mkdir -p calico_test/pkg
cp $SOURCE_ROOT/etcd-v3.5.6-linux-s390x.tar.gz calico_test/pkg
```

### 6.4. Execute Calico Tests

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

sudo mkdir -p /etc/systemd/system/docker.service.d
sudo tee /etc/systemd/system/docker.service.d/override.conf >/dev/null <<EOF
[Service]
Environment="DOCKER_MIN_API_VERSION=1.24"
EOF
sudo systemctl daemon-reload
sudo systemctl restart docker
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

### 6.5. Verify test results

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

- `statusrep/status_file_reporter_test.go` of `Felix` component fails for both `s390x` and `x86` on some distros.
- Many of `tests.st.bgp.test_*` and `nose.suite` tests of `Node` component fails for both `s390x` and `x86` on `RHEL 9.x and Ubuntu 22.04`. There are because of cgroup not being mounted.
- There are intermittent test failures in `Node` component. To run a subset of failed tests, you can refer [here](https://github.com/projectcalico/calico/tree/master/node#how-can-i-run-a-subset-of-the-tests) for more information.
- Some intermittent test failures in `Typha` component are observed in `fv-tests/server_test.go` which can be addressed by re-running the testcase and/or using `systemd` `Cgroup Driver` for Docker.
- Some intermittent test failures in `Cni-plugin` and `Felix` components are observed in `tests/calico_cni_k8s_test.go` and `proxy/health_check_nodeport_test.go` respectively which can be addressed by re-running the testcase.
- Increase `open files` `ulimit` setting if test fails with `too many open files` error.

## 7. Calico Integration

Please refer to [Calico with Kubernetes](https://github.com/linux-on-ibm-z/docs/wiki/Building-Calico-with-Kubernetes) for more information.

## References:

- https://github.com/projectcalico
