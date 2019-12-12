# Building Calico

The instructions specify the steps to build `Calico` version [v3.8.1](https://docs.projectcalico.org/v3.8/release-notes/) on Linux on IBM Z  for following distributions:

*    RHEL (7.5, 7.6)
*    SLES (12 SP4, 15, 15 SP1)
*    Ubuntu (16.04, 18.04)

_**General Notes:**_
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

* _`<host_run_etcd_ip>` and `<host-ip>` will be referred to the IP address of the host where etcd service is run._

* _Please note that in case if any calico module build gets failed, make sure to run `make clean` before rerunning the build command._

* _While running build or tests, errors like `Error: No such container: calico-etcd-ssl   Makefile:369: recipe for target 'stop-etcd' failed   make[1]: [stop-etcd] Error 1 (ignored)` might be seen and can be simply ignored. These are some extra checks for checking previously running containers and tries to stop and remove them in case they are already running._

* _Docker-ce versions between 17.06 and 18.02 have a known [issue](https://github.com/docker/for-linux/issues/238) on IBM Z. This has been fixed in version 18.03, refer to docker release [link](https://github.com/docker/docker-ce/releases) for most up to date information on which another version might contain this fix._

* You may need to manage docker as a non-root user in order to build Calico. See [here](https://docs.docker.com/install/linux/linux-postinstall/) for instructions if needed.

### Building Calico
### 1. Build using script

If you want to build Calico using manual steps, go to STEP 2.

Use the following commands to build Calico using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Calico). Please make sure you have wget and Docker installed.
    
```
wget https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Calico/3.8.1/build_Calico.sh

# Build Calico
bash build_Calico.sh   [Provide -t option for executing build with tests]

```	
	
If the build and tests complete successfully, go to STEP 6. In case of error, check logs in path `$HOME/Calico_v3.8.1/logs/` for more details or go to STEP 2 to follow manual build steps.

If the build is successful, however the tests fail, run the following command to set Calico environment and go to STEP 4.8
```
#Source environment file
source $HOME/setenv.sh
```

### 2. Install the system dependencies

* RHEL (7.5, 7.6)
  ```shell
  sudo yum install -y curl git wget tar gcc glibc-static.s390x make which
  ```

* SLES (12 SP4, 15, 15 SP1)
  ```shell
  sudo zypper install -y curl git wget tar gcc glibc-devel-static make which gzip
  ```
 
* Ubuntu (16.04, 18.04)
  ```shell
  sudo apt-get update
  sudo apt-get install -y git curl tar gcc wget make
  ```

* Docker packages are provided for SLES, Ubuntu and RHEL (7.5 or higher) in their respective repositories. Instructions for installing Docker on RHEL(7.3) can be found [here](http://www.ibm.com/developerworks/linux/linux390/docker.html). You may use the same instructions for RHEL (7.5, 7.6) as the binaries are expected to be compatible. More information about Docker CE can be found [here](https://docs.docker.com/install/).

### 3. Install `Go` and  `etcd` as prerequisites
#### 3.1 Install `Go 1.11.4`
  ```shell
  export SOURCE_ROOT=/<source_root>/
  cd $SOURCE_ROOT
  wget https://storage.googleapis.com/golang/go1.11.4.linux-s390x.tar.gz
  tar -xzf go1.11.4.linux-s390x.tar.gz
  ```
  Add ``$SOURCE_ROOT/go/bin`` to the ``PATH`` environment variable. You can do this by adding this line to your .profile file:
  ```shell
  export PATH=$PATH:$SOURCE_ROOT/go/bin
  ```
  For RHEL and SLES, export CC as
  ```shell
  export CC=gcc
  ```
  
#### 3.2 Install `etcd v3.3.7`
  ```shell
  cd $SOURCE_ROOT
  mkdir -p $SOURCE_ROOT/src/github.com/coreos
  cd $SOURCE_ROOT/src/github.com/coreos
  git clone git://github.com/coreos/etcd
  cd etcd
  git checkout v3.3.7
  ```
  Set ``GOPATH`` and ``ETCD_DATA_DIR``
  ```shell
  cd $SOURCE_ROOT
  export GOPATH=$SOURCE_ROOT
  mkdir -p $SOURCE_ROOT/etcd_temp
  export ETCD_DATA_DIR=$SOURCE_ROOT/etcd_temp
  export ETCD_UNSUPPORTED_ARCH=s390x
  ```
  Build etcd using following commands:
  ```shell
  cd $SOURCE_ROOT/src/github.com/coreos/etcd
  ./build
  ```

### 4. Build `calicoctl` and  `calico/node` image

#### 4.1 Build `go-build`
* This builds a docker image `calico/go-build` that is used to build other components
  ```shell
  git clone https://github.com/projectcalico/go-build $GOPATH/src/github.com/projectcalico/go-build
  cd $GOPATH/src/github.com/projectcalico/go-build
  git checkout v0.20
  ```

* Then  build `calico/go-build-s390x` image
  ```shell
  ARCH=s390x make image
  docker tag calico/go-build:latest-s390x calico/go-build:latest
  docker tag calico/go-build:latest-s390x calico/go-build:v0.20
  ```

#### 4.2 Build `calicoctl` binary and `calico/ctl` image
* Download the source code
  ```bash
  git clone https://github.com/projectcalico/calicoctl $GOPATH/src/github.com/projectcalico/calicoctl
  cd $GOPATH/src/github.com/projectcalico/calicoctl
  git checkout v3.8.1
  ```

* Build the `calicoctl` binary and `calico/ctl` image
  ```bash
  cd $GOPATH/src/github.com/projectcalico/calicoctl
  ARCH=s390x make calico/ctl
  ```

#### 4.3 Build `bird`
* Download the source code
  ```shell
  git clone https://github.com/projectcalico/bird $GOPATH/src/github.com/projectcalico/bird
  cd $GOPATH/src/github.com/projectcalico/bird
  git checkout v0.3.3
  ```

* Run `build.sh` to build 3 executable files (in `dist/s390x/`)
  ```shell
  ARCH=s390x ./build.sh
  ```
  
* Tag calico/bird image
  ```shell
  docker tag birdbuild-s390x:latest calico/bird:v0.3.3-s390x
  docker tag birdbuild-s390x:latest calico/bird:latest
  ```

#### 4.4 Build `Typha`
* Download the source code
  ```bash
  git clone https://github.com/projectcalico/typha $GOPATH/src/github.com/projectcalico/typha
  cd $GOPATH/src/github.com/projectcalico/typha
  git checkout v3.8.1
  ```

* Modify Makefile as follows.:
  ```diff
  diff --git a/Makefile b/Makefile
  index 5386577..54d2d5c 100644
  --- a/Makefile
  +++ b/Makefile
  @@ -263,7 +263,7 @@ $(BUILD_IMAGE): bin/calico-typha-$(ARCH) register
   	rm -rf docker-image/bin
   	mkdir -p docker-image/bin
   	cp bin/calico-typha-$(ARCH) docker-image/bin/
  -	docker build --pull -t $(BUILD_IMAGE):latest-$(ARCH) --build-arg QEMU_IMAGE=$(CALICO_BUILD) --file ./docker-image/Dockerfile.$(ARCH) docker-image
  +	docker build -t $(BUILD_IMAGE):latest-$(ARCH) --build-arg QEMU_IMAGE=$(CALICO_BUILD) --file ./docker-image/Dockerfile.$(ARCH) docker-image
   ifeq ($(ARCH),amd64)
   	docker tag $(BUILD_IMAGE):latest-$(ARCH) $(BUILD_IMAGE):latest
   endif
  ```

* Build the binaries and docker image for typha
  ```bash
  cd $GOPATH/src/github.com/projectcalico/typha
  ARCH=s390x make calico/typha
  ```

#### 4.5 Build `felix`

* To build `felix` it  needs `felixbackend.pb.go` that is generated by a docker image `calico/protoc`. Let's first built this image.
  ```shell
  git clone https://github.com/tigera/docker-protobuf $GOPATH/src/github.com/projectcalico/docker-protobuf
  cd  $GOPATH/src/github.com/projectcalico/docker-protobuf
  ```

* Create a patch file `protobuf_dockerfile.diff` with the following contents:
  ```diff
  --- originalfile	2018-12-26 00:30:21.127698510 -0500
  +++ updatedfile	2018-12-26 00:33:24.167698510 -0500
  @@ -25,6 +25,11 @@
   
   # TODO: Lock this down to specific versions
   # Install gogo, an optimised fork of the Golang generators
  +RUN rm -vrf /go/src/github.com/gogo/protobuf/*
  +RUN go get -d github.com/gogo/protobuf/proto
  +WORKDIR /go/src/github.com/gogo/protobuf
  +RUN git checkout v1.0.0
  +WORKDIR /src
   RUN go get github.com/gogo/protobuf/proto \
          github.com/gogo/protobuf/protoc-gen-gogo \
          github.com/gogo/protobuf/gogoproto \
  ```
Apply patch using command mentioned below:
  ```
  patch Dockerfile-s390x < protobuf_dockerfile.diff
  ```

* Build and tag docker image `calico/protoc-s390x`
  ```shell
  docker build -t calico/protoc-s390x -f Dockerfile-s390x .
  docker tag calico/protoc-s390x:latest calico/protoc:latest-s390x
  docker tag calico/protoc-s390x:latest calico/protoc:v0.1-s390x
  ```

* Build `felix`

  ```shell
  git clone https://github.com/projectcalico/felix.git $GOPATH/src/github.com/projectcalico/felix
  cd $GOPATH/src/github.com/projectcalico/felix
  git checkout v3.8.1
  ```

* Modify Makefile as follows.:
  ```diff
  diff --git a/Makefile b/Makefile
  index 709e44af..cbc57450 100644
  --- a/Makefile
  +++ b/Makefile
  @@ -454,7 +454,7 @@ $(BUILD_IMAGE)-$(ARCH): bin/calico-felix-$(ARCH) register
   	rm -rf docker-image/bin
   	mkdir -p docker-image/bin
   	cp bin/calico-felix-$(ARCH) docker-image/bin/
  -	docker build --pull -t $(BUILD_IMAGE):latest-$(ARCH) --build-arg QEMU_IMAGE=$(CALICO_BUILD) --file ./docker-image/Dockerfile.$(ARCH) docker-image
  +	docker build -t $(BUILD_IMAGE):latest-$(ARCH) --build-arg QEMU_IMAGE=$(CALICO_BUILD) --file ./docker-image/Dockerfile.$(ARCH) docker-image
   ifeq ($(ARCH),amd64)
   	docker tag $(BUILD_IMAGE):latest-$(ARCH) $(BUILD_IMAGE):latest
   endif
  
  ```  

* Create a file `bpf-clang-builder.Dockerfile.s390x` with the following contents:
  ```
  FROM s390x/debian:buster-slim
  ENV GOPATH /go
  RUN apt-get update && \
  apt-get upgrade -y && \
  apt-get install -y --no-install-recommends \
      llvm clang linux-headers-s390x make binutils git file iproute2 golang-go ca-certificates && \
  apt-get purge --auto-remove && \
  apt-get clean && \
  mkdir -p /src /go && \
  go get -u github.com/gobuffalo/packr/v2/packr2 && \
  rm -rf /go/src
  
  ```  

* Modify `docker-image/Dockerfile.s390x` as follows:
  ```diff
  diff --git a/docker-image/Dockerfile.s390x b/docker-image/Dockerfile.s390x
  index f3b5373..6ed11ef 100644
  --- a/docker-image/Dockerfile.s390x
  +++ b/docker-image/Dockerfile.s390x
  @@ -8,7 +8,7 @@ COPY --from=qemu /usr/bin/qemu-s390x-static /usr/bin/
  RUN apt-get update && \
  apt-get upgrade -y && \
  apt-get install -y --no-install-recommends \
  -    gpg gpg-agent libelf-dev libmnl-dev libc-dev iptables libgcc-8-dev \
  +    gpg gpg-agent libelf-dev libmnl-dev libc-dev iptables libgcc-8-dev zlib1g zlib1g-dev zlibc \
      bash-completion binutils binutils-dev ca-certificates make git curl \
      xz-utils gcc pkg-config bison flex build-essential && \
  apt-get purge --auto-remove && \
  @@ -17,11 +17,14 @@ apt-get clean
  WORKDIR /tmp
  
  RUN \
  -git clone --depth 1 -b master git://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git && \
  -cd linux/tools/bpf/bpftool/ && \
  +git clone -b master git://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git && \
  +cd linux && \
  +git checkout 222ee9087a730b1df08d09baed0d03626e67600f && \
  +cd tools/bpf/bpftool/ && \
  sed -i '/CFLAGS += -O2/a CFLAGS += -static' Makefile && \
  sed -i 's/LIBS = -lelf $(LIBBPF)/LIBS = -lelf -lz $(LIBBPF)/g' Makefile && \
  printf 'feature-libbfd=0\nfeature-libelf=1\nfeature-bpf=1\nfeature-libelf-mmap=1' >> FEATURES_DUMP.bpftool && \
  +printf '\nfeature-zlib=1' >> FEATURES_DUMP.bpftool && \
  FEATURES_DUMP=`pwd`/FEATURES_DUMP.bpftool make -j `getconf _NPROCESSORS_ONLN` && \
  strip bpftool && \
  ldd bpftool 2>&1 | grep -q -e "Not a valid dynamic program" \
  ```

* Build the felix binaries
  ```bash
  cd $GOPATH/src/github.com/projectcalico/felix
  cp bpf-clang-builder.Dockerfile.s390x docker-build-images/
  ARCH=s390x make image
  ```

#### 4.6 Build `cni-plugin` binaries and image
* Download the source code
  ```shell
  sudo mkdir -p /opt/cni/bin
  git clone https://github.com/projectcalico/cni-plugin.git $GOPATH/src/github.com/projectcalico/cni-plugin
  cd $GOPATH/src/github.com/projectcalico/cni-plugin
  git checkout v3.8.1
  ```

* Build binaries and image
  ```shell
  ARCH=s390x make image
  sudo cp bin/s390x/* /opt/cni/bin
  docker tag calico/cni:latest-s390x calico/cni:latest
  docker tag calico/cni:latest quay.io/calico/cni-s390x:v3.8.1
  docker tag calico/cni:latest-s390x calico/cni:v3.8.1
  ```

#### 4.7 Build image `calico/node`
* Download the source
  ```shell
  git clone https://github.com/projectcalico/node.git $GOPATH/src/github.com/projectcalico/node
  cd $GOPATH/src/github.com/projectcalico/node
  git checkout v3.8.1
  ```

* Modify `Makefile` as follows.:
  ```diff
  diff --git a/Makefile b/Makefile
  index ac9ca1b..733cdcf 100644
  --- a/Makefile
  +++ b/Makefile
  @@ -109,12 +109,12 @@ ifeq ($(LOCAL_BUILD),true)
   endif
   
   # Versions and location of dependencies used in the build.
  -BIRD_VER?=v0.3.3-0-g1e8dd375
  +BIRD_VER?=v0.3.3
   BIRD_IMAGE ?= calico/bird:$(BIRD_VER)-$(ARCH)
   
   # Versions and locations of dependencies used in tests.
  -CALICOCTL_VER?=master
  -CNI_VER?=master
  +CALICOCTL_VER?=latest
  +CNI_VER?=latest
   TEST_CONTAINER_NAME_VER?=latest
   CTL_CONTAINER_NAME?=calico/ctl:$(CALICOCTL_VER)-$(ARCH)
   TEST_CONTAINER_NAME?=calico/test:$(TEST_CONTAINER_NAME_VER)-$(ARCH)
  @@ -122,7 +122,7 @@ ETCD_VERSION?=v3.3.7
   # If building on amd64 omit the arch in the container name.  Fixme!
   ETCD_IMAGE?=quay.io/coreos/etcd:$(ETCD_VERSION)
   ifneq ($(BUILDARCH),amd64)
  -        ETCD_IMAGE=$(ETCD_IMAGE)-$(ARCH)
  +        ETCD_IMAGE:=$(ETCD_IMAGE)-$(ARCH)
   endif
   
   K8S_VERSION?=v1.14.1
  @@ -264,7 +264,7 @@ endif
   	docker run --rm -v $(CURDIR)/dist/bin:/go/bin:rw $(CALICO_BUILD) /bin/sh -c "\
   	  echo; echo calico-node-$(ARCH) -v;         /go/bin/calico-node-$(ARCH) -v; \
   	"
  -	docker build --pull -t $(BUILD_IMAGE):latest-$(ARCH) . --build-arg BIRD_IMAGE=$(BIRD_IMAGE) --build-arg QEMU_IMAGE=$(CALICO_BUILD) --build-arg ver=$(CALICO_GIT_VER) -f ./Dockerfile.$(ARCH)
  +	docker build -t $(BUILD_IMAGE):latest-$(ARCH) . --build-arg BIRD_IMAGE=$(BIRD_IMAGE) --build-arg QEMU_IMAGE=$(CALICO_BUILD) --build-arg ver=$(CALICO_GIT_VER) -f ./Dockerfile.$(ARCH)
   	touch $@
   
   # ensure we have a real imagetag
  @@ -417,7 +417,6 @@ stop-k8s-apiserver:
   # variables.  These are used for the STs.
   dist/calicoctl:
   	-docker rm -f calicoctl
  -	docker pull $(CTL_CONTAINER_NAME)
   	docker create --name calicoctl $(CTL_CONTAINER_NAME)
   	docker cp calicoctl:calicoctl dist/calicoctl && \
   	  test -e dist/calicoctl && \
  @@ -426,7 +425,6 @@ dist/calicoctl:
   
   dist/calico-cni-plugin dist/calico-ipam-plugin:
   	-docker rm -f calico-cni
  -	docker pull calico/cni:$(CNI_VER)
   	docker create --name calico-cni calico/cni:$(CNI_VER)
   	docker cp calico-cni:/opt/cni/bin/calico dist/calico-cni-plugin && \
   	  test -e dist/calico-cni-plugin && \
  ```

* Modify `Dockerfile.s390x` as follows.:
  ```diff
  diff --git a/Dockerfile.s390x b/Dockerfile.s390x
  index 6adfed2..3c9de96 100644
  --- a/Dockerfile.s390x
  +++ b/Dockerfile.s390x
  @@ -25,7 +25,7 @@ COPY --from=qemu /usr/bin/qemu-s390x-static /usr/bin/
  RUN apt-get update && \
  apt-get upgrade -y && \
  apt-get install -y --no-install-recommends \
  -    gpg gpg-agent libelf-dev libmnl-dev libc-dev iptables libgcc-8-dev \
  +    gpg gpg-agent libelf-dev libmnl-dev libc-dev iptables libgcc-8-dev zlib1g zlib1g-dev zlibc \
      bash-completion binutils binutils-dev make git curl \
      ca-certificates xz-utils gcc pkg-config bison flex build-essential && \
  apt-get purge --auto-remove && \
  @@ -34,11 +34,14 @@ apt-get clean
  WORKDIR /tmp
  
  RUN \
  -git clone --depth 1 -b master git://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git && \
  -cd linux/tools/bpf/bpftool/ && \
  +git clone -b master git://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git && \
  +cd linux && \
  +git checkout 222ee9087a730b1df08d09baed0d03626e67600f && \
  +cd tools/bpf/bpftool/ && \
  sed -i '/CFLAGS += -O2/a CFLAGS += -static' Makefile && \
  sed -i 's/LIBS = -lelf $(LIBBPF)/LIBS = -lelf -lz $(LIBBPF)/g' Makefile && \
  printf 'feature-libbfd=0\nfeature-libelf=1\nfeature-bpf=1\nfeature-libelf-mmap=1' >> FEATURES_DUMP.bpftool && \
  +printf '\nfeature-zlib=1' >> FEATURES_DUMP.bpftool && \
  FEATURES_DUMP=`pwd`/FEATURES_DUMP.bpftool make -j `getconf _NPROCESSORS_ONLN` && \
  strip bpftool && \
  ldd bpftool 2>&1 | grep -q -e "Not a valid dynamic program" \
  @@ -63,7 +66,6 @@ COPY --from=qemu /usr/bin/qemu-${ARCH}-static /usr/bin/
  RUN apk add --no-cache ip6tables ipset iputils iproute2 conntrack-tools runit file ca-certificates
  
  # Copy our bird binaries in
  -COPY --from=bird /bird* /bin/
  
  # Copy in the filesystem - this contains felix, calico-bgp-daemon etc...
  COPY filesystem/ /

  ```

  
* Creating filesystem/bin and dist directories for keeping binaries
  ```shell
  cd $GOPATH/src/github.com/projectcalico/node
  mkdir -p filesystem/bin
  mkdir -p dist
  cp $GOPATH/src/github.com/projectcalico/bird/dist/s390x/* $GOPATH/src/github.com/projectcalico/node/filesystem/bin
  cp $GOPATH/src/github.com/projectcalico/felix/bin/calico-felix-s390x $GOPATH/src/github.com/projectcalico/node/filesystem/bin/calico-felix
  cp $GOPATH/src/github.com/projectcalico/calicoctl/bin/calicoctl-linux-s390x $GOPATH/src/github.com/projectcalico/node/dist/calicoctl
  ```
  
* Build `calico/node`
  ```shell
  cd $GOPATH/src/github.com/projectcalico/node
  ARCH=s390x make calico/node
  ```
  
* Tag image `calico/node` to `quay.io/calico/node`
  ```shell
  docker tag calico/node:latest-s390x quay.io/calico/node-s390x:v3.8.1
  docker tag calico/node:latest-s390x calico/node
  docker tag calico/node:latest-s390x calico/node:v3.8.1
  ```

#### 4.8 Verify Calico Images
Verify that following docker images with respective tags are created:
  ```
  REPOSITORY                  TAG
  calico/node                 latest
  calico/node                 latest-s390x
  calico/node                 v3.8.1
  quay.io/calico/node-s390x   v3.8.1
  calico/cni                  latest
  calico/cni                  latest-s390x
  calico/cni                  v3.8.1
  quay.io/calico/cni-s390x    v3.8.1
  calico/felix                latest-s390x
  calico/protoc-s390x         latest
  calico/protoc               latest-s390x
  calico/protoc               v0.1-s390x
  calico/typha                latest-s390x
  birdbuild-s390x             latest
  calico/bird                 latest
  calico/bird                 v0.3.3-s390x
  calico/ctl                  latest-s390x
  calico/go-build             latest
  calico/go-build             latest-s390x
  calico/go-build             v0.20
  ```

#### 4.9 Start `calico/node`

* First start `etcd` in background that is required for running `calico/node`
  ```shell
  cd $GOPATH/src/github.com/coreos/etcd
  ./bin/etcd --listen-client-urls=http://<host-ip>:2379 --advertise-client-urls=http://<host-ip>:2379 &
  ```

* Start `calico/node`
  ```shell
  cd  $GOPATH/src/github.com/projectcalico/node
  sudo ETCD_ENDPOINTS=http://<host_run_etcd_ip>:2379 dist/calicoctl node run --node-image=quay.io/calico/node-s390x:v3.8.1
  ```

Check the output and confirm  that `calico/node` is  successfully started.

### 5. Calico testcases (Optional)

#### 5.1 Build `etcd` docker image

  ```
  cd $GOPATH/src/github.com/coreos/etcd
  ```
  
* Modify `Dockerfile-release` for s390x as follows:
  ```diff
  diff --git a/Dockerfile-release b/Dockerfile-release
  index 736445fcc..ab0df2aac 100644
  --- a/Dockerfile-release
  +++ b/Dockerfile-release
  @@ -1,7 +1,8 @@
  -FROM alpine:latest
  +FROM s390x/alpine:3.8
   
  -ADD etcd /usr/local/bin/
  -ADD etcdctl /usr/local/bin/
  +ADD bin/etcd /usr/local/bin/
  +ADD bin/etcdctl /usr/local/bin/
  +ENV ETCD_UNSUPPORTED_ARCH=s390x
   RUN mkdir -p /var/etcd/
   RUN mkdir -p /var/lib/etcd/
  ```

* Build etcd and image
  
  ```
  docker build -f Dockerfile-release  -t quay.io/coreos/etcd .
  cd bin
  tar cvf etcd-v3.3.7-linux-s390x.tar etcd etcdctl
  gzip etcd-v3.3.7-linux-s390x.tar
  docker tag quay.io/coreos/etcd:latest quay.io/coreos/etcd:v3.3.7-s390x
  docker tag quay.io/coreos/etcd quay.io/coreos/etcd:v3.3.7
  ```

#### 5.2 Build `calico/dind`

  ```
  git clone https://github.com/projectcalico/dind $GOPATH/src/github.com/projectcalico/dind
  cd $GOPATH/src/github.com/projectcalico/dind
  ```
* Build the dind
  
  ```
  docker build -t calico/dind -f Dockerfile-s390x .
  ```
  
#### 5.3 Modify Dockerfile for `calico/test`

  ```
  cd $GOPATH/src/github.com/projectcalico/node/calico_test/
  mkdir pkg
  cp $GOPATH/src/github.com/coreos/etcd/bin/etcd-v3.3.7-linux-s390x.tar.gz pkg
  ```
  
* Modify `Dockerfile.s390x.calico_test` as follows:

  ```
  --- original/Dockerfile.s390x.calico_test	2019-02-11 06:32:00.224757910 -0500
  +++ updated/Dockerfile.s390x.calico_test	2019-02-04 05:25:48.324813968 -0500
  @@ -46,7 +46,7 @@
   # Running STs in this container requires that it has all dependencies installed
   # for executing the tests. Install these dependencies:
   RUN apk add --update python python-dev py2-pip py-setuptools openssl-dev libffi-dev tshark \
  -        netcat-openbsd iptables ip6tables iproute2 iputils ipset curl && \
  +        netcat-openbsd iptables ip6tables iproute2 iputils ipset curl build-base && \
           echo 'hosts: files mdns4_minimal [NOTFOUND=return] dns mdns4' >> /etc/nsswitch.conf && \
           rm -rf /var/cache/apk/*
   
  @@ -59,7 +59,7 @@
   
   # Install etcdctl
   COPY pkg /pkg/
  -RUN tar -xzf pkg/etcd-v3.3.1-linux-s390x.tar.gz -C /usr/local/bin/
  +RUN tar -xzf pkg/etcd-v3.3.7-linux-s390x.tar.gz -C /usr/local/bin/
   
   # The container is used by mounting the code-under-test to /code
   WORKDIR /code/
  ``` 

  
* Modify Dockerfile for `workload`
  ```
  cd $GOPATH/src/github.com/projectcalico/node/workload
  ```


* Modify `Dockerfile.s390x` as follows:
  ```
  --- originalfile	2018-12-25 09:45:27.977698510 -0500
  +++ updatedfile	2018-12-26 00:19:48.197698510 -0500
  @@ -3,7 +3,7 @@
   # 1) Base image has been changed FROM alpine:3.8 to FROM s390x/alpine:3.6
   # 2) Maintainer is changed
   
  -FROM s390x/alpine:3.6
  +FROM s390x/alpine:3.8
   MAINTAINER LoZ Open Source Ecosystem (https://www.ibm.com/developerworks/community/groups/community/lozopensource)
   
   RUN apk add --no-cache \
  ```


#### 5.4 Execute Calico Tests

  _**Note:**_ While running below command for running tests, make sure `etcd` and `calico-node` are not running already. Kill `etcd` process and Stop `calico-node` container using following commands:
  ```
  sudo pkill etcd
  docker rm -f calico-node
  ```
  Execute test cases
  ```
  cd $GOPATH/src/github.com/projectcalico/node
  ARCH=s390x make st
  ```
  
#### 5.5 Verify test results
Expected output for successful test case results:
  ```
  XML: /code/report/nosetests.xml
  [success] 4.90% tests.st.ipam.test_ipam.MultiHostIpam.test_pool_wrap_1: 156.5664s
  [success] 4.79% tests.st.ipam.test_ipam.MultiHostIpam.test_pool_wrap_0: 153.1488s
  [success] 4.24% tests.st.policy.test_profile.MultiHostMainline.test_rules_source_ip_sets: 135.6369s
  .
  .
  .
  [success] 0.01% tests.st.calicoctl.test_node_run.TestNodeRun.test_node_run_dryrun: 0.2944s
  [success] 0.01% tests.st.calicoctl.test_node_checksystem.TestNodeCheckSystem.test_node_checksystem: 0.2866s
  [success] 0.01% tests.st.calicoctl.test_node_status.TestNodeStatus.test_node_status_fails: 0.2819s
  ----------------------------------------------------------------------
  Ran 97 tests in 3343.595s
  
  OK (SKIP=9)
  make stop-etcd
  make[1]: Entering directory '/home/test/go/src/github.com/projectcalico/node'
  "Build dependency versions"
  BIRD_VER              = v0.3.3    
  "Test dependency versions"
  CNI_VER               = latest    
  "Calico git version"
  CALICO_GIT_VER        = v3.8.1-dirty
  calico-etcd
  make[1]: Leaving directory '/home/test/go/src/github.com/projectcalico/node'
  ```
  _**Note:**_ If `test_felix_gateway` tests fail for Rhel(7.5, 7.6), this might be due to `firewalld` service being active. Stop the same, restart docker and then rerun the tests.
  
  Also, to run a subset of failed tests, you can refer to [here](https://github.com/projectcalico/node#how-can-i-run-a-subset-of-the-tests) for more information

### 6. Calico Integration

#### 6.1 [Calico with Kubernetes](https://github.com/linux-on-ibm-z/docs/wiki/Building-Calico-with-Kubernetes)
#### 6.2 [Calico with Host Protection](https://github.com/linux-on-ibm-z/docs/wiki/Building-Calico-with-Host-Protection)


### References:
https://github.com/projectcalico
