# Building NGINX Ingress Controller

The instructions provided below specify the steps to build [NGINX Ingress Controller](https://github.com/kubernetes/ingress-nginx) version 0.27.0 on Linux on IBM Z for following distributions:

*    RHEL (7.5, 7.6, 7.7, 8.0, 8.1)
*    SLES (12 SP4, 15 SP1)
*    Ubuntu (16.04, 18.04, 19.10)

### Prerequisites:
*   Kubernetes. For deploying NGINX Ingress Controller, you must have Kubernetes installed. Download Kubernetes binary from [Kubernetes](https://github.com/kubernetes/kubernetes/releases).
*   Docker packages are provided for SLES, Ubuntu and RHEL (7.5 or higher) in their respective repositories. Instructions for installing Docker on RHEL(7.3) can be found [here](http://www.ibm.com/developerworks/linux/linux390/docker.html). You may use the same instructions for RHEL (7.5, 7.6, 7.7) as the binaries are expected to be compatible. More information about Docker CE can be found [here](https://docs.docker.com/install/).
*   At the time of creation of these build instructions NGINX Ingress Controller was verified using Kubernetes version 1.15.1 and Docker 18.06.


_**General Notes:**_
*   _When following the steps below please use a standard permission user unless otherwise specified._
*   _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

### Step 1: Build using script

If you want to build nginx-ingress-controller using manual steps, go to STEP 2.

Use the following commands to build nginx-ingress-controller using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/NGINX-ingress-controller). Please make sure you have `wget` and `Docker` installed.

```
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/NGINX-ingress-controller/0.27.0/build_nginx-ingress-controller.sh

# Build nginx-ingress-controller
bash build_nginx-ingress-controller.sh   [Provide -t option for executing build with tests]
```	
	
If the build completes successfully, go to STEP 5. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

### Step 2: Install dependencies
```
export SOURCE_ROOT=/<source_root>/
```

*    RHEL (7.5, 7.6, 7.7)
     ```
     sudo yum install -y git make
     ```
	
*    RHEL (8.0, 8.1)
     ```
     sudo yum install -y git make
     ```

*    SLES (12 SP4, 15, 15 SP1)
     ```
     sudo zypper install -y git make
     ```
    
*	Ubuntu (16.04, 18.04, 19.04)
	 ```
	 sudo apt-get update
	 sudo apt-get install -y git make golang-1.10
	 export PATH=/usr/lib/go-1.10/bin:$PATH
	 ```

*	Install Go - Instructions for building Go can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go).


### Step 3: Build NGINX Ingress Controller
```
export GOPATH=$SOURCE_ROOT
mkdir -p $GOPATH/src/k8s.io/
cd $GOPATH/src/k8s.io/
git clone https://github.com/kubernetes/ingress-nginx.git
cd ingress-nginx/
git checkout nginx-0.27.0
```

Create a patch file named `patch.diff`. This patch is needed to build `nginx-ingress-controller-s390x` docker image.
```diff
diff --git a/Makefile b/Makefile
index b669f0312..a4be1b8f4 100644
--- a/Makefile
+++ b/Makefile
@@ -27,7 +27,7 @@ endif
 SHELL = /bin/bash
 
 # Use the 0.0 tag for testing, it shouldn't clobber any release builds
-TAG ?= master
+TAG ?= 0.27.0
 DOCKER ?= docker
 
 # Use docker to run makefile tasks
@@ -54,7 +54,7 @@ GIT_COMMIT ?= git-$(shell git rev-parse --short HEAD)
 
 PKG = k8s.io/ingress-nginx
 
-ALL_ARCH = amd64 arm arm64
+ALL_ARCH = amd64 arm arm64 s390x
 
 BUSTED_ARGS =-v --pattern=_test
 
@@ -86,6 +86,9 @@ endif
 ifeq ($(ARCH),arm64)
 	QEMUARCH=aarch64
 endif
+ifeq ($(ARCH),s390x)
+	QEMUARCH=s390x
+endif
 
 TEMP_DIR := $(shell mktemp -d)
 DOCKERFILE := $(TEMP_DIR)/rootfs/Dockerfile
@@ -121,7 +124,7 @@ container: clean-container .container-$(ARCH) ## Build image for a particular ar
 	cp bin/$(ARCH)/wait-shutdown $(TEMP_DIR)/rootfs/wait-shutdown
 
 	cp -RP ./* $(TEMP_DIR)
-	$(SED_I) "s|BASEIMAGE|$(BASEIMAGE)|g" $(DOCKERFILE)
+	$(SED_I) "s|BASEIMAGE|quay.io/kubernetes-ingress-controller/nginx-$(ARCH):0.95|g" $(DOCKERFILE)
 	$(SED_I) "s|QEMUARCH|$(QEMUARCH)|g" $(DOCKERFILE)
 	$(SED_I) "s|VERSION|$(TAG)|g" $(DOCKERFILE)
 
@@ -135,7 +138,7 @@ else
 endif
 
 	echo "Building docker image..."
-	$(DOCKER) build --no-cache --pull -t $(MULTI_ARCH_IMAGE):$(TAG) $(TEMP_DIR)/rootfs
+	$(DOCKER) build --no-cache  -t $(MULTI_ARCH_IMAGE):$(TAG) $(TEMP_DIR)/rootfs
 
 .PHONY: clean-container
 clean-container: ## Removes local image
@@ -155,7 +158,7 @@ push: .push-$(ARCH) ## Publish image for a particular arch.
 
 .PHONY: build
 build: check-go-version ## Build ingress controller, debug tool and pre-stop hook.
-ifeq ($(USE_DOCKER), true)
+ifeq ($(USE_DOCKER), false)
 	@build/run-in-docker.sh \
 		PKG=$(PKG) \
 		ARCH=$(ARCH) \
@@ -198,7 +201,7 @@ endif
 
 .PHONY: test
 test: check-go-version ## Run go unit tests.
-ifeq ($(USE_DOCKER), true)
+ifeq ($(USE_DOCKER), false)
 	@build/run-in-docker.sh \
 		PKG=$(PKG) \
 		ARCH=$(ARCH) \
diff --git a/deploy/static/mandatory.yaml b/deploy/static/mandatory.yaml
index ccdd12ed9..0cd8c4c96 100644
--- a/deploy/static/mandatory.yaml
+++ b/deploy/static/mandatory.yaml
@@ -217,7 +217,7 @@ spec:
         kubernetes.io/os: linux
       containers:
         - name: nginx-ingress-controller
-          image: quay.io/kubernetes-ingress-controller/nginx-ingress-controller:master
+          image: quay.io/kubernetes-ingress-controller/nginx-ingress-controller-s390x:0.27.0
           args:
             - /nginx-ingress-controller
             - --configmap=$(POD_NAMESPACE)/nginx-configuration
diff --git a/deploy/static/with-rbac.yaml b/deploy/static/with-rbac.yaml
index d45ef4154..0192b665e 100644
--- a/deploy/static/with-rbac.yaml
+++ b/deploy/static/with-rbac.yaml
@@ -28,7 +28,7 @@ spec:
         kubernetes.io/os: linux
       containers:
         - name: nginx-ingress-controller
-          image: quay.io/kubernetes-ingress-controller/nginx-ingress-controller:master
+          image: quay.io/kubernetes-ingress-controller/nginx-ingress-controller-s390x:0.27.0
           args:
             - /nginx-ingress-controller
             - --configmap=$(POD_NAMESPACE)/nginx-configuration
diff --git a/images/nginx/Makefile b/images/nginx/Makefile
index e52e8bf88..7bdff4852 100644
--- a/images/nginx/Makefile
+++ b/images/nginx/Makefile
@@ -18,7 +18,7 @@ REGISTRY ?= quay.io/kubernetes-ingress-controller
 ARCH ?= $(shell go env GOARCH)
 DOCKER ?= docker
 
-ALL_ARCH = amd64 arm arm64
+ALL_ARCH = amd64 arm arm64 s390x
 SED_I?=sed -i
 GOHOSTOS ?= $(shell go env GOHOSTOS)
 
@@ -38,7 +38,9 @@ endif
 ifeq ($(ARCH),arm64)
 	QEMUARCH=aarch64
 endif
-
+ifeq ($(ARCH),s390x)
+	QEMUARCH=s390x
+endif
 TEMP_DIR := $(shell mktemp -d)
 
 all: all-container

```

```
git apply patch.diff
```

*	Build nginx image for s390x

	```
	cd $GOPATH/src/k8s.io/ingress-nginx/images/nginx/
	make container
	```

*	Build NGINX Ingress Controller with the nginx image 

	```
	cd $GOPATH/src/k8s.io/ingress-nginx/
	make build container
	```
	After executing the above steps, these docker images should have been created:
	```
	quay.io/kubernetes-ingress-controller/nginx-s390x
	quay.io/kubernetes-ingress-controller/nginx-ingress-controller-s390x
	```
	**Note:** Dockerfile commands used to build the NGINX Ingress Controller docker image requires Docker 18.06+.

### Step 4: Testing (Optional)

*   Run test cases
	```
	cd $GOPATH/src/k8s.io/ingress-nginx/
	sudo -E make test
	```
    **Note:** The `k8s.io/ingress-nginx/internal/ingress/controller/store` test currency fails on both x86 and s390x.

### Step 5: Deployment

*   Patch deployment files
    ```
    cd $GOPATH/src/k8s.io/ingress-nginx/
    wget https://patch-diff.githubusercontent.com/raw/kubernetes/ingress-nginx/pull/4298.diff -O deployment.patch
    git apply deployment.patch
    ```  
    **Note:** This patch fixes RBAC issues with networking.k8s.io for deployment. It been merged into master and has fixed this [issue](https://github.com/kubernetes/ingress-nginx/issues/4296).

*	Deployment
	```
	cd $GOPATH/src/k8s.io/ingress-nginx/
	kubectl apply -f deploy/static/mandatory.yaml
	```

### Step 6: Verify installed version
```
POD_NAMESPACE=ingress-nginx
POD_NAME=$(kubectl get pods --all-namespaces | grep nginx-ingress-controller | awk '{print $2}')
kubectl exec -it $POD_NAME -n $POD_NAMESPACE -- /nginx-ingress-controller --version
```

Output should be:
```
-------------------------------------------------------------------------------
NGINX Ingress controller
  Release:    0.27.0
  Build:      git-1387f7b7e
  Repository: https://github.com/kubernetes/ingress-nginx.git
-------------------------------------------------------------------------------
```

### References:
[NGINX Ingress Controller GitHub](https://github.com/kubernetes/ingress-nginx)
