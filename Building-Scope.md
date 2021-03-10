# Building Scope

The instructions provided below specify the steps to build [Scope](https://github.com/weaveworks/scope) version 1.13.1 on Linux on IBM Z for following distributions:
*    RHEL (7.8, 7.9, 8.1, 8.2, 8.3)
*    SLES (12 SP5, 15 SP2)
*    Ubuntu (18.04, 20.04, 20.10)


_**General Notes:**_ 	 
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

* _Docker-ce versions between 17.06 and 18.02 have a known [issue](https://github.com/docker/for-linux/issues/238) on IBM Z. This has been fixed in version 18.03, refer to docker release [link](https://github.com/docker/docker-ce/releases) for most up to date information on which another version might contain this fix._

## Step 1: Install dependencies  
* RHEL (7.8, 7.9, 8.1, 8.2, 8.3)
    ```shell
    sudo yum install -y tar gcc git wget make patch.s390x
    ```
      
* SLES (12 SP5, 15 SP2)
    ```shell
    sudo zypper install -y tar gcc git wget make patch awk
    ```
  
* Ubuntu (18.04, 20.04, 20.10)
    ```shell
    sudo apt-get update
    sudo apt-get install -y tar gcc git wget make patch
    ```
      
* Docker packages are provided for RHEL, SLES and Ubuntu in their respective repositories. You can also use the static binaries provided [here](https://docs.docker.com/engine/install/binaries/#install-static-binaries/). More information about Docker CE can be found [here](https://docs.docker.com/get-docker/)..  

## Step 2: Install Go
* RHEL (8.1, 8.2, 8.3)
    ```shell
    sudo yum install golang
    ```
    
* SLES 15 SP2
    ```shell
    sudo zypper install go1.15
    ```
    
* Ubuntu (20.04. 20.10)
    ```shell
    sudo apt-get install golang
    ```
    
* RHEL (7.8, 7.9), SLES 12 SP5 and Ubuntu 18.04

    Instructions for building Go can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go).
    
## Step 3: Build Scope

* Download source code
   ```shell
   export GOPATH=/<source_root>/
   git clone https://github.com/weaveworks/scope.git $GOPATH/src/github.com/weaveworks/scope
   cd $GOPATH/src/github.com/weaveworks/scope
   git checkout v1.13.1
   ```

* Edit file `$GOPATH/src/github.com/weaveworks/scope/Makefile`

_**Note :**_ _Use tab space for allignment_

```diff
@@ -12,7 +12,7 @@
 SCOPE_BACKEND_BUILD_UPTODATE=.scope_backend_build.uptodate
 SCOPE_VERSION=$(shell git rev-parse --short HEAD)
 GIT_REVISION=$(shell git rev-parse HEAD)
-WEAVENET_VERSION=2.1.3
+WEAVENET_VERSION=2.6.5
 RUNSVINIT=vendor/github.com/peterbourgon/runsvinit/runsvinit
 CODECGEN_DIR=vendor/github.com/ugorji/go/codec/codecgen
 CODECGEN_EXE=$(CODECGEN_DIR)/bin/codecgen_$(shell go env GOHOSTOS)_$(shell go env GOHOSTARCH)

```

*  Create patch `backend_Dockerfile.diff` with following content:
```diff
diff --git a/backend/Dockerfile b/backend/Dockerfile
index dd5cf663..4a49cd83 100644
--- a/backend/Dockerfile
+++ b/backend/Dockerfile
@@ -1,4 +1,4 @@
-FROM golang:1.13.9
+FROM s390x/golang:1.13.9-stretch
 ENV SCOPE_SKIP_UI_ASSETS true
 RUN set -eux; \
    export arch_val="$(dpkg --print-architecture)"; \
@@ -21,7 +21,6 @@ RUN go clean -i net && \
                github.com/fzipp/gocyclo \
                golang.org/x/lint/golint \
                github.com/kisielk/errcheck \
-               github.com/fatih/hclfmt \
                github.com/mjibson/esc \
                github.com/client9/misspell/cmd/misspell && \
        chmod a+wr --recursive /usr/local/go && \
@@ -34,6 +33,12 @@ RUN export arch_val="$(dpkg --print-architecture)"; \
      curl -fsSL -o shfmt https://github.com/mvdan/sh/releases/download/v1.3.0/shfmt_v1.3.0_linux_amd64 && \
      chmod +x shfmt && \
      mv shfmt /usr/bin; \
+   elif [ "$arch_val" = "s390x" ]; then \
+        git clone https://github.com/mvdan/sh.git $GOPATH/src/github.com/mvdan/sh && \
+        cd $GOPATH/src/github.com/mvdan/sh && \
+        git checkout v1.3.0 && \
+        go get -d -t ./... && \
+        go install ./... ;  \
    fi;

 RUN pip install yapf==0.16.2 flake8==3.3.0 requests==2.19.1
@@ -47,6 +52,8 @@ RUN export arch_val="$(dpkg --print-architecture)"; \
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

*  Create patch `hcl_patch.diff` with following content:
```diff
diff --git a/tools/build/golang/Dockerfile b/tools/build/golang/Dockerfile
index df97b2c8..ded8ad33 100644
--- a/tools/build/golang/Dockerfile
+++ b/tools/build/golang/Dockerfile
@@ -25,7 +25,6 @@ RUN go clean -i net && \
 RUN go get -tags netgo \
                github.com/FiloSottile/gvt \
                github.com/client9/misspell/cmd/misspell \
-               github.com/fatih/hclfmt \
                github.com/fzipp/gocyclo \
                github.com/gogo/protobuf/gogoproto \
                github.com/gogo/protobuf/protoc-gen-gogoslick \
```
Apply patch using command mention below:
```shell
patch --ignore-whitespace tools/build/golang/Dockerfile < hcl_patch.diff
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
_**Note:**_`make tests` command fails with `could not read Username for 'https://github.com': terminal prompts disabled` on s390x and Intel as well. Please refer [issue](https://github.com/weaveworks/scope/issues/3820)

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
