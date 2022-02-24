# Building Scope

The instructions provided below specify the steps to build [Scope](https://github.com/weaveworks/scope) version 1.13.2 on Linux on IBM Z for following distributions:
*    RHEL (7.8, 7.9, 8.2, 8.4, 8.5)
*    SLES (12 SP5, 15 SP3)
*    Ubuntu (18.04, 20.04, 21.10)


_**General Notes:**_ 	 
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

* _Docker-ce versions between 17.06 and 18.02 have a known [issue](https://github.com/docker/for-linux/issues/238) on IBM Z. This has been fixed in version 18.03, refer to docker release [link](https://github.com/docker/docker-ce/releases) for most up to date information on which another version might contain this fix._

## Step 1: Install dependencies  
* RHEL (7.8, 7.9, 8.2, 8.4, 8.5)
    ```shell
    sudo yum install -y tar gcc git wget make patch.s390x
    ```
      
* SLES (12 SP5, 15 SP3)
    ```shell
    sudo zypper install -y tar gcc git wget make patch awk
    ```
  
* Ubuntu (18.04, 20.04, 21.10)
    ```shell
    sudo apt-get update
    sudo apt-get install -y tar gcc git wget make patch
    ```
      
* Docker packages are provided for RHEL, SLES and Ubuntu in their respective repositories. You can also use the static binaries provided [here](https://docs.docker.com/engine/install/binaries/#install-static-binaries/). More information about Docker CE can be found [here](https://docs.docker.com/get-docker/)..  

## Step 2: Install Go
* SLES 15 SP3
    ```shell
    sudo zypper install go1.16
    ```
    
* Ubuntu 21.10
    ```shell
    sudo apt-get install golang-1.16
    export PATH=/usr/lib/go-1.16/bin:$PATH
    ```
    
* RHEL, SLES 12 SP5 and Ubuntu (18.04, 20.04)

    Instructions for building Go can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go).
    
## Step 3: Build Scope

* Download source code
   ```shell
   export GOPATH=/<source_root>/
   git clone https://github.com/weaveworks/scope.git $GOPATH/src/github.com/weaveworks/scope
   cd $GOPATH/src/github.com/weaveworks/scope
   git checkout v1.13.2
   ```

*  Create patch `backend_Dockerfile.diff` with following content:
```diff
diff --git a/backend/Dockerfile b/backend/Dockerfile
index 14cac7438..187921e9d 100644
--- a/backend/Dockerfile
+++ b/backend/Dockerfile
@@ -14,7 +14,7 @@ RUN set -eux; \
 RUN go clean -i net && \
 	go install -tags netgo std && \
    export arch_val="$(dpkg --print-architecture)"; \
-   if [ "$arch_val" != "ppc64el" ]; then \
+   if [ "$arch_val" != "ppc64el" ] && [ "$arch_val" != "s390x" ]; then \
 	go install -race -tags netgo std; \
    fi; \
     go get -tags netgo \
@@ -32,6 +32,13 @@ RUN export arch_val="$(dpkg --print-architecture)"; \
      curl -fsSL -o shfmt https://github.com/mvdan/sh/releases/download/v1.3.0/shfmt_v1.3.0_linux_amd64 && \
      chmod +x shfmt && \
      mv shfmt /usr/bin; \
+   elif [ "$arch_val" = "s390x" ]; then \
+        git clone https://github.com/mvdan/sh.git $GOPATH/src/github.com/mvdan/sh && \
+        cd $GOPATH/src/github.com/mvdan/sh && \
+        git checkout v1.3.0 && \
+        go mod init && \
+        go get -d -t ./... && \
+        go install ./... ;  \
    fi;
 
 # Install Docker (client only)
@@ -43,6 +50,8 @@ RUN export arch_val="$(dpkg --print-architecture)"; \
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
     
*  Create patch `dns_snooper_others.go.diff` with following content:
```diff
diff --git a/probe/endpoint/dns_snooper_others.go b/probe/endpoint/dns_snooper_others.go
index 43b4ec6c4..3189dd8f7 100644
--- a/probe/endpoint/dns_snooper_others.go
+++ b/probe/endpoint/dns_snooper_others.go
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
As part of build process following images are generated:
```bash
weaveworks/scope:latest
weaveworks/cloud-agent:latest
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
- https://github.com/weaveworks/scope/

- https://www.weave.works/docs/scope/latest/introducing/
