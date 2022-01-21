# Building Strimzi Kafka Operator

**Note:** This package uses Log4j. Please see details [here](https://strimzi.io/blog/2021/12/14/strimzi-and-log4shell/), for the updates on security vulnerabilities.

The instructions provided below specify the steps to build or install Strimzi Kafka Operator 0.27.1 on Linux on IBM Z for following distributions:

* RHEL (7.8, 7.9, 8.2, 8.4, 8.5)
* SLES (12 SP5, 15 SP3)
* Ubuntu (18.04, 20.04, 21.04, 21.10)

## _**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified_
* _Directory `/<source root>/` and `/<s390x_jni_jar_dir>/` will be referred to in these instructions, these are temporary writable directories anywhere you'd like to place them_

## Step 1: Build and Deploy Strimzi Kafka Operator

### Step 1.1: Build environment set up

* Set environment variables:

`DOCKERHUB_USER` and `DOCKERHUB_PASS` environment variables should be set to your username and password (token) on Docker Hub, since Docker has set pull rate limits for anonymous users.

  ```bash
  export DOCKERHUB_USER=your_username_on_dockerhub  #username on docker.io
  export DOCKERHUB_PASS=your_password_on_dockerhub  #password on docker.io
  ```

If you want the built strimzi docker images to be pushed onto a specified docker registry automatically, `DOCKER_REGISTRY` and `DOCKER_ORG` environment variables should be set to the docker registry URL (and port) and username on that registry. `REGISTRY_PASS` environment variable should also be set to the password on that Docker Registry for `DOCKER_ORG` if the registry requires authentication.

  ```bash
  export DOCKER_REGISTRY=docker_registry_name       #defaults to docker.io if unset
  export DOCKER_ORG=your_organization_name          #username (organization name) on DOCKER_REGISTRY
  export REGISTRY_PASS=your_password_on_registry    #password (if needed) on DOCKER_REGISTRY
  ```

* Ensure the current user belongs to group `docker`:

Use the below command to add group `docker` if it does not exist:
  ```bash
  sudo groupadd docker
  ```
Use the below command to add current user to group `docker` if it has not been done:
  ```bash
  sudo usermod -aG docker $USER && newgrp docker
  ```

### Step 1.2: Build using script

If you want to build Strimzi Kafka Operator using manual steps, go to Step 1.3.

Use the following commands to build Strimzi Kafka Operator using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/strimzi-kafka-operator). Please make sure you have wget installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/strimzi-kafka-operator/0.27.1/build_strimzi.sh
# Build Strimzi Kafka Operator
bash build_strimzi.sh [Provide -p option if the built docker images should be pushed onto a specified registry, provide -i option if you are using an insecure private docker registry, provide -s option if you want to build system tests dependencies as well, provide -h option to check usage]
```

If the build completes successfully, go to STEP 3. In case of error, check `logs` for more details or go to STEP 1.3 to follow manual build steps.

### Step 1.3: Install the dependencies

* Set environment variables:

  ```bash
  export SOURCE_ROOT=/<source_root>/
  export PREFIX=/usr/local
  export PATCH_URL=https://github.com/linux-on-ibm-z/scripts/tree/master/strimzi-kafka-operator/0.27.1/patch
  export CURPATH=$PATH
  export S390X_JNI_JAR_DIR=/<s390x_jni_jar_dir>/
  ```

* RHEL (7.8, 7.9)

  ```bash
  sudo yum install -y yum-utils
  sudo yum-config-manager --add-repo https://download.docker.com/linux/rhel/docker-ce.repo
  sudo yum-config-manager --enable docker-ce-stable
  sudo yum install -y git make autoconf gcc gcc-c++ docker-ce tar wget patch curl conntrack ruby bison flex openssl-devel libyaml-devel libffi-devel readline-devel zlib-devel gdbm-devel ncurses-devel tcl-devel tk-devel snappy-devel bzip2 bzip2-devel lz4-devel unzip python3 perl libarchive gzip file procps diffutils
  ```

* RHEL (8.2, 8.4, 8.5)

  ```bash
  sudo yum remove -y podman buildah
  sudo yum install -y yum-utils
  sudo yum-config-manager --add-repo https://download.docker.com/linux/rhel/docker-ce.repo
  sudo yum install -y git make cmake gcc gcc-c++ ghc ghc-Cabal ghc-Cabal-devel zlib-devel docker-ce docker-ce-cli containerd.io tar wget patch maven ruby curl openssl-devel conntrack hostname unzip procps snappy snappy-devel binutils bzip2 bzip2-devel lz4-devel libzstd-devel libasan python3 unzip which libarchive diffutils gzip file perl
  ```

* SLES (12 SP5)

  ```bash
  sudo zypper install -y git gcc7 gcc7-c++ make autoconf tar wget patch curl which zip unzip ruby conntrack-tools ghc cabal-install docker-20.10.6_ce-98.66.1 bison flex libopenssl-devel readline-devel gdbm-devel gawk libsnappy1 snappy-devel libz1 zlib-devel bzip2 libbz2-devel liblz4-devel libzstd-devel python3 perl diffutils gzip file procps
  update-alternatives --install /usr/bin/cc cc /usr/bin/gcc-7 40
  update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-7 40
  update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-7 40
  update-alternatives --install /usr/bin/c++ c++ /usr/bin/g++-7 40
  ```

* SLES (15 SP3)

  ```bash
  sudo zypper install -y git gcc gcc-c++ make cmake tar wget patch curl which zip unzip ruby conntrack-tools libatomic1 docker-20.10.6_ce-6.49.3 libopenssl-devel libsnappy1 snappy-devel libz1 zlib-devel bzip2 libbz2-devel liblz4-devel libzstd-devel python3 perl diffutils awk gzip file procps
  ```

* Ubuntu (18.04)
  ```bash
  sudo apt-get update
  sudo DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends tzdata
  sudo apt-get install -y git make cmake gcc-8 g++-8 docker.io tar wget patch ruby curl conntrack cabal-install openssl libsnappy-dev zlib1g-dev libbz2-dev liblz4-dev libzstd-dev libarchive-dev diffutils gzip file procps python3 perl
  update-alternatives --install /usr/bin/cc cc /usr/bin/gcc-8 40
  update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-8 40
  update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-8 40
  update-alternatives --install /usr/bin/c++ c++ /usr/bin/g++-8 40
  ```

* Ubuntu (20.04, 21.04, 21.10)
  ```bash
  sudo apt-get update
  sudo DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends tzdata
  sudo apt-get install -y apt-utils
  sudo apt-get install -y git make cmake gcc-8 g++-8 docker.io tar wget patch ruby curl conntrack shellcheck openssl libsnappy-dev zlib1g-dev libbz2-dev liblz4-dev libzstd-dev libarchive-dev diffutils gzip file procps python3 perl
  update-alternatives --install /usr/bin/cc cc /usr/bin/gcc-8 40
  update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-8 40
  update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-8 40
  update-alternatives --install /usr/bin/c++ c++ /usr/bin/g++-8 40
  ```

### Step 1.4: Build Ruby 2.5.9 (Only on RHEL 7.x and SLES 12 SP5)
  ```bash
    cd $SOURCE_ROOT
    wget https://github.com/ruby/ruby/archive/refs/tags/v2_5_9.tar.gz
    tar xvf v2_5_9.tar.gz
    cd ruby-2_5_9
    autoconf
    ./configure --prefix=$PREFIX
    make
    sudo make install

    sudo mv /usr/bin/ruby /usr/bin/ruby.old  (if /usr/bin/ruby exists)
    sudo mv /usr/bin/gem /usr/bin/gem.old    (if /usr/bin/gem exists)

    sudo update-alternatives --install /usr/bin/ruby ruby /usr/local/bin/ruby 40
    sudo update-alternatives --install /usr/bin/gem gem /usr/local/bin/gem 40
  ```
### Step 1.5: Build GCC 7.3.0 (Only on RHEL 7.x)
  ```bash
    cd $SOURCE_ROOT
    url=http://ftp.mirrorservice.org/sites/sourceware.org/pub/gcc/releases/gcc-7.3.0/gcc-7.3.0.tar.gz
    curl -sSL $url | tar xzf -

    cd gcc-7.3.0
    ./contrib/download_prerequisites
    mkdir build-gcc; cd build-gcc
    ../configure --enable-languages=c,c++ --disable-multilib
    make -j$(nproc)
    sudo make install

    sudo update-alternatives --install /usr/bin/cc cc /usr/local/bin/gcc 40
  ```
### Step 1.6: Build OpenSSL and set up environment variables (Only on RHEL 7.x and SLES 12 SP5)
  ```bash
    cd $SOURCE_ROOT
    wget https://www.openssl.org/source/old/1.1.1/openssl-1.1.1g.tar.gz
    tar xvf openssl-1.1.1g.tar.gz
    cd openssl-1.1.1g
    ./config --prefix=${PREFIX}
    make
    sudo make install

    sudo mkdir -p /usr/local/etc/openssl
    cd /usr/local/etc/openssl
    sudo wget https://curl.se/ca/cacert.pem

    PATH=${PREFIX}/bin${PATH:+:${PATH}}
    export PATH
    PKG_CONFIG_PATH=${PREFIX}/lib/pkgconfig:${PREFIX}/lib64/pkgconfig${PKG_CONFIG_PATH:+:${PKG_CONFIG_PATH}}
    export PKG_CONFIG_PATH
    LD_LIBRARY_PATH=${PREFIX}/lib:${PREFIX}/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
    export LD_LIBRARY_PATH
    LD_RUN_PATH=${PREFIX}/lib:${PREFIX}/lib64${LD_RUN_PATH:+:${LD_RUN_PATH}}
    export LD_RUN_PATH
    export SSL_CERT_FILE=/usr/local/etc/openssl/cacert.pem
  ```
### Step 1.7: Build Cmake (Only on RHEL 7.x and SLES 12 SP5)
  ```bash
    cd $SOURCE_ROOT
    ver=3.21.2
    URL=https://github.com/Kitware/CMake/releases/download/v${ver}/cmake-${ver}.tar.gz
    curl -sSL $URL | tar xzf - || error "cmake $ver"
    cd cmake-${ver}
    ./bootstrap
    make
    sudo make install
  ```

### Step 1.8: Build Zstd (Only on RHEL 7.x)
  ```bash
    cd $SOURCE_ROOT
    ver=1.4.9
    URL=https://github.com/facebook/zstd/releases/download/v${ver}/zstd-${ver}.tar.gz
    curl -sSL $URL | tar xzf - || error "zstd $ver"
    cd zstd-${ver}/lib
    make
    sudo make install
  ```
### Step 1.9: Build rocksdbjni-5.18.4.jar and rocksdbjni-6.19.3.jar locally
* Install AdoptOpenJDK8 + OpenJ9 with Large heap
  ```bash
  cd $SOURCE_ROOT
  wget https://github.com/AdoptOpenJDK/openjdk8-binaries/releases/download/jdk8u282-b08_openj9-0.24.0/OpenJDK8U-jdk_s390x_linux_openj9_linuxXL_8u282b08_openj9-0.24.0.tar.gz
  sudo tar zxf OpenJDK8U-jdk_s390x_linux_openj9_linuxXL_8u282b08_openj9-0.24.0.tar.gz -C /opt/
  export JAVA_HOME=/opt/jdk8u282-b08
  export PATH=$JAVA_HOME/bin:$CURPATH
  ```
* Build and Create rocksdbjni-5.18.4.jar for s390x
  ```bash
  cd $SOURCE_ROOT
  git clone https://github.com/facebook/rocksdb.git
  cp -r rocksdb rocksdb-5 && cd rocksdb-5/
  git checkout v5.18.4
  sed -i '1656s/ARCH/MACHINE/g' Makefile
  PORTABLE=1 make shared_lib
  make rocksdbjava
  mkdir -p $S390X_JNI_JAR_DIR
  # Store rocksdbjni-5.18.4.jar in a temporary directory
  cp -f java/target/rocksdbjni-5.18.4-linux64.jar $S390X_JNI_JAR_DIR/rocksdbjni-5.18.4.jar
  sha1sum $S390X_JNI_JAR_DIR/rocksdbjni-5.18.4.jar > $S390X_JNI_JAR_DIR/rocksdbjni-5.18.4.jar.sha1
  sed -i "s/ .*$//g" $S390X_JNI_JAR_DIR/rocksdbjni-5.18.4.jar.sha1
  ```

* Install gflags 2.0
  ```bash
  cd $SOURCE_ROOT
  git clone https://github.com/gflags/gflags.git
  cd gflags
  git checkout v2.0
  ./configure --prefix="$PREFIX"
  make
  sudo make install
  sudo ldconfig /usr/local/lib
  ```

* Build and Create rocksdbjni-6.19.3.jar for s390x
  ```bash
  cd $SOURCE_ROOT
  wget --no-check-certificate $PATCH_URL/rocksdb_v6.19.3.diff
  mv rocksdb rocksdb-6 && cd rocksdb-6/
  git checkout v6.19.3
  cat $SOURCE_ROOT/rocksdb_v6.19.3.diff | patch -p1 || error "rocksdb_v6.19.3.diff"
  PORTABLE=1 make -j$(nproc) rocksdbjavastatic
  # Store rocksdbjni-6.19.3.jar in a temporary directory
  cp -f java/target/rocksdbjni-6.19.3-linux64.jar $S390X_JNI_JAR_DIR/rocksdbjni-6.19.3.jar
  sha1sum $S390X_JNI_JAR_DIR/rocksdbjni-6.19.3.jar > $S390X_JNI_JAR_DIR/rocksdbjni-6.19.3.jar.sha1
  sed -i "s/ .*$//g" $S390X_JNI_JAR_DIR/rocksdbjni-6.19.3.jar.sha1
  ```

### Step 1.10: Build zstd-jni-1.4.5-6.jar locally (Only when you want to run system tests)
* Install SBT
  ```bash
  cd $SOURCE_ROOT
  get -O sbt.tgz https://github.com/sbt/sbt/releases/download/v1.3.13/sbt-1.3.13.tgz
  tar -zxvf sbt.tgz
  export PATH=${PATH}:$SOURCE_ROOT/sbt/bin/
  ```
* Build SBT-JNI
  ```bash
  cd $SOURCE_ROOT
  git clone https://github.com/joprice/sbt-jni.git
  cd sbt-jni/ && git checkout v0.2.0
  sbt compile package && sbt +publishLocal
  ```
* Build Zstd JNI for s390x
  ```bash
  cd $SOURCE_ROOT
  git clone -b v1.4.5-6 https://github.com/luben/zstd-jni.git
  cd zstd-jni
  wget -O - "https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/ApacheSpark/3.0.1/patch/ZstdBuild.diff" | git apply
  sbt compile package
  # Store zstd-jni.jar in a temporary directory
  cp -f target/zstd-jni-1.4.5-6.jar $S390X_JNI_JAR_DIR/zstd-jni-1.4.5-6.jar
  sha1sum $S390X_JNI_JAR_DIR/zstd-jni-1.4.5-6.jar > $S390X_JNI_JAR_DIR/zstd-jni-1.4.5-6.jar.sha1
  sed -i "s/ .*$//g" $S390X_JNI_JAR_DIR/zstd-jni-1.4.5-6.jar.sha1
  ```
### Step 1.11: Reset env variable $PATH
  ```bash
    export PATH=$CURPATH
  ```
### Step 1.12: Install Maven (Only on SLES, Ubuntu and RHEL 7.x)
  ```bash
    cd $SOURCE_ROOT
    wget https://archive.apache.org/dist/maven/maven-3/3.8.2/binaries/apache-maven-3.8.2-bin.tar.gz
    tar -zxf apache-maven-3.8.2-bin.tar.gz
    export PATH=$SOURCE_ROOT/apache-maven-3.8.2/bin:$PATH
    mvn --version
  ```
### Step 1.13: Copy locally built rocksdbjni-6.19.3.jar into local maven repo
  ```bash
    mkdir -p $HOME/.m2/repository/org/rocksdb/rocksdbjni/6.19.3
    cp -f $S390X_JNI_JAR_DIR/rocksdbjni-6.19.3.jar $HOME/.m2/repository/org/rocksdb/rocksdbjni/6.19.3/rocksdbjni-6.19.3.jar
    cp -f $S390X_JNI_JAR_DIR/rocksdbjni-6.19.3.jar.sha1 $HOME/.m2/repository/org/rocksdb/rocksdbjni/6.19.3/rocksdbjni-6.19.3.jar.sha1
  ```
### Step 1.14: Start docker service
  ```bash
  sudo service docker start
  ```
If the built Strimzi images will be pushed to an insecure private docker registry, please create or edit `/etc/docker/daemon.json` with super user permission, and add the following lines in it:
  ```bash
  {
    "insecure-registries": ["__PUT_DOCKER_REGISTRY_NAME_HERE__"]
  }
  ```
Please remember to replace the above string `__PUT_DOCKER_REGISTRY_NAME_HERE__` with the value of environment variable `$DOCKER_REGISTRY`. Then restart docker service with the below command:
  ```bash
  sudo service docker restart
  ```
Since the building process will pull images from Docker Hub, you need to login to docker.io with the below command to increase pull rate limits:
  ```bash
  docker login --username=$DOCKERHUB_USER --password=$DOCKERHUB_PASS
  ```
If the docker registry where the built Strimzi images would be pushed to also requires authentication, you could run the below command to login to it:
  ```bash
  docker login --username=$DOCKER_ORG --password=$REGISTRY_PASS $DOCKER_REGISTRY
  ```
Next, install `buildx` for docker (Only on Ubuntu and SLES):
  ```bash
  cd $SOURCE_ROOT
  wget https://github.com/docker/buildx/releases/download/v0.6.1/buildx-v0.6.1.linux-s390x
  mkdir -p ~/.docker/cli-plugins
  mv buildx-v0.6.1.linux-s390x ~/.docker/cli-plugins/docker-buildx
  chmod a+x ~/.docker/cli-plugins/docker-buildx
  ```        
### Step 1.15: Build Shellcheck (Only on RHEL 8.x, Ubuntu 18.04 and SLES 12 SP5)
* Install GCC 10.2 (Only on RHEL 8.2)
  ```bash
  sudo yum install -y gcc-toolset-10
  source /opt/rh/gcc-toolset-10/enable
  ```
* Build cabal-install (Only on RHEL 8.x)
  ```bash
  cd $SOURCE_ROOT
  wget https://downloads.haskell.org/~cabal/cabal-install-2.0.0.1/cabal-install-2.0.0.1.tar.gz
  tar -xvf cabal-install-2.0.0.1.tar.gz
  cd cabal-install-2.0.0.1
  ./bootstrap.sh
  ```
* Build Shellcheck
  ```bash
  export PATH=$HOME/.cabal/bin:$PATH
  cabal --version
  cabal update

  cd $SOURCE_ROOT
  git clone https://github.com/koalaman/shellcheck.git
  cd shellcheck/
  git checkout v0.7.2
  cabal install
  cabal test 
  shellcheck --version
  ```
### Step 1.16: Run Shellcheck in docker container (Only on RHEL 7.x and SLES 15 SP3)
```bash
  cd $SOURCE_ROOT
  mkdir shellcheck_docker
  cd shellcheck_docker
  wget --no-check-certificate $PATCH_URL/shellcheck.Dockerfile
  docker build -t local/shellcheck-ubuntu:latest -f ./shellcheck.Dockerfile .

  echo "docker run --rm -v \$(pwd):/opt/project local/shellcheck-ubuntu:latest /usr/bin/shellcheck \"\$@\"" > shellcheck.sh
  chmod +x shellcheck.sh
  sudo mv shellcheck.sh /usr/bin/
  sudo ln -s /usr/bin/shellcheck.sh /usr/bin/shellcheck
  shellcheck --version
