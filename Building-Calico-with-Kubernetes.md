# Integrating Calico with Kubernetes

[Calico](https://www.tigera.io/project-calico/) enables networking and network policy in Kubernetes clusters across the cloud. The instructions provided you the steps to integrate Calico with Kubernetes on Linux on IBM Z for following distribution:

- RHEL (7.8, 7.9, 8.6, 8.7, 9.0, 9.1)
- SLES (12 SP5, 15 SP4)
- Ubuntu (20.04, 22.04, 22.10, 23.04)

_**General Notes:**_

- _When following the steps below please use a standard permission user unless otherwise specified._

- _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

- _Following build instructions were tested using Kubernetes version 1.27.1_

## Step 1: Build Calico basic components

Instructions for building the basic Calico components, which includes `calico/ctl` , `calico/node` and `calico/kube-controllers` can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Calico)

## Step 2: Build Kubernetes Support

### 2.1) Export Environment Variable

```bash
export PATCH_URL=https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Calico/3.25.1/patch
```

### 2.2) Build the `Tigera Operator` image

- This builds a docker image `tigera/operator` that will be used to manage the lifecycle of a Calico installation on Kubernetes.

  ```bash
  mkdir -p $GOPATH/src/github.com/tigera/operator
  git clone -b v1.29.3 https://github.com/tigera/operator $GOPATH/src/github.com/tigera/operator

  cd $GOPATH/src/github.com/tigera/operator
  cp build/Dockerfile.amd64 build/Dockerfile.s390x
  curl -s $PATCH_URL/operator.patch | git apply -
  make image
  # The built image needs to be tagged with the version number to correctly work with kubernetes
  docker tag tigera/operator:latest-s390x quay.io/tigera/operator:v1.29.3
  ```

### 2.3) Build the `node-driver-registrar` image

```bash
cd $GOPATH/src/github.com/projectcalico/calico/pod2daemon/
make image
docker tag calico/node-driver-registrar:latest-s390x calico/node-driver-registrar:v3.25.1
```

- Verify the following images are on the system:

  ```txt
  REPOSITORY                                  TAG
  calico/kube-controllers                       latest-s390x
  calico/node-driver-registrar                  latest-s390x
  tigera/operator                               latest-s390x
  calico/felix                                  latest-s390x
  calico/node                                   latest-s390x
  calico/typha                                  latest-s390x
  calico/dikastes                               latest-s390x
  calico/flannel-migration-controller           latest-s390x
  calico/apiserver                              latest-s390x
  calico/cni                                    latest-s390x
  calico/ctl                                    latest-s390x
  calico/csi                                    latest-s390x
  calico/pod2daemon-flexvol                     latest-s390x
  calico/pod2daemon                             latest-s390x
  calico/bird                                   latest-s390x
  calico/kube-controllers                       v3.25.1
  calico/node-driver-registrar                  v3.25.1
  calico/felix                                  v3.25.1
  calico/node                                   v3.25.1
  calico/typha                                  v3.25.1
  calico/dikastes                               v3.25.1
  calico/flannel-migration-controller           v3.25.1
  calico/apiserver                              v3.25.1
  calico/cni                                    v3.25.1
  calico/ctl                                    v3.25.1
  calico/pod2daemon-flexvol                     v3.25.1
  calico/pod2daemon                             v3.25.1
  ```

## Step 3: Install Calico in Kubernetes environment

Once you have all necessary components built on Z systems, you can

- Configure and run your Kubernetes following [here](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/)

