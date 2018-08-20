# Integrating Calico with Kubernetes

Calico enables networking and network policy in Kubernetes clusters across the cloud. The instructions provided you the steps to integrate Calico with Kubernetes on Linux on IBM Z for following distribution:

*    RHEL (7.3, 7.4, 7.5)
*    Ubuntu (16.04, 18.04)
*    SLES 12 SP3 

_**General Notes:**_
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

### 1. Build Calico basic components

Instructions for building the basic Calico components, which includes `calicoctl` and `calico/node` can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Calico)

### 2. Build Kubernetes Support
#### 2.1. Install Calico CNI plugins
* Create `/opt/cni/bin` on your machine
  ```bash
  sudo mkdir -p /opt/cni/bin
  ```

* Download the source code for cni-plugin
  ```bash
  sudo mkdir -p /opt/cni/bin
  git clone https://github.com/projectcalico/cni-plugin.git $GOPATH/src/github.com/projectcalico/cni-plugin
  cd $GOPATH/src/github.com/projectcalico/cni-plugin
  git checkout v3.1.3
  mkdir dist
  ARCH=s390x make image
  sudo cp dist/s390x/* /opt/cni/bin
  docker tag calico/cni-s390x:latest quay.io/calico/cni-s390x:v3.1.3
  ```

#### 2.2. Build the Calico network policy controller
* Download the source code
  ```bash
  git clone https://github.com/projectcalico/k8s-policy.git $GOPATH/src/github.com/projectcalico/k8s-policy
  cd $GOPATH/src/github.com/projectcalico/k8s-policy
  git checkout v3.1.3
  ARCH=s390x make image
  docker tag calico/kube-controllers-s390x quay.io/calico/kube-controllers:v3.1.3
  docker tag calico/kube-controllers-s390x quay.io/calico/kube-controllers-s390x:v3.1.3
  ```

### 3. Install Calico in Kubernetes environment
Once you have all necessary components built on z systems, you can

* Run `calico/node` by
  ```
  sudo ETCD_ENDPOINTS=http://<ETCD_IP>:<ETCD_PORT> calicoctl node run --node-image=quay.io/calico/node-s390x:v3.1.3
  ```

  This assumes you already have `calicoctl` built from the [basic calico building instruction](https://github.com/linux-on-ibm-z/docs/wiki/Building-Calico) and its location is in your `PATH` environment variable.


* Configure and run your Kubernetes following [here](https://docs.projectcalico.org/v3.1/getting-started/kubernetes/)

* Install the calico policy controller following [here](https://docs.projectcalico.org/v3.1/getting-started/kubernetes/installation/calico)

### 4. Usage samples
The demos of the simple usage of calico with Kubernetes can be found at

* [Simple policy demo](https://docs.projectcalico.org/v3.1/getting-started/kubernetes/tutorials/simple-policy)
* [Star policy demo](https://docs.projectcalico.org/v3.1/getting-started/kubernetes/tutorials/stars-policy/)
* [Advanced policy demo](https://docs.projectcalico.org/v3.1/getting-started/kubernetes/tutorials/advanced-policy)

So far the Simple policy demo has been verified on s390x with Kubernetes v1.7.4, when the porting was conducted. Also note that all images (e.g., nginx, busybox) used in the demo should be s390x compatible. Images pulled directly from the Internet can be used for x86 only, using them on Linux on z will lead to errors.
 