```

### Step 1.17: Install Java 11
* RHEL (7.8, 7.9, 8.2, 8.4, 8.5)
  * With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9)
    * Download and install IBM Semeru Runtime (Java 11) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).
  * With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)
    * Download and install Eclipse Adoptium Temurin Runtime (Java 11) from [here](https://adoptium.net/releases.html?variant=openjdk11&jvmVariant=hotspot).
  * With OpenJDK:
    ```
    sudo yum install -y java-11-openjdk java-11-openjdk-devel
    ```	
* SLES (12 SP5, 15 SP3)
  * With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9)
    * Download and install IBM Semeru Runtime (Java 11) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).
  * With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)
    * Download and install Eclipse Adoptium Temurin Runtime (Java 11) from [here](https://adoptium.net/releases.html?variant=openjdk11&jvmVariant=hotspot).	
  * With OpenJDK:
    ```
    sudo zypper install -y java-11-openjdk java-11-openjdk-devel
    ```
* Ubuntu (18.04, 20.04, 21.04, 21.10)
  * With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9)
    * Download and install IBM Semeru Runtime (Java 11) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).
  * With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)
    * Download and install Eclipse Adoptium Temurin Runtime (Java 11) from [here](https://adoptium.net/releases.html?variant=openjdk11&jvmVariant=hotspot).
  * With OpenJDK
    ```
    sudo apt-get install -y openjdk-11-jdk
    ```	
_**Note:** At the time of creation of these build instructions, Strimzi was verified with IBM Semeru Runtime (`build 11.0.13+8 with openj9-0.29.0`), Eclipse Adoptium Temurin Runtime (`build 11.0.13+8`) and OpenJDK 11 (latest distro provided version) on all above distributions._

* Set the environment variables for Java 11
  ```bash
  export JAVA_HOME=/<Path to JDK 11>/
  export PATH=$JAVA_HOME/bin:$PATH
  ```
### Step 1.18: Install Helm
```bash
  cd $SOURCE_ROOT
  curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/master/scripts/get-helm-3
  chmod 700 get_helm.sh
  ./get_helm.sh
