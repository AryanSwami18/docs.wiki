# Building Calico

The instructions specify the steps to build `Calico` version [v2.5.1](http://docs.projectcalico.org/v2.5/releases/) on Linux on IBM Z  for following distributions:

*    RHEL (7.1, 7.2, 7.3, 7.4)
*    Ubuntu (16.04, 17.04)
*    SLES (12, 12 SP1, 12 SP2)


_**General Notes:**_
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

### Prerequisites
  * Go
  -- Instructions for building Go can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go).
  * Docker -- Instructions for install Docker can be found [here](https://www.ibm.com/developerworks/linux/linux390/docker.html)
  * etcd  -- Instructions for building etcd can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-etcd)
### Building Calico
### 1. Install the system dependencies

   * RHEL (7.1, 7.2, 7.3, 7.4)
```shell
   sudo yum install curl git wget tar gcc glibc-static.s390x make
```
  * SLES (12, 12 SP1, 12 SP2)
```shell
   sudo zypper install curl git wget tar gcc glibc-static.s390x make
```

   * Ubuntu (16.04, 17.04)
```shell
   sudo apt-get update
   sudo apt-get install git curl tar gcc wget make
```

### 2. Build dependent 3rd party software

##### 2.1 Build `glibc`

```shell
   cd  /<source_root>/
   export GOPATH=`pwd`
   git clone https://github.com/sgerrand/docker-glibc-builder $GOPATH/src/github.com/projectcalico/docker-glibc-builder
   cd $GOPATH/src/github.com/projectcalico/docker-glibc-builder
```
Modify file `Dockerfile` to use `s390x/ubuntu` as the base image

```diff
@@ -1,4 +1,4 @@
-FROM ubuntu:16.04
+FROM s390x/ubuntu
MAINTAINER Sasha Gerrand <github+docker-glibc-builder@sgerrand.com>

```

Build a docker image and then use it to build `glibc`

```shell
   docker build -t glibc-builder .
   docker run --rm -e STDOUT=1 glibc-builder 2.24 /usr/glibc-compat > glibc-bin-2.24.tar.gz 
```

Create a file `ld.so.conf` with following content

```
# libc default configuration
/usr/local/lib
/usr/glibc-compat/lib
/usr/lib
/lib
```



### 3. Build `calicoctl` and  `calico/node` image

##### 3.1 Build `go-build`
This builds a docker image `calico/go-build` that is used to build other components

```shell
   cd /<source_root>/
   git clone https://github.com/projectcalico/go-build $GOPATH/src/github.com/projectcalico/go-build
   cd $GOPATH/src/github.com/projectcalico/go-build
```
Add `Dockerfile.s390x` for s390x

```
FROM s390x/golang:1.8.3-alpine3.6
MAINTAINER Tom Denham <tom@projectcalico.org>

# Install su-exec for use in the entrypoint.sh (so processes run as the right user)
# Install bash for the entry script (and because it's generally useful)
# Install curl to download glide
# Install git for fetching Go dependencies
# Install ssh for fetching Go dependencies
# Install mercurial for fetching go dependencies
# Install wget for fetching glibc
# Install make for building things
# Install util-linux for column command (used for output formatting).
RUN apk add --no-cache su-exec curl bash git openssh mercurial make wget util-linux

# Disable ssh host key checking
RUN echo 'Host *' >> /etc/ssh/ssh_config
RUN echo '    StrictHostKeyChecking no' >> /etc/ssh/ssh_config

# Install glibc
COPY pkg /pkg/
RUN cd / && tar xvf /pkg/glibc-bin-2.24.tar.gz \
 && mv /pkg/ld.so.conf /usr/glibc-compat/etc/ \
 && /usr/glibc-compat/sbin/ldconfig /lib /usr/glibc/usr/lib \
 && rm -rf /pkg

# Disable cgo so that binaries we build will be fully static.
ENV CGO_ENABLED=0

# Apply patches to Go runtime and recompile.
# See https://github.com/golang/go/issues/5838 for defails of vfork patch.

# Recompile the standard library with cgo disabled.  This prevents the standard library from being
# marked stale, causing full rebuilds every time.
RUN go install -v std

# Install glide
RUN go get github.com/Masterminds/glide
ENV GLIDE_HOME /home/user/.glide

# Install ginkgo CLI tool for running tests
RUN go get github.com/onsi/ginkgo/ginkgo

# Install linting tools
RUN go get -u gopkg.in/alecthomas/gometalinter.v1
RUN ln -s `which gometalinter.v1` /usr/local/bin/gometalinter
RUN gometalinter --install

# Install license checking tool.
RUN go get github.com/pmezard/licenses

# Install tool to merge coverage reports.
RUN go get github.com/wadey/gocovmerge

# Install patched version of goveralls (upstream is bugged if not used from Travis).
RUN wget https://github.com/fasaxc/goveralls/releases/download/v0.0.1-smc/goveralls && \
    chmod +x goveralls && \
    mv goveralls /usr/bin/

# Ensure that everything under the GOPATH is writable by everyone
RUN chmod -R 777 $GOPATH

COPY entrypoint.sh /usr/local/bin/entrypoint.sh
ENTRYPOINT ["/usr/local/bin/entrypoint.sh"]

```
Modify the  Makefile with following content

