# Building NGINX Ingress Controller

Below Instructions are currently <b>broken</b>. Please refer to [this](https://github.com/kubernetes/ingress-nginx/issues/4879) for more information.

The instructions provided below specify the steps to build [NGINX Ingress Controller](https://github.com/kubernetes/ingress-nginx) version 0.25.0 on Linux on IBM Z for following distributions:

*    RHEL (7.5, 7.6, 8.0)
*    SLES (12 SP4, 15, 15 SP1)
*    Ubuntu (16.04, 18.04, 19.04)

### Prerequisites:
*   Kubernetes. For deploying NGINX Ingress Controller, you must have Kubernetes installed. Download Kubernetes binary from [Kubernetes](https://github.com/kubernetes/kubernetes/releases).
*   Docker packages are provided for SLES, Ubuntu and RHEL (7.5 or higher) in their respective repositories. Instructions for installing Docker on RHEL(7.3) can be found [here](http://www.ibm.com/developerworks/linux/linux390/docker.html). You may use the same instructions for RHEL (7.5, 7.6) as the binaries are expected to be compatible. More information about Docker CE can be found [here](https://docs.docker.com/install/).
*   At the time of creation of these build instructions NGINX Ingress Controller was verified using Kubernetes version 1.15.1 and Docker 18.06.


_**General Notes:**_
*   _When following the steps below please use a standard permission user unless otherwise specified._
*   _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

### Step 1: Build using script

If you want to build nginx-ingress-controller using manual steps, go to STEP 2.

Use the following commands to build nginx-ingress-controller using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/NGINX-ingress-controller). Please make sure you have `wget` and `Docker` installed.

```
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/NGINX-ingress-controller/0.25.0/build_nginx-ingress-controller.sh

# Build nginx-ingress-controller
bash build_nginx-ingress-controller.sh   [Provide -t option for executing build with tests]
```	
	
If the build completes successfully, go to STEP 5. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

### Step 2: Install dependencies
```
export SOURCE_ROOT=/<source_root>/
```

*    RHEL (7.5, 7.6)
     ```
     sudo yum install -y git make
     ```
	
*    RHEL (8.0)
     ```
     sudo yum install -y git make golang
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

*	Go ( Only for RHEL 7.x and SLES )
  -- Instructions for building Go can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go)


### Step 3: Build NGINX Ingress Controller
```
export GOPATH=$SOURCE_ROOT
mkdir -p $GOPATH/src/k8s.io/
cd $GOPATH/src/k8s.io/
git clone https://github.com/kubernetes/ingress-nginx.git
cd ingress-nginx/
git checkout nginx-0.25.0
```

Create a patch file named `patch.diff`. This patch is needed to build `nginx-ingress-controller-s390x` docker image.
```diff
diff --git a/Makefile b/Makefile
index 05b8b1214..56c232f2a 100644
--- a/Makefile
+++ b/Makefile
@@ -48,7 +48,7 @@ DUMB_ARCH = ${ARCH}
 
 GOBUILD_FLAGS := -v
 
-ALL_ARCH = amd64 arm arm64
+ALL_ARCH = amd64 arm arm64 s390x
 
 QEMUVERSION = v4.0.0
 
@@ -85,6 +85,9 @@ endif
 ifeq ($(ARCH),arm64)
 	QEMUARCH=aarch64
 endif
+ifeq ($(ARCH),s390x)
+	QEMUARCH=s390x
+endif
 
 TEMP_DIR := $(shell mktemp -d)
 
@@ -127,7 +130,7 @@ else
 	$(SED_I) "s/CROSS_BUILD_//g" $(DOCKERFILE)
 endif
 
-	@$(DOCKER) build --no-cache --pull -t $(MULTI_ARCH_IMG):$(TAG) $(TEMP_DIR)/rootfs
+	@$(DOCKER) build --no-cache -t $(MULTI_ARCH_IMG):$(TAG) $(TEMP_DIR)/rootfs
 
 ifeq ($(ARCH), amd64)
 	# This is for maintaining backward compatibility
diff --git a/deploy/static/mandatory.yaml b/deploy/static/mandatory.yaml
index d93223157..32a38afd0 100644
--- a/deploy/static/mandatory.yaml
+++ b/deploy/static/mandatory.yaml
@@ -211,7 +211,7 @@ spec:
       serviceAccountName: nginx-ingress-serviceaccount
       containers:
         - name: nginx-ingress-controller
-          image: quay.io/kubernetes-ingress-controller/nginx-ingress-controller:0.25.0
+          image: quay.io/kubernetes-ingress-controller/nginx-ingress-controller-s390x:0.25.0
           args:
             - /nginx-ingress-controller
             - --configmap=$(POD_NAMESPACE)/nginx-configuration
diff --git a/deploy/static/with-rbac.yaml b/deploy/static/with-rbac.yaml
index 3da4505e3..4ffe59236 100644
--- a/deploy/static/with-rbac.yaml
+++ b/deploy/static/with-rbac.yaml
@@ -24,7 +24,7 @@ spec:
       serviceAccountName: nginx-ingress-serviceaccount
       containers:
         - name: nginx-ingress-controller
-          image: quay.io/kubernetes-ingress-controller/nginx-ingress-controller:0.25.0
+          image: quay.io/kubernetes-ingress-controller/nginx-ingress-controller-s390x:0.25.0
           args:
             - /nginx-ingress-controller
             - --configmap=$(POD_NAMESPACE)/nginx-configuration
diff --git a/images/nginx/Makefile b/images/nginx/Makefile
index 500f0d782..24c1595e8 100644
--- a/images/nginx/Makefile
+++ b/images/nginx/Makefile
@@ -18,7 +18,7 @@ REGISTRY ?= quay.io/kubernetes-ingress-controller
 ARCH ?= $(shell go env GOARCH)
 DOCKER ?= docker
 
-ALL_ARCH = amd64 arm arm64
+ALL_ARCH = amd64 arm arm64 s390x
 SED_I?=sed -i
 GOHOSTOS ?= $(shell go env GOHOSTOS)
 
@@ -41,6 +41,9 @@ endif
 ifeq ($(ARCH),arm64)
 	QEMUARCH=aarch64
 endif
+ifeq ($(ARCH),s390x)
+	QEMUARCH=s390x
+endif
 
 TEMP_DIR := $(shell mktemp -d)
 
diff --git a/images/nginx/rootfs/build.sh b/images/nginx/rootfs/build.sh
index cbda0c18f..5dcc30958 100755
--- a/images/nginx/rootfs/build.sh
+++ b/images/nginx/rootfs/build.sh
@@ -102,6 +102,13 @@ if [[ ${ARCH} == "armv7l" ]]; then
   touch /etc/ssl/certs/ca-certificates.crt
   c_rehash
 fi
+if [[ ${ARCH} == "s390x" ]]; then
+  ln -s /usr/lib/s390x-linux-gnu/liblua5.1.so /usr/lib/liblua.so
+  ln -s /usr/lib/s390x-linux-gnu /usr/lib/lua-platform-path
+  # avoid error:
+  # git: ../nptl/pthread_mutex_lock.c:81: __pthread_mutex_lock: Assertion `mutex->__data.__owner == 0' failed.
+  git config --global pack.threads "1"
+fi
 
 mkdir -p /etc/nginx
 
@@ -173,6 +180,13 @@ get_src c573435f495aac159e34eaa0a3847172a2298eb6295fcdc35d565f9f9b990513 \
 get_src 82209d5a5d9545c6dde3db7857f84345db22162fdea9743d5e2b2094d8d407f8 \
         "https://github.com/openresty/lua-resty-balancer/archive/v${LUA_RESTY_BALANCER_VERSION}.tar.gz"
 
+# temp patch luajit to add s390x support
+if [[ ${ARCH} == "s390x" ]]; then
+  cd "$BUILD_PATH/openresty-$OPENRESTY_VERSION/bundle/LuaJIT-2.1-20190507"
+  wget https://github.com/openresty/luajit2/compare/v2.1-agentzh...linux-on-ibm-z:v2.1-agentzh_s390x.diff -O s390x.patch
+  git apply s390x.patch
+fi
+
 # improve compilation times
 CORES=$(($(grep -c ^processor /proc/cpuinfo) - 0))
 
@@ -194,6 +208,10 @@ if [[ ${ARCH} == "aarch64" ]]; then
   export PCRE_DIR=/usr/lib/aarch64-linux-gnu
 fi
 
+if [[ ${ARCH} == "s390x" ]]; then
+  export PCRE_DIR=/usr/lib/s390x-linux-gnu
+fi
+
 cd "$BUILD_PATH"
 
 export PATH=$PATH:/usr/local/openresty/luajit
diff --git a/rootfs/etc/nginx/template/nginx.tmpl b/rootfs/etc/nginx/template/nginx.tmpl
index 14478afd3..01f764b8e 100755
--- a/rootfs/etc/nginx/template/nginx.tmpl
+++ b/rootfs/etc/nginx/template/nginx.tmpl
@@ -881,7 +881,7 @@ stream {
 
         {{ $externalAuth := $location.ExternalAuth }}
         {{ if eq $applyGlobalAuth true }}
-        {{ $externalAuth = $all.Cfg.GlobalExternalAuth }}
+        {{ $externalAuth := $all.Cfg.GlobalExternalAuth }}
         {{ end }}
 
         {{ if not (empty $location.Rewrite.AppRoot)}}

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
	**Note:** Dockerfile commands used to build the NGINX Ingress Controller docker image requires Docker 17.09+.

### Step 4: Testing (Optional)

*	Create patch file `test.patch` to remove unsupported go test option:
    ```
    diff --git a/build/test.sh b/build/test.sh
    index c94d2ac79..003942985 100755
    --- a/build/test.sh
    +++ b/build/test.sh
    @@ -28,5 +28,5 @@ if [ -z "${PKG}" ]; then
       exit 1
     fi
 
    -go test -v -race -tags "cgo" \
    +go test -v -tags "cgo" \
       $(go list "${PKG}/..." | grep -v vendor | grep -v '/test/e2e' | grep -v images | grep -v "docs/examples")    
    ```
    ```
    git apply test.patch
    ```

*   Run test cases
	```
	cd $GOPATH/src/k8s.io/ingress-nginx/
	make test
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
  Release:    0.25.0
  Build:      git-1387f7b7e
  Repository: https://github.com/kubernetes/ingress-nginx.git
-------------------------------------------------------------------------------
```

### References:
[NGINX Ingress Controller GitHub](https://github.com/kubernetes/ingress-nginx)