```
### Step 1.19: Install Yq
```bash
  cd $SOURCE_ROOT
  curl -fsSL -o yq_linux_s390x.tar.gz https://github.com/mikefarah/yq/releases/download/v4.11.1/yq_linux_s390x.tar.gz
  tar xf yq_linux_s390x.tar.gz
  chmod +x yq_linux_s390x
  sudo mv yq_linux_s390x /usr/local/bin/yq
```
### Step 1.20: Install asciidoctor and asciidoctor-pdf
```bash
  cd $SOURCE_ROOT
  sudo gem install asciidoctor
  sudo gem install asciidoctor-pdf
```
### Step 1.21: Install minikube and kubectl
* Install minikube and kubectl binaries
  ```bash
  cd $SOURCE_ROOT
  export KUBERNETES_VERSION=`curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt`
  curl -LO https://github.com/kubernetes/minikube/releases/download/v1.24.0/minikube-linux-s390x && sudo install minikube-linux-s390x /usr/bin/minikube && rm -rf minikube-linux-s390x
  curl -LO https://storage.googleapis.com/kubernetes-release/release/$KUBERNETES_VERSION/bin/linux/s390x/kubectl && chmod +x kubectl && sudo cp kubectl /usr/bin/ && rm -rf kubectl
  ```
* Set up the environment for minikube service 
  ```bash
  sudo setenforce 0  (Only on RHEL)
  ```
### Step 1.22: Build kaniko-executor docker image locally
```bash
  cd $SOURCE_ROOT
  git clone https://github.com/GoogleContainerTools/kaniko.git
  cd kaniko/
  git checkout v1.7.0
  docker buildx build --platform linux/s390x --load --build-arg GOARCH=s390x -t local/kaniko-project/executor:v1.7.0 -f ./deploy/Dockerfile .
  docker tag local/kaniko-project/executor:v1.7.0 gcr.io/kaniko-project/executor:v1.7.0