```diff
@@ -3,3 +3,6 @@ calico/go-build:

 calico/go-build-ppc64le:
        docker build -t calico/go-build-ppc64le -f Dockerfile.ppc64le .
+
+calico/go-build-s390x:
+       docker build -t calico/go-build-s390x  -f Dockerfile.s390x .

```
Then  build `calico/go-build` image

```shell
   mkdir pkg
   cp $GOPATH/src/github.com/projectcalico/docker-glibc-builder/glibc-bin-2.24.tar.gz pkg/
   cp $GOPATH/src/github.com/projectcalico/docker-glibc-builder/ld.so.conf pkg/
   make calico/go-build-s390x
   docker tag calico/go-build-s390x calico/go-build
```
##### 3.2 Build `calicoctl` binary and `calico/ctl` image

```shell
   git clone https://github.com/projectcalico/calicoctl $GOPATH/src/github.com/projectcalico/calicoctl
   cd $GOPATH/src/github.com/projectcalico/calicoctl
   git checkout v1.5.0
```
Modify `Makefile` for s390x

```diff
@@ -80,9 +80,16 @@ dist/calicoctl: $(CALICOCTL_FILES) vendor
        $(MAKE) dist/calicoctl-linux-amd64
        mv dist/calicoctl-linux-amd64 dist/calicoctl

+dist/calicoctl-s390x: $(CALICOCTL_FILES) vendor
+       $(MAKE) dist/calicoctl-linux-s390x
+       mv dist/calicoctl-linux-s390x dist/calicoctl
+
 dist/calicoctl-linux-amd64: $(CALICOCTL_FILES) vendor
        $(MAKE) OS=linux ARCH=amd64 binary-containerized

+dist/calicoctl-linux-s390x: $(CALICOCTL_FILES) vendor
+       $(MAKE) OS=linux ARCH=s390x binary-containerized
+
 dist/calicoctl-darwin-amd64: $(CALICOCTL_FILES) vendor
        $(MAKE) OS=darwin ARCH=amd64 binary-containerized

```

Build the calicoctl binary

```shell
   make  dist/calicoctl-s390x
```

Modify the `calicoctl/Dockerfile.calicoctl` as follow

```diff
@@ -1,21 +1,20 @@
-FROM alpine:3.4
+FROM s390x/alpine:3.6
 MAINTAINER Tom Denham <tom@projectcalico.org>

 ADD dist/calicoctl ./calicoctl

 ENV CALICO_CTL_CONTAINER=TRUE
 ENV PATH=$PATH:/
-
+COPY pkg /pkg/
 # glibc and libltdl are needed by docker command line tool
 ENV GLIBC_VERSION 2.23-r3
 RUN apk add --no-cache libltdl
 RUN apk add --no-cache --update wget openssl ca-certificates && \
   wget -q -O /etc/apk/keys/sgerrand.rsa.pub https://raw.githubusercontent.com/sgerrand/alpine-pkg-glibc/master/sgerrand.rsa.pub && \
-  wget https://github.com/sgerrand/alpine-pkg-glibc/releases/download/${GLIBC_VERSION}/glibc-${GLIBC_VERSION}.apk && \
-  wget https://github.com/sgerrand/alpine-pkg-glibc/releases/download/${GLIBC_VERSION}/glibc-bin-${GLIBC_VERSION}.apk && \
-  apk add glibc-${GLIBC_VERSION}.apk glibc-bin-${GLIBC_VERSION}.apk && \
-  rm -f glibc-${GLIBC_VERSION}.apk glibc-bin-${GLIBC_VERSION}.apk && \
-  apk del openssl ca-certificates wget
+  tar xvf pkg/glibc-bin-2.24.tar.gz && \
+  mv /pkg/ld.so.conf /usr/glibc-compat/etc/ && \
+  /usr/glibc-compat/sbin/ldconfig /lib /usr/glibc/usr/lib && \
+  rm -rf /pkg

 WORKDIR /root
 ENTRYPOINT ["/calicoctl"]
```
Build the `calico/ctl` image

