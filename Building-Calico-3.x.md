# Building Calico 3.x

The instructions specify the steps to build `Calico` version [v3.0.5](https://docs.projectcalico.org/v3.0/releases/) on Linux on IBM Z  for following distributions:

*    RHEL (7.3, 7.4)
*    SLES (12 SP2, 12 SP3)
*    Ubuntu (16.04, 18.04)

_**General Notes:**_
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

### Prerequisites
  * Go
  -- Instructions for building Go can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go).
  * Docker -- Instructions for install Docker can be found [here](https://www.ibm.com/developerworks/linux/linux390/docker.html) (Docker-ce versions between 17.06 and 18.02 have a known [issue](https://github.com/docker/for-linux/issues/238) on IBM Z. This has been fixed in version 18.03, refer to docker release [link](https://github.com/docker/docker-ce/releases) for most up to date information on which another version might contain this fix.)
  * etcd  -- Instructions for building etcd can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-etcd)
### Building Calico
### 1. Install the system dependencies

* RHEL (7.3, 7.4)
  ```shell
  sudo yum install curl git wget tar gcc glibc-static.s390x make
  ```
 
* SLES (12 SP2, 12 SP3)
  ```shell
  sudo zypper install curl git wget tar gcc glibc-static.s390x make
  ```
 
* Ubuntu (16.04, 18.04)
  ```shell
  sudo apt-get update
  sudo apt-get install git curl tar gcc wget make
  ```

### 2. Build `calicoctl` and  `calico/node` image

#### 2.1 Build `go-build`
* This builds a docker image `calico/go-build` that is used to build other components
  ```shell
  cd /<source_root>/
  export GOPATH=`pwd`
  git clone https://github.com/projectcalico/go-build $GOPATH/src/github.com/projectcalico/go-build
  cd $GOPATH/src/github.com/projectcalico/go-build
  git checkout v0.13
  ```

* Then  build `calico/go-build-s390x` image
  ```shell
  ARCH=s390x make calico/go-build
  docker tag calico/go-build:latest-s390x calico/go-build-s390x:latest
  docker tag calico/go-build:latest-s390x calico/go-build:latest
  ```

#### 2.2 Build `calicoctl` binary and `calico/ctl` image
* Download the source code
  ```bash
  git clone https://github.com/projectcalico/calicoctl $GOPATH/src/github.com/projectcalico/calicoctl
  cd $GOPATH/src/github.com/projectcalico/calicoctl
  git checkout v2.0.3
  ```
* Modify `calicoctl/Dockerfile.calicoctl-s390x` to change `FROM s390x/alpine:3.4` to `FROM s390x/alpine:3.6` 

* Build the `calicoctl` binary and `calico/ctl` image
  ```bash
  cd $GOPATH/src/github.com/projectcalico/calicoctl
  ARCH=s390x make calico/ctl
  docker tag calico/ctl-s390x calico/ctl-s390x:v2.0.3 
  ```

#### 2.3 Build `bird`
* Download the source code
  ```shell
  git clone https://github.com/projectcalico/bird $GOPATH/src/github.com/projectcalico/bird
  cd $GOPATH/src/github.com/projectcalico/bird
  git checkout v0.3.2
  ```
  
* Create `Dockerfile-s390x` with following content
  ```bash
  FROM s390x/alpine:3.6
  MAINTAINER Tom Denham <tom@projectcalico.org>

  RUN apk update
  RUN apk add alpine-sdk linux-headers autoconf flex bison ncurses-dev readline-dev

  WORKDIR /code
  ```
  
* Modify `build.sh` as follows
   ```diff
   @@ -14,6 +14,10 @@ if [ $ARCH = ppc64le ]; then
        ARCHTAG=-ppc64le
   fi

   +if [ $ARCH = s390x ]; then
   +        ARCHTAG=-s390x
   +fi
   +
   DIST=dist/$ARCH

   docker build -t birdbuild$ARCHTAG -f Dockerfile$ARCHTAG .
   ```

