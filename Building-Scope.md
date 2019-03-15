# Building Scope

The instructions provided below specify the steps to build [Scope](https://github.com/weaveworks/scope) version 1.9.1 on Linux on IBM Z for following distributions:
*    RHEL (7.3, 7.4, 7.5)
*    SLES (12 SP3, 15)
*    Ubuntu (16.04, 18.04)


_**General Notes:**_ 	 
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

* _Docker-ce versions between 17.06 and 18.02 have a known [issue](https://github.com/docker/for-linux/issues/238) on IBM Z. This has been fixed in version 18.03, refer to docker release [link](https://github.com/docker/docker-ce/releases) for most up to date information on which another version might contain this fix._

## Step 1: Install dependencies  
* RHEL (7.3, 7.4, 7.5)
    ```shell
    sudo yum install tar gcc git wget make patch.s390x
    ```
      
* SLES (12 SP3, 15)
    ```shell
    sudo zypper install docker tar gcc git wget make patch
    ```
  
* Ubuntu (16.04, 18.04)
    ```shell
    sudo apt-get update
    sudo apt-get install tar gcc git wget make patch
    ```
      
* Install Go - Instructions for building Go can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go).

* Docker packages are provided for SLES, Ubuntu and RHEL (7.5 or higher) in their respective repositories. Instructions for installing Docker on RHEL(7.3) can be found [here](http://www.ibm.com/developerworks/linux/linux390/docker.html). You may use the same instructions for RHEL (7.4, 7.5) as the binaries are expected to be compatible. More information about Docker CE can be found [here](https://docs.docker.com/install/).
    
## Step 2: Build Scope

* Download source code
```shell
export GOPATH=/<source_root>/
git clone https://github.com/weaveworks/scope.git $GOPATH/src/github.com/weaveworks/scope
cd $GOPATH/src/github.com/weaveworks/scope
git checkout v1.9.1
```

* Build Weave

Build Weave by following instructions [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Weave) (_Step 3 and Step 4 are optional because launching of weave is not needed for using scope_).
    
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
@@ -46,11 +46,10 @@
 all: $(SCOPE_EXPORT)

 docker/weave:
-       curl -L https://github.com/weaveworks/weave/releases/download/v$(WEAVENET_VERSION)/weave -o docker/weave
        chmod u+x docker/weave

 docker/weaveutil:
-       $(SUDO) docker run --rm  --entrypoint=cat weaveworks/weaveexec:$(WEAVENET_VERSION) /usr/bin/weaveutil > $@
+       $(SUDO) docker run --rm  --entrypoint=cat weaveworks/weaveexec-s390x:latest /usr/bin/weaveutil > $@
        chmod +x $@

 docker/%: %
```

*  Create patch `backend_Dockerfile.diff` with following content:
```diff
@@ -1,14 +1,15 @@
-FROM golang:1.10.2-stretch
+FROM s390x/golang:1.10.2-stretch
 ENV SCOPE_SKIP_UI_ASSETS true
 RUN apt-get update && \
-       apt-get install -y libpcap-dev python-requests time file shellcheck git gcc-arm-linux-gnueabihf curl build-essential python-pip && \
+       apt-get install -y libpcap-dev python-requests time file shellcheck git gcc curl build-essential python-pip && \
        rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*
 RUN go clean -i net && \
-       go install -tags netgo std && \
-       go install -race -tags netgo std
-RUN curl -fsSL -o shfmt https://github.com/mvdan/sh/releases/download/v1.3.0/shfmt_v1.3.0_linux_amd64 && \
-    chmod +x shfmt && \
-    mv shfmt /usr/bin
+       go install -tags netgo std
+RUN git clone https://github.com/mvdan/sh.git $GOPATH/src/github.com/mvdan/sh && \
+        cd $GOPATH/src/github.com/mvdan/sh && \
+       git checkout v1.3.0 && \
+        go get -d -t ./... && \
+        go install ./...
 RUN go get -tags netgo \
                github.com/fzipp/gocyclo \
                github.com/golang/lint/golint \
```
Apply patch using command mention below:
```shell
patch --ignore-whitespace backend/Dockerfile < backend_Dockerfile.diff
```

*  Create patch `client_Dockerfile.diff` with following content:
```diff
@@ -1,4 +1,4 @@
-FROM node:8.4.0
+FROM s390x/node:8.4.0
 WORKDIR /home/weave
 COPY package.json yarn.lock /home/weave/
 ENV NPM_CONFIG_LOGLEVEL=warn NPM_CONFIG_PROGRESS=false
 ```
 Apply patch using command mention below:
```shell
patch --ignore-whitespace client/Dockerfile < client_Dockerfile.diff
```
    
*  Create patch `Dockerfile.cloud-agent.diff` with following content:
```diff
@@ -1,4 +1,4 @@
-FROM alpine:3.5
+FROM s390x/alpine:3.7
 WORKDIR /home/weave
 RUN apk add --update bash conntrack-tools iproute2 util-linux curl && \
        rm -rf /var/cache/apk/*
```
Apply patch using command mention below:
```shell
patch --ignore-whitespace docker/Dockerfile.cloud-agent < Dockerfile.cloud-agent.diff
```
    
*  Create patch `dns_snooper_others.go.diff` with following content:
```diff
@@ -1,4 +1,4 @@
-// +build darwin arm
+// +build darwin arm s390x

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

## Step 3: Run UnitTest (Optional)
```shell
cd $GOPATH/src/github.com/weaveworks/scope
make tests
```

## Step 4: Installing weave scope
``` shell
export PATH=$GOPATH/src/github.com/weaveworks/scope:$PATH
scope launch
```
After Scope is installed, open your browser to `http://<hostname>:4040`
    
_**Note:**_ _More information on installing weave scope can be found [here](https://www.weave.works/docs/scope/latest/installing/#docker-single-node)_
    
### References:
https://github.com/weaveworks/scope/

https://www.weave.works/docs/scope/latest/introducing/