```
### Step 1.23: Build Strimzi-kafka-operator binaries and docker images
* Download the source and patches
  ```bash
  cd $SOURCE_ROOT
  wget --no-check-certificate $PATCH_URL/operator_0.27.1.diff
  git clone https://github.com/strimzi/strimzi-kafka-operator.git
  cd strimzi-kafka-operator/
  git checkout 0.27.1
  ```
* Apply patches
  ```bash
  patch -p1 < $SOURCE_ROOT/operator_0.27.1.diff
  sed -i 's/"$code" == "404"/"$code" == "404" || "$code" == "000"/g' docker-images/build.sh  (Only on SLES 12 SP5)
  ```
* Set up environment variables for building docker images
  ```bash
  export DOCKER_TAG=0.27.1
  export DOCKER_BUILDX=buildx
  export DOCKER_BUILD_ARGS="--platform linux/s390x --load"
  ```
* Build the binaries and docker images, push images to your repository
  ```bash
  make clean
  #Skip the tests run during the build
  make MVN_ARGS='-DskipTests -DskipITs' all
  ```
  Once this completes, you should have the following new repositories under your username (organization name) on that registry:
  *  `$DOCKER_REGISTRY/$DOCKER_ORG/jmxtrans`
  *  `$DOCKER_REGISTRY/$DOCKER_ORG/kafka`
  *  `$DOCKER_REGISTRY/$DOCKER_ORG/kaniko-executor`
  *  `$DOCKER_REGISTRY/$DOCKER_ORG/maven-builder`
  *  `$DOCKER_REGISTRY/$DOCKER_ORG/operator`
  *  `$DOCKER_REGISTRY/$DOCKER_ORG/test-client` 
  
  <br>If you do not want to push images to your repository after building them locally, you can use the below commands instead:

  ```bash
  make MVN_ARGS='-DskipTests -DskipITs' java_install
  make MVN_ARGS='-DskipTests -DskipITs' docker_build
  ```
* If you choose to push the built images to your registry in the above step, you could update the following deployment configuration files as well, so that the newly built images will be pulled from your repositories rather than the official Strimzi repositories when being deployed in a Kubernetes (Minikube) cluster:
  ```bash
  sed -Ei -e "s#(image|value): quay.io/strimzi/([a-z0-9-]+):latest#\1: $DOCKER_REGISTRY/$DOCKER_ORG/\2:latest#" \
        -e "s#(image|value): quay.io/strimzi/([a-zA-Z0-9-]+:[0-9.]+)#\1: $DOCKER_REGISTRY/$DOCKER_ORG/\2#" \
        -e "s#([0-9.]+)=quay.io/strimzi/([a-zA-Z0-9-]+:[a-zA-Z0-9.-]+-kafka-[0-9.]+)#\1=$DOCKER_REGISTRY/$DOCKER_ORG/\2#" \
        packaging/install/cluster-operator/060-Deployment-strimzi-cluster-operator.yaml
  ```

### Step 1.24: Build Strimzi-kafka-bridge binary and docker image
```bash
  cd $SOURCE_ROOT
  export DOCKER_TAG=0.21.3
  git clone https://github.com/strimzi/strimzi-kafka-bridge.git
  cd strimzi-kafka-bridge/
  git checkout 0.21.3
  make all  #When you want to push the image to your registry
  make java_package docker_build  #When you only want to build the image