* Run `build.sh` to build 3 executable files (in `dist/s390x/`)
  ```shell
  ARCH=s390x ./build.sh
  ```

#### 2.4 Build `confd`
* Download the source code
  ```shell
  git clone https://github.com/projectcalico/confd $GOPATH/src/github.com/projectcalico/confd
  cd $GOPATH/src/github.com/projectcalico/confd
  git checkout v1.0.4
  ```
* Modify `Dockerfile` to change `FROM alpine` to `FROM s390x/alpine:3.6`
  
* Build the `confd` binaries
  ```bash
  ARCH=s390x make container
  ```

#### 2.5 Build `libnetwork-plugin`
* Download the source code
  ```shell
  git clone https://github.com/projectcalico/libnetwork-plugin $GOPATH/src/github.com/projectcalico/libnetwork-plugin
  cd $GOPATH/src/github.com/projectcalico/libnetwork-plugin
  git checkout v1.1.0
  ```

* Modify `Dockerfile` to change `FROM alpine:latest` to `FROM s390x/alpine:3.6` and build

* Build `libnetwork-plugin`
  ```shell
  make calico/libnetwork-plugin
  ```

#### 2.6 Build `Typha`
* Download the source code
  ```bash
  git clone https://github.com/projectcalico/typha $GOPATH/src/github.com/projectcalico/typha
  cd $GOPATH/src/github.com/projectcalico/typha
  git checkout v0.6.3
  ```

* Build the binaries and docker image for typha
  ```bash
  cd $GOPATH/src/github.com/projectcalico/typha
  ARCH=s390x make calico/typha
  ```

#### 2.7 Build `felix`

* To build `felix` it  needs `felixbackend.pb.go` that is generated by a docker image `calico/protoc`. Let's first built this image.
  ```shell
  git clone https://github.com/tigera/docker-protobuf $GOPATH/src/github.com/projectcalico/docker-protobuf
  cd  $GOPATH/src/github.com/projectcalico/docker-protobuf
  ```

* Copy `Dockerfile` to `Dockerfile-s390x` and modify as shown below
  ```diff
  @@ -1,13 +1,13 @@
  -FROM golang:1.9.2
  +FROM s390x/golang:1.9.2

  -MAINTAINER Shaun Crampton <shaun@tigera.io>
  +MAINTAINER LoZ Open Source Ecosystem (https://www.ibm.com/developerworks/community/groups/community/lozopensource)

   RUN apt-get update && apt-get install -y git make autoconf automake libtool unzip

   # Clone the initial protobuf library down
   RUN mkdir -p /src
   WORKDIR /src
  -ENV PROTOBUF_TAG v3.5.1
  +ENV PROTOBUF_TAG v3.4.1
   RUN git clone https://github.com/google/protobuf

   # Switch to protobuf folder and carry out build

  ```

* Build docker image `calico/protoc-s390x`
  ```shell
  docker build -t calico/protoc-s390x -f Dockerfile-s390x .
  ```

* Build `felix`

  * RHEL and Ubuntu

     ```shell
      git clone https://github.com/projectcalico/felix $GOPATH/src/github.com/projectcalico/felix
      cd $GOPATH/src/github.com/projectcalico/felix
      git checkout 3.0.4
     ```

    * Modify `Makefile` as follows

      ```diff
      @@ -61,6 +61,7 @@ endif
       ifeq ($(ARCH),s390x)
              ARCHTAG:=-s390x
              GO_BUILD_VER?=latest
      +       PROTOC_VER?=latest
              FV_TYPHAIMAGE?=calico/typha-s390x:latest
       endiff
      ```
  * SLES

     _**Note:**_ _Few TC failures are observed when we use Felix version 3.0.4 with SLES due to `iptables` issue, TC failures are resolved by using Felix v3.1.2._

     ```shell
      git clone https://github.com/projectcalico/felix $GOPATH/src/github.com/projectcalico/felix
      cd $GOPATH/src/github.com/projectcalico/felix
      git checkout 3.1.2
     ```

    * Modify `Makefile` as follows

      ```diff
      @@ -63,6 +63,7 @@ endif
       ifeq ($(ARCH),s390x)
              ARCHTAG:=-s390x
              GO_BUILD_VER?=latest
      +        PROTOC_VER?=latest
              FV_TYPHAIMAGE?=calico/typha-s390x:latest
       endif
      ```    

