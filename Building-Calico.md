# Building Calico

The instructions specify the steps to build `Calico` version [v2.2.1](http://docs.projectcalico.org/v2.2/releases/) on Linux on IBM z Systems for following distributions:

*    RHEL (7.1, 7.2, 7.3)
*    Ubuntu (16.04, 16.10)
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

   * RHEL (7.1, 7.2, 7.3)
```shell
   sudo yum install curl git wget tar gcc glibc-static.s390x make
```
  * SLES (12, 12 SP1, 12 SP2)
```shell
   sudo zypper install curl git wget tar gcc glibc-static.s390x make
```

   * Ubuntu (16.04, 16.10)
```shell
   sudo apt-get update
   sudo apt-get install git curl tar gcc wget make
```

### 2. Build dependent 3rd party software

##### 2.1 Build `runit`

```shell
   cd /<source_root>/
   wget http://smarden.org/runit/runit-2.1.2.tar.gz
   tar xvf runit-2.1.2.tar.gz
   cd admin/runit-2.1.2/src
   make load
   cd ../
```
Modify file  `src/load` to add `-static` option to link static

```diff
@@ -1,4 +1,4 @@
   main="$1"; shift
-  exec gcc -s -o "$main" "$main".o  ${1+"$@"}
+  exec gcc -s -o "$main" "$main".o -static ${1+"$@"}
```
Build and pack executable files

```shell
   package/compile
   tar cvf runit.tar command/
   gzip runit.tar
```


##### 2.2 Build `glibc`

```shell
   cd /<source_root>/
   git clone https://github.com/sgerrand/docker-glibc-builder
   cd docker-glibc-builder/
```
Modify file `Dockerfile` to use `s390x/ubuntu` as the base image

```diff
@@ -1,4 +1,4 @@
-FROM ubuntu-debootstrap:14.04
+FROM s390x/ubuntu
MAINTAINER Sasha Gerrand <github+docker-glibc-builder@sgerrand.com>

```

Build a docker image and then use it to build `glibc`

```shell
   docker build -t glibc-builder .
   docker run --rm -e STDOUT=1 glibc-builder 2.24 /usr/glibc-compat > glibc-bin-2.24.tar.gz
```



### 3. Build `calicoctl` and  `calico/node` image

##### 3.1 Build `go-build`
This builds a docker image `calico/go-build` that is used to build other components

```shell
   cd /<source_root>/
   mkdir -p calico/src/github.com/projectcalico
   cd calico/src/github.com/projectcalico
   git clone https://github.com/projectcalico/go-build
   cd go-build
   git checkout v0.6
```
Modify `Dockerfile` for s390x

```diff
@@ -1,4 +1,4 @@
-FROM golang:1.8.1-alpine
+FROM tmh1999/alpine-s390x
MAINTAINER Tom Denham <tom@projectcalico.org>

# Install su-exec for use in the entrypoint.sh (so processes run as the right user)
@@ -10,7 +10,23 @@ MAINTAINER Tom Denham <tom@projectcalico.org>
# Install wget for fetching glibc
# Install make for building things
# Install util-linux for column command (used for output formatting).
+RUN apk update
RUN apk add --no-cache su-exec curl bash git openssh mercurial make wget util-linux
+RUN apk add go musl-dev
+ENV GOROOT=/usr/lib/go
+ENV GOPATH=/go
+ENV PATH=$PATH:$GOROOT/bin:$GOPATH/bin
+ENV GOARCH=s390x
+ENV GOROOT_BOOTSTRAP=/usr/lib/go
+RUN wget https://storage.googleapis.com/golang/go1.8.1.linux-s390x.tar.gz \
+    && tar xf  go1.8.1.linux-s390x.tar.gz -C /usr/local \
+    && cd /usr/local/go/src \
+    && ./make.bash  \
+    && cp ../bin/go* /usr/bin/ \
+    && rm -rf /usr/lib/go
+
+ENV GOROOT=/usr/local/go
+ENV PATH=$PATH:$GOROOT/bin:$GOPATH/bin

# Disable ssh host key checking
RUN echo 'Host *' >> /etc/ssh/ssh_config
@@ -18,18 +34,16 @@ RUN echo '    StrictHostKeyChecking no' >> /etc/ssh/ssh_config

# Install glibc
RUN wget -q -O /etc/apk/keys/sgerrand.rsa.pub https://raw.githubusercontent.com/sgerrand/alpine-pkg-glibc/master/sgerra
-RUN wget https://github.com/sgerrand/alpine-pkg-glibc/releases/download/2.23-r3/glibc-2.23-r3.apk
-RUN apk add glibc-2.23-r3.apk
-
+COPY pkg /pkg/
+RUN  cd / && \
+     tar xvf pkg/glibc-bin-2.24.tar.gz && \
+     mv /pkg/ld.so.conf /usr/glibc-compat/etc/   &&  \
+     /usr/glibc-compat/sbin/ldconfig /lib /usr/glibc/usr/lib && \
+     rm -rf /pkg
# Disable cgo so that binaries we build will be fully static.
ENV CGO_ENABLED=0
# Apply patches to Go runtime and recompile.
# See https://github.com/golang/go/issues/5838 for defails of vfork patch.
-COPY patches/use-clone-vfork-b7edfba429d982e3e065d637334bcc63ad49f8f9.patch \
-     /tmp/use-clone-vfork-b7edfba429d982e3e065d637334bcc63ad49f8f9.patch
-RUN cd /usr/local/go && \
-    patch -p 1 < /tmp/use-clone-vfork-b7edfba429d982e3e065d637334bcc63ad49f8f9.patch
RUN go install -v -a syscall


```

```shell
   mkdir pkg
   cp /<source_root>/docker-glibc-builder/glibc-bin-2.24.tar.gz pkg/
```

Create a file `pkg/ld.so.conf` with following content

```shell
     /usr/local/lib
     /usr/glibc-compat/lib
     /usr/lib
     /lib
```
Then  build `calico/go-build` image

```shell
   make
```
##### 3.2 Build `calicoctl`

```shell
   cd /<source_root>/calico/src/github.com/projectcalico
   git clone https://github.com/projectcalico/calicoctl
   cd calicoctl
   git checkout v1.2.1
```
Modify `Makefile.calicoctl` for s390x

```diff
@@ -6,7 +6,7 @@
###############################################################################
# Determine which OS / ARCH.
OS := $(shell uname -s | tr A-Z a-z)
-ARCH := amd64
+ARCH := s390x
###############################################################################
# Subcomponent versions:
GO_BUILD_VER:=latest
@@ -75,11 +75,11 @@ binary: $(CALICOCTL_FILES) vendor
        GOOS=$(OS) GOARCH=$(ARCH) CGO_ENABLED=0 go build -v $$INSTALL_FLAG -o dist/calicoctl-$(OS)-$(ARCH) $(LDFLAGS) "./calicoctl/calicoctl.go"

dist/calicoctl: $(CALICOCTL_FILES) vendor
-       $(MAKE) dist/calicoctl-linux-amd64
-       mv dist/calicoctl-linux-amd64 dist/calicoctl
+       $(MAKE) dist/calicoctl-linux-s390x
+       mv dist/calicoctl-linux-s390x dist/calicoctl

-dist/calicoctl-linux-amd64: $(CALICOCTL_FILES) vendor
-       $(MAKE) OS=linux ARCH=amd64 binary-containerized
+dist/calicoctl-linux-s390x: $(CALICOCTL_FILES) vendor
+       $(MAKE) OS=linux ARCH=s390x binary-containerized

```
Build the executable file   `calicoctl`


```shell
   make  dist/calicoctl
   mkdir -p /<source_root>/calico/src/github.com/projectcalico/calicoctl/calico_node/filesystem/bin/
```
##### 3.3 Build `bird`

```shell
   cd /<source_root>/calico/src/github.com/projectcalico
   git clone https://github.com/projectcalico/bird
   cd bird
   git checkout v0.3.1
```
Modify `Dockerfile` for s390x

```diff
@@ -1,4 +1,4 @@
-FROM alpine:latest
+FROM tmh1999/alpine-s390x
MAINTAINER Tom Denham <tom@projectcalico.org>

```
Run `build.sh` to build 3 executable files (in `dist/`)

```shell
   ./build.sh
   cp dist/* /<source_root>/calico/src/github.com/projectcalico/calicoctl/calico_node/filesystem/bin/
```
##### 3.4 Build `confd`

```shell
   cd /<source_root>
   git clone https://github.com/kelseyhightower/confd.git calico/src/github.com/kelseyhightower/confd
   cd calico/src/github.com/kelseyhightower/confd
   export GOPATH=/<source_root>/calico
```
On SLES or RHEL  link `s390x-linux-gnu-gcc` with `gcc` if it is not done in installing GO.

```shell
   sudo ln /usr/bin/gcc /usr/bin/s390x-linux-gnu-gcc
```
Then build
```shell
   go build -ldflags "-v -linkmode=external '-extldflags=-v -static'"
   cp confd /<source_root>/calico/src/github.com/projectcalico/calicoctl/calico_node/filesystem/bin/
```


##### 3.5 Build `libnetwork-plugin`
```shell
   cd /<source_root>/calico/src/github.com/projectcalico
   git clone https://github.com/projectcalico/libnetwork-plugin
   cd libnetwork-plugin
   git checkout  v1.1.0
```
Modify `Dockerfile` to change `FROM alpine` to `FROM tmh1999/alpine-s390x` and build

```shell
   make calico/libnetwork-plugin
   cp dist/libnetwork-plugin /<source_root>/calico/src/github.com/projectcalico/calicoctl/calico_node/filesystem/bin/
```


##### 3.6 Build `felix`
```shell
   cd /<source_root>/calico/src/github.com/projectcalico
   git clone https://github.com/projectcalico/felix
   cd felix
   git checkout 2.2.2
```
Modify `Makefile` to use `calico/go-build:latest`

```diff
@@ -80,7 +80,7 @@ help:

-GO_BUILD_CONTAINER?=calico/go-build:v0.6
+GO_BUILD_CONTAINER?=calico/go-build


```
To build `felix` it  needs `felixbackend.pb.go` that is generated by a docker image `calico/protoc`. Let's first built this image.
```shell
   cd /<source_root>/calico/src/github.com/projectcalico
   git clone https://github.com/tigera/docker-protobuf
   cd  docker-protobuf
```
Modify `Dockerfile` as follows

```diff
@@ -1,4 +1,4 @@
-FROM golang:1.6
+FROM s390x/ubuntu

MAINTAINER Shaun Crampton <shaun@tigera.io>

@@ -8,6 +8,10 @@ WORKDIR /src
# We want v3.0.0 but the tag for v3.0.0 has broken download links.  Pin to
# master for now :-(
ENV PROTOBUF_TAG master
+RUN apt-get -y  update \
+     && apt-get -y  install golang git curl
+ENV GOROOT=/usr/lib/go
+ENV GOPATH=/usr/local

```
Build docker images `calico/protoc`

```shell
   docker build -t calico/protoc .
```
Come back to `felix` component and build

```shell
   cd /<source_root>/calico/src/github.com/projectcalico/felix
   make bin/calico-felix
   cp bin/calico-felix /<source_root>/calico/src/github.com/projectcalico/calicoctl/calico_node/filesystem/bin/
```


##### 3.7 Build `calico-bgp-daemon`

```shell
   cd /<source_root>/calico/src/github.com/projectcalico
   git clone https://github.com/projectcalico/calico-bgp-daemon
   cd calico-bgp-daemon
   git checkout v0.2.1
```
Modify `Dockerfile` and  build

```diff
@@ -1,4 +1,4 @@
-FROM alpine:3.4
+FROM tmh1999/alpine-s390x

```

```shell
   make build-containerized
   cp dist/* /<source_root>/calico/src/github.com/projectcalico/calicoctl/calico_node/filesystem/bin/
```


##### 3.8 Build image `calico/node`

```shell
   cd  /<source_root>/calico/src/github.com/projectcalico/calicoctl
   cp -r /<source_root>/calico/src/github.com/projectcalico/go-build/pkg  calico_node/
   cp /<source_root>/admin/runit-2.1.2/runit.tar.gz calico_node/pkg/
```
Modify `Makefile.calico-node`

```diff
@@ -123,7 +123,7 @@ $(NODE_CONTAINER_BIN_DIR)/allocate-ipip-addr: dist/allocate-ipip-addr

## Build startup.go
startup:
-       GOOS=linux GOARCH=amd64 CGO_ENABLED=0 go build -v -i -o dist/startup $(LDFLAGS) "./calico_node/startup/startup.go"
+       GOOS=linux GOARCH=s390x CGO_ENABLED=0 go build -v -i -o dist/startup $(LDFLAGS) "./calico_node/startup/startup.go"

dist/startup: $(STARTUP_FILES) vendor
        mkdir -p dist
@@ -139,7 +139,7 @@ dist/startup: $(STARTUP_FILES) vendor

## Build allocate_ipip_addr.go
allocate-ipip-addr:
-       GOOS=linux GOARCH=amd64 CGO_ENABLED=0 go build -v -i -o dist/allocate-ipip-addr $(LDFLAGS) "./calico_node/allocateipip/allocate_ipip_addr.go"
+       GOOS=linux GOARCH=s390x CGO_ENABLED=0 go build -v -i -o dist/allocate-ipip-addr $(LDFLAGS) "./calico_node/allocateipip/allocate_ipip_addr.go"

dist/allocate-ipip-addr: $(ALLOCATE_IPIP_FILES) vendor
        mkdir -p dist


```
and modify docker file `calico_node/Dockerfile`

```diff
@@ -11,25 +11,22 @@
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.
-FROM alpine:3.4
+FROM tmh1999/alpine-s390x
MAINTAINER Tom Denham <tom@projectcalico.org>

# Set the minimum Docker API version required for libnetwork.
ENV DOCKER_API_VERSION 1.21
-
+COPY pkg /pkg/
+RUN apk update
# Download and install glibc for use by non-static binaries that require it.
RUN apk --no-cache add wget ca-certificates libgcc && \
     wget -q -O /etc/apk/keys/sgerrand.rsa.pub https://raw.githubusercontent.com/sgerrand/alpine-pkg-glibc/master/sgerra
-    wget https://github.com/sgerrand/alpine-pkg-glibc/releases/download/2.23-r3/glibc-2.23-r3.apk && \
-    wget https://github.com/sgerrand/alpine-pkg-glibc/releases/download/2.23-r3/glibc-bin-2.23-r3.apk && \
-    apk add glibc-2.23-r3.apk glibc-bin-2.23-r3.apk && \
-    /usr/glibc-compat/sbin/ldconfig /lib /usr/glibc/usr/lib && \
-    apk del wget && \
-    rm -f glibc-2.23-r3.apk glibc-bin-2.23-r3.apk
-
+    tar xvf pkg/glibc-bin-2.24.tar.gz && \
+    mv pkg/ld.so.conf /usr/glibc-compat/etc/   &&  \
+    /usr/glibc-compat/sbin/ldconfig /lib /usr/glibc/usr/lib
# Install runit from the community repository, as its not yet available in global
-RUN apk add --no-cache --repository "http://alpine.gliderlabs.com/alpine/edge/community" runit
-
+RUN  tar xvf pkg/runit.tar.gz  && \
+     cp command/* /sbin/

```


Modify `calico_node/filesystem/etc/service/available/confd/run`

```diff
@@ -8,7 +8,7 @@ else
     ETCD_NODE=${ETCD_ENDPOINTS:=${ETCD_SCHEME:=http}://${ETCD_AUTHORITY}}
     ETCD_ENDPOINTS_CONFD=`echo "-node=$ETCD_NODE" | sed -e 's/,/ -node=/g'`

-    exec confd -confdir=/etc/calico/confd -interval=5 -watch -no-discover --log-level=debug \
+    exec confd -confdir=/etc/calico/confd -interval=5 -watch  --log-level=debug \
            $ETCD_ENDPOINTS_CONFD -client-key=${ETCD_KEY_FILE} \
            -client-cert=${ETCD_CERT_FILE} -client-ca-keys=${ETCD_CA_CERT_FILE}
fi

```

Build `calico/node`

```shell
   make calico/node
```

##### 3.9 Start `calico/node`

1. First start `etcd` that is required by running `calico/node`

```shell
   etcd --listen-client-urls=http://<host-ip>:2379 --advertise-client-urls=http://<host-ip>:2379
```
2. Tag image `calico/node` to `quay.io/calico/node`

```shell
   docker tag  calico/node quay.io/calico/node
```
3. Start `calico/node`

```shell
   cd  /<source_root>/calico/src/github.com/projectcalico/calicoctl
   ETCD_ENDPOINTS=http://<host_run_etcd_ip>:2379 dist/calicoctl node run
```


Check the output and confirm  that `calico/node` is  successfully started.




### 4. Calico Integration

#### 4. 1 [Calico with Docker](https://github.com/linux-on-ibm-z/docs/wiki/Building-Calico-with-Docker)
#### 4. 2 [Calico with Kubernetes](https://github.com/linux-on-ibm-z/docs/wiki/Building-Calico-with-Kubernetes)
#### 4. 3 [Calico with Host Protection](https://github.com/linux-on-ibm-z/docs/wiki/Building-Calico-with-Host-Protection)
#### 4. 4 [Calico with Mesos](https://github.com/linux-on-ibm-z/docs/wiki/Building-Calico-with-Mesos)


### References:
https://github.com/projectcalico