```shell
   mkdir pkg
   cp $GOPATH/src/github.com/projectcalico/docker-glibc-builder/glibc-bin-2.24.tar.gz pkg/
   cp $GOPATH/src/github.com/projectcalico/docker-glibc-builder/ld.so.conf pkg/
   make  calico/ctl
   docker tag calico/ctl calico/ctl:v1.5.0
```
##### 3.3 Build `bird`

```shell
   git clone https://github.com/projectcalico/bird $GOPATH/src/github.com/projectcalico/bird
   cd $GOPATH/src/github.com/projectcalico/bird
   git checkout v0.3.1
```
Modify `Dockerfile` to change `FROM alpine:latest` to `FROM s390x/alpine:3.6`,

Run `build.sh` to build 3 executable files (in `dist/`)

```shell
   ./build.sh
```

##### 3.4 Build `confd`

```shell
   docker tag calico/go-build:latest calico/go-build:v0.4
   git clone https://github.com/projectcalico/confd $GOPATH/src/github.com/projectcalico/confd
   cd $GOPATH/src/github.com/projectcalico/confd
   git checkout v0.12.1-calico-0.3.0
   make bin/confd
```


##### 3.5 Build `libnetwork-plugin`
```shell
   git clone https://github.com/projectcalico/libnetwork-plugin $GOPATH/src/github.com/projectcalico/libnetwork-plugin
   cd $GOPATH/src/github.com/projectcalico/libnetwork-plugin
   git checkout  v1.1.0
```
Modify `Dockerfile` to change `FROM alpine` to `FROM s390x/alpine:3.6` and build

```shell
   make calico/libnetwork-plugin
```


##### 3.6 Build `felix`

To build `felix` it  needs `felixbackend.pb.go` that is generated by a docker image `calico/protoc`. Let's first built this image.
```shell
   git clone https://github.com/tigera/docker-protobuf $GOPATH/src/github.com/projectcalico/docker-protobuf
   cd  $GOPATH/src/github.com/projectcalico/docker-protobuf
```
Modify `Dockerfile`

```diff
@@ -1,4 +1,4 @@
-FROM golang:1.6
+FROM s390x/golang:1.8.3

 MAINTAINER Shaun Crampton <shaun@tigera.io>

@@ -7,7 +7,7 @@ WORKDIR /src

 # We want v3.0.0 but the tag for v3.0.0 has broken download links.  Pin to
 # master for now :-(
-ENV PROTOBUF_TAG master
+ENV PROTOBUF_TAG v3.4.1

```

Build docker image `calico/protoc`

```shell
   docker build -t calico/protoc .
```

Tag the image `calico/go-build` with `calico/go-build:v0.6`

```diff
docker tag calico/go-build:latest calico/go-build:v0.6

```

Build `felix`

```shell
   git clone https://github.com/projectcalico/felix $GOPATH/src/github.com/projectcalico/felix
   cd $GOPATH/src/github.com/projectcalico/felix
   git checkout 2.5.1
   make bin/calico-felix
```


##### 3.7 Build `calico-bgp-daemon`

```shell
   git clone https://github.com/projectcalico/calico-bgp-daemon $GOPATH/src/github.com/projectcalico/calico-bgp-daemon
   cd $GOPATH/src/github.com/projectcalico/calico-bgp-daemon
   git checkout v0.2.1
```
Modify `Dockerfile` to change `FROM alpine:3.4` to `FROM s390x/alpine:3.6` and run

```shell
   make build-containerized
```

##### 3.8 Build image `calico/node`

```shell
   git clone https://github.com/projectcalico/calico $GOPATH/src/github.com/projectcalico/calico
   cd $GOPATH/src/github.com/projectcalico/calico
   git checkout v2.5.1
```
Modify `calico_node/Makefile`
```diff
@@ -181,7 +181,7 @@ $(NODE_CONTAINER_BIN_DIR)/allocate-ipip-addr: dist/allocate-ipip-addr
 ## Build startup.go
 .PHONY: startup
 startup:
-       GOOS=linux GOARCH=amd64 CGO_ENABLED=0 go build -v -i -o dist/startup $(LDFLAGS) startup/startup.go
+       GOOS=linux GOARCH=s390x CGO_ENABLED=0 go build -v -i -o dist/startup $(LDFLAGS) startup/startup.go

 dist/startup: $(STARTUP_FILES) vendor
        mkdir -p dist
@@ -200,7 +200,7 @@ dist/startup: $(STARTUP_FILES) vendor
 ## Build allocate_ipip_addr.go
 .PHONY: allocate-ipip-addr
 allocate-ipip-addr:
-       GOOS=linux GOARCH=amd64 CGO_ENABLED=0 go build -v -i -o dist/allocate-ipip-addr $(LDFLAGS) allocateipip/allocate_ipip_addr.go
+       GOOS=linux GOARCH=s390x CGO_ENABLED=0 go build -v -i -o dist/allocate-ipip-addr $(LDFLAGS) allocateipip/allocate_ipip_addr.go

 dist/allocate-ipip-addr: $(ALLOCATE_IPIP_FILES) vendor
        mkdir -p dist
```

