# Building Calico

The instructions specify the steps to build `Calico` version [v3.1.3](https://docs.projectcalico.org/v3.1/releases/) on Linux on IBM Z  for following distributions:

*    RHEL (7.3, 7.4, 7.5)
*    SLES 12 SP3
*    Ubuntu (16.04, 18.04)

_**General Notes:**_
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

* _`<host_run_etcd_ip>` and `<host-ip>` will be referred to the IP address of the host where etcd service is run._

* _Please note that in case if any calico module build gets failed, make sure to run `make clean` before rerunning the build command._

* _While running build or tests, errors like `Error: No such container: calico-etcd-ssl   Makefile:369: recipe for target 'stop-etcd' failed   make[1]: [stop-etcd] Error 1 (ignored)` might be seen and can be simply ignored. These are some extra checks for checking previously running containers and tries to stop and remove them in case they are already running._


### Building Calico
### 1. Install the system dependencies

* RHEL (7.3, 7.4, 7.5)
  ```shell
  sudo yum install curl git wget tar gcc glibc-static.s390x make which
  ```
  * Docker -- Instructions for installation of Docker for Rhel (7.3, 7.4, 7.5) can be found [here](https://docs.docker.com/install/linux/docker-ce/binaries/#install-static-binaries).
 
* SLES 12 SP3
  ```shell
  sudo zypper install curl git wget tar gcc glibc-static.s390x make which
  ```
  * Docker -- Instructions for installation of Docker for SLES 12 SP3 can be found [here](https://docs.docker.com/install/linux/docker-ce/binaries/#install-static-binaries).
 
* Ubuntu (16.04, 18.04)
  ```shell
  sudo apt-get update
  sudo apt-get install git curl tar gcc wget make
  ```
  * Docker -- Instructions for installation of Docker for Ubuntu (16.04, 18.04) can be found [here](https://docs.docker.com/install/linux/docker-ce/ubuntu/#install-using-the-repository).
  
_**Note:**_ Docker-ce versions between 17.06 and 18.02 have a known [issue](https://github.com/docker/for-linux/issues/238) on IBM Z. This has been fixed in version 18.03, refer to docker release [link](https://github.com/docker/docker-ce/releases) for most up to date information on which another version might contain this fix.

### 2. Install `Go` and  `etcd` as prerequisites
#### 2.1 Install `Go 1.10.1`
  ```shell
  cd /<source_root>/
  wget https://storage.googleapis.com/golang/go1.10.1.linux-s390x.tar.gz
  tar -xzf go1.10.1.linux-s390x.tar.gz
  ```
  Add ``/<source_root>/go/bin`` to the ``PATH`` environment variable. You can do this by adding this line to your .profile file:
  ```shell
  export PATH=$PATH:/<source_root>/go/bin
  ```
  Redirect the ``GOROOT`` environment variable to ``/<source_root>/go`` by doing this:
  ```shell
  export GOROOT=/<source_root>/go
  ```
  
#### 2.2 Install `etcd 3.3.3`
  ```shell
  cd /<source_root>/
  mkdir -p /<source_root>/src/github.com/coreos
  cd /<source_root>/src/github.com/coreos
  git clone git://github.com/coreos/etcd
  cd etcd
  git checkout v3.3.3
  ```
  Set ``GOPATH`` and ``ETCD_DATA_DIR``:
  ```shell
  cd /<source_root>/
  export GOPATH=/<source_root>/
  mkdir -p /<source_root>/etcd_temp
  export ETCD_DATA_DIR=/<source_root>/etcd_temp
  export ETCD_UNSUPPORTED_ARCH=s390x
  ```
  Build etcd using following commands:
  ```shell
  cd /<source_root>/src/github.com/coreos/etcd
  ./build
  ```

### 3. Build `calicoctl` and  `calico/node` image

#### 3.1 Build `go-build`
* This builds a docker image `calico/go-build` that is used to build other components
  ```shell
  cd /<source_root>/
  git clone https://github.com/projectcalico/go-build $GOPATH/src/github.com/projectcalico/go-build
  cd $GOPATH/src/github.com/projectcalico/go-build
  git checkout v0.16
  ```

* Then  build `calico/go-build-s390x` image
  ```shell
  ARCH=s390x make calico/go-build
  docker tag calico/go-build:latest-s390x calico/go-build-s390x:latest
  docker tag calico/go-build:latest-s390x calico/go-build:latest
  ```

#### 3.2 Build `calicoctl` binary and `calico/ctl` image
* Download the source code
  ```bash
  git clone https://github.com/projectcalico/calicoctl $GOPATH/src/github.com/projectcalico/calicoctl
  cd $GOPATH/src/github.com/projectcalico/calicoctl
  git checkout v3.1.3
  ```

* Build the `calicoctl` binary and `calico/ctl` image
  ```bash
  cd $GOPATH/src/github.com/projectcalico/calicoctl
  ARCH=s390x make calico/ctl
  docker tag calico/ctl-s390x calico/ctl-s390x:v3.1.3
  ```

#### 3.3 Build `bird`
* Download the source code
  ```shell
  git clone https://github.com/projectcalico/bird $GOPATH/src/github.com/projectcalico/bird
  cd $GOPATH/src/github.com/projectcalico/bird
  git checkout v0.3.2
  ```
  
* Create `Dockerfile-s390x` with following content
  ```bash
  FROM s390x/alpine:3.6
  MAINTAINER LoZ Open Source Ecosystem (https://www.ibm.com/developerworks/community/groups/community/lozopensource)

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

#### 3.4 Build `confd`
* Download the source code
  ```shell
  git clone https://github.com/projectcalico/confd $GOPATH/src/github.com/projectcalico/confd
  cd $GOPATH/src/github.com/projectcalico/confd
  git checkout v3.1.3
  ```
* Create `Dockerfile-s390x` with following content
  ```
  FROM s390x/alpine:3.6
  MAINTAINER LoZ Open Source Ecosystem (https://www.ibm.com/developerworks/community/groups/community/lozopensource)
  
  # Copy in the binary.
  ADD bin/confd /bin/confd
  ```
  
* Build the `confd` binaries
  ```bash
  ARCH=s390x make container
  ```

#### 3.5 Build `libnetwork-plugin`
* Download the source code
  ```shell
  git clone https://github.com/projectcalico/libnetwork-plugin $GOPATH/src/github.com/projectcalico/libnetwork-plugin
  cd $GOPATH/src/github.com/projectcalico/libnetwork-plugin
  git checkout v1.1.0
  ```

* Modify `Dockerfile` to change `FROM alpine` to `FROM s390x/alpine:3.6` and build

* Build `libnetwork-plugin`
  ```shell
  make calico/libnetwork-plugin
  ```
_**Note:**_ In case `make calico/libnetwork-plugin` step fails with error `signal SIGSEGV: segmentation violation code`, run the same command again. 

#### 3.6 Build `Typha`
* Download the source code
  ```bash
  git clone https://github.com/projectcalico/typha $GOPATH/src/github.com/projectcalico/typha
  cd $GOPATH/src/github.com/projectcalico/typha
  git checkout v0.7.4
  ```

* Build the binaries and docker image for typha
  ```bash
  cd $GOPATH/src/github.com/projectcalico/typha
  ARCH=s390x make calico/typha
  ```

#### 3.7 Build `felix`

* To build `felix` it  needs `felixbackend.pb.go` that is generated by a docker image `calico/protoc`. Let's first built this image.
  ```shell
  git clone https://github.com/tigera/docker-protobuf $GOPATH/src/github.com/projectcalico/docker-protobuf
  cd  $GOPATH/src/github.com/projectcalico/docker-protobuf
  ```

* Modify `Dockerfile-s390x` as shown below.
  ```diff
  @@ -25,6 +25,11 @@ RUN rm -rf protobuf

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


* Build docker image `calico/protoc-s390x`
  ```shell
  docker build -t calico/protoc-s390x -f Dockerfile-s390x .
  ```

* Build `felix`

  ```shell
  git clone https://github.com/projectcalico/felix $GOPATH/src/github.com/projectcalico/felix
  cd $GOPATH/src/github.com/projectcalico/felix
  git checkout 3.1.3
  ```

* Modify `Makefile` as follows

  ```diff
  @@ -63,6 +63,7 @@ endif
   ifeq ($(ARCH),s390x)
          ARCHTAG:=-s390x
          GO_BUILD_VER?=latest
  +       PROTOC_VER?=latest
          FV_TYPHAIMAGE?=calico/typha-s390x:latest
   endif
  ```    

* Build the felix binaries
  ```bash
  cd $GOPATH/src/github.com/projectcalico/felix
  ARCH=s390x make calico/felix
  ```

#### 3.8 Build `calico-bgp-daemon`
* Download the source code
  ```shell
  git clone https://github.com/projectcalico/calico-bgp-daemon $GOPATH/src/github.com/projectcalico/calico-bgp-daemon
  cd $GOPATH/src/github.com/projectcalico/calico-bgp-daemon
  git checkout v0.2.1
  ```
* Modify `Makefile` as shown below
  ```diff
  @@ -21,11 +21,15 @@ vendor: glide.yaml

   binary: dist/calico-bgp-daemon

  -dist/gobgp:
  -       mkdir -p $(@D)
  -       docker run --rm -v $(CURDIR)/dist:/go/bin \
  -       -e LOCAL_USER_ID=$(LOCAL_USER_ID) \
  -       $(CALICO_BUILD) go get -v github.com/osrg/gobgp/gobgp
  +gobgp:
  +       git clone -b v1.33 https://github.com/osrg/gobgp gobgp
  +dist/gobgp: gobgp
  +        mkdir -p $(@D)
  +        docker run --rm -v $(CURDIR)/dist:/go/bin \
  +        -v $(CURDIR)/gobgp:/go/src/github.com/osrg/gobgp \
  +        -w /go/src/github.com/osrg/gobgp \
  +        -e LOCAL_USER_ID=$(LOCAL_USER_ID) \
  +        $(CALICO_BUILD) go get -v github.com/osrg/gobgp/gobgp

   dist/calico-bgp-daemon: $(SRC_FILES) vendor
          mkdir -p $(@D)
  ```
_**Note:**_ While using above `diff` to modify `Makefile`, make sure to remove all white-spaces before the text to be added and add a single TAB instead. Otherwise, the `make` command might give error as `missing separator (did you mean TAB instead of 8 spaces?)`.
  
* Modify `Dockerfile` to change `FROM alpine:3.4` to `FROM s390x/alpine:3.6` and run  

  ```shell
  make build-containerized
  ```

#### 3.9 Build image `calico/node`
* Download the source
  ```shell
  git clone https://github.com/projectcalico/calico $GOPATH/src/github.com/projectcalico/calico
  cd $GOPATH/src/github.com/projectcalico/calico
  git checkout v3.1.3
  ```

* Modify `calico_node/Makefile` as follows
  ```diff
  @@ -155,7 +155,6 @@ dist/calicoctl-v1.0.2:
   # variables.  These are used for the STs.
   dist/calicoctl:
          -docker rm -f calicoctl
  -       docker pull $(CTL_CONTAINER_NAME)
          docker create --name calicoctl $(CTL_CONTAINER_NAME)
          docker cp calicoctl:calicoctl dist/calicoctl && \
            test -e dist/calicoctl && \
  @@ -163,7 +162,6 @@ dist/calicoctl:
          -docker rm -f calicoctl
   dist/calico-cni-plugin dist/calico-ipam-plugin:
          -docker rm -f calico-cni
  -       docker pull calico/cni:$(CNI_VER)
          docker create --name calico-cni calico/cni:$(CNI_VER)
          docker cp calico-cni:/opt/cni/bin/calico dist/calico-cni-plugin && \
            test -e dist/calico-cni-plugin && \
  @@ -222,7 +220,6 @@ $(NODE_CONTAINER_BIN_DIR)/calico-felix update-felix:
          -docker rm -f calico-felix
          # Latest felix binaries are stored in automated builds of calico/felix.
          # To get them, we create (but don't start) a container from that image.
  -       if $(PULL_FELIX); then docker pull $(FELIX_CONTAINER_NAME); fi
          docker create --name calico-felix $(FELIX_CONTAINER_NAME)
          # Then we copy the files out of the container.  Since docker preserves
          # mtimes on its copy, check the file really did appear, then touch it
  @@ -237,7 +234,6 @@ $(NODE_CONTAINER_BIN_DIR)/confd:
          -docker rm -f calico-confd
          # Latest confd binaries are stored in automated builds of calico/confd.
          # To get them, we create (but don't start) a container from that image.
  -       docker pull $(CONFD_CONTAINER_NAME)
          docker create --name calico-confd $(CONFD_CONTAINER_NAME)
          # Then we copy the files out of the container.  Since docker preserves
          # mtimes on its copy, check the file really did appear, then touch it
  @@ -363,7 +359,6 @@ busybox.tar:
          docker save --output busybox.tar $(ARCH)/busybox:latest
  
   routereflector.tar:
  -       -docker pull calico/routereflector$(ARCHTAG):$(RR_VER)
          docker save --output routereflector.tar calico/routereflector$(ARCHTAG):$(RR_VER)
  
   workload.tar:
  ```

* Get the yaml binary if not installed, needed for building `calico/node`
  ```shell
  go get gopkg.in/mikefarah/yq.v1
  cd $GOPATH/bin
  ln -s yq.v1 yaml
  export PATH=$PATH:$GOPATH/bin
  ```

* Build `calico/node`
  ```shell
  docker tag calico/libnetwork-plugin calico/libnetwork-plugin-s390x:v1.1.0
  docker tag calico/felix-s390x calico/felix-s390x:3.1.3
  docker tag calico/confd-s390x calico/confd-s390x:v3.1.3
  cd $GOPATH/src/github.com/projectcalico/calico/calico_node
  RELEASE_STREAM=v3.1 ARCH=s390x make dist/calicoctl
  mkdir filesystem/bin
  cp $GOPATH/src/github.com/projectcalico/bird/dist/s390x/* filesystem/bin
  cp $GOPATH/src/github.com/projectcalico/calico-bgp-daemon/dist/* filesystem/bin
  RELEASE_STREAM=v3.1 ARCH=s390x make calico/node
  ```

#### 3.10 Start `calico/node`

* First start `etcd` in background that is required by running `calico/node`
  ```shell
  cd $GOPATH/src/github.com/coreos/etcd
  ./bin/etcd --listen-client-urls=http://<host-ip>:2379 --advertise-client-urls=http://<host-ip>:2379 &
  ```

* Tag image `calico/node` to `quay.io/calico/node`
  ```shell
  docker tag calico/node-s390x quay.io/calico/node-s390x:v3.1.3
  docker tag calico/node-s390x calico/node
  ```

* Start `calico/node`
  ```shell
  cd  $GOPATH/src/github.com/projectcalico/calico/calico_node
  sudo ETCD_ENDPOINTS=http://<host_run_etcd_ip>:2379 dist/calicoctl node run --node-image=quay.io/calico/node-s390x:v3.1.3
  ```

Check the output and confirm  that `calico/node` is  successfully started.

### 4. Calico testcases (Optional)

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
    git checkout v3.1.3
    mkdir dist
    ARCH=s390x make image
    sudo cp dist/s390x/* /opt/cni/bin
    docker tag calico/cni-s390x:latest quay.io/calico/cni-s390x:v3.1.3
    ```

* Build `calico/routereflector`

  ```shell
  git clone https://github.com/projectcalico/routereflector.git $GOPATH/src/github.com/projectcalico/routereflector
  cd $GOPATH/src/github.com/projectcalico/routereflector
  git checkout v0.6.1
  cp $GOPATH/src/github.com/projectcalico/bird/dist/s390x/* image/
  docker tag calico/confd-s390x:v3.1.3 calico/confd:v3.1.0
  ```
  
  Copy `Dockerfile` to `Dockerfile-s390x` and modify as shown below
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
  @@ -11,6 +11,10 @@ ifeq ($(ARCH),ppc64le)
          ARCHTAG:=-ppc64le
   endif
  
  +ifeq ($(ARCH),s390x)
  +        ARCHTAG:=-s390x
  +endif
  +
   .PHONEY: clean
  
   # These variables can be overridden by setting an environment variable.
  @@ -36,7 +40,6 @@ dist/confd: dist
          -docker rm -f calico-confd
          # Latest confd binaries are stored in automated builds of calico/confd.
          # To get them, we create (but don't start) a container from that image.
  -       docker pull $(CONFD_CONTAINER_NAME)
          docker create --name calico-confd $(CONFD_CONTAINER_NAME)
          # Then we copy the files out of the container.  Since docker preserves
          # mtimes on its copy, check the file really did appear, then touch it
  ```
  
  Build the routereflector 
  
  ```
  cd $GOPATH/src/github.com/projectcalico/routereflector
  ARCH=s390x make
  docker tag calico/routereflector-s390x:latest calico/routereflector:v0.6.1
  ```
  
* Build `calico/dind`

  ```
  git clone https://github.com/projectcalico/dind $GOPATH/src/github.com/projectcalico/dind
  cd $GOPATH/src/github.com/projectcalico/dind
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
  cp dist/calicoctl dist/calicoctl-v3.1.3
  docker pull s390x/busybox
  docker tag s390x/busybox busybox
  docker pull s390x/nginx
  docker tag s390x/nginx nginx
  docker tag calico/routereflector-s390x calico/routereflector-s390x:v0.6.1
  docker tag calico/cni-s390x calico/cni:v3.1.3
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
  
  _**Note:**_ While running below command for running tests, make sure `etcd` and `calico-node` are not running already. Kill `etcd` process and Stop `calico-node` container using following commands:
  ```
  sudo pkill etcd
  docker rm -f calico-node
  ```
  Execute test cases
  ```
  RELEASE_STREAM=v3.1 ARCH=s390x make st
  ```
  Expected output for successful test case results:
  ```
  XML: /code/nosetests.xml
  [success] 6.51% tests.st.ipam.test_ipam.MultiHostIpam.test_pool_wrap_1: 159.6887s
  [success] 6.42% tests.st.ipam.test_ipam.MultiHostIpam.test_pool_wrap_0: 157.5574s
  [success] 4.09% tests.st.bgp.test_ipip.TestIPIP.test_gce_rr_0: 100.2997s
  .
  .
  .
  [success] 0.01% tests.st.calicoctl.test_node_status.TestNodeStatus.test_node_status_fails: 0.3290s
  [success] 0.01% tests.st.calicoctl.test_node_checksystem.TestNodeCheckSystem.test_node_checksystem: 0.3167s
  [success] 0.01% tests.st.calicoctl.test_node_run.TestNodeRun.test_node_run_dryrun: 0.3161s
  ----------------------------------------------------------------------
  Ran 88 tests in 2596.586s
  
  OK (SKIP=9)
  make stop-etcd
  make[1]: Entering directory '/src/github.com/projectcalico/calico/calico_node'
  CALICO_VER            = v3.1.3
  CALICO_GIT_VER        = v3.1.3-dirty
  BIRD_VER              = v0.3.2
  CONFD_VER             = v3.1.3
  CALICOCTL_VER         = v3.1.3
  CNI_VER               = v3.1.3
  FELIX_VER             = 3.1.3
  GOBGPD_VER            = v0.2.1
  KUBE_CONTROLLERS_VER  = v3.1.3
  TYPHA_VER             = v0.7.4
  RR_VER                = v0.6.1
  calico-etcd
  Error: No such container: calico-etcd-ssl
  Makefile:369: recipe for target 'stop-etcd' failed
  make[1]: [stop-etcd] Error 1 (ignored)
  make[1]: Leaving directory '/src/github.com/projectcalico/calico/calico_node'
  ```
  _**Note:**_ If `test_felix_gateway` tests fail for Rhel(7.3, 7.4, 7.5), this might be due to `firewalld` service being active. Stop the same, restart docker and then rerun the tests.

### 5. Calico Integration

#### 5.1 [Calico with Kubernetes](https://github.com/linux-on-ibm-z/docs/wiki/Building-Calico-with-Kubernetes)
#### 5.2 [Calico with Host Protection](https://github.com/linux-on-ibm-z/docs/wiki/Building-Calico-with-Host-Protection)


### References:
https://github.com/projectcalico