* Build the felix binaries
  ```bash
  cd $GOPATH/src/github.com/projectcalico/felix
  ARCH=s390x make calico/felix
  ```

#### 2.8 Build `calico-bgp-daemon`
* Download the source code
  ```shell
  git clone https://github.com/projectcalico/calico-bgp-daemon $GOPATH/src/github.com/projectcalico/calico-bgp-daemon
  cd $GOPATH/src/github.com/projectcalico/calico-bgp-daemon
  git checkout v0.2.1
  ```

* Modify `Dockerfile` to change `FROM alpine:3.4` to `FROM s390x/alpine:3.6` and run  

  ```shell
  make build-containerized
  ```

#### 2.9 Build image `calico/node`
* Download the source
  ```shell
  git clone https://github.com/projectcalico/calico $GOPATH/src/github.com/projectcalico/calico
  cd $GOPATH/src/github.com/projectcalico/calico
  git checkout v3.0.5
  ```

* Modify `calico_node/Makefile` as follows
  ```diff
  @@ -154,7 +154,7 @@ dist/calicoctl-v1.0.2:
   # variables.  These are used for the STs.
   dist/calicoctl:
          -docker rm -f calicoctl
  -       docker pull $(CTL_CONTAINER_NAME)
  +       #docker pull $(CTL_CONTAINER_NAME)
          docker create --name calicoctl $(CTL_CONTAINER_NAME)
          docker cp calicoctl:calicoctl dist/calicoctl && \
            test -e dist/calicoctl && \
  @@ -162,7 +162,7 @@ dist/calicoctl:
          -docker rm -f calicoctl
   dist/calico-cni-plugin dist/calico-ipam-plugin:
          -docker rm -f calico-cni
  -       docker pull calico/cni:$(CNI_VER)
  +       #docker pull calico/cni:$(CNI_VER)
          docker create --name calico-cni calico/cni:$(CNI_VER)
          docker cp calico-cni:/opt/cni/bin/calico dist/calico-cni-plugin && \
            test -e dist/calico-cni-plugin && \
  @@ -221,7 +221,7 @@ $(NODE_CONTAINER_BIN_DIR)/calico-felix update-felix:
          -docker rm -f calico-felix
          # Latest felix binaries are stored in automated builds of calico/felix.
          # To get them, we create (but don't start) a container from that image.
  -       if $(PULL_FELIX); then docker pull $(FELIX_CONTAINER_NAME); fi
  +       #if $(PULL_FELIX); then docker pull $(FELIX_CONTAINER_NAME); fi
          docker create --name calico-felix $(FELIX_CONTAINER_NAME)
          # Then we copy the files out of the container.  Since docker preserves
          # mtimes on its copy, check the file really did appear, then touch it
  @@ -236,7 +236,7 @@ $(NODE_CONTAINER_BIN_DIR)/confd:
          -docker rm -f calico-confd
          # Latest confd binaries are stored in automated builds of calico/confd.
          # To get them, we create (but don't start) a container from that image.
  -       docker pull $(CONFD_CONTAINER_NAME)
  +       #docker pull $(CONFD_CONTAINER_NAME)
          docker create --name calico-confd $(CONFD_CONTAINER_NAME)
          # Then we copy the files out of the container.  Since docker preserves
          # mtimes on its copy, check the file really did appear, then touch it
  @@ -360,7 +360,7 @@ busybox.tar:
          docker save --output busybox.tar $(ARCH)/busybox:latest

   routereflector.tar:
  -       -docker pull calico/routereflector$(ARCHTAG):$(RR_VER)
  +       #-docker pull calico/routereflector$(ARCHTAG):$(RR_VER)
          docker save --output routereflector.tar calico/routereflector$(ARCHTAG):$(RR_VER)

   workload.tar:

  ```

