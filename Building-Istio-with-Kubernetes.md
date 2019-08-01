# Integrating Istio with Kubernetes

Istio is used as an open platform to connect, manage, and secure microservices in kubernetes cluster across the cloud. The instructions provided below specify the steps to integrate Istio(v1.2.2) with Kubernetes on Linux on IBM Z for following distributions:

*    RHEL (7.4, 7.5, 7.6, 8.0)
*    SLES (12 SP4, 15)
*    Ubuntu (16.04, 18.04, 19.04)

_**General Notes:**_

* _Below steps should be performed as `root` user._

### Prerequisites:
* Istioctl and its associated binaries -- Instructions for building can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Istio)
* Docker packages are provided for SLES, Ubuntu and RHEL (7.5 or higher) in their respective repositories. You may use the same instructions for RHEL (7.4, 7.5, 7.6) as the binaries are expected to be compatible. More information about Docker CE can be found [here](https://docs.docker.com/install/).

_**Note:**_ Docker-ce versions between 17.06 and 18.02 have a known [issue](https://github.com/docker/for-linux/issues/238) on IBM Z. This has been fixed in version 18.03, refer to docker release [link](https://github.com/docker/docker-ce/releases) for most up to date information on which another version might contain this fix.

### 1. Build Istio component Images
#### 1.1) Set below env variables:

```
export GOPATH=/<Directory mapped as per $GOPATH from Istio build steps>/
export PATH=$PATH:$GOPATH/bin
```
#### 1.2) Build Grafana image

  ```bash
  cd $GOPATH
  ```
  * Create `Dockerfile.grafana` with below contents:

	```shell		
	# Base Image
	FROM s390x/ubuntu:18.04
	ARG GRAFANA_VER=6.1.6
	# The author
	LABEL maintainer="LoZ Open Source Ecosystem (https://www.ibm.com/developerworks/community/groups/community/lozopensource)"
	ENV QT_QPA_PLATFORM=offscreen GOPATH=/opt
	ENV PATH=$PATH:/usr/local/node-v10.15.3-linux-s390x/bin:/usr/local/go/bin:/usr/share/grafana/bin/linux-s390x
	# Install dependencies
	RUN apt-get update -y && apt-get install -y \
	    build-essential \
	    gcc \
	    git \
	    make \
	    phantomjs \
	    python \
	    wget \
	    unzip \
	# Install go
	 && cd $GOPATH \
	 && wget https://storage.googleapis.com/golang/go1.11.5.linux-s390x.tar.gz \
	 && chmod ugo+r go1.11.5.linux-s390x.tar.gz \
	 && tar -C /usr/local -xzf go1.11.5.linux-s390x.tar.gz \
	# Install Nodejs
	 && cd $GOPATH \
	 && wget https://nodejs.org/dist/v10.15.3/node-v10.15.3-linux-s390x.tar.xz \
	 && chmod ugo+r node-v10.15.3-linux-s390x.tar.xz \
	 && tar -C /usr/local -xf node-v10.15.3-linux-s390x.tar.xz \
	# Get the Grafana Soure code and build Grafana backend
	 && git clone https://github.com/grafana/grafana.git $GOPATH/src/github.com/grafana/grafana \
	 && cd $GOPATH/src/github.com/grafana/grafana && git checkout v${GRAFANA_VER} \
	 && make deps-go \
	 && make build-go \
	# Install yarn
	 && npm install -g yarn \
	# Build frontend
	 && cd $GOPATH/src/github.com/grafana/grafana \
	 && make deps-js \
	 && make build-js \
	# Copy it to /usr/share
	 && cp -Rf $GOPATH/src/github.com/grafana/grafana /usr/share/ \
	# Clean up cache data and remove dependencies that are not required
	 && apt-get remove -y \
	    build-essential \
	    gcc \
	    git \
	    make \
	    phantomjs \
	    python \
	    wget \
	    unzip \
	 && apt autoremove -y \
	 && apt-get clean && rm -rf /var/lib/apt/lists/* $GOPATH/src/github.com $GOPATH/node-v10.15.3-linux-s390x.tar.xz $GOPATH/go1.11.5.linux-s390x.tar.gz
	VOLUME ["/usr/share/grafana/conf","/usr/share/grafana/data"]
	EXPOSE 3000
	WORKDIR "/usr/share/grafana/"
	ENTRYPOINT grafana-server start
	# End of Dockerfile
	```
	Build docker image:
	```
	docker build -t grafana/grafana:6.1.6 -f Dockerfile.grafana .
	```
   
#### 1.3) Build jaegertracing/all-in-one image 

  ```bash
  cd $GOPATH
  ```
  * Create `Dockerfile.jaeger` with below contents:

	```shell
	# Base Image
	FROM s390x/ubuntu:18.04
	# The author
	MAINTAINER LoZ Open Source Ecosystem (https://www.ibm.com/developerworks/community/groups/community/lozopensource)
	# Set environment variable
	ENV GOPATH=/tmp/source
	ENV QT_QPA_PLATFORM=offscreen
	ENV PATH=$GOPATH/bin:/usr/local/go/bin:$GOPATH/node-v8.16.0-linux-s390x/bin:$PATH
	WORKDIR $GOPATH
	###Install build dependencies
	RUN apt-get update && apt-get install -y \
	    git \
	    make \
	    wget \
	    tar  \
	    gcc  \
	    python \
	    phantomjs \
	## Install go
	 && cd $GOPATH && wget https://storage.googleapis.com/golang/go1.11.5.linux-s390x.tar.gz \
	 && chmod ugo+r go1.11.5.linux-s390x.tar.gz \
	 && tar -C /usr/local -xzf go1.11.5.linux-s390x.tar.gz \
	##Install nodejs
	 && cd $GOPATH && wget https://nodejs.org/dist/v8.16.0/node-v8.16.0-linux-s390x.tar.gz \
	 && tar -xvf node-v8.16.0-linux-s390x.tar.gz \
	## Install yarn
	 && npm install -g yarn \
	##Clone the latest stable Jaeger 1.12.0 source
	 && cd $GOPATH && mkdir -p $GOPATH/src/github.com/jaegertracing \
	 && cd $GOPATH/src/github.com/jaegertracing && git clone https://github.com/jaegertracing/jaeger.git \
	 && cd jaeger/ \
	 && git checkout v1.12.0 \
	 && git submodule update --init --recursive \
	##Build, install
	 && go get -d -u github.com/golang/dep \
 	&& cd $GOPATH/src/github.com/golang/dep \
	 && DEP_LATEST=$(git describe --abbrev=0 --tags) \
	 && git checkout $DEP_LATEST \
	 && go install -ldflags="-X main.version=$DEP_LATEST" ./cmd/dep \
	 && cd $GOPATH/src/github.com/jaegertracing/jaeger/ \
	 && make install-ci \
	 && sed -i 's/valDirStatfs.Bsize/int64(valDirStatfs.Bsize)/' plugin/storage/badger/stats_linux.go \
	 && sed -i 's/keyDirStatfs.Bsize/int64(keyDirStatfs.Bsize)/' plugin/storage/badger/stats_linux.go \
	 && make build-all-in-one-linux \
	 && mkdir -p /go/bin/ \
	 && mkdir -p /etc/jaeger \
	 && cp $GOPATH/src/github.com/jaegertracing/jaeger/cmd/all-in-one/all-in-one-linux /go/bin/  \
	 && cp $GOPATH/src/github.com/jaegertracing/jaeger/cmd/all-in-one/sampling_strategies.json /etc/jaeger/
	# Agent zipkin.thrift compact
	EXPOSE 5775/udp
	# Agent jaeger.thrift compact
	EXPOSE 6831/udp
	# Agent jaeger.thrift binary
	EXPOSE 6832/udp
	# Agent config HTTP
	EXPOSE 5778
	# Collector HTTP
	EXPOSE 14268
	# Collector gRPC
	EXPOSE 14250
	# Web HTTP
	EXPOSE 16686
	ENTRYPOINT ["/go/bin/all-in-one-linux"]
	CMD ["--sampling.strategies-file=/etc/jaeger/sampling_strategies.json"]
	# End of Dockerfile
	```		

	Build docker image:
	```
	docker build -t jaegertracing/all-in-one:1.9 -f Dockerfile.jaeger .
	```

#### 1.4) Build kiali image 
  ```
  cd $GOPATH
  wget https://nodejs.org/dist/v8.16.0/node-v8.16.0-linux-s390x.tar.gz
  tar -xvf node-v8.16.0-linux-s390x.tar.gz
  export PATH=$GOPATH/node-v8.16.0-linux-s390x/bin:$PATH
  git clone https://github.com/kiali/kiali.git $GOPATH/src/github.com/kiali/kiali
  cd $GOPATH/src/github.com/kiali/kiali
  git checkout v0.20.0
  ```
  * Edit `Makefile` with below contents:
  ```diff
  @@ -46,7 +46,7 @@ GOPATH ?= ${HOME}/go
   # Environment variables set when running the Go compiler.
   GO_BUILD_ENVVARS = \
          GOOS=linux \
  -       GOARCH=amd64 \
  +       GOARCH=s390x \
          CGO_ENABLED=0 \

   .PHONY: help
  ```
  * Build kiali
  ```
  make dep-update
  make build
  make test
  ```

  * Edit `$GOPATH/src/github.com/kiali/kiali/deploy/docker/Dockerfile` with below contents:
  ```diff
  @@ -1,4 +1,4 @@
  -FROM centos:centos7
  +FROM s390x/ubuntu:18.04

   LABEL maintainer="kiali-dev@googlegroups.com"
  ```

  * Build docker image:
  ```
  make docker-build-kiali
  docker tag kiali/kiali:dev quay.io/kiali/kiali:v0.20
  ```

#### 1.5) Build prometheus image 
  ```shell
  docker pull ibmcom/prometheus-s390x:v2.8.0
  docker tag ibmcom/prometheus-s390x:v2.8.0 prom/prometheus:v2.8.0
  ```
 
#### 1.6) Build istionightly/base_debug image
  ```
  cd $GOPATH/src/istio.io/istio/docker 
  docker build -t istionightly/base_debug:latest -f Dockerfile.bionic_debug .
  ```

#### 1.7) Edit `$GOPATH/src/istio.io/istio/docker/Dockerfile.kubectl` as mentioned below:
  ```diff
  @@ -2,7 +2,7 @@ FROM istionightly/base_debug
   # Image for post install jobs

   # This container should only contain kubectl.  Hard-coding to use Linux K8s 1.11.1 version.
  -ADD https://storage.googleapis.com/kubernetes-release/release/v1.11.1/bin/linux/amd64/kubectl /usr/bin/kubectl
  +ADD https://storage.googleapis.com/kubernetes-release/release/v1.11.1/bin/linux/s390x/kubectl /usr/bin/kubectl
   RUN chmod +x /usr/bin/kubectl

   # Ensure a kubectl compatible with the container OS was used.  This is a safety
  ```

#### 1.8) Build remaining images
 
  ```
  cd $GOPATH/src/istio.io/istio/ 
  make docker
  ```
  
 After execution of above steps, below images will be created:  
* istio/node-agent-k8s
* istio/kubectl
* istio/sidecar_injector
* istio/galley
* istio/citadel
* istio/mixer_codegen
* istio/mixer
* istio/proxy_init
* istio/test_policybackend
* istio/app
* istio/proxyv2
* istio/proxytproxy
* istio/proxy_debug
* istio/pilot
* istionightly/base_debug
* prom/prometheus v2.8.0
* quay.io/kiali/kiali v0.20
* grafana/grafana 6.1.6
* jaegertracing/all-in-one 1.9


### 2. Kubernetes local cluster setup with Istio

#### 2.1) Setup local kubernetes cluster
_**Note:** Perform below steps as `root` user_
* You must have Kubernetes 1.12 or newer version. You should also have a local configured copy of kubectl. Download Kubernetes binary from [Kubernetes](https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG.md). At the time of creation of these build instructions Istio was verified using Kubeadm v1.12+.
* Start kubernetes cluster using `kubeadm init --pod-network-cidr=10.244.0.0/16`

#### 2.2) Istio integration with Kubernetes
  ```bash
  cd $GOPATH/src/istio.io/istio
  ./install/updateVersion.sh
  ```

  * Run `istio-demo.yaml` and verify if all the istio pods are in running state.
  ```bash
  kubectl apply -f ./install/kubernetes/istio-demo.yaml
  kubectl get pods -n istio-system
  ```
  * You should get output in following form
  
  ```bash
      NAME                                                         READY    STATUS    RESTARTS     AGE
  grafana-97fb6966d-8xh9v                                           1/1     Running     0          152m
  istio-citadel-78b76f89f-6sk5h                                     1/1     Running     0          152m
  istio-cleanup-secrets-cd4a148f37dc386986d6a6d899778849-cvrr8      0/1     Completed   0          152m
  istio-egressgateway-76c5c7688f-fnxsj                              1/1     Running     0          152m
  istio-galley-55b695c6f4-9qnwp                                     1/1     Running     0          152m
  istio-grafana-post-install-cd4a148f37dc386986d6a6d89977884mnrxc   0/1     Completed   0          152m
  istio-ingressgateway-78b65f69df-48wgs                             1/1     Running     0          152m
  istio-pilot-795974454b-dv8vj                                      2/2     Running     0          152m
  istio-policy-5465646f96-6krgl                                     2/2     Running     0          152m
  istio-security-post-install-cd4a148f37dc386986d6a6d8997788rzcd8   0/1     Completed   0          152m
  istio-sidecar-injector-55cbd4f845-25pcj                           1/1     Running     0          152m
  istio-telemetry-7c94c879f5-94w6m                                  2/2     Running     0          152m
  istio-tracing-595796cf54-grp6d                                    1/1     Running     0          152m
  kiali-55fcfc86cc-rnljp                                            1/1     Running     0          152m
  prometheus-5679cb4dcd-cr9d5                                       1/1     Running     0          152m

  ```    

  ### 3. Usage samples

The demos of the simple usage of Istio with Kubernetes can be found at
* [Istio Ingress Controller](https://istio.io/docs/tasks/traffic-management/ingress/)

Istio Ingress demo has been verified on s390x with Kubernetes v1.12+ version at the time of creation of these instructions. Make sure that all images used in the demo are s390x compatible.