Modify `calico_node/Dockerfile`

```diff
@@ -11,21 +11,19 @@
 # WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 # See the License for the specific language governing permissions and
 # limitations under the License.
-FROM alpine
+FROM s390x/alpine:3.6
 MAINTAINER Tom Denham <tom@projectcalico.org>

 # Set the minimum Docker API version required for libnetwork.
 ENV DOCKER_API_VERSION 1.21

+COPY pkg /pkg/
 # Download and install glibc for use by non-static binaries that require it.
 RUN apk --no-cache add wget ca-certificates libgcc && \
     wget -q -O /etc/apk/keys/sgerrand.rsa.pub https://raw.githubusercontent.com/sgerrand/alpine-pkg-glibc/master/sgerrand.rsa.pub && \
-    wget https://github.com/sgerrand/alpine-pkg-glibc/releases/download/2.23-r3/glibc-2.23-r3.apk && \
-    wget https://github.com/sgerrand/alpine-pkg-glibc/releases/download/2.23-r3/glibc-bin-2.23-r3.apk && \
-    apk add glibc-2.23-r3.apk glibc-bin-2.23-r3.apk && \
-    /usr/glibc-compat/sbin/ldconfig /lib /usr/glibc/usr/lib && \
-    apk del wget && \
-    rm -f glibc-2.23-r3.apk glibc-bin-2.23-r3.apk
+    tar xvf pkg/glibc-bin-2.24.tar.gz && \
+    mv pkg/ld.so.conf /usr/glibc-compat/etc/ && \
+    /usr/glibc-compat/sbin/ldconfig /lib /usr/glibc/usr/lib

 # Install runit from the community repository, as its not yet available in global
 RUN apk add --no-cache --repository "http://alpine.gliderlabs.com/alpine/edge/community" runit
```
Get the yaml binary if not installed, needed for building `calico/node`

```shell
   go get github.com/mikefarah/yaml
   export PATH=$PATH:$GOPATH/bin
```

Tag the image `calico/go-build` with `calico/go-build:v0.7`

```diff
docker tag calico/go-build:latest calico/go-build:v0.7

```

Build `calico/node`

```shell
   cd $GOPATH/src/github.com/projectcalico/calico/calico_node
   make dist/calicoctl
   mkdir pkg
   cp $GOPATH/src/github.com/projectcalico/docker-glibc-builder/glibc-bin-2.24.tar.gz pkg/
   cp $GOPATH/src/github.com/projectcalico/docker-glibc-builder/ld.so.conf pkg/
   mkdir filesystem/bin
   cp $GOPATH/src/github.com/projectcalico/bird/dist/* filesystem/bin
   cp $GOPATH/src/github.com/projectcalico/confd/bin/confd filesystem/bin
   cp $GOPATH/src/github.com/projectcalico/libnetwork-plugin/dist/libnetwork-plugin filesystem/bin
   cp $GOPATH/src/github.com/projectcalico/felix/bin/calico-felix filesystem/bin
   cp $GOPATH/src/github.com/projectcalico/calico-bgp-daemon/dist/* filesystem/bin
   make calico/node
```

##### 3.9 Start `calico/node`

1. First start `etcd` that is required by running `calico/node`

```shell
   etcd --listen-client-urls=http://<host-ip>:2379 --advertise-client-urls=http://<host-ip>:2379
```
2. Tag image `calico/node` to `quay.io/calico/node`

```shell
   docker tag  calico/node quay.io/calico/node:v2.5.1
```
3. Start `calico/node`

```shell
   cd  $GOPATH/src/github.com/projectcalico/calico/calico_node
   ETCD_ENDPOINTS=http://<host_run_etcd_ip>:2379 dist/calicoctl node run --node-image=quay.io/calico/node:v2.5.1
```


Check the output and confirm  that `calico/node` is  successfully started.


### 4. Calico Integration

#### 4. 1 [Calico with Docker](https://github.com/linux-on-ibm-z/docs/wiki/Building-Calico-with-Docker)
#### 4. 2 [Calico with Kubernetes](https://github.com/linux-on-ibm-z/docs/wiki/Building-Calico-with-Kubernetes)
#### 4. 3 [Calico with Host Protection](https://github.com/linux-on-ibm-z/docs/wiki/Building-Calico-with-Host-Protection)
#### 4. 4 [Calico with Mesos](https://github.com/linux-on-ibm-z/docs/wiki/Building-Calico-with-Mesos)


### References:
https://github.com/projectcalico