# Building service-catalog

The instructions provided below specify the steps to build [service-catalog client](https://github.com/kubernetes-incubator/service-catalog.git)  version 0.3.0 and deploy service catalog on k8s cluster on Linux on IBM Z for the following distributions:

* RHEL (7.6, 7.7, 7.8, 8.1, 8.2)
* SLES (12 SP4, 12 SP5, 15 SP1)
* Ubuntu (16.04, 18.04, 20.04)

_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified_

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it_

#### Step 1: Install the Dependencies
```
export SOURCE_ROOT=/<source_root>/
```

*   RHEL (7.6, 7.7, 7.8, 8.1, 8.2)
    ```
    sudo yum install -y git make iptables
    ```

*   SLES (12 SP4, 12 SP5, 15 SP1)
    ```
    sudo zypper install -y git make iptables curl device-mapper-devel gzip
    ```

*   Ubuntu (16.04, 18.04, 20.04)
    ```    
    sudo apt-get update
    sudo apt-get install -y git make iptables patch libdevmapper-dev
    ```

* Docker packages are provided for SLES, Ubuntu and RHEL (7.5 or higher) in their respective repositories. Instructions for installing Docker on RHEL(7.3) can be found [here](http://www.ibm.com/developerworks/linux/linux390/docker.html). You may use the same instructions for RHEL (7.6, 7.7, 7.8, 8.1, 8.2) as the binaries are expected to be compatible. More information about Docker CE can be found [here](https://docs.docker.com/install/).  

*   Install Go v1.13 -- Instructions for building Go can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go).

#### Step 2: Build and Install service-catalog client

*   Download service-catalog source code

```
export GOPATH=$SOURCE_ROOT
mkdir $GOPATH/bin
export PATH=$GOPATH/bin:$PATH
mkdir -p $GOPATH/src/github.com/kubernetes-incubator
cd $GOPATH/src/github.com/kubernetes-incubator
git clone https://github.com/kubernetes-incubator/service-catalog.git
cd service-catalog
git checkout v0.3.0
```
   
*   Create patch `patch.diff` with the following content:

```diff
diff --git a/Makefile b/Makefile
index 017685783..8ba8c8854 100644
--- a/Makefile
+++ b/Makefile
@@ -75,7 +75,7 @@ ALL_CLIENT_PLATFORM=darwin linux windows
 PLATFORM ?= linux
 # This is the current platform, so that we can build a native client binary by default
 CLIENT_PLATFORM?=$(shell uname -s | tr A-Z a-z)
-ARCH     ?= amd64
+ARCH     ?= s390x

 ifeq ($(PLATFORM),windows)
 FILE_EXT=.exe
diff --git a/build/build-image/Dockerfile b/build/build-image/Dockerfile
index 879eff7ef..9cc0354ac 100644
--- a/build/build-image/Dockerfile
+++ b/build/build-image/Dockerfile
@@ -15,8 +15,16 @@
 FROM golang:GO_VERSION

 # Install etcd
-RUN curl -sSL https://github.com/coreos/etcd/releases/download/v3.2.24/etcd-v3.2.24-linux-amd64.tar.gz \
-    | tar -vxz -C /usr/local/bin --strip=1 etcd-v3.2.24-linux-amd64/etcd
+ENV ETCD_DATA_DIR=/data ETCD_UNSUPPORTED_ARCH=s390x
+RUN mkdir -p /src/github.com/coreos && \
+    cd /src/github.com/coreos && \
+    rm -rf etcd && \
+    git clone https://github.com/coreos/etcd && \
+    cd etcd && \
+    git checkout v3.2.24 && \
+    mkdir -p /data && \
+    ./build && \
+    cd bin && cp -rf etcd etcdctl /usr/bin/

 # Install the golint, use this to check our source for niceness
 COPY vendor/golang.org /go/src/golang.org
@@ -31,7 +39,11 @@ ENV PATH=$PATH:/vlinker/bin

 # Install the azure client, used to publish svcat binaries
 ENV AZCLI_VERSION=v0.3.1
-RUN curl -sLo /usr/local/bin/az https://github.com/carolynvs/az-cli/releases/download/$AZCLI_VERSION/az-linux-amd64 && \
+RUN go get github.com/carolynvs/az-cli && \
+    cd $GOPATH/src/github.com/carolynvs/az-cli/ && \
+    git checkout $AZCLI_VERSION && \
+    make build && \
+    cp ./bin/az /usr/local/bin/az && \
     chmod +x /usr/local/bin/az

 # Create the full dir tree that we'll mount our src into when we run the image

```
    
*   Apply patch using the command mention below:
```
cd $GOPATH/src/github.com/kubernetes-incubator/service-catalog
git apply patch.diff
```

*   Build and Install service-catalog client, svcat:

```
cd $GOPATH/src/github.com/kubernetes-incubator/service-catalog
make svcat-install
```		  

**Note:** Docker commands used in these build instructions require Docker 17.09.0-ce and above.  

#### Step 3: Test service-catalog (Optional)

*   Create patch `test.diff` with the following content:
    
```diff
diff --git a/Makefile b/Makefile
index 017685783..1acf7b035 100644
--- a/Makefile
+++ b/Makefile
@@ -281,7 +281,7 @@ test-unit-native: check-go

 test-unit: .init .generate_files
        @echo Running tests:
-       $(DOCKER_CMD) go test -race $(UNIT_TEST_FLAGS) \
+       $(DOCKER_CMD) go test $(UNIT_TEST_FLAGS) \
          $(addprefix $(SC_PKG)/,$(TEST_DIRS)) $(UNIT_TEST_LOG_FLAGS)

 test-update-goldenfiles: .init


```
```
cd $GOPATH/src/github.com/kubernetes-incubator/service-catalog
git apply test.diff
```

*   Run test cases

```
cd $GOPATH/src/github.com/kubernetes-incubator/service-catalog
make build
make test-unit
```

#### Step 4: Deploy service-catalog to Kubernetes

Use the catalog chart to deploy the service-catalog into your cluster.
		
*   Prerequisites 

     *  Helm -- Instructions for install Helm can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Helm).   

*   Install service-catalog
    
   
    *   Create patch `deploy.diff` with the following content:
```diff
diff --git a/charts/catalog/values.yaml b/charts/catalog/values.yaml
index 3fd646b..5fe22a5 100644
--- a/charts/catalog/values.yaml
+++ b/charts/catalog/values.yaml
@@ -1,6 +1,6 @@
 # Default values for Service Catalog
 # service-catalog image to use
-image: quay.io/kubernetes-service-catalog/service-catalog:v0.3.0
+image: quay.io/kubernetes-service-catalog/service-catalog-s390x:v0.3.0
 # imagePullSecrets pre-existing secrets to use to pull images from a private registry
 imagePullSecrets: []
 # imagePullPolicy for the service-catalog; valid values are "IfNotPresent",

```

*    Apply patch using commands :
        ```
        cd $GOPATH/src/github.com/kubernetes-incubator/service-catalog
        git apply deploy.diff
        ```

*    Install service-catalog using Helm : 
        ```
        cd $GOPATH/src/github.com/kubernetes-incubator/service-catalog
        helm install catalog charts/catalog
        ```
    
After executing the above steps, these docker images should have been created:
```
scbuildimage
quay.io/kubernetes-service-catalog/service-catalog-s390x
```
	
#### References: 
[https://github.com/kubernetes-incubator/service-catalog/](https://github.com/kubernetes-incubator/service-catalog/)
