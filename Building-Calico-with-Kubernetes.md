# Integrating Calico with Kubernetes

Calico enables networking and network policy in Kubernetes clusters across the cloud. The instructions provided you the steps to integrate Calico with Kubernetes on Linux on IBM Z for following distribution:

* RHEL (7.8, 7.9, 8.2, 8.4, 8.5)
* SLES (12 SP5, 15 SP3)
* Ubuntu (18.04, 20.04)

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

* _Following build instructions were tested using Kubernetes version 1.22.5_

## Step 1: Build Calico basic components

Instructions for building the basic Calico components, which includes `calicoctl` and `calico/node` can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Calico)

## Step 2: Build Kubernetes Support

* Export Environment Variable

  ```bash
  export PATCH_URL=https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Calico/3.21.2/patch
  ```

### 2.1) Build the Calico network policy controller

* Download the source code

  ```bash
  git clone -b v3.21.2 https://github.com/projectcalico/k8s-policy.git $GOPATH/src/github.com/projectcalico/k8s-policy
  cd $GOPATH/src/github.com/projectcalico/k8s-policy
  ARCH=s390x CALICOCTL_VER=latest CNI_VER=latest-s390x EXTRA_DOCKER_ARGS="-v `pwd`/../:/go/src/github.com/projectcalico" make image
  ```

### 2.2) Build the `Tigera Operator` image

* This builds a docker image `tigera/operator` that will be used to manage the lifecycle of a Calico installation on Kubernetes
  ```bash
  mkdir -p $GOPATH/src/github.com/tigera/operator
  git clone -b v1.23.3 https://github.com/tigera/operator $GOPATH/src/github.com/tigera/operator
  cd $GOPATH/src/github.com/tigera/operator
  curl -s $PATCH_URL/operator.patch | git apply -
  wget -O Dockerfile.s390x $PATCH_URL/Dockerfile.s390x.operator
  mv Dockerfile.s390x $GOPATH/src/github.com/tigera/operator/build
  docker tag calico/go-build:v0.59 calico/go-build:v0.59-s390x
  ```

* Build image

  ```bash
  cd $GOPATH/src/github.com/tigera/operator
  ARCH=s390x GO_BUILD_VER=v0.59 make image
  ```

### 2.3) Tag the docker images

The built docker images need to be tagged with the version number to correctly work with kubernetes:

```bash
docker tag calico/pod2daemon-flexvol:latest-s390x calico/pod2daemon-flexvol:v3.21.2
docker tag calico/kube-controllers:latest-s390x calico/kube-controllers:v3.21.2
docker tag calico/flannel-migration-controller:latest-s390x calico/calico/flannel-migration-controller:v3.21.2
docker tag tigera/operator:latest-s390x quay.io/tigera/operator:v1.23.3
docker tag calico/apiserver:latest-s390x docker.io/calico/apiserver:v3.21.2
```

Verify the following images are on the system:

```txt
REPOSITORY                                  TAG
quay.io/coreos/etcd                         v3.3.7-s390x
calico/pod2daemon-flexvol                   latest-s390x
calico/kube-controllers                     latest-s390x
calico/flannel-migration-controller         latest-s390x
calico/node                                 latest-s390x
calico/cni                                  latest-s390x
calico/felix                                latest-s390x
calico/typha                                latest-s390x
calico/ctl                                  latest-s390x
tigera/operator                             latest-s390x
calico/pod2daemon-flexvol                   v3.21.2
calico/kube-controllers                     v3.21.2
calico/calico/flannel-migration-controller  v3.21.2
calico/node                                 v3.21.2
calico/cni                                  v3.21.2
calico/felix                                v3.21.2
calico/typha                                v3.21.2
calico/ctl                                  v3.21.2
calico/go-build                             v0.59
quay.io/tigera/operator                     v1.23.3
calico/apiserver                            v3.21.2
```

## Step 3: Install Calico in Kubernetes environment

Once you have all necessary components built on Z systems, you can

