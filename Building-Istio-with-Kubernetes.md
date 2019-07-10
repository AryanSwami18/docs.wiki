# Integrating Istio with Kubernetes

Istio is used as an open platform to connect, manage, and secure microservices in kubernetes cluster across the cloud. The DRAFT instructions provided below specify the steps to integrate Istio(v1.1.7) with Kubernetes on Linux on IBM Z for following distribution:

*    RHEL (7.4, 7.5, 7.6)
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
  
#### 1.2) Build prometheus image

  ```bash
  cd $GOPATH
  ```
  * Create `Dockerfile.prometheus` with below contents:
	 
	```shell
	FROM s390x/ubuntu:18.04
	ENV GOPATH=/go PATH=/usr/lib/go-1.10/bin:$PATH:/go/bin:/prometheus	
	RUN apt-get update && apt-get install -y \
		cmake \
		curl \
		gcc \
		git \
		g++ \
		make \
		tar \
		wget \
		golang-1.10 \

	 && mkdir -p $GOPATH/src/github.com/prometheus \
	 && cd $GOPATH/src/github.com/prometheus \
	 && git clone git://github.com/prometheus/prometheus.git \
	 && cd prometheus \
	 && git checkout v2.3.1 \
	 && make build \
	 && mkdir -p /prometheus && mkdir -p /etc/prometheus \
	 && cp prometheus /bin/prometheus && cp promtool /bin/promtool \
	 && cp -p documentation/examples/prometheus.yml /etc/prometheus/prometheus.yml \
	 && chmod +x /etc/prometheus/prometheus.yml \
	 && cp -Rf console_libraries /etc/prometheus/ \
	 && cp -Rf consoles /etc/prometheus/ \
	 && rm -rf /go/src/github.com  
	#Export port 9090
	EXPOSE 9090
	VOLUME     [ "/prometheus" ]
	WORKDIR    /prometheus
	ENTRYPOINT [ "/bin/prometheus" ]
	CMD        [ "--config.file=/etc/prometheus/prometheus.yml", \
				 "--storage.tsdb.path=/prometheus", \
				 "--web.console.libraries=/usr/share/prometheus/console_libraries", \
				 "--web.console.templates=/usr/share/prometheus/consoles" ]
	 
	```
	 Build docker image:
	 ```shell
	 docker build -t prom/prometheus:v2.3.1 -f Dockerfile.prometheus .
	 ```
	 
#### 1.3) Build Grafana image

  ```bash
  cd $GOPATH
  ```
  * Create `Dockerfile.grafana` with below contents:

	```shell		
	# Base Image
	FROM s390x/ubuntu:18.04
	ARG GRAFANA_VER=6.0.2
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
	docker build -t grafana/grafana:6.0.2 -f Dockerfile.grafana .
	```
   
#### 1.4) Build jaegertracing/all-in-one image 

  * Follow instructions till Step 2 from [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Jaeger) to build Jaeger v1.12.0 binary.
Later use this binary to create image.

  * Edit `$GOPATH/src/github.com/jaegertracing/jaeger/cmd/all-in-one/Dockerfile` as mentioned below:
  ```diff
  @@ -21,8 +21,8 @@ EXPOSE 14250
   # Web HTTP
   EXPOSE 16686

  -COPY ./cmd/all-in-one/all-in-one-linux /go/bin/
  -COPY ./cmd/all-in-one/sampling_strategies.json /etc/jaeger/
  +COPY all-in-one-linux /go/bin/
  +COPY sampling_strategies.json /etc/jaeger/

   ENTRYPOINT ["/go/bin/all-in-one-linux"]
   CMD ["--sampling.strategies-file=/etc/jaeger/sampling_strategies.json"]

  ```

  * Build docker image:
  ```
  cd $GOPATH/src/github.com/jaegertracing/jaeger/cmd/all-in-one/
  docker build -t jaegertracing/all-in-one:1.9 .
  ```

#### 1.5) Build kiali image 
  ```
  cd $GOPATH
  git clone https://github.com/kiali/kiali.git $GOPATH/src/github.com/kiali/kiali
  cd $GOPATH/src/github.com/kiali/kiali
  git checkout v0.16.0
  ```
  * Edit `Makefile` with below contents:
  ```diff
  @@ -74,7 +74,7 @@ GOPATH ?= ${HOME}/go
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
  make docker-build
  docker tag kiali/kiali:dev kiali/kiali:v0.16
  ```