```

## Step 2: Run unit tests and integration tests (optional)

### Step 2.1: Set up environment variables
```bash
  export TEST_CLUSTER=minikube
  export DOCKER_TAG=0.27.1
  export BRIDGE_IMAGE=$DOCKER_REGISTRY/$DOCKER_ORG/kafka-bridge:0.21.3
```
### Step 2.2: Start minikube service
```bash
  minikube start --driver docker --memory=4096
```
_**Note:**_2GB default memory isn't always enough, so you need to use `--memory=4096` argument to provide a larger memory space to `minikube start` command.__

_**Note:**_You will have to provide `--insecure-registry __PUT_DOCKER_REGISTRY_NAME_HERE__` option to `minikube start` command if you are using an insecure private docker registry. Please remember to replace the above string `__PUT_DOCKER_REGISTRY_NAME_HERE__` with the value of environment variable `$DOCKER_REGISTRY`.__

### Step 2.3: Run the test suite
  
  Use the following commands to run the test suite:
  ```bash
  cd $SOURCE_ROOT/strimzi-kafka-operator
  mvn -e -V -B -Dmaven.javadoc.skip=true -Dsurefire.rerunFailingTestsCount=5 -Dfailsafe.rerunFailingTestsCount=2 install
  ```
_**Note:**_The built Strimzi images should be pushed to your specified docker registry before running the test suite.__

_**Note:**_The following is a list of test modules which might fail intermittently but will pass after rerun:__

  * `topic-operator` (Test cases such as `TopicOperatorMockTest.testCreatedWithDefaultsInKube` in this module might fail intermittently)
  * `cluster-operator` (Test cases such as `ConnectorMockTest.testConnectorConnectConnectorConnect` and `ConnectorMockTest.testConnectorRestartTaskFail` in this module might fail intermittently)

Increase the **memory space** and the **number of CPU cores** allocated to `minikube` service to higher values (for example providing `--cpus=4 --memory=8192` arguments to `minikube start` command ) would be helpful to reduce the intermittent failure of these modules.

## Step 3: Run system tests (optional)
* Please ensure the Strimzi images built in Step 1 have been pushed to your specified docker registry before performing this step.
* Please follow the instructions in Step 2.2 to start minikube service.
### Step 3.1: Build and push keycloak-operator image to your registry
```bash
  cd $SOURCE_ROOT
  wget --no-check-certificate $PATCH_URL/keycloak-operator.diff
  git clone https://github.com/keycloak/keycloak-operator.git
  cd keycloak-operator
  git checkout 15.0.2
  sed -i "s/YOUR_OWN_REPO/${DOCKER_REGISTRY}/g" ${SOURCE_ROOT}/keycloak-operator.diff
  patch -p1 < ${SOURCE_ROOT}/keycloak-operator.diff
  docker buildx build --platform linux/s390x --push --tag ${DOCKER_REGISTRY}/keycloak/keycloak-operator:15.0.2 .
