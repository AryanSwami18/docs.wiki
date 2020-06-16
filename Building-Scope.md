# Building Scope

The instructions provided below specify the steps to build [Scope](https://github.com/weaveworks/scope) version 1.13.1 on Linux on IBM Z for following distributions:
*    RHEL (7.6, 7.7, 7.8, 8.1, 8.2)
*    SLES (12 SP4, 12 SP5, 15 SP1)
*    Ubuntu (16.04, 18.04, 20.04)


_**General Notes:**_ 	 
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

* _Docker-ce versions between 17.06 and 18.02 have a known [issue](https://github.com/docker/for-linux/issues/238) on IBM Z. This has been fixed in version 18.03, refer to docker release [link](https://github.com/docker/docker-ce/releases) for most up to date information on which another version might contain this fix._

## Step 1: Install dependencies  
* RHEL (7.6, 7.7, 7.8, 8.1, 8.2)
    ```shell
    sudo yum install -y tar gcc git wget make patch.s390x
    ```
      
* SLES (12 SP4, 12 SP5, 15 SP1)
    ```shell
    sudo zypper install -y docker tar gcc git wget make patch awk
    ```
  
* Ubuntu (16.04, 18.04, 20.04)
    ```shell
    sudo apt-get update
    sudo apt-get install -y tar gcc git wget make patch
    ```
      
* Docker packages are provided for SLES, Ubuntu and RHEL (7.5 or higher) in their respective repositories. Instructions for installing Docker on RHEL(7.3) can be found [here](http://www.ibm.com/developerworks/linux/linux390/docker.html). You may use the same instructions for RHEL (7.6, 7.7, 7.8, 8.1, 8.2) as the binaries are expected to be compatible. More information about Docker CE can be found [here](https://docs.docker.com/install/).  

## Step 2: Install Go
* RHEL (8.1, 8.2)
    ```shell
    sudo yum install golang
    ```
    
* SLES (15 SP1)
    ```shell
    sudo zypper install go1.14
    export PATH=/usr/lib64/go/1.14/bin:$PATH
    ```
    
* Ubuntu (20.04)
    ```shell
    sudo apt-get install golang
    ```
    
* RHEL (7.6, 7.7, 7.8), SLES (12 SP4, 12 SP5), Ubuntu (16.04, 18.04)

    Instructions for building Go can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go).
    
## Step 3: Build Scope

* Download source code
   ```shell
   export GOPATH=/<source_root>/
   git clone https://github.com/weaveworks/scope.git $GOPATH/src/github.com/weaveworks/scope
   cd $GOPATH/src/github.com/weaveworks/scope
   git checkout v1.13.1
   ```

* Build Weave

  Instructions for building Weave can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Weave) (_Step 3 and Step 4 are optional because launching of weave is not needed for using scope_).
    
  Copy the weave binary to the required folder
  ```
  cd $GOPATH/src/github.com/weaveworks/scope
  docker tag weaveworks/weave-s390x:latest weaveworks/weave:latest
  docker tag weaveworks/weaveexec-s390x:latest weaveworks/weaveexec:latest
  docker tag weaveworks/weave-kube-s390x:latest weaveworks/weave-kube:latest
  docker tag weaveworks/weave-npc-s390x:latest weaveworks/weave-npc:latest
  cp $GOPATH/src/github.com/weaveworks/weave/weave docker/weave
  ```

* Edit file `$GOPATH/src/github.com/weaveworks/scope/Makefile`

_**Note :**_ _Use tab space for allignment_

```diff
@@ -12,7 +12,7 @@
 SCOPE_BACKEND_BUILD_UPTODATE=.scope_backend_build.uptodate
 SCOPE_VERSION=$(shell git rev-parse --short HEAD)
 GIT_REVISION=$(shell git rev-parse HEAD)
-WEAVENET_VERSION=2.1.3
+WEAVENET_VERSION=2.6.4
 RUNSVINIT=vendor/github.com/peterbourgon/runsvinit/runsvinit
 CODECGEN_DIR=vendor/github.com/ugorji/go/codec/codecgen
 CODECGEN_EXE=$(CODECGEN_DIR)/bin/codecgen_$(shell go env GOHOSTOS)_$(shell go env GOHOSTARCH)
@@ -55,11 +55,10 @@
 	@cd $(GOPATH)/src;protoc --proto_path=$(GOPATH)/src --gofast_out=plugins=grpc:. github.com/weaveworks/scope/cri/runtime/api.proto
 
 docker/weave:
-	curl -L https://github.com/weaveworks/weave/releases/download/v$(WEAVENET_VERSION)/weave -o docker/weave
 	chmod u+x docker/weave
 
 docker/weaveutil:
-	$(SUDO) docker run --rm  --entrypoint=cat weaveworks/weaveexec:$(WEAVENET_VERSION) /usr/bin/weaveutil > $@
+	$(SUDO) docker run --rm  --entrypoint=cat weaveworks/weaveexec-s390x:latest /usr/bin/weaveutil > $@
 	chmod +x $@
 
 docker/%: %

```

*  Create patch `backend_Dockerfile.diff` with following content:
```diff
@@ -1,4 +1,4 @@
-FROM golang:1.13.9
+FROM s390x/golang:1.13.9-stretch
 ENV SCOPE_SKIP_UI_ASSETS true
 RUN set -eux; \
    export arch_val="$(dpkg --print-architecture)"; \
@@ -34,6 +34,12 @@ RUN export arch_val="$(dpkg --print-architecture)"; \
      curl -fsSL -o shfmt https://github.com/mvdan/sh/releases/download/v1.3.0/shfmt_v1.3.0_linux_amd64 && \
      chmod +x shfmt && \
      mv shfmt /usr/bin; \
+   elif [ "$arch_val" = "s390x" ]; then \
+       git clone https://github.com/mvdan/sh.git $GOPATH/src/github.com/mvdan/sh && \
+        cd $GOPATH/src/github.com/mvdan/sh && \
+        git checkout v1.3.0 && \
+        go get -d -t ./... && \
+        go install ./... ;  \
    fi;

 RUN pip install yapf==0.16.2 flake8==3.3.0 requests==2.19.1
@@ -47,6 +53,8 @@ RUN export arch_val="$(dpkg --print-architecture)"; \
         curl -fsSLO https://download.docker.com/linux/static/stable/x86_64/docker-${DOCKERVERSION}.tgz; \
     elif [ "$arch_val" = "ppc64el" ]; then \
         curl -fsSLO https://download.docker.com/linux/static/stable/ppc64le/docker-${DOCKERVERSION}.tgz; \
+    elif [ "$arch_val" = "s390x" ]; then \
+        curl -fsSLO https://download.docker.com/linux/static/stable/s390x/docker-${DOCKERVERSION}.tgz; \
     else \
         echo "No Docker client found for architecture $(arch_val)." && \
         exit 1; \

```
Apply patch using command mention below:
```shell
patch --ignore-whitespace backend/Dockerfile < backend_Dockerfile.diff
```

*  Create patch `client_Dockerfile.diff` with following content:
```diff
@@ -1,7 +1,7 @@
 # Changes to this file will not take effect in CI
 # until the image version in the CI config is updated. See
 # https://github.com/weaveworks/scope/blob/master/.circleci/config.yml#L11
-FROM node:10.19
+FROM s390x/node:10.19
 ENV NPM_CONFIG_LOGLEVEL=warn
 ENV NPM_CONFIG_PROGRESS=false
 ENV XDG_CACHE_HOME=/home/weave/scope/.cache
 ```
Apply patch using command mention below:
```shell
patch --ignore-whitespace client/Dockerfile < client_Dockerfile.diff
```
     
*  Create patch `dns_snooper_others.go.diff` with following content:
```diff
@@ -1,4 +1,4 @@
-// +build darwin arm arm64
+// +build darwin arm arm64 s390x

 // Cross-compiling the snooper requires having pcap binaries,
 // let's disable it for now.
```
Apply patch using command mention below:
```shell
patch --ignore-whitespace probe/endpoint/dns_snooper_others.go < dns_snooper_others.go.diff
```
* Build
```shell
cd $GOPATH/src/github.com/weaveworks/scope
make
```
As part of build process following images are gererated:
```bash
weaveworks/scope:latest
weaveworks/cloud-agent:latest
weaveworks/scope-ui-build:latest
weaveworks/scope-backend-build:latest
```

## Step 4: Run UnitTest (Optional)
```shell
cd $GOPATH/src/github.com/weaveworks/scope
make tests
```

## Step 5: Install weave scope
``` shell
export PATH=$GOPATH/src/github.com/weaveworks/scope:$PATH
scope launch
```
After Scope is installed, open your browser to `http://<hostname>:4040`
    
_**Note:**_ _More information to install weave scope can be found [here](https://www.weave.works/docs/scope/latest/installing/#docker-single-node)_
    
### References:
https://github.com/weaveworks/scope/

https://www.weave.works/docs/scope/latest/introducing/