#### 1.6) Build ubuntu:xenial image 
  ```shell
  docker pull s390x/ubuntu:16.04
  docker tag s390x/ubuntu:16.04 ubuntu:xenial
  ```
 
#### 1.7) Build istionightly/base_debug image
  ```
  cd $GOPATH/src/istio.io/istio/docker 
  docker build -t istionightly/base_debug:latest -f Dockerfile.xenial_debug .
  ```

#### 1.8) Edit `$GOPATH/src/istio.io/istio/docker/Dockerfile.kubectl` as mentioned below:
  ```diff
  @@ -2,7 +2,7 @@ FROM istionightly/base_debug
   # Image for post install jobs

   # This container should only contain kubectl.  Hard-coding to use Linux K8s 1.11.1 version.
  -ADD https://storage.googleapis.com/kubernetes-release/release/v1.11.1/bin/linux/amd64/kubectl /usr/bin/kubectl
  +ADD https://storage.googleapis.com/kubernetes-release/release/v1.11.1/bin/linux/s390x/kubectl /usr/bin/kubectl
   RUN chmod +x /usr/bin/kubectl

   # Ensure a kubectl compatible with the container OS was used.  This is a safety
  ```

#### 1.9) Build remaining images
 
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
* istio/servicegraph
* istio/proxy_init
* istio/test_policybackend
* istio/app
* istio/proxyv2
* istio/proxytproxy
* istio/proxy_debug
* istio/pilot
* istionightly/base_debug
* prom/prometheus v2.3.1
* kiali/kiali v0.16
* grafana/grafana 6.0.2
* jaegertracing/all-in-one 1.9


### 2. Kubernetes local cluster setup with Istio

#### 2.1) Setup local kubernetes cluster
_**Note:** Perform below steps as `root` user_
* You must have Kubernetes 1.11 or newer version. You should also have a local configured copy of kubectl. Download Kubernetes binary from [Kubernetes](https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG-1.11.md#server-binaries). At the time of creation of these build instructions Istio was verified using Kubeadm v1.11.10.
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
      NAME                                                         READY      STATUS    RESTARTS     AGE
  grafana-55cd86b44c-hx5wt                                          1/1       Running     0          21h
  istio-citadel-66cd7f94f7-gxjfp                                    1/1       Running     0          21h
  istio-cleanup-secrets-eec7a74473deee98cad0a996f41a32a4-zz4n9      0/1       Completed   0          21h
  istio-egressgateway-58f766cdbd-bl5xn                              1/1       Running     0          21h
  istio-galley-7899b6d68d-kdqpx                                     1/1       Running     0          21h
  istio-grafana-post-install-eec7a74473deee98cad0a996f41a32arcrld   0/1       Completed   0          21h
  istio-ingressgateway-68d8bdb5ff-2lf4c                             1/1       Running     0          21h
  istio-pilot-6869ff5b76-7xf4n                                      2/2       Running     0          21h
  istio-policy-7bdf497d4-v8w9r                                      2/2       Running     0          21h
  istio-security-post-install-eec7a74473deee98cad0a996f41a32285j7   0/1       Completed   0          21h
  istio-sidecar-injector-c4d94f56d-lhttc                            1/1       Running     0          21h
  istio-telemetry-65cc5df48b-86xkh                                  2/2       Running     0          21h
  istio-tracing-7454db9d79-cbrk9                                    1/1       Running     0          21h
  kiali-66d74fc6cc-h4xbp                                            1/1       Running     0          21h
  prometheus-7d9fb4b69c-l9pgp                                       1/1       Running     0          21h

  ```    

  ### 3. Usage samples

The demos of the simple usage of Istio with Kubernetes can be found at
* [Istio Ingress Controller](https://istio.io/docs/tasks/traffic-management/ingress/)

Istio Ingress demo has been verified on s390x with Kubernetes v1.11.10 version at the time of creation of these instructions. Make sure that all images used in the demo are s390x compatible.