* Create `calico_node/Dockerfile-s390x` with following content

  ```diff
  FROM s390x/alpine:3.6

  # Set the minimum Docker API version required for libnetwork.
  ENV DOCKER_API_VERSION 1.21

  # Install remaining runtime deps required for felix from the global repository
  RUN apk add --no-cache ip6tables ipset iputils iproute2 conntrack-tools runit file

  # Copy in the filesystem - this contains felix, bird, gobgp etc...
  COPY filesystem /

  CMD ["start_runit"]

  ```


* Get the yaml processor if not installed, needed for building `calico/node`
  ```shell
  go get gopkg.in/mikefarah/yq.v1
  cd $GOPATH/bin
  ln -s yq.v1 yaml
  export PATH=$PATH:$GOPATH/bin 
  ```

* Build `calico/node`
  ```shell
  docker tag calico/libnetwork-plugin calico/libnetwork-plugin-s390x:v1.1.0
  docker tag calico/felix-s390x calico/felix-s390x:3.0.4
  docker tag calico/confd calico/confd-s390x:v1.0.4
  cd $GOPATH/src/github.com/projectcalico/calico/calico_node
  ARCH=s390x make dist/calicoctl
  mkdir filesystem/bin
  cp $GOPATH/src/github.com/projectcalico/bird/dist/s390x/* filesystem/bin
  cp $GOPATH/src/github.com/projectcalico/calico-bgp-daemon/dist/* filesystem/bin
  ARCH=s390x make calico/node
  ```

#### 2.10 Start `calico/node`

* First start `etcd` that is required by running `calico/node`
  ```shell
  cd $GOPATH/src/github.com/coreos/etcd
  ./bin/etcd --listen-client-urls=http://<host-ip>:2379 --advertise-client-urls=http://<host-ip>:2379
  ```

* Tag image `calico/node` to `quay.io/calico/node`
  ```shell
  docker tag calico/node-s390x quay.io/calico/node-s390x:v3.0.5
  docker tag calico/node-s390x calico/node
  ```

* Start `calico/node`
  ```shell
  cd  $GOPATH/src/github.com/projectcalico/calico/calico_node
  sudo ETCD_ENDPOINTS=http://<host_run_etcd_ip>:2379 dist/calicoctl node run --node-image=quay.io/calico/node-s390x:v3.0.5
  ```

Check the output and confirm  that `calico/node` is  successfully started.

### 2.11 Calico testcases (Optional)

* Build `etcd`

  ```
  cd $GOPATH/src/github.com/projectcalico/
  git clone https://github.com/coreos/etcd
  cd etcd
  git checkout v3.3.1
  ```
  
  Modify `Dockerfile-release` for s390x
  
  ```diff
  @@ -1,7 +1,9 @@
  -FROM alpine:latest
  +FROM s390x/alpine:3.6
  +
  +ADD bin/etcd /usr/local/bin/
  +ADD bin/etcdctl /usr/local/bin/
  +ENV ETCD_UNSUPPORTED_ARCH=s390x

  -ADD etcd /usr/local/bin/
  -ADD etcdctl /usr/local/bin/
  RUN mkdir -p /var/etcd/
  RUN mkdir -p /var/lib/etcd/
 
  ```
  
  Then build etcd and image
  
  ```
  ./build
  docker build -f Dockerfile-release  -t quay.io/coreos/etcd .
  cd bin
  tar cvf etcd-v3.3.1-linux-s390x.tar etcd etcdctl
  gzip etcd-v3.3.1-linux-s390x.tar
  ```