- Install Calico as per [instructions](https://docs.tigera.io/calico/latest/getting-started/kubernetes/quickstart#install-calico); ensure `tigera-opeartor.yaml` and `custom-resources.yaml` have correct values reflecting the operational cluster:

```
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.25.1/manifests/tigera-operator.yaml
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.25.1/manifests/custom-resources.yaml
```

- Following `pods` are expected following a successful deployment:

```
NAMESPACE          NAME                                          READY   STATUS    RESTARTS   AGE
calico-apiserver   calico-apiserver-64b64b65fd-pr7gp             1/1     Running   0          47s
calico-apiserver   calico-apiserver-64b64b65fd-sjkbn             1/1     Running   0          47s
calico-system      calico-kube-controllers-789dc4c76b-cmjll      1/1     Running   0          48s
calico-system      calico-node-pqsjn                             1/1     Running   0          48s
calico-system      calico-typha-569d4c554b-9dvfq                 1/1     Running   0          48s
calico-system      csi-node-driver-wkp5k                         2/2     Running   0          48s
kube-flannel       kube-flannel-ds-2p4k9                         1/1     Running   0          3d20h
kube-system        coredns-5d78c9869d-xxtwv                      1/1     Running   0          3d20h
kube-system        coredns-5d78c9869d-zbsd8                      1/1     Running   0          3d20h
kube-system        etcd-sacks1.fyre.ibm.com                      1/1     Running   1          3d20h
kube-system        kube-apiserver-sacks1.fyre.ibm.com            1/1     Running   1          3d20h
kube-system        kube-controller-manager-sacks1.fyre.ibm.com   1/1     Running   1          3d20h
kube-system        kube-proxy-7vnk2                              1/1     Running   0          3d20h
kube-system        kube-scheduler-sacks1.fyre.ibm.com            1/1     Running   1          3d20h
tigera-operator    tigera-operator-549d4f9bdb-vsrtw              1/1     Running   0          22h
```

## Step 4: (Optional) Use Calico network policy on top of flannel networking - [Flannel](https://docs.projectcalico.org/getting-started/kubernetes/flannel/)

- Ensure you have a Calico [compatible](https://docs.projectcalico.org/getting-started/kubernetes/requirements) Kubernetes cluster

- Download and install [flannel](https://docs.tigera.io/calico/latest/getting-started/kubernetes/flannel/install-for-flannel) networking manifest for the Kubernetes API datastore

```
curl https://raw.githubusercontent.com/projectcalico/calico/v3.25.1/manifests/canal.yaml -O
kubectl apply -f canal.yaml
```

- Following `pods` are expected upon successful deployment:

```
NAMESPACE          NAME                                          READY   STATUS    RESTARTS   AGE
calico-apiserver   calico-apiserver-64b64b65fd-pr7gp             1/1     Running   0          13m
calico-apiserver   calico-apiserver-64b64b65fd-sjkbn             1/1     Running   0          13m
calico-system      calico-kube-controllers-789dc4c76b-cmjll      1/1     Running   0          13m
calico-system      calico-node-pqsjn                             1/1     Running   0          13m
calico-system      calico-typha-569d4c554b-9dvfq                 1/1     Running   0          13m
calico-system      csi-node-driver-wkp5k                         2/2     Running   0          13m
kube-flannel       kube-flannel-ds-2p4k9                         1/1     Running   0          3d20h
kube-system        calico-kube-controllers-674fff74c8-lmmj5      1/1     Running   0          23s
kube-system        canal-lv7ng                                   2/2     Running   0          23s
kube-system        coredns-5d78c9869d-xxtwv                      1/1     Running   0          3d20h
kube-system        coredns-5d78c9869d-zbsd8                      1/1     Running   0          3d20h
kube-system        etcd-sacks1.fyre.ibm.com                      1/1     Running   1          3d20h
kube-system        kube-apiserver-sacks1.fyre.ibm.com            1/1     Running   1          3d20h
kube-system        kube-controller-manager-sacks1.fyre.ibm.com   1/1     Running   1          3d20h
kube-system        kube-proxy-7vnk2                              1/1     Running   0          3d20h
kube-system        kube-scheduler-sacks1.fyre.ibm.com            1/1     Running   1          3d20h
tigera-operator    tigera-operator-549d4f9bdb-vsrtw              1/1     Running   0          22h
```

## Networking test tutorial

- https://docs.tigera.io/calico/latest/getting-started/kubernetes/hardway/test-networking