* Configure and run your Kubernetes following [here](https://docs.projectcalico.org/getting-started/kubernetes/)

  Note: If you run into problems like `Readiness probe failed: Get http://localhost:9099/readiness: dial tcp [::1]:9099: connect: connection refused` when running kubernetes, it might be because Calico requires net.ipv4.conf.all.rp_filter to be set to 0 or 1.

  Try doing

  ```shell
  sysctl -w net.ipv4.conf.all.rp_filter=1
  ```

  and retry creating the pods. See [this issue](https://github.com/projectcalico/calico/issues/2345) for more information about the error

* Install the calico policy controller following [here](https://docs.projectcalico.org/getting-started/kubernetes/self-managed-onprem/)

* Following `pods` are expected following a successful deployment:
```
NAMESPACE         NAME                                             READY   STATUS    RESTARTS   AGE
calico-apiserver  calico-apiserver-54b98ccf5b-87hpg               1/1     Running   0          2m53s
calico-apiserver  calico-apiserver-54b98ccf5b-r66jr               1/1     Running   0          2m53s
calico-system     calico-kube-controllers-5cbf59cb6f-ktr4c         1/1     Running   0          4m53s
calico-system     calico-node-js4f5                                1/1     Running   0          4m36s
calico-system     calico-typha-778847954d-prpn4                    1/1     Running   0          4m35s
kube-system       coredns-558bd4d5db-d8cbv                         1/1     Running   1          3d21h
kube-system       coredns-558bd4d5db-ftkmx                         1/1     Running   1          3d21h
kube-system       etcd-<target node>                               1/1     Running   3          3d21h
kube-system       kube-apiserver-<target node>                     1/1     Running   2          3d21h
kube-system       kube-controller-manager-<target node>            1/1     Running   2          3d21h
kube-system       kube-flannel-ds-764qp                            1/1     Running   1          3d19h
kube-system       kube-proxy-r87bg                                 1/1     Running   3          3d21h
kube-system       kube-scheduler-<target node>                     1/1     Running   2          3d21h
tigera-operator   tigera-operator-6446b796c7-7f56w                 1/1     Running   3          3d19h
```

## Step 4: (Optional) Use Calico network policy on top of flannel networking - [Flannel](https://docs.projectcalico.org/getting-started/kubernetes/flannel/)

* Ensure you have a Calico [compatible](https://docs.projectcalico.org/getting-started/kubernetes/requirements) Kubernetes cluster

* Download the flannel networking manifest for the Kubernetes API datastore
```
curl https://docs.projectcalico.org/manifests/canal.yaml -O
```

* Modify `canal.yaml` file to point to correct container images generated during Calico build, specifically:
```
image: docker.io/calico/cni:v3.21.2
image: docker.io/calico/pod2daemon-flexvol:v3.21.2
image: docker.io/calico/node:v3.21.2
image: docker.io/calico/kube-controllers:v3.21.2
```

* Issue the following command to install Calico:
```
kubectl apply -f canal.yaml
```

* Following `pods` are expected upon successful deployment:
```
NAMESPACE     NAME                                             READY   STATUS    RESTARTS   AGE
kube-system   calico-kube-controllers-56dc597597-lhzwk         1/1     Running   0          23m
kube-system   canal-t6bf4                                      2/2     Running   0          23m
kube-system   coredns-558bd4d5db-hwknt                         1/1     Running   0          39m
kube-system   coredns-558bd4d5db-sk2rd                         1/1     Running   0          39m
kube-system   etcd-<target-node>                               1/1     Running   0          39m
kube-system   kube-apiserver-<target node>                     1/1     Running   0          39m
kube-system   kube-controller-manager-<target node>            1/1     Running   0          39m
kube-system   kube-proxy-4bqwg                                 1/1     Running   0          39m
kube-system   kube-scheduler-<target node>                     1/1     Running   0          39m
```

## Step 5: Usage samples

- https://docs.projectcalico.org/security/get-started
