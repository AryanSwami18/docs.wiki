# Building service-catalog

_**Note:**_ These instructions are no longer maintained. Service Catalog v0.3.1 is the final release since the project has been archived. For more details, click [here](https://github.com/kubernetes-retired/service-catalog/issues/2913).

_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified_

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it_

### Prerequisites:
* Docker packages are provided for RHEL, SLES and Ubuntu in their respective repositories. You can also use the static binaries provided [here](https://docs.docker.com/engine/install/binaries/#install-static-binaries/). More information about Docker CE can be found [here](https://docs.docker.com/install/).

* Kubernetes: Binaries can be used on all distros including rhel 8.x and sles. Also kubernetes can be installed by adding repositories mentioned on kubernetes official documentation.

Service Catalog Client Binary for v0.3.1 is available [here](https://github.com/kubernetes-sigs/service-catalog/releases/tag/v0.3.1). The instructions provided below specify the steps to install Service Catalog client and server v0.3.1 on Linux on IBM Z.

## Step 1: Install the dependencies

```
export SOURCE_ROOT=/<source_root>/
```

*   RHEL (7.8, 7.9, 8.4, 8.5)
    ```
    sudo yum install -y git curl wget gzip
    ```

*   SLES (12 SP5, 15 SP3)
    ```
    sudo zypper install -y git curl wget gzip
    ```

*   Ubuntu (18.04, 20.04, 21.10, 22.04)
    ```
    sudo apt-get update
    sudo apt-get install -y git curl wget gzip
    ```

* Install Helm

```bash
cd $SOURCE_ROOT
wget https://get.helm.sh/helm-v3.4.1-linux-s390x.tar.gz
tar -xvf helm-v3.4.1-linux-s390x.tar.gz
sudo mv linux-s390x/helm /usr/local/bin/helm
export PATH=/usr/local/bin:$PATH
```

## Step 2: Install the Service Catalog client

```bash
cd $SOURCE_ROOT
curl -sLO https://download.svcat.sh/cli/v0.3.1/linux/s390x/svcat
chmod +x ./svcat
sudo mv ./svcat /usr/local/bin/
svcat version --client
```

## Step 3: Deploy Service Catalog to Kubernetes

Use the catalog chart to deploy the service-catalog into your cluster.

*   Install Service Catalog server
```bash
cd $SOURCE_ROOT
git clone https://github.com/kubernetes-sigs/service-catalog.git
cd service-catalog/
git checkout v0.3.1
```

*   Create patch `deploy.diff` with the following content:
```diff
diff --git a/charts/catalog/values.yaml b/charts/catalog/values.yaml
index 2a4d4f66b..9c7ce620d 100644
--- a/charts/catalog/values.yaml
+++ b/charts/catalog/values.yaml
@@ -1,6 +1,6 @@
 # Default values for Service Catalog
 # service-catalog image to use
-image: quay.io/kubernetes-service-catalog/service-catalog:v0.3.1
+image: quay.io/kubernetes-service-catalog/service-catalog-s390x:v0.3.1
 # imagePullSecrets pre-existing secrets to use to pull images from a private registry
 imagePullSecrets: []
 # imagePullPolicy for the service-catalog; valid values are "IfNotPresent",
```

*    Apply patch using commands :
```bash
cd $SOURCE_ROOT/service-catalog
git apply deploy.diff
```

*    Install service-catalog using Helm : 
```bash
cd $SOURCE_ROOT/service-catalog
kubectl create namespace catalog
helm install catalog charts/catalog --namespace catalog
```
  
After executing the above steps, following pods will be up and running:
```
NAMESPACE     NAME                                                  READY   STATUS    RESTARTS   AGE
catalog       catalog-catalog-controller-manager-7f46f7966d-jlqcd   1/1     Running   0          13m
catalog       catalog-catalog-webhook-5bf586b465-lqw67              1/1     Running   0          13m
kube-system   coredns-f9fd979d6-28j46                               1/1     Running   0          54m
kube-system   coredns-f9fd979d6-hb456                               1/1     Running   0          54m
kube-system   etcd-host                                             1/1     Running   0          55m
kube-system   kube-apiserver-host                                   1/1     Running   0          55m
kube-system   kube-controller-manager-host                          1/1     Running   0          55m
kube-system   kube-proxy-j2l4v                                      1/1     Running   0          54m
kube-system   kube-scheduler-host                                   1/1     Running   0          55m
```

### References: 
* [https://github.com/kubernetes-incubator/service-catalog/](https://github.com/kubernetes-incubator/service-catalog/)
* [https://svc-cat.io/docs/install/](https://svc-cat.io/docs/install/)
* [https://svc-cat.io/docs/cli/](https://svc-cat.io/docs/cli/)
