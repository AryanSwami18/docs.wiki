# Building Alfresco

The instructions provided below specify the steps to build [Alfresco](https://www.alfresco.com/) version 23.2.1 container images on Linux on IBM Z for following distributions:

* RHEL (8.8. 9.2, 9.4)
* Ubuntu 22.04

Additionally, binaries are available to install from [here](https://hub.alfresco.com/t5/alfresco-content-services-blog/alfresco-community-edition-23-2-release-notes/ba-p/318918) if not using a containerized environment. To use these binaries, different Java flavors can be installed on mentioned distributions. Instructions for installing the binaries can be found [here](https://docs.alfresco.com/content-services/community/install/zip/). A checklist for verifying the binaries can be found [here](https://docs.alfresco.com/content-services/community/install/zip/additions/#post-installation-checks).

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

### Prerequisites:

* Docker packages for RHEL and Ubuntu can be installed by following the instructions [here](https://docs.docker.com/engine/install/#server).

### Step 1: Build using script

If you want to build Alfresco using manual steps, go to STEP 2.

Use the following commands to build Alfresco using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Alfresco). Please make sure you have wget installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Alfresco/23.2.1/build_alfresco.sh

# Build Alfresco
bash build_alfresco.sh
```

### Step 2: Install dependencies

  ```bash
  export SOURCE_ROOT=/<source_root>/
  ```

  * RHEL 8.8

    ```bash
    sudo yum install -y git gcc gcc-c++ python3 make wget ant iptables-services procps-ng xz curl patch jq
    ```

  * RHEL (9.2, 9.4)

    ```bash
    sudo yum install -y --allowerasing git gcc gcc-c++ python3 make wget ant iptables-services procps-ng xz curl patch jq
    ```

  * Ubuntu 22.04

    ```bash
    sudo apt-get update
    sudo apt-get install -y git gcc g++ python3 make wget ant iptables procps xz-utils curl patch jq
    ```

#### 2.1) Download and Install Java
 * With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9)
    * Download and install IBM Semeru Runtime 17.

```bash
cd $SOURCE_ROOT
curl -SL -o jre.tar.gz https://github.com/ibmruntimes/semeru17-binaries/releases/download/jdk-17.0.9%2B9_openj9-0.41.0/ibm-semeru-open-jre_s390x_linux_17.0.9_9_openj9-0.41.0.tar.gz
sudo mkdir -p /opt/java/jre
sudo tar -zxvf  jre.tar.gz -C /opt/java/jre --strip-components 1
rm -f jre.tar.gz

curl -SL -o jdk.tar.gz https://github.com/ibmruntimes/semeru17-binaries/releases/download/jdk-17.0.9%2B9_openj9-0.41.0/ibm-semeru-open-jdk_s390x_linux_17.0.9_9_openj9-0.41.0.tar.gz
sudo mkdir -p /opt/java/jdk
sudo tar -zxvf  jdk.tar.gz -C /opt/java/jdk --strip-components 1
rm -f jdk.tar.gz
export JAVA_HOME=/opt/java/jdk

sudo update-alternatives --install "/usr/bin/java" "java" "/opt/java/jdk/bin/java" 40
sudo update-alternatives --install "/usr/bin/javac" "javac" "/opt/java/jdk/bin/javac" 40
sudo update-alternatives --set java "/opt/java/jdk/bin/java"
sudo update-alternatives --set javac "/opt/java/jdk/bin/javac"
export JAVA_HOME="$(readlink -f /etc/alternatives/javac | sed 's:/bin/javac::')"
```
    
  * With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)
    * Download and install Eclipse Adoptium Temurin Runtime 17.

```bash
cd $SOURCE_ROOT
curl -SL -o jre.tar.gz https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.9%2B9/OpenJDK17U-jre_s390x_linux_hotspot_17.0.9_9.tar.gz
sudo mkdir -p /opt/java/jre
sudo tar -zxvf  jre.tar.gz -C /opt/java/jre --strip-components 1
rm -f jre.tar.gz

curl -SL -o jdk.tar.gz https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.9%2B9/OpenJDK17U-jdk_s390x_linux_hotspot_17.0.9_9.tar.gz
sudo mkdir -p /opt/java/jdk
sudo tar -zxvf  jdk.tar.gz -C /opt/java/jdk --strip-components 1
rm -f jdk.tar.gz
export JAVA_HOME=/opt/java/jdk

sudo update-alternatives --install "/usr/bin/java" "java" "/opt/java/jdk/bin/java" 40
sudo update-alternatives --install "/usr/bin/javac" "javac" "/opt/java/jdk/bin/javac" 40
sudo update-alternatives --set java "/opt/java/jdk/bin/java"
sudo update-alternatives --set javac "/opt/java/jdk/bin/javac"
export JAVA_HOME="$(readlink -f /etc/alternatives/javac | sed 's:/bin/javac::')"
```

  * With OpenJDK Runtime
    * Install OpenJDK Runtime 17.

```bash
# For RHEL only
sudo yum install -y java-17-openjdk-devel
export JAVA_HOME=/usr/lib/jvm/java-17
```

```bash
# For Ubuntu only
sudo apt-get install -y openjdk-17-jdk
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-s390x
```

#### 2.2) Install Maven

```bash
cd $SOURCE_ROOT
wget https://archive.apache.org/dist/maven/maven-3/3.9.9/binaries/apache-maven-3.9.9-bin.tar.gz
tar -xzf apache-maven-3.9.9-bin.tar.gz
export PATH=$SOURCE_ROOT/apache-maven-3.9.9/bin:$PATH
```

### Step 3: Build component docker images

#### 3.1) Build alfresco-base-java image

```bash
cd $SOURCE_ROOT
git clone https://github.com/Alfresco/alfresco-docker-base-java.git
cd alfresco-docker-base-java
```

```bash
# For IBM Semeru or Temurin JDKs only
git fetch --depth 1 origin "178324f2dd7f5b010cd93a17a414cd82d916d9b5"
git checkout "178324f2dd7f5b010cd93a17a414cd82d916d9b5"
sed -i "s#FROM.*#FROM registry.access.redhat.com/ubi8:8.8-1067.1698056881 AS ubi8#g" Dockerfile
sed -i "s#RUN export#RUN yum install -y glibc-langpack-en \&\& \\\\\n    yum clean all \&\& \\\\\n    export#" Dockerfile
cp $SOURCE_ROOT/jre.tar.gz .
docker build -t "alfresco/alfresco-base-java:jre17-ubi8" . \
  --build-arg JAVA_PKG="jre.tar.gz" \
  --build-arg CREATED="$(date --iso-8601=seconds)" \
  --build-arg REVISION="$(git rev-parse --verify HEAD)" \
  --no-cache
```

```bash
# For OpenJDK JDKs only
git fetch --depth 1 origin "a73707370d15987b62a8f82746a72219374deabb"
git checkout "a73707370d15987b62a8f82746a72219374deabb"
sed -i "s#FROM rockylinux:8.*#FROM registry.access.redhat.com/ubi8:8.8-1067.1698056881 AS ubi8#g" Dockerfile
docker build -t "alfresco/alfresco-base-java:jre17-ubi8" . \
     --build-arg DISTRIB_NAME=ubi --build-arg DISTRIB_MAJOR=8 \
     --build-arg JAVA_MAJOR="17" --build-arg JDIST=jre \
     --build-arg CREATED="$(date --iso-8601=seconds)" --build-arg REVISION="$(git rev-parse --verify HEAD)" --no-cache
```

#### 3.2) Build alfresco-base-tomcat image

```bash
cd "$SOURCE_ROOT"
git clone --depth 1 -b master https://github.com/Alfresco/alfresco-docker-base-tomcat 
cd alfresco-docker-base-tomcat
git fetch --depth 1 origin "3dcbc74d36fc3c14610ca8c31bf07a5be90639b2"
git checkout "3dcbc74d36fc3c14610ca8c31bf07a5be90639b2"
sed -i 's/quay.io\///g' Dockerfile
docker build -t "alfresco/alfresco-base-tomcat:tomcat10-jre17-ubi8" . \
  --build-arg DISTRIB_NAME=ubi --build-arg DISTRIB_MAJOR=8 \
  --build-arg JAVA_MAJOR="17" --build-arg JDIST=jre --build-arg TOMCAT_MAJOR=10 \
  --build-arg TOMCAT_VERSION="$(jq -r .tomcat_version tomcat10.json)" \
  --build-arg TOMCAT_SHA512="$(jq -r .tomcat_sha512 tomcat10.json)" \
  --build-arg TCNATIVE_VERSION="$(jq -r .tcnative_version tomcat10.json)" \
  --build-arg TCNATIVE_SHA512="$(jq -r .tcnative_sha512 tomcat10.json)" \
  --build-arg CREATED="$(date --iso-8601=seconds)" --build-arg REVISION="$(git rev-parse --verify HEAD)" --no-cache
```

#### 3.3) Build alfresco-community-repo

```bash
export PACKAGE_VERSION="23.2.1"
export COMMUNITY_REPO_VERSION="23.2.0.60"
cd $SOURCE_ROOT
git clone --depth 1 -b "${COMMUNITY_REPO_VERSION}" https://github.com/Alfresco/alfresco-community-repo.git
cd alfresco-community-repo
sed -i "s/FROM.*/FROM alfresco\/alfresco-base-tomcat:tomcat10-jre17-ubi8/g" packaging/docker-alfresco/Dockerfile
mvn clean install -DskipTests=true -Dversion.edition=Community -Pbuild-docker-images -Dimage.tag="${COMMUNITY_REPO_VERSION}"
```

#### 3.4) Build Alfresco share

```bash
export COMMUNITY_SHARE_VERSION="23.2.0.72"
cd $SOURCE_ROOT
git clone --depth 1 -b "${COMMUNITY_SHARE_VERSION}" https://github.com/Alfresco/alfresco-community-share.git
cd alfresco-community-share
sed -i "s/FROM.*/FROM alfresco\/alfresco-base-tomcat:tomcat10-jre17-ubi8/g" packaging/docker/Dockerfile
mvn clean install -DskipTests=true -Dmaven.javadoc.skip=true -Pbuild-docker-images -Dimage.tag="${COMMUNITY_SHARE_VERSION}" -Drepo.image.tag="${COMMUNITY_REPO_VERSION}"
docker tag "alfresco/alfresco-share-base:${COMMUNITY_SHARE_VERSION}" "alfresco/alfresco-share:${PACKAGE_VERSION}"
```

#### 3.5) Build acs-community-packaging

```bash
cd "$SOURCE_ROOT"
git clone --depth 1 -b "${PACKAGE_VERSION}" https://github.com/Alfresco/acs-community-packaging.git
cd acs-community-packaging
mvn clean install -DskipTests=true -Pbuild-docker-images -Dmaven.javadoc.skip=true -Dimage.tag="${PACKAGE_VERSION}" -Drepo.image.tag="${COMMUNITY_REPO_VERSION}" -Dshare.image.tag="${COMMUNITY_SHARE_VERSION}"
```

#### 3.6) Build Alfresco Search Services

```bash
export SEARCH_SERVICES_COMMIT="bda494d06127a7a4f6fe92d6bca6288139ba190e"
export SEARCH_SERVICES_VERSION="2.0.9.1"
cd "$SOURCE_ROOT"
git clone --depth 1 -b master https://github.com/Alfresco/SearchServices.git
cd SearchServices/
git fetch --depth 1 origin "${SEARCH_SERVICES_COMMIT}"
git checkout "${SEARCH_SERVICES_COMMIT}"
sed -i "s/FROM.*/FROM alfresco\/alfresco-base-java:jre17-ubi8/g" search-services/packaging/src/docker/Dockerfile
cd search-services/
curl -sSL "https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Alfresco/23.2.1/patch/search-restlet.patch" | git apply -
mvn clean install -DskipTests=true
cd packaging/target/docker-resources
docker build -t alfresco/alfresco-search-services:${SEARCH_SERVICES_VERSION} .
```

#### 3.7) Build Alfresco Activemq

```bash
export ACTIVEMQ_VERSION="5.18.3"
export ACTIVEMQ_COMMIT="f7283c546ec8a1c137a38ea3fc1db8b93299cc35"
cd "$SOURCE_ROOT"
git clone --depth 1 -b master https://github.com/Alfresco/alfresco-docker-activemq.git
cd alfresco-docker-activemq/
git fetch --depth 1 origin "${ACTIVEMQ_COMMIT}"
git checkout "${ACTIVEMQ_COMMIT}"
docker build -t "alfresco/alfresco-activemq:${ACTIVEMQ_VERSION}-jre17-ubi8" . --build-arg ACTIVEMQ_VERSION=${ACTIVEMQ_VERSION} --build-arg DISTRIB_NAME=ubi --build-arg DISTRIB_MAJOR=8 --build-arg JAVA_MAJOR="17" --build-arg JDIST=jre --no-cache
```

#### 3.8) Build Alfresco alfresco-acs-nginx

```bash
export ACS_NGINX_VERSION="3.4.2"
cd "$SOURCE_ROOT"
git clone --depth 1 -b "${ACS_NGINX_VERSION}" https://github.com/Alfresco/acs-ingress.git
cd acs-ingress
docker build -t alfresco/alfresco-acs-nginx:${ACS_NGINX_VERSION} .
```

#### 3.9) Build Alfresco transform core

```bash
export TRANSFORM_CORE_VERSION="5.1.0"
cd "$SOURCE_ROOT"
git clone --depth 1 -b "${TRANSFORM_CORE_VERSION}" https://github.com/Alfresco/alfresco-transform-core.git
cd alfresco-transform-core
grep -RiIl 'jre17-rockylinux8-202302221525' | xargs sed -i "s/jre17-rockylinux8-202302221525/jre17-ubi8/g"
grep -RiIl 'jre17-rockylinux8-202306121108' | xargs sed -i "s/jre17-rockylinux8-202306121108/jre17-ubi8/g"
grep -RiIl '5.18.3-jre17-rockylinux8' | xargs sed -i "s/5.18.3-jre17-rockylinux8/${ACTIVEMQ_VERSION}-jre17-ubi8/g"
grep -RiIl '2.0.1.alfresco-2' | xargs sed -i 's/2.0.1.alfresco-2/2.0.0/g'
mvn clean install -pl '!engines/aio,!engines/pdfrenderer,!engines/tika,!engines/imagemagick,!engines/libreoffice' -Plocal,docker-it-setup -DskipTests=true
```

#### 3.10) Install qemu x86_64 emulator

```bash
export QEMU_VERSION="v7.1.0"
cd "$SOURCE_ROOT"
mkdir qemu
cd qemu
curl -sSL "${PATCH_URL}/qus-Dockerfile" > Dockerfile
curl -sSL "${PATCH_URL}/qus-configure-qemu.sh" > configure-qemu.sh 
curl -sSL "https://raw.githubusercontent.com/tonistiigi/binfmt/refs/heads/master/patches/preserve-argv0/0001-linux-user-default-to-preserve-argv0.patch" > linux-user-default-to-preserve-argv0.patch
curl -sSL "${PATCH_URL}/qus-register.sh" > register.sh
docker build -t "qus:${QEMU_VERSION}" --build-arg "QEMU_TAG=${QEMU_VERSION}" .
docker run --rm --privileged "qus:${QEMU_VERSION}"
```

#### 3.11) Build Alfresco content app

```bash
export CONTENT_APP_VERSION="4.4.1"
cd "$SOURCE_ROOT"
git clone --depth 1 -b "${CONTENT_APP_VERSION}" https://github.com/Alfresco/alfresco-content-app.git
cd alfresco-content-app/
curl -sSL https://github.com/Alfresco/alfresco-content-app/commit/3e0ce59eec4487e9b51334280260ec83bd7c138d.patch | git apply -
docker run --rm -it --platform=linux/amd64 \
    --mount type=bind,source="${SOURCE_ROOT}",target=/src \
    amd64/node:18 \
    sh -c "cd /src/alfresco-content-app && npm install && npm run build.release"
sudo chown -R "$(id -u):$(id -g)" .
docker build -t "alfresco/alfresco-content-app:${CONTENT_APP_VERSION}" . --build-arg PROJECT_NAME=content-ce
```

### Step 4: Execute Test Suite (Optional)

Run a subset of tests that do not require a full Alfresco development environment to be setup.

```bash
cd "$SOURCE_ROOT/alfresco-community-repo"
mvn -B test -pl core,data-model -am -DfailIfNoTests=false
mvn -B test -pl "repository,mmt" -am "-Dtest=AllUnitTestsSuite,AllMmtUnitTestSuite" -DfailIfNoTests=false
cd "$SOURCE_ROOT/alfresco-transform-core"
mvn -U -Dmaven.wagon.http.pool=false clean test -DadditionalOption=-Xdoclint:none -Dmaven.javadoc.skip=true -Dparent.core.deploy.skip=true -Dtransformer.base.deploy.skip=true -Plocal,docker-it-setup,misc,pdf-renderer,tika
```

### Step 5: Start Alfresco service

#### 5.1) Get Alfresco docker compose file

```bash
export ACS_DOCKER_COMPOSE_VERSION="v8.0.0"
cd "$SOURCE_ROOT"
mkdir -p docker-compose-source
cd docker-compose-source
wget -O docker-compose.yml https://raw.githubusercontent.com/Alfresco/acs-deployment/${ACS_DOCKER_COMPOSE_VERSION}/docker-compose/community-docker-compose.yml
```

_*Note:*_ _Some third party Alfresco transformers (imagemagick, libreoffice) are not available on s390x. Please follow the steps given below to remove code relevant to these transformers and enable the available transformers._

```bash
cat << EOF | sed -i '128r /dev/stdin' docker-compose.yml
      DISABLE_CONTROL_CENTER: "true"
EOF
cat << EOF | sed -i '58r /dev/stdin' docker-compose.yml
  transform-misc:
    image: alfresco/alfresco-transform-misc:latest
    mem_limit: 1536m
    environment:
      JAVA_OPTS: " -XX:MinRAMPercentage=50 -XX:MaxRAMPercentage=80"
    ports:
      - "8094:8090"
EOF
cat << EOF | sed -i '47r /dev/stdin' docker-compose.yml
        -DlocalTransform.misc.url=http://transform-misc:8090/
EOF
sed -i '47d;51,59d;122,128d' docker-compose.yml
sed -i "s#alfresco/alfresco-activemq:5.18-jre17-rockylinux8#alfresco/alfresco-activemq:${ACTIVEMQ_VERSION}-jre17-ubi8#" docker-compose.yml
sed -i '/control-center/d' docker-compose.yml
```

#### 5.2) Start Alfresco

The Docker Compose plugin is required to start the alfresco docker-compose.yml script. Please ensure the docker-compose-plugin package is installed based on your distro.

```bash
cd $SOURCE_ROOT/docker-compose-source
docker compose up
```

### Reference:

- https://www.alfresco.com/