```
### Step 3.2: Build and push keycloak related images to your registry
```bash
  cd $SOURCE_ROOT
  git clone https://github.com/keycloak/keycloak-containers.git
  #Build and push keycloak image
  cd keycloak-containers
  git checkout 15.0.2
  cd server
  docker buildx build --platform linux/s390x --push --tag ${DOCKER_REGISTRY}/keycloak/keycloak:15.0.2 .
  #Build and push keycloak-init-container image
  cd ..
  git checkout a03d3e8c54c3ad364d4ee912fca0298bc5a7099c
  cd keycloak-init-container
  docker buildx build --platform linux/s390x --push --tag ${DOCKER_REGISTRY}/keycloak/keycloak-init-container:master .
```
### Step 3.3: Build and push Strimzi test-clients images to your registry
```bash
  cd $SOURCE_ROOT
  git clone https://github.com/strimzi/test-clients.git
  cd test-clients
  git checkout 0.1.1
  export DOCKER_TAG=0.1.1
  export DOCKER_VERSION_ARG=0.1.1
  ./docker-images/build-images.sh build
  export DOCKER_ORG=strimzi-test-clients
  ./docker-images/build-images.sh
```
### Step 3.4: Build Golang 1.17 toolchain image
```bash
  cd $SOURCE_ROOT
  mkdir golang-wasmtime && cd golang-wasmtime
  wget https://github.com/bytecodealliance/wasmtime/releases/download/v0.31.0/wasmtime-v0.31.0-s390x-linux-c-api.tar.xz
  tar xvf wasmtime-v0.31.0-s390x-linux-c-api.tar.xz
  wget --no-check-certificate $PATCH_URL/golang-wasmtime.Dockerfile
  docker build -t golang-wasmtime:1.17 -f ./golang-wasmtime.Dockerfile .
```
### Step 3.5: Build and push open-policy-agent image to your registry
```bash
  cd $SOURCE_ROOT
  wget --no-check-certificate $PATCH_URL/opa.diff
  git clone https://github.com/open-policy-agent/opa.git
  cd opa
  git checkout v0.34.0
  patch -p1 < ${SOURCE_ROOT}/opa.diff
  
  #Build opa-wasm-builder image and wasm lib, then use Golang toolchain image to build opa_linux_s390x binary
  make ci-go-ci-build-linux
  sudo chown -R $(id -u):$(id -g) _release
  
  #Build and push opa image
  make image-s390x
  docker tag openpolicyagent/opa:0.34.0 ${DOCKER_REGISTRY}/openpolicyagent/opa:latest
  docker push ${DOCKER_REGISTRY}/openpolicyagent/opa:latest