* Build CNI plugins binaries and CNI image

    ```
    sudo mkdir -p /opt/cni/bin
    git clone https://github.com/projectcalico/cni-plugin.git $GOPATH/src/github.com/projectcalico/cni-plugin
    cd $GOPATH/src/github.com/projectcalico/cni-plugin
    git checkout v2.0.4
    mkdir dist
    ARCH=s390x make docker-image
    sudo cp dist/s390x/* /opt/cni/bin
    docker tag calico/cni-s390x:latest quay.io/calico/cni-s390x:v2.0.4
    ```

* Build `calico/routereflector`

  ```shell
  git clone https://github.com/projectcalico/routereflector.git $GOPATH/src/github.com/projectcalico/routereflector
  cd $GOPATH/src/github.com/projectcalico/routereflector
  git checkout v0.5.0
  cp $GOPATH/src/github.com/projectcalico/bird/dist/s390x/* image/
  docker tag calico/confd-s390x:v1.0.4 calico/confd:v1.0.0-beta1-4-g4619952
  ```
  
  Modify `Dockerfile` as follows
  
  ```diff
  @@ -14,7 +14,10 @@

  # For details and docs - see https://github.com/phusion/baseimage-docker#getting_started

  -FROM ubuntu:14.04
  +FROM s390x/ubuntu:16.04
  +
  +RUN apt-get update && \
  +       apt-get install -y python3-minimal

  CMD ["/sbin/my_init"]

  ```
  
  Modify `Makefile` as follows
  
  ```diff
  @@ -23,7 +23,7 @@ dist/confd: dist
        -docker rm -f calico-confd
        # Latest confd binaries are stored in automated builds of calico/confd.
        # To get them, we create (but don't start) a container from that image.
  -     docker pull $(CONFD_CONTAINER_NAME)
  +     # docker pull $(CONFD_CONTAINER_NAME)
        docker create --name calico-confd $(CONFD_CONTAINER_NAME)
        # Then we copy the files out of the container.  Since docker preserves
        # mtimes on its copy, check the file really did appear, then touch it
  ```
  
  Modify `image/install.sh` as follows
  
  ```diff
  @@ -16,10 +16,6 @@ $minimal_apt_get_install apt-transport-https ca-certificates
   # Install add-apt-repository
   $minimal_apt_get_install software-properties-common

  -# Find the list of packages just installed - these can be deleted later.
  -grep -Fxvf  /tmp/base.txt <(dpkg -l | grep ^ii | sed 's_  _\t_g' | cut \
  --f 2) >/tmp/add-apt.txt
  -
   # Add new repos and update again
   LC_ALL=C.UTF-8 LANG=C.UTF-8 add-apt-repository -y ppa:cz.nic-labs/bird
   apt-get update
  @@ -29,8 +25,7 @@ apt-get update
   # - packages required by felix
   # - pip (which includes various setuptools package discovery).
   $minimal_apt_get_install \
  -        bird \
  -        bird6
  +        bird

   # Create the config directory for confd
   mkdir config
  ```
  
  Modify `image/cleanup.sh` as follows
  
  ```diff
  @@ -5,8 +5,6 @@ set -x
   # Remove extra packages using dpkg rather than apt-get - this prevents us from
   # deleting dependent packages that we still require.
   # - Remove any temporary packages installed in the install.sh script.
  -echo "Removing extra packages"
  -cat /tmp/add-apt.txt | xargs xargs dpkg -r --force-depends

   # Remove any other junk created during installation that is not required.
   apt-get clean
  
  ```
  
  Build the routereflector 
  
  ```
  cd $GOPATH/src/github.com/projectcalico/routereflector
  make
  docker tag calico/routereflector:latest calico/routereflector:v0.5.0
  ```
  
