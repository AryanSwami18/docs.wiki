# Integrating Calico with Istio in Kubernetes

Calico integrates with Istio to enable networking and network policy in Kubernetes clusters across the cloud. The instructions provided you the steps to integrate Calico with Istio in Kubernetes on Linux on IBM Z for following distribution:

* RHEL (7.6, 7.7, 8.1, 8.2)
* Ubuntu (16.04, 18.04, 20.04)
* SLES (12 SP4, 15 SP1)

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

* _Following build instructions were tested using Kubernetes version 1.18.3._
  * Instructions to install Kubernetes can be found [here](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/#installing-kubeadm-kubelet-and-kubectl)

## Step 1: Prerequisites

* Set environment variables

  ```bash
  export SOURCE_ROOT=/<source_root>/
  ```

## Step 2: Setup Calico

### 2.1) Build Calico

Follow [Building Calico 3.x](https://github.com/linux-on-ibm-z/docs/wiki/Building-Calico-3.x) upto the end of Step 4.8.

### 2.2) Build calico/dikastes:v3.14.1

```bash
export PATCH_URL=https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Calico/3.14.1/patch
```

* Build calico/go-build:v0.24

  ```bash
  cd $GOPATH/src/github.com/projectcalico/go-build
  git checkout -f v0.24
  curl $PATCH_URL/Dockerfile.s390x.v0.24.diff | git apply -
  ARCH=s390x VERSION=v0.24 ARCHIMAGE='$(DEFAULTIMAGE)' make image
  ```

* Build calico/protoc:v0.1-s390x

  ```bash
  cd $GOPATH/src/github.com/projectcalico
  git clone https://github.com/projectcalico/docker-protobuf.git
  cd docker-protobuf
  curl $PATCH_URL/Dockerfile-s390x.protoc.diff | git apply -
  docker build -t calico/protoc:v0.1-s390x -f Dockerfile-s390x .
  ```

* Build calico/dikastes:v3.14.1

  ```bash
  cd $GOPATH/src/github.com/projectcalico
  git clone -b v3.14.1 https://github.com/projectcalico/app-policy.git
  cd app-policy
  curl $PATCH_URL/Dockerfile.s390x.dikastes.diff | git apply -
  ARCH=s390x make image
  docker tag calico/dikastes:latest-s390x calico/dikastes:v3.14.1
  docker rmi calico/dikastes:latest-s390x
  ```

### 2.3) Setup Calico in Kubernetes

* Follow [Integrating Calico with Kubernetes](https://github.com/linux-on-ibm-z/docs/wiki/Building-Calico-with-Kubernetes)

* Setup calicoctl by following: [Install calicoctl as a Kubernetes pod](https://docs.projectcalico.org/archive/v3.14/getting-started/clis/calicoctl/install#installing-calicoctl-as-a-kubernetes-pod)

## Step 3: Setup Istio

### 3.1) Build Istio

Follow [Building Istio](https://github.com/linux-on-ibm-z/docs/wiki/Building-Istio) upto the end of Step 3.

Follow [Integrating Istio with Kubernetes](https://github.com/linux-on-ibm-z/docs/wiki/Building-Istio-with-Kubernetes) section: **Build Istio component Images**

### 3.2) Integrate Istio into Kubernetes

### Enable Network Policy

* Install flexvolume driver:

  ```bash
  sudo mkdir -p /usr/libexec/kubernetes/kubelet-plugins/volume/exec/nodeagent~uds
  sudo docker run --rm \
    -v /usr/libexec/kubernetes/kubelet-plugins/volume/exec/nodeagent~uds:/host/driver \
    calico/pod2daemon-flexvol:v3.14.1
  ```

* Follow [Enable Calico application layer policy for Istio](https://docs.projectcalico.org/archive/v3.14/security/app-layer-policy)
  * _**NOTE:**_ Instead of following the **Install Istio** section, perform the following to start the istio pods:

    ```bash
    cd $GOPATH/src/istio.io/istio
    ./install/updateVersion.sh
    kubectl apply -f install/kubernetes/helm/istio-init/files/
    kubectl apply -f install/kubernetes/istio-demo-auth.yaml
    ```

### Enforce Network Policy

* Once all the above has been complete, you can create and enforce policies via: [Enforce network policy using Istio](https://docs.projectcalico.org/archive/v3.14/security/enforce-policy-istio)
