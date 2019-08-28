# Integrating Calico with Kubernetes

Calico enables networking and network policy in Kubernetes clusters across the cloud. The instructions provided you the steps to integrate Calico with Kubernetes on Linux on IBM Z for following distribution:

*    RHEL (7.5, 7.6)
*    Ubuntu (16.04, 18.04, 19.04)
*    SLES (12 SP4, 15, 15 SP1) 

_**General Notes:**_
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

### 1. Build Calico basic components

Instructions for building the basic Calico components, which includes `calicoctl` and `calico/node`can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Calico)

### 2. Build Kubernetes Support

#### 2.1 Build  `Pod2Daemon` image
* This builds a docker image `pod2dameon` that will be used when running kubernetes with Calico
  ```shell 
  git clone https://github.com/projectcalico/pod2daemon.git $GOPATH/src/github.com/projectcalico/pod2daemon
  cd $GOPATH/src/github.com/projectcalico/pod2daemon
  git checkout v3.8.1
  ```
* Build binaries and image
  ```shell
  ARCH=s390x make image
  docker tag calico/pod2daemon-flexvol:latest-s390x  calico/pod2daemon-flexvol:v3.8.1
  ```

#### 2.2. Build the Calico network policy controller
* Download the source code
  ```bash
  git clone https://github.com/projectcalico/k8s-policy.git $GOPATH/src/github.com/projectcalico/k8s-policy
  cd $GOPATH/src/github.com/projectcalico/k8s-policy
  git checkout v3.8.1
  ARCH=s390x make image
  docker tag calico/kube-controllers:latest-s390x calico/kube-controllers:v3.8.1
  ```

### 3. Install Calico in Kubernetes environment
Once you have all necessary components built on z systems, you can

* Run `calico/node` by
  ```
  sudo ETCD_ENDPOINTS=http://<ETCD_IP>:<ETCD_PORT> calicoctl node run --node-image=quay.io/calico/node-s390x:v3.8.1
  ```

  This assumes you already have `calicoctl` built from the [basic calico building instruction](https://github.com/linux-on-ibm-z/docs/wiki/Building-Calico) and its location is in your `PATH` environment variable.


* Configure and run your Kubernetes following [here](https://docs.projectcalico.org/v3.8/getting-started/kubernetes/)

     Note: If you run into problems like `Readiness probe failed: Get http://localhost:9099/readiness: dial tcp [::1]:9099: connect: connection refused` on ubuntu 19.04 when running kubernetes, 
     it might be because Calico requires net.ipv4.conf.all.rp_filter to be set to 0 or 1. 
     Try doing
    ```shell
    sysctl -w net.ipv4.conf.all.rp_filter=1
    ```
    
    and retry creating the pods. See [this issue](https://github.com/projectcalico/calico/issues/2345) for more information about the error
     
* Install the calico policy controller following [here](https://docs.projectcalico.org/v3.8/getting-started/kubernetes/installation/calico)



### 4. Usage samples
The demos of the simple usage of calico with Kubernetes can be found at

* [Simple policy tutorial](https://docs.projectcalico.org/v3.8/security/simple-policy)
* [Stars policy tutorial](https://docs.projectcalico.org/v3.8/security/stars-policy/)
* [Advanced policy tutorial](https://docs.projectcalico.org/v3.8/security/advanced-policy)

 