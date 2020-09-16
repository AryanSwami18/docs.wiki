# Integrating Istio with Kubernetes

The instructions provided below specify the steps to integrate Istio(v1.3.6) with Kubernetes on Linux on IBM Z for following distributions:

*    RHEL (7.6, 7.7, 8.1, 8.2)
*    SLES (12 SP4, 15 SP1)
*    Ubuntu (16.04, 18.04, 20.04)

### Prerequisites:
* Istioctl and its associated binaries -- Instructions for building can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Istio)
* Docker packages are provided for SLES, Ubuntu and RHEL (7.6 or higher) in their respective repositories. You may use the same instructions for RHEL (7.6, 7.7) as the binaries are expected to be compatible. More information about Docker CE can be found [here](https://docs.docker.com/install/).

_**Note:**_ Docker-ce versions between 17.06 and 18.02 have a known [issue](https://github.com/docker/for-linux/issues/238) on IBM Z. This has been fixed in version 18.03, refer to docker release [link](https://github.com/docker/docker-ce/releases) for most up to date information on which another version might contain this fix.

_**Note:** RHEL 8.x now uses nftables as the default packet filtering framework, and is also used by firewall. In case of RHEL 8.1 if iptables version is < 1.8.4, follow below steps to build and install it from source._
  
  ### Install iptables:

  * RHEL 8.1
  ```
  wget http://www.netfilter.org/projects/iptables/files/iptables-1.8.4.tar.bz2
  tar -xf iptables-1.8.4.tar.bz2
  cd iptables-1.8.4
  sudo yum install kernel-devel autoconf automake libtool
  ./configure --prefix=/usr --sbindir=/sbin --disable-nftables --enable-libipq --with-xtlibdir=/lib/xtables
  make
  sudo make install
  sudo ln -sfv ../../sbin/xtables-multi /usr/bin/iptables-xml
  iptables -V
  ```

  * RHEL 8.2
  ```
  sudo yum install -y iptables-services 
  ```
  _**Note:** `nftables` are enabled by default on RHEL 8.2. Follow below steps to disable nftables and enable iptables on RHEL 8.2._

  ```
  sudo systemctl disable nftables && sudo systemctl stop nftables 
  sudo systemctl start iptables && sudo systemctl enable iptables
  ```

### 1. Build Istio component Images
#### 1.1) Set below env variables:

```
export GOPATH=/<Directory mapped as per $GOPATH from Istio build steps>/
export PATH=$GOPATH/bin:$PATH
```
#### 1.2) Build Grafana image

  ```bash
  cd $GOPATH
  ```
  * Create `Dockerfile.grafana` with below contents:

	```shell		
    # Base Image
    FROM ubuntu:18.04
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
	sudo docker build -t grafana/grafana:6.1.6 -f Dockerfile.grafana .
	```
   
#### 1.3) Build jaegertracing/all-in-one image 

  ```bash
  cd $GOPATH
  ```
  * Create `Dockerfile.jaeger` with below contents:

	```shell
    # Base Image
    FROM ubuntu:18.04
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
     && git checkout v1.14.0 \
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
	sudo docker build -t jaegertracing/all-in-one:1.14 -f Dockerfile.jaeger .
	```

#### 1.4) Build kiali image 
  ```
  cd $GOPATH
  wget https://nodejs.org/dist/v8.16.0/node-v8.16.0-linux-s390x.tar.gz
  tar -xvf node-v8.16.0-linux-s390x.tar.gz
  export PATH=$GOPATH/node-v8.16.0-linux-s390x/bin:$PATH
  git clone https://github.com/kiali/kiali.git $GOPATH/src/github.com/kiali/kiali
  cd $GOPATH/src/github.com/kiali/kiali
  git checkout v1.4
  ```
  * Edit `Makefile` with below contents:
  ```diff
  @@ -46,7 +46,7 @@
   # Environment variables set when running the Go compiler.
   GO_BUILD_ENVVARS = \
          GOOS=linux \
  -       GOARCH=amd64 \
  +       GOARCH=s390x \
          CGO_ENABLED=0 \

   .PHONY: help
  ```

  * Edit `server/server.go` with below contents:

  ```diff
  @@ -2,7 +2,7 @@
   
   import (
          "fmt"
  -       "github.com/nytimes/gziphandler"
  +       "github.com/NYTimes/gziphandler"
          "net/http"
   
          "github.com/kiali/kiali/config"
  ```

  * Edit `glide.yaml` with below contents:

  ```diff
   - package: k8s.io/apimachinery
     version: kubernetes-1.11.1
   - package: github.com/golang/protobuf
  -  version: v1.2.0
  +  version: v1.4.0
   - package: github.com/gogo/protobuf
     version: c0656edd0d9eab7c66d1eb0c568f9039345796f7 # From vendor/k8s.io/api/Godeps/Godeps.json
   - package: github.com/prometheus/client_golang

  ```

  * Build kiali
  
  ```
  make dep-update
  sudo -E env PATH=$PATH make build
  make test
  ```

  * Edit `$GOPATH/src/github.com/kiali/kiali/deploy/docker/Dockerfile` with below contents:
  ```diff
  @@ -1,4 +1,4 @@
  -FROM registry.access.redhat.com/ubi7-minimal
  +FROM ubuntu:18.04

   LABEL maintainer="kiali-dev@googlegroups.com"

  ```

  * Build docker image:
  ```
  sudo -E env PATH=$PATH make docker-build-kiali
  sudo docker tag kiali/kiali:dev quay.io/kiali/kiali:v1.4
  ```

#### 1.5) Build prometheus image 
  ```shell
  sudo docker pull ibmcom/prometheus-s390x:v2.8.0
  sudo docker tag ibmcom/prometheus-s390x:v2.8.0 prom/prometheus:v2.8.0
  ```
 
#### 1.6) Build istionightly/base_debug image
  ```
  cd $GOPATH/src/istio.io/istio/docker 
  sudo docker build -t istionightly/base_debug:latest -f Dockerfile.bionic_debug .
  ```

#### 1.7) Edit `$GOPATH/src/istio.io/istio/docker/Dockerfile.kubectl` as mentioned below:
  ```diff
  @@ -6,7 +6,7 @@
   FROM docker.io/istio/base:${BASE_VERSION} as default

   # This container should only contain kubectl.  Hard-coding to use Linux K8s 1.13.10 version.
  -ADD https://storage.googleapis.com/kubernetes-release/release/v1.13.10/bin/linux/amd64/kubectl /usr/bin/kubectl
  +ADD https://storage.googleapis.com/kubernetes-release/release/v1.13.10/bin/linux/s390x/kubectl /usr/bin/kubectl
   RUN chmod +x /usr/bin/kubectl

   # Ensure a kubectl compatible with the container OS was used.  This is a safety
  ```

#### 1.8) Build istio/base:1.3 image
  Modify `$GOPATH/src/istio.io/istio/docker/Dockerfile.base` as follows for Ubuntu 20.04 and RHEL 8.x:
  ```diff
  --- a/docker/Dockerfile.base
  +++ b/docker/Dockerfile.base
  @@ -1,4 +1,4 @@
  -FROM ubuntu:xenial
  +FROM ubuntu:focal
   # Base image for debug builds.
   # Built manually uploaded as "istionightly/base_debug"  
  ```
  Modify `$GOPATH/src/istio.io/istio/docker/Dockerfile.base` as follows for other distros:
  ```diff
  --- a/docker/Dockerfile.base
  +++ b/docker/Dockerfile.base
  @@ -1,4 +1,4 @@
  -FROM ubuntu:xenial
  +FROM ubuntu:bionic
   # Base image for debug builds.
   # Built manually uploaded as "istionightly/base_debug"  
  ```
  Build `istio/base:1.3` Docker image
  ```
  cd $GOPATH/src/istio.io/istio/docker  
  sudo docker build -t istio/base:1.3 -f Dockerfile.base .
  ```

#### 1.9) Build remaining images

  Modify `$GOPATH/src/istio.io/istio/Makefile` as follows:
  ```diff
  index b4d7b0902..eeb62d805 100644
  --- a/Makefile
  +++ b/Makefile
  @@ -135,7 +135,7 @@ export ISTIO_BIN=$(GO_TOP)/bin
   # Using same package structure as pkg/
   export OUT_DIR=$(GO_TOP)/out
   export ISTIO_OUT:=$(OUT_DIR)/$(GOOS)_$(GOARCH)/$(BUILDTYPE_DIR)
  -export ISTIO_OUT_LINUX:=$(OUT_DIR)/linux_amd64/$(BUILDTYPE_DIR)
  +export ISTIO_OUT_LINUX:=$(OUT_DIR)/linux_s390x/$(BUILDTYPE_DIR)
   export HELM=$(ISTIO_OUT)/helm
   export ARTIFACTS ?= $(ISTIO_OUT)
  ```
  Modify `$GOPATH/src/istio.io/istio/pilot/docker/Dockerfile.proxy_init` as follows for Ubuntu 20.04 and RHEL 8.x:
  ```diff 
  index 01c416520..9ba227e24 100644
  --- a/pilot/docker/Dockerfile.proxy_init
  +++ b/pilot/docker/Dockerfile.proxy_init
  @@ -15,8 +15,8 @@
   FROM gcr.io/distroless/cc:latest as distroless

  -COPY --from=default /sbin/xtables-multi /sbin/iptables* /sbin/ip6tables* /sbin/ip /sbin/
  -COPY --from=default /lib/xtables/ /lib/xtables
  -COPY --from=default /lib/x86_64-linux-gnu/ /lib/x86_64-linux-gnu
  +COPY --from=default /sbin/xtables-nft-multi /sbin/iptables* /sbin/ip6tables* /sbin/ip  /sbin/
  +COPY --from=default /usr/lib/s390x-linux-gnu/xtables/ /usr/lib/s390x-linux-gnu/xtables
  +COPY --from=default /lib/s390x-linux-gnu/ /lib/s390x-linux-gnu
   COPY --from=default /etc/iproute2 /etc/iproute2

   COPY istio-iptables /usr/local/bin/istio-iptables
  ```
  Modify `$GOPATH/src/istio.io/istio/pilot/docker/Dockerfile.proxy_init` as follows for other distros:
  ```diff 
  index 01c416520..9ba227e24 100644
  --- a/pilot/docker/Dockerfile.proxy_init
  +++ b/pilot/docker/Dockerfile.proxy_init
  @@ -15,8 +15,8 @@
   FROM gcr.io/distroless/cc:latest as distroless

   COPY --from=default /sbin/xtables-multi /sbin/iptables* /sbin/ip6tables* /sbin/ip /sbin/
  -COPY --from=default /lib/xtables/ /lib/xtables
  -COPY --from=default /lib/x86_64-linux-gnu/ /lib/x86_64-linux-gnu
  +COPY --from=default /usr/lib/s390x-linux-gnu/xtables/ /usr/lib/s390x-linux-gnu/xtables
  +COPY --from=default /lib/s390x-linux-gnu/ /lib/s390x-linux-gnu
   COPY --from=default /etc/iproute2 /etc/iproute2

   COPY istio-iptables /usr/local/bin/istio-iptables
  ```
 
  Build remaining Docker images:
  ```
  cd $GOPATH/src/istio.io/istio/ 
  sudo -E env PATH=$PATH make docker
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
* istio/base
* prom/prometheus v2.8.0
* quay.io/kiali/kiali v1.4
* grafana/grafana 6.1.6
* jaegertracing/all-in-one 1.14


### 2. Kubernetes local cluster setup with Istio

#### 2.1) Setup local kubernetes cluster
* You must have Kubernetes 1.13 or newer version. You should also have a local configured copy of kubectl. Download Kubernetes binary from [Kubernetes](https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG.md). At the time of creation of these build instructions Istio was verified using Kubeadm v1.16.
* Start kubernetes cluster using `sudo kubeadm init --pod-network-cidr=10.244.0.0/16`

#### 2.2) Istio integration with Kubernetes
  ```bash
  cd $GOPATH/src/istio.io/istio
  ```
  * Edit `install/kubernetes/helm/istio/charts/gateways/templates/rolebindings.yaml` with below contents:
  ```diff
  @@ -1,7 +1,8 @@
   {{- range $key, $spec := .Values }}
   {{- if ne $key "enabled" }}
   {{- if $spec.enabled }}
  -{{- if ($spec.sds) and (eq $spec.sds.enabled true) }}
  +{{- if $spec.sds }}
  +{{- if eq $spec.sds.enabled true }}
   apiVersion: rbac.authorization.k8s.io/v1
   kind: RoleBinding
   metadata:
  @@ -19,3 +20,4 @@ subjects:
   {{- end }}
   {{- end }}
   {{- end }}
  +{{- end }}
  ```
  * Edit `install/kubernetes/helm/istio/charts/gateways/templates/role.yaml` with below contents:
  ```diff
  @@ -1,7 +1,8 @@
   {{- range $key, $spec := .Values }}
   {{- if ne $key "enabled" }}
   {{- if $spec.enabled }}
  -{{- if ($spec.sds) and (eq $spec.sds.enabled true) }}
  +{{- if $spec.sds }}
  +{{- if eq $spec.sds.enabled true }}
   apiVersion: rbac.authorization.k8s.io/v1
   kind: RoleBinding
   metadata:
  @@ -16,3 +17,4 @@ subjects:
   {{- end }}
   {{- end }}
   {{- end }}
  +{{- end }}
  ```

  ```bash
  ./install/updateVersion.sh
  ```

  * Run `istio-demo.yaml` and verify if all the istio pods are in running state.
  ```bash
  kubectl apply -f ./install/kubernetes/helm/istio-init/files/crd-10.yaml
  kubectl apply -f ./install/kubernetes/helm/istio-init/files/crd-11.yaml
  kubectl apply -f ./install/kubernetes/helm/istio-init/files/crd-12.yaml
  kubectl apply -f ./install/kubernetes/helm/istio-init/files/crd-certmanager-10.yaml
  kubectl apply -f ./install/kubernetes/helm/istio-init/files/crd-certmanager-11.yaml
  kubectl apply -f ./install/kubernetes/istio-demo.yaml
  kubectl get pods -n istio-system
  ```
  * You should get output similar to:
  
  ```bash
  NAME                                                              READY   STATUS      RESTARTS   AGE
  grafana-d8465c484-445sh                                           1/1     Running     0          4h25m
  istio-citadel-645fc7f8b9-26k9j                                    1/1     Running     0          4h25m
  istio-egressgateway-5558b7d447-smxj2                              1/1     Running     0          4h25m
  istio-galley-6746d9cccc-qgb64                                     1/1     Running     0          4h25m
  istio-grafana-post-install-bcdf2483e7911f63a8edd6706f08674mz7wn   0/1     Completed   0          4h25m
  istio-ingressgateway-58c58675d4-2pvn6                             1/1     Running     0          4h25m
  istio-pilot-6967b5bf5-rbx2d                                       2/2     Running     0          4h25m
  istio-policy-585bbfcf6b-9pnrh                                     2/2     Running     1          4h25m
  istio-security-post-install-bcdf2483e7911f63a8edd6706f08672g4fv   0/1     Completed   0          4h25m
  istio-sidecar-injector-855db64dbd-997rl                           1/1     Running     0          4h25m
  istio-telemetry-5445d8db8-fw2bx                                   2/2     Running     2          4h25m
  istio-tracing-55c965d5b6-zz7h2                                    1/1     Running     0          4h25m
  kiali-5cd7c8b6d-9skgv                                             1/1     Running     0          4h25m
  prometheus-6f74d6f76d-pfbsb                                       1/1     Running     0          4h25m
  ```    

  ### 3. Usage samples

The demos of the simple usage of Istio with Kubernetes can be found at
* [Istio Ingress Controller](https://istio.io/docs/tasks/traffic-management/ingress/)

Istio Ingress demo has been verified on s390x with Kubernetes v1.16 version at the time of creation of these instructions. Make sure that all images used in the demo are s390x compatible.
