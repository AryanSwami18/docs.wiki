# Building flannel

The instructions provided below specify the steps to build flannel version 0.7.1 on IBM z Systems for following distributions:
* RHEL (7.1, 7.2, 7.3)
* SLES (12, 12 SP1, 12 SP2)
* Ubuntu (16.04, 16.10)

### Prerequisites
  * Go 1.8.1
  -- Instructions for building Go can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go)
  * Docker -- Instructions for install Docker can be found [here](https://www.ibm.com/developerworks/linux/linux390/docker.html)

_**General Notes:**_  
_When following the steps below please use a standard permission user unless otherwise specified._

## Step 1: Building and Installing flannel
#### 1.1) Install dependencies     
*	RHEL (7.1, 7.2, 7.3)
        
       ```bash
            sudo yum install -y git make
       ```
       
*	SLES (12, 12 SP1, 12 SP2)
     
       ```bash
            sudo zypper install -y git-core make
       ```
       
*	Ubuntu (16.04, 16.10)

       ```bash
            sudo apt-get update
            sudo apt-get install git make
       ``` 
            

#### 1.2) Get the source

        export GOPATH=$HOME/gopath
        git clone https://github.com/linux-on-ibm-z/flannel $GOPATH/src/github.com/coreos/flannel
        cd $GOPATH/src/github.com/coreos/flannel
        git checkout v0.7.1-s390x


#### 1.3) Create kube-cross:v1.7.5-3 image
        
Create file `Dockerfile.kube-cross` with below content:

        FROM s390x/ubuntu:16.04

        # Install go 1.7.1
        RUN apt-get update && apt-get install -y gcc wget && \
            wget https://storage.googleapis.com/golang/go1.7.1.linux-s390x.tar.gz && \
            chmod ugo+r go1.7.1.linux-s390x.tar.gz && \
            tar -C /usr/local -xzf go1.7.1.linux-s390x.tar.gz
        ENV PATH /usr/local/go/bin:$PATH
        RUN mkdir /go
        ENV GOPATH /go
        ENV GOARM 7
        ENV KUBE_DYNAMIC_CROSSPLATFORMS \
        s390x

        ENV KUBE_CROSSPLATFORMS \
        linux/386 \
        linux/arm linux/arm64 \
        linux/ppc64le \
        linux/s390x \
        darwin/amd64 darwin/386 \
        windows/amd64 windows/386

        # Pre-compile the standard go library when cross-compiling. This is much easier now when we have go1.5+
        RUN for platform in ${KUBE_CROSSPLATFORMS}; do GOOS=${platform%/*} GOARCH=${platform##*/} go install std; done

        # Install g++, then download and install protoc for generating protobuf output
        RUN apt-get update \
        && apt-get install -y g++ rsync apt-utils curl  file git unzip autoconf libtool automake g++ make git bzip2 curl unzip zlib1g-dev etcd \
        && apt-get clean && rm -rf /var/lib/apt/lists/*
        RUN mkdir -p /usr/local/src/protobuf \
        && cd /usr/local/src/protobuf \
        && git clone https://github.com/google/protobuf.git \
        && cd protobuf && git checkout -b v3.0.0 \
        && ./autogen.sh && ./configure \
        && make install \
        && ldconfig \
        && cd .. \
        && rm -rf protobuf \
        && protoc --version

        # Use dynamic cgo linking for architectures other than amd64 for the server platforms
        # More info here: https://wiki.debian.org/CrossToolchains
        RUN echo "deb http://emdebian.org/tools/debian/ jessie main" > /etc/apt/sources.list.d/cgocrosscompiling.list \
        && curl -s http://emdebian.org/tools/debian/emdebian-toolchain-archive.key | apt-key add - \
        && for platform in ${KUBE_DYNAMIC_CROSSPLATFORMS}; do dpkg --add-architecture ${platform}; done \
        && apt-get update \
        && apt-get install -y build-essential \
        #  && for platform in ${KUBE_DYNAMIC_CROSSPLATFORMS}; do apt-get install -y crossbuild-essential-${platform}; done \
        && apt-get clean && rm -rf /var/lib/apt/lists/*

        # work around 64MB tmpfs size in Docker 1.6
        ENV TMPDIR /tmp.k8s

        # Get the code coverage tool, godep, and go-bindata
        RUN  mkdir $TMPDIR \
        && export GOPATH=$TMPDIR \
        && chmod a+rwx $TMPDIR \
        && chmod o+t $TMPDIR \
        && chmod o+t $TMPDIR \
        && go get golang.org/x/tools/cmd/cover \
        golang.org/x/tools/cmd/goimports \
        github.com/tools/godep \
        github.com/jteeuwen/go-bindata/go-bindata
            
Create kube-cross image using the below command

        docker build -f Dockerfile.kube-cross -t gcr.io/google_containers/kube-cross:v1.7.5-3 .
            
#### 1.4) flannel Busybox image need updated libs. Pull them out of the kube-cross image
    
        cd $GOPATH/src/github.com/coreos/flannel
        id=$(docker create gcr.io/google_containers/kube-cross:v1.7.5-3)
        docker cp $id:/lib/s390x-linux-gnu/ld-2.23.so dist/ld64.so.1-s390x
        docker cp $id:/lib/s390x-linux-gnu/libc-2.23.so dist/libc.so.6-s390x
        docker cp $id:/lib/s390x-linux-gnu/libpthread-2.23.so dist/libpthread.so.0-s390x
        docker rm -vf $id
            
#### 1.5) Build flannel-s390x
        
        cd $GOPATH/src/github.com/coreos/flannel
        make dist/flanneld-s390x ARCH=s390x

## Step 2: Functional Test cases 
        cd $GOPATH/src/github.com/coreos/flannel
        make test ARCH=s390x

## Step 3: e2e test cases
#### 3.1) Create etcd:v3.0.3 image 
 Create file `Dockerfile.etcd` with below content:
      
        FROM s390x/ubuntu:16.04

        # The author
        MAINTAINER LoZ Open Source Ecosystem (https://www.ibm.com/developerworks/community/groups/community/lozopensource)

        # Install go 1.7
        RUN apt-get update && apt-get install -y wget tar \
        && wget https://storage.googleapis.com/golang/go1.7.1.linux-s390x.tar.gz \
        && chmod ugo+r go1.7.1.linux-s390x.tar.gz \
        && tar -C /usr/local -xzf go1.7.1.linux-s390x.tar.gz
        ENV PATH /usr/local/go/bin:$PATH
        
        # Build etcd
        RUN apt-get install -y git curl
        ENV GOPATH $HOME
        RUN echo $GOPATH
        RUN mkdir -p $HOME/src/github.com/coreos \
        && cd $HOME/src/github.com/coreos \
        && git clone https://github.com/coreos/etcd \
        && cd etcd \
        && git checkout v3.0.3
        RUN export GOPATH=$HOME && cd $HOME/src/github.com/coreos/etcd \
        && ./build \
        && cp ./bin/etcd /usr/local/bin/etcd \
        && cp ./bin/etcdctl /usr/local/bin/etcdctl
        #RUN cp /usr/bin/etcd /usr/local/bin/etcd
        #RUN cp /usr/bin/etcdctl /usr/local/bin/etcdctl
        ENV ETCD_UNSUPPORTED_ARCH s390x
        RUN apt-get install -y libglib3.0-cil libglib3.0-cil-dev
        EXPOSE 2379 2380
        ENTRYPOINT ["etcd"]
            
Create etcd image using the below command
        
        docker build -f Dockerfile.etcd -t quay.io/coreos/etcd:v3.0.3 .
#### 3.2) generate iptables

        make dist/iptables-s390x ARCH=s390x
_**Note**_: _Use root user to run this command. The standard user does not have privilages to build iptables._

#### 3.3) run test case
    
        make e2e-test ARCH=s390x



##### References:
https://github.com/coreos/flannel.git
