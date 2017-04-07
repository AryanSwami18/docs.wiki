<!---PACKAGE:Deis Workflow--->
<!---DISTRO:UBUNTU 16.04:2--->

# Building Deis Workflow v2

[Deis Workflow v2](https://github.com/deis/workflow) is an open source Platform as a Service (PaaS) that adds a developer-friendly layer to any Kubernetes cluster, making it easy to deploy and manage applications. The stable release of Workflow 2.7.0 has been built and tested on Linux on z Systems.  The following instructions can be used for Ubuntu 16.04.

### _**General Note:**_
* _When following the steps below please use a standard permission user unless otherwise specified_
* _A directory \<source root\> will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it. In the following instruction, you should start each step or each component from \<source root\> directory_

## Prerequisite
1. Docker and Golang
  ```
  apt-get update
  apt-get install -y docker.io aufs-tools git golang-go shellcheck jq
  export GOPATH=/YOUR_GOPATH
  export PATH=$PATH:$GOPATH/bin
  ```

2. Building Glide
  ```
  go get github.com/Masterminds/glide
  ```

3. Building Kubernetes as per [building instruction](https://github.com/linux-on-ibm-z/docs/wiki/Building-Kubernetes). Note that Deis Workflow requires the latest patch release of Kubernetes v1.3 or higher. Workflow is not compatible with Kubernetes v1.2, and Kubernetes v1.3.0 through v1.3.3 have a bug when mounting secrets which prevents Deis Workflow from starting. Kubernetes v1.5 is highly recommended but is not required. The porting was done with v1.4.5.

## Step 1. Building and Installing Deis Workflow v2
1. quay.io/deis/base:v0.3.5
  ```
  docker pull s390x/ubuntu:16.04
  git clone https://github.com/deis/docker-base.git
  cd docker-base
  git checkout v0.3.5
  ```
  Make changes to `./rootfs/Dockerfile`
  ```diff
  @@ -1,4 +1,4 @@
  -FROM gcr.io/google_containers/ubuntu-slim:0.5
  +FROM s390x/ubuntu:16.04
  ```
  Then
  ```
  make build
  ```

2. quay.io/deis/go-dev:v0.21.0
  ```
  git clone https://github.com/deis/docker-go-dev.git
  cd docker-go-dev
  git checkout v0.21.0
  ```
  You need to build dependencies, so
  ```
  mkdir -p rootfs/prereqs
  ```

  * Building `k8s-claimer`
    ```
    mkdir $GOPATH/src/github.com/deis
    cd $GOPATH/src/github.com/deis
    git clone https://github.com/deis/k8s-claimer.git
    cd k8s-claimer
    git checkout v0.1.0
    glide up
    go build -o k8s-claimer
    cp k8s-claimer /<source_root>/docker-go-dev/rootfs/prereqs
    ```

  * Building `protoc`
    ```
    git clone https://github.com/google/protobuf.git
    cd protobuf
    git checkout v3.1.0
    apt-get install autoconf automake libtool curl make g++ unzip
    ./autogen.sh
    ./configure
    make
    make check
    make install
    ldconfig
    cp /usr/local/bin/protoc /<source_root>/docker-go-dev/rootfs/prereqs
    ```

  * Others
    ```
    cp /usr/bin/shellcheck /<source_root>/docker-go-dev/rootfs/prereqs
    cp $GOPATH/bin/glide /<source_root>/docker-go-dev/rootfs/prereqs
    ```

  Then make following changes to `./rootfs/Dockerfile`
  ```diff
  @@ -1,7 +1,7 @@
   FROM quay.io/deis/base:v0.3.5
  
  -ENV GO_VERSION=1.7.4 \
  -    GLIDE_VERSION=v0.12.3 \
  +ENV GO_VERSION=1.7.1 \
  +    GLIDE_VERSION=v0.13.0 \
       GLIDE_HOME=/root \
       PATH=$PATH:/usr/local/go/bin:/go/bin \
       GOPATH=/go
  @@ -16,18 +16,14 @@ RUN apt-get update && DEBIAN_FRONTEND=noninteractive apt-get install -y \
     unzip \
     upx \
     zip \
  +  wget \
     --no-install-recommends \
     && rm -rf /var/lib/apt/lists/* \
  -  && curl -L https://storage.googleapis.com/golang/go$GO_VERSION.linux-amd64.tar.gz | tar -C /usr/local -xz \
  -  && curl -sSL https://github.com/Masterminds/glide/releases/download/$GLIDE_VERSION/glide-$GLIDE_VERSION-linux-  amd64.tar.gz \
  -    | tar -vxz -C /usr/local/bin --strip=1 \
  -  && curl -L https://s3-us-west-2.amazonaws.com/get-deis/shellcheck-0.4.3-linux-amd64 -o /usr/local/bin/shellcheck \
  -  && chmod +x /usr/local/bin/shellcheck \
  -  && curl -L https://storage.googleapis.com/k8s-claimer/git-e4dcc16/k8s-claimer-git-e4dcc16-linux-amd64 -o   /usr/local/bin/k8s-claimer \
  -       && chmod +x /usr/local/bin/k8s-claimer \
  -  && curl -sSL -o /tmp/protoc.zip https://github.com/google/protobuf/releases/download/v3.1.0/protoc-3.1.0-linux-x86_64.zip \
  -  && unzip /tmp/protoc.zip 'bin/protoc' -d /usr/local \
  -  && rm /tmp/protoc.zip \
  +  && wget https://storage.googleapis.com/golang/go1.7.1.linux-s390x.tar.gz \
  +  && chmod ugo+r go1.7.1.linux-s390x.tar.gz \
  +  && tar -C /usr/local -xzf go1.7.1.linux-s390x.tar.gz \
  +  && rm -rf go1.7.1.linux-s390x.tar.gz \
  +
     && apt-get purge -y --auto-remove \
       unzip \
     && apt-get autoremove -y \
  @@ -40,6 +36,7 @@ RUN apt-get update && DEBIAN_FRONTEND=noninteractive apt-get install -y \
     github.com/golang/protobuf/protoc-gen-go \
     && gometalinter --install
  
  +COPY prereqs/* /usr/local/bin/
   WORKDIR /go
  ```
  Then 
  ```
  make build
  ```

3. heroku/cedar
  ```
  git clone https://github.com/heroku/stack-images.git
  cd stack-images
  git checkout 2.1.4
  ```
  Make changes to `./Dockerfile`
  ```diff
  @@ -1,4 +1,4 @@
  -FROM ubuntu-debootstrap:14.04
  +FROM s390x/ubuntu:16.04
  ```
  Make changes to `./bin/cedar-14.sh`
  ```diff
  @@ -5,12 +5,12 @@ set -e
   set -x
  
   cat > /etc/apt/sources.list <<EOF
  -deb http://archive.ubuntu.com/ubuntu trusty main
  -deb http://archive.ubuntu.com/ubuntu trusty-security main
  -deb http://archive.ubuntu.com/ubuntu trusty-updates main
  -deb http://archive.ubuntu.com/ubuntu trusty universe
  +deb http://ports.ubuntu.com/ubuntu-ports/ xenial main restricted
  +deb http://ports.ubuntu.com/ubuntu-ports/ xenial-security main restricted
  +deb http://ports.ubuntu.com/ubuntu-ports/ xenial-updates main restricted
  +deb http://ports.ubuntu.com/ubuntu-ports/ xenial universe
  +deb http://apt.postgresql.org/pub/repos/apt/ xenial-pgdg main
  
  -deb http://apt.postgresql.org/pub/repos/apt/ trusty-pgdg main
   EOF
  
   apt-key add - <<'PGDG_ACCC4CF8'
  @@ -101,6 +101,7 @@ apt-get install -y --force-yes \
       libbz2-dev \
       libcurl4-openssl-dev \
       libev-dev \
  +    libuuid-perl \
       libevent-dev \
       libglib2.0-dev \
       libjpeg-dev \
  @@ -116,19 +117,18 @@ apt-get install -y --force-yes \
       libxml2-dev \
       libxslt-dev \
       netcat-openbsd \
  -    openjdk-7-jdk \
  -    openjdk-7-jre-headless \
  +    openjdk-8-jdk \
  +    openjdk-8-jre-headless \
       openssh-client \
       openssh-server \
  -    postgresql-client-9.6 \
  -    postgresql-server-dev-9.6 \
  +    postgresql-client-9.5 \
  +    postgresql-server-dev-9.5 \
       python \
       python-dev \
       ruby \
       ruby-dev \
       socat \
       stunnel \
  -    syslinux \
       tar \
       telnet \
       zip \
       zlib1g-dev \
  -    #
  -
  -# locales
  -apt-cache search language-pack \
  -    | cut -d ' ' -f 1 \
  -    | grep -v '^language\-pack\-\(gnome\|kde\)\-' \
  -    | grep -v '\-base$' \
  -    | xargs apt-get install -y --force-yes --no-install-recommends
  
   cd /
   rm -rf /var/cache/apt/archives/*.deb
  @@ -155,9 +147,6 @@ function pruned_find() {
   pruned_find -perm /u+s | xargs -r chmod u-s
   pruned_find -perm /g+s | xargs -r chmod g-s
  
  -# remove non-root ownership of files
  -chown root:root /var/lib/libuuid
  -
   # display build summary
   set +x
  ```
  Then 
  ```
  docker build -t heroku/cedar:14 .
  ```

4. quay.io/deis/slugrunner:v2.2.2
  ```
  git clone https://github.com/deis/slugrunner.git
  cd slugrunner
  git checkout v2.2.2
  ```
  
  * Building `objstorage`
  
    ```
    cd $GOPATH/src/github.com/deis
    git clone https://github.com/deis/object-storage-cli.git
    ```

    Make changes to `./Makefile`
    ```diff
    @@ -8,7 +8,7 @@ else
            GOOS=linux
     endif
    
    -DEV_ENV_IMAGE := quay.io/deis/go-dev:0.11.1
    +DEV_ENV_IMAGE := quay.io/deis/go-dev:v0.21.0
     DEV_ENV_WORK_DIR := /go/src/${REPO_PATH}
    ```

    Then
    ```
    make bootstrap
    make build
    cp ./objstorage /<source_root>/slugrunner/bin
    ```
  
  Make changes to `./Makefile`
  ```diff
  @@ -10,7 +10,7 @@ SHELL_SCRIPTS = $(wildcard rootfs/bin/*) $(wildcard rootfs/runner/*) $(wildcard
  
   # The following variables describe the containerized development environment
   # and other build options
  -DEV_ENV_IMAGE := quay.io/deis/go-dev:0.11.0
  +DEV_ENV_IMAGE := quay.io/deis/go-dev:v0.21.0
   DEV_ENV_WORK_DIR := /go/src/${REPO_PATH}
   DEV_ENV_CMD := docker run --rm -v ${CURDIR}:${DEV_ENV_WORK_DIR} -w ${DEV_ENV_WORK_DIR} ${DEV_ENV_IMAGE}
   DEV_ENV_CMD_INT := docker run -it --rm -v ${CURDIR}:${DEV_ENV_WORK_DIR} -w ${DEV_ENV_WORK_DIR} ${DEV_ENV_IMAGE}
  @@ -21,7 +21,7 @@ bootstrap:
          @echo Nothing to do.
  
   docker-build:
  -       docker build --pull --rm -t ${IMAGE} rootfs
  +       docker build --rm -t ${IMAGE} rootfs
          docker tag ${IMAGE} ${MUTABLE_IMAGE}
  
   deploy: docker-build docker-push kube-pod
  ```
  
  then 
  ```
  make docker-builder
  docker tag IMG_ID quay.io/deis/slugrunner:v2.2.2
  ```
5. quay.io/deis/slugbuilder:v2.4.4
  
  ```
  git clone https://github.com/deis/slugbuilder.git
  cd slugbuilder
  git checkout v2.4.4
  cp $GOPATH/src/github.com/deis/object-storage-cli/objstorage rootfs/bin/
  ```

  Make changes to `./Makefile`
  ```diff
  @@ -14,7 +14,7 @@ SHELL_SCRIPTS = $(wildcard _scripts/*.sh) $(wildcard rootfs/bin/*_object) $(wild

   # The following variables describe the containerized development environment
   # and other build options
  -DEV_ENV_IMAGE := quay.io/deis/go-dev:0.11.0
  +DEV_ENV_IMAGE := quay.io/deis/go-dev:0.21.0
   DEV_ENV_WORK_DIR := /go/src/${REPO_PATH}
  @@ -28,7 +28,7 @@ build:
          @echo Nothing to do.
  
   docker-build:
  -       docker build --pull --rm -t ${IMAGE} rootfs
  +       docker build --rm -t ${IMAGE} rootfs
          docker tag ${IMAGE} ${MUTABLE_IMAGE}
  
   deploy: docker-build docker-push
  ```
  
  Make changes to `./rootfs/Dockerfile`
  ```diff
  @@ -7,7 +7,7 @@ RUN addgroup --quiet --gid 2000 slug && \
   # disable source repos (speeds up apt-get update)
   RUN sed -i -e 's/^deb-src/#deb-src/' /etc/apt/sources.list && \
       apt-get update && \
  -    apt-get install -y md5deep && \
  +    apt-get install -y md5deep libonig-dev && \
       # cleanup
       apt-get autoremove -y && \
       apt-get clean -y && \
  @@ -31,9 +31,10 @@ RUN sed -i -e 's/^deb-src/#deb-src/' /etc/apt/sources.list && \
  
   ADD . /
   ENV PYTHONPATH $PYTHONPATH:/usr/local/lib/python3/site-packages
  -ADD https://storage.googleapis.com/object-storage-cli/bb8e054/objstorage-bb8e054-linux-amd64 /bin/objstorage
  +ADD ./bin/* /bin/
   RUN chmod +x /bin/objstorage && \
       chown -R slug:slug /app && \
  +    ln -s /usr/bin/hashdeep /usr/local/bin/md5deep && \
       chown slug:slug /bin/get_object \
                       /bin/normalize_storage \  
  ```
  
  Then
  ```
  make docker-build
  docker tag IMG_ID quay.io/deis/slugbuilder:v2.4.4
  ```

6. quay.io/deis/builder:v2.5.2
  
  ```
  git clone https://github.com/deis/builder.git
  cd builder
  git checkout v2.5.2
  ```
  
  Make changes to `./Makefile`
  ```diff
  @@ -4,7 +4,7 @@ include versioning.mk
  
   # dockerized development environment variables
   REPO_PATH := github.com/deis/${SHORT_NAME}
  -DEV_ENV_IMAGE := quay.io/deis/go-dev:0.17.0
  +DEV_ENV_IMAGE := quay.io/deis/go-dev:v0.21.0
   DEV_ENV_WORK_DIR := /go/src/${REPO_PATH}
   DEV_ENV_PREFIX := docker run --rm -v ${CURDIR}:${DEV_ENV_WORK_DIR} -w ${DEV_ENV_WORK_DIR}
   DEV_ENV_CMD := ${DEV_ENV_PREFIX} ${DEV_ENV_IMAGE}
  @@ -32,7 +32,7 @@ glideup:
   # the build as a `docker build`.
   build:
          ${DEV_ENV_CMD} go build -ldflags ${LDFLAGS} -o ${BINARY_DEST_DIR}/boot boot.go
  -       ${DEV_ENV_CMD} upx -9 ${BINARY_DEST_DIR}/boot
  +#      ${DEV_ENV_CMD} upx -9 ${BINARY_DEST_DIR}/boot
  
   test: test-style test-unit
  ```
  
  Make changes to `./rootfs/Dockerfile`
  ```diff
  @@ -1,4 +1,4 @@
  -FROM quay.io/deis/base:v0.3.4
  +FROM quay.io/deis/base:v0.3.5
  
   RUN adduser --system \
          --shell /bin/bash \
  @@ -8,10 +8,10 @@ RUN adduser --system \
          git
  
   RUN apt-key adv --keyserver keyserver.ubuntu.com --recv-keys E1DF1F24 && \
  -       echo "deb http://ppa.launchpad.net/git-core/ppa/ubuntu xenial main" >> /etc/apt/sources.list && \
          apt-get update && \
          apt-get install -y --no-install-recommends \
                  git \
  +                md5deep \
                  sudo \
                  openssh-server \
  ```
  
  Then
  ```
  make bootstrap
  make docker-build
  docker tag IMG_ID quay.io/deis/builder:v2.5.2
  ```

7. deis/monitor:v2.6.0

  * quay.io/deis/grafana:v2.6.0
    ```
    git clone https://github.com/deis/monitor.git
	cd monitor
	git checkout v2.6.0
	cd grafana
	mkdir -p rootfs/bin
    ```
	
    Build dependencies
    * Buiding `grafana-server, grafana-cli`
      ```
      mkdir -p $GOPATH/src/github.com/grafana
      cd $GOPATH/src/github.com/grafana
      git clone https://github.com/grafana/grafana.git
      cd grafana
      go run build.go setup
      go run build.go build
      cp bin/{grafana-cli,grafana-server} /<source_root>/monitor/grafana/rootfs/bin
      ```
 
	* Building `envtpl`
	  ```
	  go get github.com/arschles/envtpl
	  cp $GOPATH/bin/envtpl /<source_root>/monitor/grafana/rootfs/bin
	  ```
	
    Make changes to `./rootfs/Dokerfile`
    ```diff
    @@ -1,17 +1,14 @@
    -FROM quay.io/deis/base:v0.3.4
    +FROM quay.io/deis/base:v0.3.5
    
     COPY . /
    
    +RUN mkdir -p /usr/share/grafana
    +COPY ./bin/* /usr/share/grafana/
    +COPY ./bin/grafana-server /usr/sbin/
    +
    +
     RUN apt-get update && \
            apt-get install -y libfontconfig && \
    -       curl -sL -o /usr/share/grafana/envtpl https://github.com/arschles/envtpl/releases/download/0.2.3/envtpl_linux_amd64 && \
    -       chmod +x /usr/share/grafana/envtpl && \
    -       curl -so /tmp/grafana.deb https://grafanarel.s3.amazonaws.com/builds/grafana_3.1.0-1468321182_amd64.deb && \
    -       dpkg -i /tmp/grafana.deb && \
    -       rm /tmp/grafana.deb && \
    -       rm /etc/grafana/grafana.ini && \
    -       chmod +x /usr/share/grafana/start-grafana && \
    -       chmod 644 /usr/share/grafana/grafana.ini.tpl && \
         # cleanup
         apt-get autoremove -y && \
         apt-get clean -y && \
    ```
    
    Then
    ```
    make docker-build
    docker tag IMG_ID quay.io/deis/grafana:v2.6.0
    ```

  * quay.io/deis/influxdb:v2.6.0
    ```
    cd /<source_root>/monitor/influxdb/
    mkdir -p rootfs/bin
    cp $GOPATH/bin/envtpl ./rootfs/bin
    ```
    
    Make changes to `./rootfs/Dokerfile`
    ```diff
    @@ -1,4 +1,4 @@
    -FROM quay.io/deis/base:v0.3.4
    +FROM quay.io/deis/base:v0.3.5
    
     RUN adduser --system \
            --shell /bin/bash \
    @@ -7,17 +7,17 @@ RUN adduser --system \
            --group \
            influxdb
    
    +COPY bin/* /home/influxdb
     COPY . /
    
    -RUN curl -SL -o /home/influxdb/envtpl https://github.com/arschles/envtpl/releases/download/0.2.3/envtpl_linux_amd64 \
    -       && chmod +x /home/influxdb/envtpl \
    -       && curl -SL -o /tmp/influxdb.deb https://dl.influxdata.com/influxdb/releases/influxdb_1.0.0_amd64.deb \
    -       && dpkg -i /tmp/influxdb.deb \
    -       && rm /tmp/influxdb.deb \
    +RUN apt-get update \
    +        && apt-get install -y influxdb \
            && mkdir -p /data \
            && chown influxdb:influxdb /data \
    -       && chown -R influxdb:influxdb /home/influxdb \
    -       && chmod +x /home/influxdb/start-influx
    +        && chown -R influxdb:influxdb /home/influxdb \
    +        && chmod +x /home/influxdb/start-influx \
    +        && apt-get clean \
    +        && apt-get autoremove
    
     VOLUME /data    
    ```
    
    Then 
    ```
    make docker-build
    docker tag IMG_ID quay.io/deis/influxdb:v2.6.0
    ```
  * quay.io/deis/telegraf:v2.6.0
    ```
    cd /<source_root>/monitor/telegraf
    mkdir -p rootfs/bin
    ```
    
    Build dependencies
    * Building `telegraf`
      ```
      go get github.com/influxdata/telegraf
      cd $GOPATH/src/github.com/influxdata/telegraf
      make
      cp $GOPATH/bin/telegraf /<source_root>/monitor/telegraf/rootfs/bin
      ```
    
    * Following the previous steps, you should have other dependencies
      ```
      cp /usr/bin/jq /<source_root>/monitor/telegraf/rootfs/bin
      cp $GOPATH/bin/envtpl /<source_root>/monitor/telegraf/rootfs/bin
      ```
    
    Make changes to `./rootfs/Dokerfile`
    ```diff
    @@ -1,17 +1,12 @@
    -FROM quay.io/deis/base:v0.3.4
    +FROM quay.io/deis/base:v0.3.5
    
     COPY . /
    +ADD ./bin/* /usr/bin/
    
    -RUN mkdir -p /usr/local/bin/ \
    +RUN mkdir -p /usr/local/bin/
       # This will come back once the kuberentes plugin is release in November
       # && curl -SL -o /tmp/telegraf.deb https://dl.influxdata.com/telegraf/releases/telegraf_1.0.0_amd64.deb \
       # && dpkg -i /tmp/telegraf.deb \
       # && rm /tmp/telegraf.deb \
    -  && curl -sSL -o /usr/bin/telegraf https://storage.googleapis.com/telegraf/telegraf \
    -  && chmod +x /usr/bin/telegraf \
    -       && curl -sSL -o /usr/bin/envtpl https://github.com/arschles/envtpl/releases/download/0.2.3/envtpl_linux_amd64 \
    -       && chmod +x /usr/bin/envtpl \
    -  && curl -Ls -o /usr/bin/jq https://github.com/stedolan/jq/releases/download/jq-1.5/jq-linux64 \
    -  && chmod +x /usr/bin/jq
    
     CMD ["/start-telegraf"]
    ```
    
    Then
    ```
    make docker-build
    docker tag IMG_ID quay.io/deis/telegraf:v2.6.0
    ```

8. quay.io/deis/dockerbuilder:v2.4.0
  ```
  git clone https://github.com/deis/dockerbuilder.git
  cd dockerbuilder
  git checkout v2.4.0
  mkdir -p rootfs/bin
  cp $GOPATH/src/github.com/deis/object-storage-cli/objstorage ./rootfs/bin
  ```
  
  Make changes to `./rootfs/Dockerfile`
  ```diff
  @@ -1,4 +1,4 @@
  -FROM quay.io/deis/base:v0.3.4
  +FROM quay.io/deis/base:v0.3.5
  
   RUN buildDeps='gcc git libffi-dev libssl-dev python-dev python-pip python-wheel python-setuptools'; \
       apt-get update && \
  @@ -30,7 +30,7 @@ RUN buildDeps='gcc git libffi-dev libssl-dev python-dev python-pip python-wheel
           /usr/lib/x86_64-linux-gnu/gconv/EBC* && \
       bash -c "mkdir -p /usr/share/man/man{1..8}"
  
  -ADD https://storage.googleapis.com/object-storage-cli/bb8e054/objstorage-bb8e054-linux-amd64 /bin/objstorage
  +ADD ./bin/objstorage /bin/objstorage
   RUN chmod +x /bin/objstorage
  ```
  
  Then
  ```
  make docker-build
  docker tag IMG_ID quay.io/deis/dockerbuilder:v2.4.0
  ```

9. quay.io/deis/router:v2.6.3
  ```
  git clone https://github.com/deis/router.git
  cd rounter
  git checkout v2.6.3
  ```
  
  Make changes to `./Makefile`
  ```diff
  @@ -12,7 +12,7 @@ REPO_PATH := github.com/deis/${SHORT_NAME}
  
   # The following variables describe the containerized development environment
   # and other build options
  -DEV_ENV_IMAGE := quay.io/deis/go-dev:0.17.0
  +DEV_ENV_IMAGE := quay.io/deis/go-dev:v0.21.0
   DEV_ENV_WORK_DIR := /go/src/${REPO_PATH}
   DEV_ENV_CMD := docker run --rm -v ${CURDIR}:${DEV_ENV_WORK_DIR} -w ${DEV_ENV_WORK_DIR} ${DEV_ENV_IMAGE}
   DEV_ENV_CMD_INT := docker run -it --rm -v ${CURDIR}:${DEV_ENV_WORK_DIR} -w ${DEV_ENV_WORK_DIR} ${DEV_ENV_IMAGE}
  @@ -52,9 +52,9 @@ docker-build: build check-docker
   # Builds the binary-- this should only be executed within the
   # containerized development environment.
   binary-build:
  -       GOOS=linux GOARCH=amd64 go build -o ${BINDIR}/${SHORT_NAME} -ldflags ${LDFLAGS} ${SHORT_NAME}.go
  +       GOOS=linux GOARCH=s390x go build -o ${BINDIR}/${SHORT_NAME} -ldflags ${LDFLAGS} ${SHORT_NAME}.go
          $(call check-static-binary,$(BINDIR)/${SHORT_NAME})
  -       ${UPX} ${BINDIR}/${SHORT_NAME}
  +#      ${UPX} ${BINDIR}/${SHORT_NAME}
  
   clean: check-docker
          docker rmi ${IMAGE}
  ```
  
  Make changes to `./rootfs/Dockerfile`
  ```diff
  @@ -1,4 +1,4 @@
  -FROM quay.io/deis/base:v0.3.4
  +FROM quay.io/deis/base:v0.3.5
  
   RUN adduser --system \
  ```
  
  Then
  ```
  make bootstrap
  make docker-build
  docker tag IMG_ID quay.io/deis/router:v2.6.3
  ```

10. deis/skydns:latest

  ```
  mkdir -p $GOPATH/src/github.com/skynetservices/
  cd $GOPATH/src/github.com/skynetservices/
  git clone https://github.com/skynetservices/skydns.git
  cd skydns
  git checkout 2.5.3a
  go build -v
  ```
  
  Make changes to `./Dockerfile`
  ```diff
  @@ -1,8 +1,6 @@
  -FROM alpine:latest
  +FROM s390x/ubuntu:16.04
   MAINTAINER Miek Gieben <miek@miek.nl> (@miekg)
  
  -RUN apk --update add bind-tools && rm -rf /var/cache/apk/*
  -
   ADD skydns skydns
  ```
  
  Then
  ```
  docker build -t deis/skydns .
  ```

11. deis/etcd:latest
  ```
  git clone https://github.com/deis/etcd.git
  cd etcd
  git checkout make_image
  ```
  
  Make changes to `./Makefile`
  ```diff
  @@ -4,10 +4,10 @@
   SHORT_NAME ?= etcd
  
   # Set these if they are not present in the environment.
  -export GOARCH ?= amd64
  +export GOARCH ?= s390x
   export GOOS ?= linux
   export MANIFESTS ?= ./manifests
  -export DEV_REGISTRY ?= "$(shell docker-machine ip deis):5000"
  +export DEV_REGISTRY ?= "$(shell docker-machine ip deis)"
   export DEIS_REGISTRY ?= ${DEV_REGISTRY}/
  
   # Non-optional environment variables
  @@ -19,7 +19,7 @@ BINDIR := rootfs/usr/local/bin
   VERSION ?= 0.0.1-$(shell date "+%Y%m%d%H%M%S")
   LDFLAGS := "-s -X main.version=${VERSION}"
   IMAGE_PREFIX ?= deis
  -IMAGE := ${DEIS_REGISTRY}/${IMAGE_PREFIX}/${SHORT_NAME}:${VERSION}
  +IMAGE := ${IMAGE_PREFIX}/${SHORT_NAME}:${VERSION}
   RC := ${MANIFESTS}/deis-${SHORT_NAME}-rc.json
   DISCOVERY_RC := ${MANIFESTS}/deis-${SHORT_NAME}-discovery-rc.json
  ```
  
  Make changes to `./rootfs/Dockerfile`
  ```diff
  @@ -1,12 +1,8 @@
  -FROM alpine:3.2
  +FROM s390x/ubuntu:16.04
  
   # Install etcd and etcdctl
  -RUN apk add --update-cache curl tar \
  -    && curl -sSL https://github.com/coreos/etcd/releases/download/v2.2.1/etcd-v2.2.1-linux-amd64.tar.gz \
  -    | tar -vxz -C /usr/local/bin --strip=1 etcd-v2.2.1-linux-amd64/etcd etcd-v2.2.1-linux-amd64/etcdctl \
  -    && chown root:root /usr/local/bin/etcd /usr/local/bin/etcdctl \
  -    && apk del --purge curl tar \
  -    && rm -rf /var/cache/apk/*
  +RUN apt-get update \
  +    && apt-get install -y etcd
  
   COPY . /
  ```
  
  Then 
  ```
  make bootstrap # note that this will fail but you can ignore the failure
  make docker-build
  docker tag IMG_ID deis/etcd:latest
  ```

12. quay.io/deis/postgres:v2.2.4
  ```
  git clone https://github.com/deis/postgres.git
  cd postgres
  git checkout v2.2.4
  ```
  
  Prepare a patch of `boringssl`
  * Get the source
    ```
    git clone git clone https://github.com/grpc/grpc.git
    cd grpc
    pip install -rrequirements.txt
    git submodule update --init
    ```
  
  * Make changes to `./third_party/boringssl/CMakeLists.txt`
    ```diff
    @@ -136,6 +136,8 @@ elseif (${CMAKE_SYSTEM_PROCESSOR} STREQUAL "armv7-a")
       set(ARCH "arm")
     elseif (${CMAKE_SYSTEM_PROCESSOR} STREQUAL "aarch64")
       set(ARCH "aarch64")
    +elseif (${CMAKE_SYSTEM_PROCESSOR} STREQUAL "s390x")
    +  set(ARCH "s390x")
     else()
       message(FATAL_ERROR "Unknown processor:" ${CMAKE_SYSTEM_PROCESSOR})
     endif()
    ```
    
  * Make changes to `./third_party/boringssl/include/openssl/base.h`
    ```diff
    @@ -79,7 +79,7 @@ extern "C" {
     #elif defined(__arm) || defined(__arm__) || defined(_M_ARM)
     #define OPENSSL_32_BIT
     #define OPENSSL_ARM
    -#elif defined(__PPC64__) || defined(__powerpc64__)
    +#elif defined(__PPC64__) || defined(__powerpc64__) || defined(__s390x__)
     #define OPENSSL_64_BIT
     #elif defined(__mips__) && !defined(__LP64__)
     #define OPENSSL_32_BIT
    ```
  
  * Copy the patch files
    ```
    mkdir -p /<source_root>/postgres/boringsslfix
    cp ./third_party/boringssl/CMakeLists.txt /<source_root>/postgres/boringsslfix
    cp ./third_party/boringssl/include/openssl/base.h /<source_root>/postgres/boringsslfix
    ```  
  
  Make changes to `./Dockerfile`
  ```diff
  @@ -1,8 +1,8 @@
   FROM quay.io/deis/base:v0.3.4
  
   ENV LANG=en_US.utf8 \
  -    PG_MAJOR=9.4 \
  -    PG_VERSION=9.4.9-1.pgdg16.04+1 \
  +    PG_MAJOR=9.5 \
  +    PG_VERSION=9.5.4 \
       PGDATA=/var/lib/postgresql/data
  
   # Set this separately from those above since it depends on one of them
  @@ -15,27 +15,39 @@ RUN adduser --system \
       --group \
       postgres
  
  +COPY boringsslfix/* /tmp/
  +
   RUN buildDeps='gcc git libffi-dev libssl-dev python-dev python-pip python-wheel' && \
       localedef -i en_US -c -f UTF-8 -A /etc/locale.alias en_US.UTF-8 && \
       export DEBIAN_FRONTEND=noninteractive && \
       apt-key adv --keyserver ha.pool.sks-keyservers.net --recv-keys B97B0AFCAA1A47F044F244A07FCC7D46ACCC4CF8 && \
  -    echo 'deb http://apt.postgresql.org/pub/repos/apt/ xenial-pgdg main' $PG_MAJOR > /etc/apt/sources.list.d/pgdg.list && \
       apt-get update && \
       apt-get install -y --no-install-recommends \
           $buildDeps \
  +        libreadline6 libreadline6-dev build-essential \
           gosu \
           lzop \
  -        postgresql-$PG_MAJOR=$PG_VERSION \
  -        postgresql-contrib-$PG_MAJOR=$PG_VERSION \
  +        wget \
  +        cmake \
           pv \
           python \
  -        postgresql-common \
           util-linux \
  +        postgresql \
  +        postgresql-contrib \
  +        postgresql-common \
           # swift package needs pkg_resources and setuptools
           python-pkg-resources \
           python-setuptools && \
       mkdir -p /run/postgresql && \
       chown -R postgres /run/postgresql && \
  +    pip install --upgrade pip && \
  +    git clone https://github.com/grpc/grpc.git && \
  +    cd grpc && \
  +    pip install -rrequirements.txt && \
  +    git submodule update --init && \
  +    cp /tmp/CMakeLists.txt third_party/boringssl/ && \
  +    cp /tmp/base.h third_party/boringssl/include/openssl/ && \
  +    GRPC_PYTHON_BUILD_WITH_CYTHON=1 pip install . && \
       pip install --disable-pip-version-check --no-cache-dir git+https://github.com/deis/wal-e.git@380821a6c4ea4f98a244680d7c6c5b04b8c694b3 \
                                                              google-gax===0.12.5 \
                                                              envdir && \
  ```
  
  
  Make changes to `./Makefile`
  ```diff
  @@ -12,7 +12,7 @@ SHELL_SCRIPTS = $(wildcard _scripts/*.sh) rootfs/bin/backup rootfs/bin/is_runnin
  
   # The following variables describe the containerized development environment
   # and other build options
  -DEV_ENV_IMAGE := quay.io/deis/go-dev:0.19.0
  +DEV_ENV_IMAGE := quay.io/deis/go-dev:v0.21.0
   DEV_ENV_WORK_DIR := /go/src/${REPO_PATH}
   DEV_ENV_CMD := docker run --rm -v ${CURDIR}:${DEV_ENV_WORK_DIR} -w ${DEV_ENV_WORK_DIR} ${DEV_ENV_IMAGE}
   DEV_ENV_CMD_INT := docker run -it --rm -v ${CURDIR}:${DEV_ENV_WORK_DIR} -w ${DEV_ENV_WORK_DIR} ${DEV_ENV_IMAGE}
  ```
  
  Then
  ```
  make docker-build
  docker tag IMG_ID quay.io/deis/postgres:v2.2.4
  ```

13. quay.io/deis/registry-proxy:v1.1.0
  ```
  git clone https://github.com/deis/registry-proxy.git
  cd registry-proxy
  git checkout v1.1.0
  ```
   
  Make changes to `./rootfs/Dockerfile`
  ```diff
  @@ -1,10 +1,16 @@
  -FROM nginx:1.11
  +FROM s390x/ubuntu:16.04
  
   RUN apt-get update \
  -       && apt-get install -y \
  -               curl \
  -               --no-install-recommends \
  -       && apt-get clean \
  +       && apt-get install --no-install-recommends --no-install-suggests -y \
  +        curl wget tar gcc make libpcre3-dev openssl libssl-dev \
  +        && cd /tmp \
  +        && wget http://nginx.org/download/nginx-1.11.0.tar.gz \
  +        && tar xvf nginx-1.11.0.tar.gz \
  +        && cd nginx-1.11.0 \
  +        && ./configure --prefix=/usr \
  +        && make \
  +        && make install \
  +        && apt-get clean \
          && rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* /usr/share/man /usr/share/doc
  
  COPY . /
  ```
   
  Then
  ```
  make docker-build
  docker tag IMG_ID quay.io/deis/registry-proxy:v1.1.0
  ```

14. quay.io/deis/redis:v2.2.2
  
  ```
  git clone https://github.com/deis/redis.git
  cd redis
  git checkout v2.2.2
  ```
  
  Make changes to `./Makefile`
  ```diff
  @@ -12,7 +12,7 @@ SHELL_SCRIPTS = $(wildcard _scripts/*.sh) rootfs/bin/boot
  
   # The following variables describe the containerized development environment
   # and other build options
  -DEV_ENV_IMAGE := quay.io/deis/go-dev:0.11.0
  +DEV_ENV_IMAGE := quay.io/deis/go-dev:v0.21.0
   DEV_ENV_WORK_DIR := /go/src/${REPO_PATH}
   DEV_ENV_CMD := docker run --rm -v ${CURDIR}:${DEV_ENV_WORK_DIR} -w ${DEV_ENV_WORK_DIR} ${DEV_ENV_IMAGE}
   DEV_ENV_CMD_INT := docker run -it --rm -v ${CURDIR}:${DEV_ENV_WORK_DIR} -w ${DEV_ENV_WORK_DIR} ${DEV_ENV_IMAGE}
  ```
  
  Make changes to `./rootfs/Dockerfile`
  ```diff 
  @@ -1,4 +1,4 @@
  -FROM quay.io/deis/base:v0.3.4
  +FROM quay.io/deis/base:v0.3.5
  
   COPY . /
  ```
  
  Then
  ```
  make docker-build
  docker tag IMG_ID quay.io/deis/redis:v2.2.2
  ```

15. quay.io/deis/nsq:v2.2.3
  ```
  git clone https://github.com/deis/nsq.git
  cd nsq
  git checkout v2.2.3
  mkdir -p rootfs/bin
  ```
  
  Build `nsq`
  ```
  mkdir -p $GOPATH/src/github.com/nsqio
  cd $GOPATH/src/github.com/nsqio
  git clone https://github.com/nsqio/nsq.git
  cd nsq
  make install
  cp build/*nsq* /<source_root>/nsq/rootfs/bin
  ```
  
  Make chages to `./rootfs/Dockerfile`
  ```diff
  @@ -1,17 +1,18 @@
   FROM quay.io/deis/base:v0.3.5
  
  +COPY ./bin/*nsq* /bin/
  +
   RUN adduser --system \
         --shell /bin/bash \
         --disabled-password \
         --home /opt/nsq \
         --group \
         nsq \
  -    && curl -Ls https://github.com/stedolan/jq/releases/download/jq-1.5/jq-linux64 > /usr/bin/jq \
  -    && chmod +x /usr/bin/jq \
  -    && curl -s https://s3.amazonaws.com/bitly-downloads/nsq/nsq-0.3.8.linux-amd64.go1.6.2.tar.gz | tar xz \
  -    && mv /nsq-0.3.8.linux-amd64.go1.6.2/bin/* /bin \
  -    && rm -r /nsq-0.3.8.linux-amd64.go1.6.2 \
  -    && mkdir /opt/nsq/data
  +
  +    && mkdir /opt/nsq/data \
  +    && apt-get update \
  +    && apt-get install -y jq \
  +    && apt-get clean
  
   COPY . /
   RUN chown -R nsq:nsq /opt/nsq
  ```
  
  Then
  ```
  make docker-build
  docker tag IMG_ID quay.io/deis/nsq:v2.2.3
  ```

16. quay.io/goswagger/swagger:0.5.0
  ```
  git clone https://github.com/go-swagger/go-swagger.git
  cd go-swagger
  git checkout 0.5.0
  mkdir bin
  ```
  
  Build `swagger`
  ```
  go get -u github.com/go-swagger/go-swagger/cmd/swagger
  cp /GOPATH/bin/swagger ./bin/
  ```
  
  Make changes to `./Dockerfile`
  ```diff
  @@ -1,8 +1,9 @@
  -FROM alpine
  +FROM s390x/ubuntu:16.04
   MAINTAINER go-swagger <ivan+goswagger@flanders.co.nz>
  
  -RUN apk --update add ca-certificates shared-mime-info
  +RUN apt-get update &&\
  +  apt-get install -y ca-certificates shared-mime-info git
  
  -ADD ./dist/swagger /usr/bin/swagger
  +ADD ./bin/swagger /usr/bin/swagger
  
   ENTRYPOINT ["/usr/bin/swagger"]
  ```
  
  Then
  ```
  docker build -t quay.io/goswagger/swagger:0.5.0 .
  ```

17. quay.io/deis/workflow-manager:v2.4.2

  Note that you should have built `quay.io/goswagger/swagger:0.5.0` first as the previous step.
  ```
  git clone https://github.com/deis/workflow-manager.git
  cd workflow-manager
  git checkout v2.4.2
  ```

  Make changes to `./Makefile`
  ```diff
  @@ -2,7 +2,7 @@ SHORT_NAME := workflow-manager
  
   include versioning.mk
  
  -DEV_ENV_IMAGE := quay.io/deis/go-dev:0.17.0
  +DEV_ENV_IMAGE := quay.io/deis/go-dev:v0.21.0
   SWAGGER_IMAGE := quay.io/goswagger/swagger:0.5.0
   DEV_ENV_WORK_DIR := /go/src/github.com/deis/${SHORT_NAME}
   DEV_ENV_CMD := docker run --rm -v ${CURDIR}:${DEV_ENV_WORK_DIR} -w ${DEV_ENV_WORK_DIR} ${DEV_ENV_IMAGE}
  ```
  
  Then
  ```
  make bootstrap
  make docker-build
  docker tag IMG_ID quay.io/deis/workflow-manager:v2.4.2
  ```

18. quay.io/deis/logger:v2.3.1
  ```
  git clone https://github.com/deis/logger.git
  cd logger
  git checkout v2.3.1
  ```
  
  Make changes to `./Makefile`
  ```diff
  @@ -13,7 +13,7 @@ REPO_PATH = github.com/deis/logger
  
   # The following variables describe the containerized development environment
   # and other build options
  -DEV_ENV_IMAGE := quay.io/deis/go-dev:0.17.0
  +DEV_ENV_IMAGE := quay.io/deis/go-dev:v0.21.0
   DEV_ENV_WORK_DIR := /go/src/${REPO_PATH}
   DEV_ENV_OPTS := --rm -v ${CURDIR}:${DEV_ENV_WORK_DIR} -w ${DEV_ENV_WORK_DIR}
   DEV_ENV_CMD := docker run ${DEV_ENV_OPTS} ${DEV_ENV_IMAGE}
  @@ -50,7 +50,7 @@ bootstrap: check-docker
  
   # This is so you can build the binary without using docker
   build-binary:
  -       GOOS=linux GOARCH=amd64 go build -ldflags ${LDFLAGS} -o $(BINARY_DEST_DIR)/logger .
  +       GOOS=linux GOARCH=s390x go build -ldflags ${LDFLAGS} -o $(BINARY_DEST_DIR)/logger .
  
   build: docker-build
  ```
  
  Make changes to `./rootfs/Dockerfile`
  ```diff
  @@ -1,4 +1,4 @@
  -FROM quay.io/deis/base:v0.3.4
  +FROM quay.io/deis/base:v0.3.5
  
   # Add logger user and group
  ```
  
  Then
  ```
  make bootstrap
  make build
  docker tag IMG_ID quay.io/deis/logger:v2.3.1
  ```

19. quay.io/deis/fluentd:v2.4.1
  ```
  git clone https://github.com/deis/fluentd.git
  cd fluentd
  git checkout v2.4.1
  ```
  
  Make changes to `./rootfs/Dockerfile`
  ```diff
  @@ -1,4 +1,4 @@
  -FROM quay.io/deis/base:v0.3.4
  +FROM quay.io/deis/base:v0.3.5
  
   COPY . /
  ```
  
  Then
  ```
  make docker-build
  docker tag IMG_ID quay.io/deis/fluentd:v2.4.1
  ```

20. quay.io/deis/minio:v2.3.1
  ```
  git clone https://github.com/deis/minio.git
  cd minio
  git checkout v2.3.1
  mkdir -p rootfs/bin
  ```
  
  Build `minio`
  ```
  mkdir -p $GOPATH/src/github.com/minio
  cd $GOPATH/src/github.com/mini
  git clone https://github.com/minio/minio.git
  cd minio
  ```
    
  * Make changes to `./Makefile`
    ```diff
    @@ -20,11 +20,15 @@ else
     ifeq ($(CPU), amd64)
       HOST := $(HOST)64
     else
    +ifeq ($(CPU), s390x)
    +  HOST := $(HOST)64
    +else
     ifeq ($(CPU), i686)
       HOST := $(HOST)32
     endif
     endif
     endif
    +endif
    
    
     #############################################
    @@ -67,7 +71,7 @@ getdeps: checks
            @echo "Installing misspell:" && go get -u github.com/client9/misspell/cmd/misspell
            @echo "Installing ineffassign:" && go get -u github.com/gordonklaus/ineffassign
    
    -verifiers: vet fmt lint cyclo spelling
    +verifiers: fmt lint cyclo spelling
    
     vet:
            @echo "Running $@:"
    ```
    
  * Make changes to `./buildscripts/checkdeps.sh`
    ```diff
    @@ -84,13 +84,13 @@ check_minimum_version() {
    
     assert_is_supported_arch() {
         case "${ARCH}" in
    -        x86_64 | amd64 | aarch64 | arm* )
    +        x86_64 | amd64 | aarch64 | s390x | arm* )
                 return
                 ;;
             *)
                 echo "ERROR"
                 echo "Arch '${ARCH}' not supported."
    -            echo "Supported Arch: [x86_64, amd64, aarch64, arm*]"
    +            echo "Supported Arch: [x86_64, amd64, aarch64, s390x, arm*]"
                 exit 1
         esac
     }
    ```
    
  * Make changes to `./vendor/github.com/minio/sha256-simd/cpuid.go`
    ```diff
    @@ -23,33 +23,19 @@ var armSha = haveArmSha()
    
     // haveAVX returns true when there is AVX support
     func haveAVX() bool {
    -       _, _, c, _ := cpuid(1)
    -
    -       // Check XGETBV, OXSAVE and AVX bits
    -       if c&(1<<26) != 0 && c&(1<<27) != 0 && c&(1<<28) != 0 {
    -               // Check for OS support
    -               eax, _ := xgetbv(0)
    -               return (eax & 0x6) == 0x6
    -       }
            return false
     }
    
     // haveAVX2 returns true when there is AVX2 support
     func haveAVX2() bool {
    -       mfi, _, _, _ := cpuid(0)
    -
    -       // Check AVX2, AVX2 requires OS support, but BMI1/2 don't.
    -       if mfi >= 7 && haveAVX() {
    -               _, ebx, _, _ := cpuidex(7, 0)
    -               return (ebx & 0x00000020) != 0
    -       }
            return false
     }
    
     // haveSSSE3 returns true when there is SSSE3 support
     func haveSSSE3() bool {
    +       return false
    +}
    
    -       _, _, c, _ := cpuid(1)
    -
    -       return (c & 0x00000200) != 0
    +func haveArmSha() bool {
    +       return false
     }
    ```
    
  * Make changes to `./vendor/github.com/minio/sha256-simd/sha256.go`
    ```diff
    @@ -70,13 +70,9 @@ func block(dig *digest, p []byte) {
            }
            switch !is386bit && !isARM {
            case avx2:
    -               blockAvx2Go(dig, p)
            case avx:
    -               blockAvxGo(dig, p)
            case ssse3:
    -               blockSsseGo(dig, p)
            case armSha:
    -               blockArmGo(dig, p)
            default:
                    blockGeneric(dig, p)
            }
    ```
    
  * Then
    ```
    make install
    ```
  
  Then 
  ```
  go get -u github.com/minio/mc
  cd /<source_root>/minio
  cp $GOPATH/bin/{minio,mc} rootfs/bin
  ```
  
  Make changes to `./Makefile`
  ```diff
  @@ -2,14 +2,14 @@ SHORT_NAME := minio
  
   # dockerized development environment variables
   REPO_PATH := github.com/deis/${SHORT_NAME}
  -DEV_ENV_IMAGE := quay.io/deis/go-dev:0.17.0
  +DEV_ENV_IMAGE := quay.io/deis/go-dev:v0.21.0
   DEV_ENV_WORK_DIR := /go/src/${REPO_PATH}
   DEV_ENV_PREFIX := docker run --rm -v ${CURDIR}:${DEV_ENV_WORK_DIR} -w ${DEV_ENV_WORK_DIR}
   DEV_ENV_CMD := ${DEV_ENV_PREFIX} ${DEV_ENV_IMAGE}
  
   LDFLAGS := "-s -X main.version=${VERSION}"
   BINDIR := ./rootfs/bin
  -DEV_REGISTRY ?= $(docker-machine ip deis):5000
  +DEV_REGISTRY ?= $(docker-machine ip deis)
   DEIS_REGISTRY ?= ${DEV_REGISTRY}
  
   IMAGE_PREFIX ?= deis
  ```
  
  Make changes to `./rootfs/Dockerfile`
  ```diff
  @@ -1,4 +1,4 @@
  -FROM quay.io/deis/base:v0.3.4
  +FROM quay.io/deis/base:v0.3.5
  
   RUN adduser --system \
          --shell /bin/bash \
  @@ -9,12 +9,10 @@ RUN adduser --system \
  
   COPY . /
  
  -RUN curl -f -SL https://dl.minio.io/client/mc/release/linux-amd64/archive/mc.OFFICIAL.2015-09-05T23-43-46Z -o /usr/bin/mc \
  -       && chmod 755 /usr/bin/mc \
  -       && mkdir /home/minio/.minio \
  -       && chown minio:minio /home/minio/.minio
  -ADD https://storage.googleapis.com/minio-mirror/linux-amd64/minio-2016-06-03T19-32-05Z /bin/minio
  -RUN chmod 755 /bin/minio
  +COPY bin/minio /bin/
  +COPY bin/mc /usr/bin/
  +RUN mkdir /home/minio/.minio \
  +    && chown minio:minio /home/minio/.minio
  
   USER minio
  ```
  
  Then
  ```
  make bootstrap
  make docker-build
  docker tag IMG_ID quay.io/deis/minio:v2.3.1
  ```

21. quay.io/deis/controller:v2.7.0
  ```
  git clone https://github.com/deis/controller.git
  cd controller
  git checkout v2.7.0
  ```
  
  Make changes to `./rootfs/Dockerfile`
  ```diff
  @@ -1,4 +1,4 @@
  -FROM quay.io/deis/base:v0.3.4
  +FROM quay.io/deis/base:v0.3.5
  
   RUN adduser --system \
          --shell /bin/bash \
  ```
  
  Then
  ```
  make build
  docker tag IMG_ID quay.io/deis/controller:v2.7.0
  ```

22. quay.io/deis/registry:v2.2.2
  ```
  git clone https://github.com/deis/registry.git
  cd registry
  git checkout v2.2.2
  ```
  
  Make changes to `./Makefile`
  ```diff
  @@ -11,7 +11,7 @@ REPO_PATH = github.com/deis/registry
  
   # The following variables describe the containerized development environment
   # and other build options
  -DEV_ENV_IMAGE := quay.io/deis/go-dev:0.17.0
  +DEV_ENV_IMAGE := quay.io/deis/go-dev:v0.21.0
   DEV_ENV_WORK_DIR := /go/src/${REPO_PATH}
   DEV_ENV_PREFIX := docker run --rm -v ${CURDIR}:${DEV_ENV_WORK_DIR} -w ${DEV_ENV_WORK_DIR}
   DEV_ENV_CMD := ${DEV_ENV_PREFIX} ${DEV_ENV_IMAGE}
  @@ -50,7 +50,7 @@ docker-push: check-docker
   build-binary:
          ${DEV_ENV_CMD} go build -ldflags ${LDFLAGS} -o $(BINDIR)/${SHORT_NAME} main.go
          $(call check-static-binary,$(BINDIR)/${SHORT_NAME})
  -       ${DEV_ENV_CMD} upx -9 --brute $(BINDIR)/${SHORT_NAME}
  +#      ${DEV_ENV_CMD} upx -9 --brute $(BINDIR)/${SHORT_NAME}
  
   # Deploy is a Kubernetes-oriented target
  ```
  
  Make changes to `./rootfs/Dockerfile`
  ```diff
  @@ -1,4 +1,4 @@
  -FROM quay.io/deis/base:v0.3.4
  +FROM quay.io/deis/base:v0.3.5
  
   COPY . /
  ```
  
  Then 
  ```
  make docker-build
  docker tag IMG_TAG quay.io/deis/registry:v2.2.2
  ```

## Step 2. Build and install Helm Classic
```
git clone https://github.com/helm/helm-classic.git
cd helm-classic
git checkout 0.8.1
make bootstrap
make build
```

## Step 3. Build and install Deis Workflow CLI
```
git clone https://github.com/deis/workflow-cli
cd workflow-cli
git checkout v2.10.0
```

Make changes to `./Dockerfile`
```diff
@@ -1,13 +1,12 @@
 FROM quay.io/deis/go-dev:v0.21.0
 # This Dockerfile is used to bundle the source and all dependencies into an image for testing.

-RUN echo "deb http://packages.cloud.google.com/apt cloud-sdk-jessie main" \
-  | tee /etc/apt/sources.list.d/google-cloud-sdk.list \
-  && curl https://packages.cloud.google.com/apt/doc/apt-key.gpg \
-  | apt-key add - \
-  && apt-get update \
-  && apt-get install -y google-cloud-sdk \
-  --no-install-recommends \
+RUN \
+  apt-get update \
+  && apt-get install -y wget \
+  && wget http://launchpadlibrarian.net/264018750/google-cloud-sdk_111.0.0-0ubuntu1~16.04.0_all.deb \
+  && dpkg -i google-cloud-sdk_111.0.0-0ubuntu1~16.04.0_all.deb \
+  && rm -rf google-cloud-sdk_111.0.0-0ubuntu1~16.04.0_all.deb \
   && rm -rf /var/lib/apt/lists/*

 ENV CGO_ENABLED=0
```

Make changes to `./Makefile`
```diff
@@ -17,7 +17,7 @@ IMAGE_PREFIX ?= deisci
 IMAGE := ${REGISTRY}${IMAGE_PREFIX}/workflow-cli-dev:${REVISION}

 BUILD_OS ?=linux darwin windows
-BUILD_ARCH ?=amd64 386
+BUILD_ARCH ?=amd64 386 s390x

 DIST_DIR ?= _dist
```

Then
```
make build
```

## Step 4. Install Deis Workflow Helmc charts
This will install Deis Workflow v2 on exisitng Kubernetes cluster. Ensure your Kubernets cluster is up and running prior to executing this step

__Note__ Deis proxy registry does not work for some reason therefore you need to do the following: https://github.com/deis/registry/issues/64#issuecomment-254916941
```
git clone https://github.com/deis/charts
cd charts
curl https://gist.githubusercontent.com/bacongobbler/0b5f2c4fe6f067ddb775d53d635cc74d/raw/992a95edb8430ebcddba526fb1c48d9d0fcc1166/remove-registry-proxy.patch | git apply -
kubectl delete namespace deis
# also delete any app namespaces so you have a fresh cluster
rm -rf ~/.helmc/workspace/charts/workflow-v2.7.0
cp -r workflow-v2.7.0 ~/.helmc/workspace/charts/
helmc generate workflow-v2.7.0
sed -i -- 's/LoadBalancer/NodePort/g' ~/.helmc/workspace/charts/workflow-v2.7.0/manifests/deis-router-service.yaml
helmc install workflow-v2.7.0
```

__Note__ When starting Kubernetes services, ensure authentication is implemented and dns is set properly. Assume you have built and install Kubernetes following https://github.com/linux-on-ibm-z/docs/wiki/Building-Kubernetes. To build the certificate,
```
git clone https://github.com/kubernetes/contrib.git
cd contrib/ansible/roles/kubernetes/files
./make-ca-cert_contirb.sh <Your_IP> IP:<Your_IP>,IP:10.0.0.1,DNS:kubernetes,DNS:kubernetes.default,DNS:kubernetes.default.svc,DNS:kubernetes.default.svc.cluster.local
```

Then your certificate and key files will be in `/srv/kubernetes`. Then start the Kubernetes services as follows:
```
etcd --addr=127.0.0.1:4001 --bind-addr=0.0.0.0:4001 --data-dir=/var/etcd/data &

hyperkube apiserver --portal_net=10.0.0.1/24 --address=0.0.0.0 --insecure-bind-address=0.0.0.0 --etcd_servers=http://127.0.0.1:4001  --v=2 --admission-control=NamespaceLifecycle,LimitRanger,ServiceAccount,ResourceQuota --tls-private-key-file=/srv/kubernetes/server.key --client-ca-file=/srv/kubernetes/ca.crt --tls-cert-file=/srv/kubernetes/server.crt &
hyperkube kubelet --root-dir=/var/data/kubelet --hostname-override="127.0.0.1" --address="0.0.0.0" --api-servers=http://localhost:8080 --cluster-dns=10.0.0.10 --cluster-domain=kube.local &
hyperkube controller-manager --master=127.0.0.1:8080 --v=2 --root-ca-file=/srv/kubernetes/ca.crt --service-account-private-key-file=/srv/kubernetes/server.key &
hyperkube scheduler --master=127.0.0.1:8080 --v=2 &
hyperkube proxy --master=http://127.0.0.1:8080 --v=2 &
```

## Post install steps
### Ensure all Deis pods are running
```
$kubectl get pods --namespace=deis
NAMESPACE        NAME                                     READY     STATUS    RESTARTS   AGE
deis             deis-builder-371419795-2lg33             1/1       Running   0          2h
deis             deis-controller-2097356857-4f8be         1/1       Running   1          2h
deis             deis-database-2346481533-p5zyh           1/1       Running   1          2h
deis             deis-logger-1750174080-topah             1/1       Running   2          2h
deis             deis-logger-fluentd-j7iv5                1/1       Running   1          2h
deis             deis-logger-redis-4282343581-hyejt       1/1       Running   1          2h
deis             deis-minio-4284334528-e3sbz              1/1       Running   1          2h
deis             deis-monitor-grafana-947410455-xvrof     1/1       Running   1          2h
deis             deis-monitor-influxdb-802438432-eiiz1    1/1       Running   1          2h
deis             deis-nsqd-2528936859-luh3k               1/1       Running   2          2h
deis             deis-registry-4098254024-2wgsg           1/1       Running   6          2h
deis             deis-router-1833288991-2ju3d             1/1       Running   1          2h
deis             deis-workflow-manager-3131272911-grynf   1/1       Running   1          2h
```

## Optional

### Deploy a Docker application in Deis Workflow

Start a private Docker registry, for example,
```
docker run -d -p 5000:5000 --name registry deisregistry
```
Push your Docker application to private registry, for example,
```
docker tag 81b85fa7ebc9 localhost:5000/tomcat
docker push localhost:5000/tomcat
``` 
Register and create your application in Deis
```
deis register http://deis.<your node IP>.nip.io
deis create my-deis-tomcat --no-remote
deis pull localhost:5000/tomcat:latest -a my-deis-tomcat
```

If your application is deployed successfully you can access it from your browser, for example, `http://my-deis-tomcat.<your node IP>.nip.io/`.

### Deploy your Dockerfile application in Deis Workflow

Generate key if not already present: 
```
ssh-keygen -t rsa
```

Add key to Deis: 
```
deis keys:add
```

Clone your repository containing Dockerfile, for example, 
```
git clone https://github.com/deis/helloworld.git
cd helloworld
```

Create you application: 
```
deis create
```

Push your application to Deis: 
```
git push deis master
```

If application is deployed successfully you can access it from your browser, for example, `http://truthy-earrings.<your node IP>.nip.io/`.
	
### Deploy your Buildpack application in Deis Workflow

__Note__ Make sure you have built [s390x compatible buildpacks](https://github.com/linux-on-ibm-z/docs/wiki/Building-Deis-Buildpacks) before attempting to deploy buildpack related applications

Generate key if not already present: 
```
ssh-keygen -t rsa
```

Add key to Deis: 
```
deis keys:add
```

Clone your repository containing Nodejs application:, for example,  `https://github.com/<your user name>/test-node.git` 
```
cd test-node
deis create test-node
deis config:set BUILDPACK_URL=https://github.com/<your user name>/nodejs-buildpack -a test-node
git push deis master
```

If application is deployed successfully you can access it from your browser, for example, `http://test-node.<your node IP>.nip.io/`.


## Reference
https://github.com/deis/workflow