* Build `calico/dind`

  ```
  git clone https://github.com/projectcalico/dind $GOPATH/src/github.com/projectcalico/dind
  cd $GOPATH/src/github.com/projectcalico/dind
  ```
  
  Create `Dockerfile-s390x` with following content 
  
  ```
  FROM s390x/docker:18.03.0-dind
  MAINTAINER LoZ Open Source Ecosystem (https://www.ibm.com/developerworks/community/groups/community/lozopensource)

  RUN apk add --update iptables ip6tables ipset iproute2 curl busybox-extras && \
  echo 'hosts: files mdns4_minimal [NOTFOUND=return] dns mdns4' >> /etc/nsswitch.conf && \
  rm -rf /var/cache/apk/*
  ```
  
  Build the dind
  
  ```
  docker build -t calico/dind -f Dockerfile-s390x .
  ```
  
* Build `calico/test`

  ```
  cd $GOPATH/src/github.com/projectcalico/calico/calico_node/calico_test/
  mkdir pkg
  cp $GOPATH/src/github.com/projectcalico/etcd/bin/etcd-v3.3.1-linux-s390x.tar.gz pkg
  ```
  
  Copy `Dockerfile.calico_test` to `Dockerfile-s390x.calico_test` and modify as shown below
  
  ```diff
  @@ -32,7 +32,7 @@
  # - eliminate most isolation, (--uts=host --pid=host --net=host --privileged)
  # - volume mount your ST source code
  # - run 'nosetests'
  -FROM docker:1.13.0
  +FROM s390x/docker:18.03.0
  MAINTAINER Tom Denham <tom@projectcalico.org>

  # Running STs in this container requires that it has all dependencies installed
  @@ -45,11 +45,13 @@ RUN apk add --update python python-dev py2-pip py-setuptools openssl-dev libffi-
  COPY requirements.txt /requirements.txt
  RUN pip install -r /requirements.txt

  +RUN apk update \
  +&&   apk add ca-certificates wget \
  +&&   update-ca-certificates
  +
  # Install etcdctl
  -RUN wget https://github.com/coreos/etcd/releases/download/v2.3.3/etcd-v2.3.3-linux-amd64.tar.gz && \
  -    tar -xzf etcd-v2.3.3-linux-amd64.tar.gz && \
  -    cd etcd-v2.3.3-linux-amd64 && \
  -    ln -s etcdctl /usr/local/bin/
  +COPY pkg /pkg/
  +RUN tar -xzf pkg/etcd-v3.3.1-linux-s390x.tar.gz -C /usr/local/bin/

  # The container is used by mounting the code-under-test to /code
  WORKDIR /code/

  ```

* Run the test cases

  ```shell
  cd $GOPATH/src/github.com/projectcalico/calico/calico_node
  cp dist/calicoctl dist/calicoctl-v1.0.2
  docker pull s390x/busybox
  docker tag s390x/busybox busybox
  docker pull s390x/nginx
  docker tag s390x/nginx nginx
  docker tag calico/routereflector calico/routereflector-s390x:v0.5.0
  docker tag calico/cni-s390x calico/cni:v2.0.4
  docker tag quay.io/coreos/etcd quay.io/coreos/etcd:v3.2.5-s390x
  ```
  
  Copy `workload/Dockerfile` to `workload/Dockerfile-s390x` and modify as shown below
  
  ```diff
  @@ -1,4 +1,4 @@
  -FROM alpine:3.4
  +FROM s390x/alpine:3.6
  RUN apk add --no-cache \
     python \
     netcat-openbsd
  ```
  
  Run test cases
  
  ```
  ARCH=s390x make st
  ```

### 3. Calico Integration

#### 3. 1 [Calico with Kubernetes](https://github.com/linux-on-ibm-z/docs/wiki/Building-Calico-with-Kubernetes)
#### 3. 2 [Calico with Host Protection](https://github.com/linux-on-ibm-z/docs/wiki/Building-Calico-with-Host-Protection)


### References:
https://github.com/projectcalico