```
### Step 3.6: Build kaniko-executor docker image v1.6.0 locally
```bash
  cd $SOURCE_ROOT
  mkdir system_test && cd system_test
  wget --no-check-certificate $PATCH_URL/kaniko.diff
  git clone https://github.com/GoogleContainerTools/kaniko.git
  cd kaniko/
  git checkout v1.6.0
  patch -p1 < ../kaniko.diff
  docker buildx build --platform linux/s390x --load --build-arg GOARCH=s390x -t local/kaniko-project/executor:v1.6.0 -f ./deploy/Dockerfile .
```
### Step 3.7: Apply patches for system tests
```bash
  cd $SOURCE_ROOT
  export DOCKER_ORG=your_organization_name    #username (organization name) on DOCKER_REGISTRY
  wget --no-check-certificate $PATCH_URL/systemtests.diff
  sed -i "s/YOUR_OWN_REPO/${DOCKER_REGISTRY}/g" systemtests.diff
  sed -i "s/YOUR_OWN_ORG/${DOCKER_ORG}/g" systemtests.diff
  cd strimzi-kafka-operator/
  patch -p1 < ${SOURCE_ROOT}/systemtests.diff
```
### Step 3.8: Build previous releases of Strimzi-kafka-operator
* Prepare directories
  ```bash
  cd $SOURCE_ROOT
  mkdir -p system_test/0.26.0
  mkdir -p system_test/0.24.0
  ```
* Build Strimzi-kafka-operator 0.26.0
  ```bash
  cd $SOURCE_ROOT/system_test/0.26.0
  wget --no-check-certificate $PATCH_URL/operator_0.26.0.diff
  wget --no-check-certificate $PATCH_URL/operator_log4j_0.26.0.diff
  wget --no-check-certificate $PATCH_URL/incompatible_types_0.26.0.diff   (Only when using IBM Semeru Runtime)

  git clone https://github.com/strimzi/strimzi-kafka-operator.git
  cp -r strimzi-kafka-operator ../0.24.0/
  cd strimzi-kafka-operator/
  git checkout 0.26.0
  patch -p1 < ../operator_0.26.0.diff
  #To avoid Log4Shell vulnerability
  patch -p1 < ../operator_log4j_0.26.0.diff
  sed -i 's/"$code" == "404"/"$code" == "404" || "$code" == "000"/g' docker-images/build.sh   (Only on SLES 12 SP5)
  patch -p1 < ../incompatible_types_0.26.0.diff   (Only when using IBM Semeru Runtime)
  export DOCKER_TAG=0.26.0
  #Skip the tests run during the build
  make MVN_ARGS='-DskipTests -DskipITs' all
  ```
* Build Strimzi-kafka-operator 0.24.0
  ```bash
  cd $SOURCE_ROOT/system_test/0.24.0
  wget --no-check-certificate $PATCH_URL/operator_0.24.0.diff
  wget --no-check-certificate $PATCH_URL/operator_log4j_0.24.0.diff
  wget --no-check-certificate $PATCH_URL/incompatible_types_0.24.0.diff   (Only when using IBM Semeru Runtime)

  cd strimzi-kafka-operator/
  git checkout 0.24.0
  patch -p1 < ../operator_0.24.0.diff
  #To avoid Log4Shell vulnerability
  patch -p1 < ../operator_log4j_0.24.0.diff
  sed -i 's/"$code" == "404"/"$code" == "404" || "$code" == "000"/g' docker-images/build.sh  (Only on SLES 12 SP5)
  patch -p1 < ../incompatible_types_0.24.0.diff  (Only when using IBM Semeru Runtime)
  export DOCKER_TAG=0.24.0
  #Skip the tests run during the build
  make MVN_ARGS='-DskipTests -DskipITs' all
  ```

### Step 3.9: Build previous releases of Strimzi-kafka-bridge
* Build Strimzi-kafka-bridge 0.20.3  
  ```bash
  cd $SOURCE_ROOT/system_test/0.26.0
  wget --no-check-certificate $PATCH_URL/bridge_0.20.3.diff
  wget --no-check-certificate $PATCH_URL/bridge_log4j_0.20.3.diff
  export DOCKER_TAG=0.20.3
  git clone https://github.com/strimzi/strimzi-kafka-bridge.git
  cp -r strimzi-kafka-bridge ../0.24.0/
  cd strimzi-kafka-bridge/
  git checkout 0.20.3
  patch -p1 < ../bridge_0.20.3.diff
  #To avoid Log4Shell vulnerability
  patch -p1 < ../bridge_log4j_0.20.3.diff
  make all
  ```
* Build Strimzi-kafka-bridge 0.20.1  
  ```bash
  cd $SOURCE_ROOT/system_test/0.24.0
  wget --no-check-certificate $PATCH_URL/bridge_0.20.1.diff
  wget --no-check-certificate $PATCH_URL/bridge_log4j_0.20.1.diff
  export DOCKER_TAG=0.20.1
  cd strimzi-kafka-bridge/
  git checkout 0.20.1
  patch -p1 < ../bridge_0.20.1.diff
  #To avoid Log4Shell vulnerability
  patch -p1 < ../bridge_log4j_0.20.1.diff
  make all
  ```
### Step 3.10: Run the test suite
* Please follow the instructions in Step 2.1 to set up environment variables.  
* Use the following commands to execute a group of system tests (for example tests in `bridge` profile):
  ```bash
  cd $SOURCE_ROOT/strimzi-kafka-operator
  mvn -f systemtest/pom.xml -Pbridge -DexcludedGroups=flaky,loadbalancer,networkpolicies, -Dmaven.javadoc.skip=true -B -V -Dfailsafe.rerunFailingTestsCount=2 -Djunit.jupiter.execution.parallel.enabled=false -Djunit.jupiter.execution.parallel.config.fixed.parallelism=1 verify
  ```
  * Available regression test profiles are: `azp_kafka_oauth`, `azp_security`, `azp_dynconfig_listeners_tracing_watcher`, `azp_operators`, `azp_rolling_update_bridge`, `azp_connect_mirrormaker` and `azp_remaining`.
  * Other common test profiles are: `acceptance`, `smoke`, `azp_upgrade`, `azp_kafka_upgrade`, `bridge`, `operators`, `components` and `all`.
  
  _**Note:** `loadbalancer` and `networkpolicies` groups are excluded since they are not supported by Minikube._
* Use `it.test` option to run an individual system test:
  ```bash
  cd $SOURCE_ROOT/strimzi-kafka-operator
  mvn -f systemtest/pom.xml -Pazp_upgrade -Dit.test=StrimziDowngradeST#testDowngradeStrimziVersion -Dmaven.javadoc.skip=true -B -V -Dfailsafe.rerunFailingTestsCount=2 verify
  ```
_**Note:**_The following test failures or errors are observed both on Intel and s390x:__
  *  ConnectBuilderST.setup
  *  AllNamespacesST.setup
  *  SingleNamespaceST.setup
  *  SpecificST.testRackAware
  *  SpecificST.testRackAwareConnectCorrectDeployment
  *  SpecificST.testRackAwareConnectWrongDeployment
## Step 4: Deploy the Kafka Cluster Operator on Kubernetes or Minikube (Optional)
* Please ensure the Strimzi images built in Step 1 have been pushed to your specified docker registry before performing this step.
* The original installation files assume you're installing into the namespace `myproject`. If you wish to use a different one, you'll need to replace it in the installation files using the below command. 
  ```bash
  sed -Ei "s/myproject/<desired_namespace>/g" packaging/install/cluster-operator/*RoleBinding*.yaml
  ```
* If you want to deploy the Operator in minikube and minikube has not been started yet, please follow the instructions in Step 2.2 to start it with appropriate arguments.
* Then create the namespace and deploy the Cluster Operator by running the following commands (replace `myproject` with your desired namespace if necessary):
  ```bash
  kubectl create ns myproject
  kubectl -n myproject create -f packaging/install/cluster-operator
  ```
  After that, you could use the below command to view the pods in this namespace:
  ```bash
  kubectl get pods --namespace=myproject
  ```
  The outputs should look similar to this:
  ```bash
  NAME                                        READY   STATUS    RESTARTS   AGE
  strimzi-cluster-operator-5ddc7469fc-4ljff   1/1     Running   0          101s
  ```
  You could also use the below command to further look into this newly created cluster operator pod.
  ```bash
  kubectl describe pods strimzi-cluster-operator-5ddc7469fc-4ljff --namespace=myproject
  ```
* Finally, you can deploy the cluster custom resource with:
  ```bash
  kubectl -n myproject create -f packaging/examples/kafka/kafka-ephemeral.yaml 
  ```
  This will then give you a small ephemeral Apache Kafka Cluster with three nodes each for Apache Zookeeper and Apache Kafka. You now need to wait while Kubernetes (Minikube) starts the required pods, services and so on.
  After a while, you could use the below command to view the pods in this namespace:
  ```bash
  kubectl get pods --namespace=myproject
  ```
  The outputs should look similar to this:
  ```bash
  NAME                                          READY   STATUS    RESTARTS   AGE
  my-cluster-entity-operator-7b6c8bf49b-vp957   3/3     Running   0          43s
  my-cluster-kafka-0                            1/1     Running   0          67s
  my-cluster-kafka-1                            1/1     Running   0          67s
  my-cluster-kafka-2                            1/1     Running   0          67s
  my-cluster-zookeeper-0                        1/1     Running   0          101s
  my-cluster-zookeeper-1                        1/1     Running   0          101s
  my-cluster-zookeeper-2                        1/1     Running   0          101s
  strimzi-cluster-operator-5ddc7469fc-4ljff     1/1     Running   0          6m26s
  ```
  You could also use the below command to further look into each pod.
  ```bash
  kubectl describe pods __NAME_OF_A_SPECIFIC_POD__ --namespace=myproject
  ```

## Step 5: Evaluate the functionality of Strimzi Kafka Operator (Optional)

Refer to [Documentation](https://strimzi.io/docs/operators/latest/quickstart.html) for instructions to evaluate the functionality of Strimzi and access the Kafka cluster to send and receive messages.

## Reference

* <https://strimzi.io/>
* <https://github.com/strimzi/strimzi-kafka-operator>
* <https://github.com/strimzi/strimzi-kafka-operator/blob/main/development-docs/DEV_GUIDE.md>
* <https://github.com/strimzi/strimzi-kafka-operator/blob/main/development-docs/TESTING.md>
* <https://strimzi.io/docs/operators/latest/quickstart.html>
