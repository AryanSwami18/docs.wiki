# Building Alfresco

_**ATTENTION!!! This package uses Log4j. Please see details [here](https://hub.alfresco.com/t5/alfresco-content-services-blog/cve-2021-44228-related-to-apache-log4j-security-advisory/ba-p/310717), for the updates on security vulnerabilities.**_

The instructions provided below specify the steps to build [Alfresco](https://www.alfresco.com/) version 7.0.0 on Linux on IBM Z for following distributions:

*   RHEL (7.8, 7.9, 8.2)
*   SLES (12 SP5, 15 SP2)
*   Ubuntu (18.04, 20.04)

_**General Notes:**_
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

### Prerequisites:

* Docker packages are provided for RHEL, SLES and Ubuntu in their respective repositories. You may use the static binaries provided [here](https://docs.docker.com/engine/install/binaries/#install-static-binaries/).

* Docker Compose. Build instructions for installing docker compose can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Docker-Compose)

_**Note:**_ Docker-ce versions between 17.06 and 18.02 have a known [issue](https://github.com/docker/for-linux/issues/238) on IBM Z. This has been fixed in version 18.03, refer to docker release [link](https://github.com/docker/docker-ce/releases) for most up to date information on which another version might contain this fix.


### Step 1: Build using script

If you want to build Alfresco using manual steps, go to STEP 2.

Use the following commands to build Alfresco using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Alfresco). Please make sure you have wget installed.

```
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Alfresco/7.0.0/build_alfresco.sh

# Build Alfresco
bash build_alfresco.sh
```

### Step 2: Install dependencies
  ```bash
  export SOURCE_ROOT=/<source_root>/
  ```

  * RHEL (7.8, 7.9)
    ```bash
    sudo yum install -y git gcc make java-1.8.0-openjdk-devel wget ant iptables-services procps-ng xz texinfo curl patch
    ```
  * RHEL 8.2
    ```bash
    sudo yum install -y git gcc maven make java-1.8.0-openjdk-devel wget ant iptables-services procps-ng xz curl patch
    ```
  * SLES (12 SP5, 15 SP2)
    ```bash
    sudo zypper install -y git gcc make java-1_8_0-openjdk-devel wget ant iptables procps xz curl patch awk
    ```
  * Ubuntu (18.04, 20.04)
    ```bash
    sudo apt-get update
    sudo apt-get install -y git gcc maven make openjdk-8-jdk wget ant iptables procps xz-utils curl patch
    ```

#### 2.1) Download and install Java
```bash
cd $SOURCE_ROOT
wget https://github.com/AdoptOpenJDK/openjdk11-binaries/releases/download/jdk-11.0.10%2B9_openj9-0.24.0/OpenJDK11U-jdk_s390x_linux_openj9_11.0.10_9_openj9-0.24.0.tar.gz
tar -xf OpenJDK11U-jdk_s390x_linux_openj9_11.0.10_9_openj9-0.24.0.tar.gz
sudo mkdir -p /usr/lib/jvm
sudo cp -r jdk-11.0.10+9 /usr/lib/jvm/

export PATH=/usr/sbin:$PATH  #Only for RHEL and SLES
sudo update-alternatives --install "/usr/bin/java" "java" "/usr/lib/jvm/jdk-11.0.10+9/bin/java" 40
sudo update-alternatives --install "/usr/bin/javac" "javac" "/usr/lib/jvm/jdk-11.0.10+9/bin/javac" 40
sudo update-alternatives --set java "/usr/lib/jvm/jdk-11.0.10+9/bin/java"
sudo update-alternatives --set javac "/usr/lib/jvm/jdk-11.0.10+9/bin/javac"
export JAVA_HOME="$(readlink -f /etc/alternatives/javac | sed 's:/bin/javac::')"
```

#### 2.2) Install Maven (for SLES and RHEL 7.x)
```bash
cd $SOURCE_ROOT
wget https://archive.apache.org/dist/maven/maven-3/3.6.3/binaries/apache-maven-3.6.3-bin.tar.gz
tar -xvzf apache-maven-3.6.3-bin.tar.gz
export PATH=$SOURCE_ROOT/apache-maven-3.6.3/bin:$PATH
```

### Step 3: Build component docker images

#### 3.1) Build alfresco-base-java image

```bash
cd $SOURCE_ROOT
git clone https://github.com/Alfresco/alfresco-docker-base-java
cd alfresco-docker-base-java
git checkout 178324f2dd7f5b010cd93a17a414cd82d916d9b5
sed -i "s/centos:7.9.2009/s390x\/clefos:7.7.1908/g" centos-7/Dockerfile
(cd centos-7 && docker build -t centos-7 .)
cp $SOURCE_ROOT/OpenJDK11U-jdk_s390x_linux_openj9_11.0.10_9_openj9-0.24.0.tar.gz .
export java_filename='OpenJDK11U-jdk_s390x_linux_openj9_11.0.10_9_openj9-0.24.0.tar.gz'
docker build -t alfresco/alfresco-base-java . --build-arg CENTOS_MAJOR=7 --build-arg JAVA_PKG="${java_filename}" --no-cache
```

#### 3.2) Build alfresco-base-tomcat image

```bash
cd $SOURCE_ROOT
git clone https://github.com/Alfresco/alfresco-docker-base-tomcat
cd alfresco-docker-base-tomcat
git checkout 19ac8029da07aeda6e23b7656e763650c5727f31
sed -i "s/FROM.*/FROM alfresco\/alfresco-base-java:latest/g" java-11/centos-7/Dockerfile
(cd java-11/centos-7 && docker build -t java-11-centos-7 .)
docker build -t alfresco/alfresco-base-tomcat . --build-arg CENTOS_MAJOR=7 --build-arg JAVA_MAJOR=11 --build-arg TOMCAT_MAJOR=9 --no-cache
```

#### 3.3) Build required native jffi jars

* Switch jdk to use OpenJDK 8
    * RHEL
    ```bash
    sudo update-alternatives --install "/usr/bin/java" "java" "/usr/lib/jvm/java-1.8.0-openjdk/bin/java" 20
    sudo update-alternatives --install "/usr/bin/javac" "javac" "/usr/lib/jvm/java-1.8.0-openjdk/bin/javac" 20
    sudo update-alternatives --set java "/usr/lib/jvm/java-1.8.0-openjdk/bin/java"
    sudo update-alternatives --set javac "/usr/lib/jvm/java-1.8.0-openjdk/bin/javac"
    export JAVA_HOME="$(readlink -f /etc/alternatives/javac | sed 's:/bin/javac::')"
    ```
    * SLES
    ```bash
    sudo update-alternatives --install "/usr/bin/java" "java" "/usr/lib64/jvm/java-1.8.0-openjdk/bin/java" 20
    sudo update-alternatives --install "/usr/bin/javac" "javac" "/usr/lib64/jvm/java-1.8.0-openjdk/bin/javac" 20
    sudo update-alternatives --set java "/usr/lib64/jvm/java-1.8.0-openjdk/bin/java"
    sudo update-alternatives --set javac "/usr/lib64/jvm/java-1.8.0-openjdk/bin/javac"
    export JAVA_HOME="$(readlink -f /etc/alternatives/javac | sed 's:/bin/javac::')"
    ```
    * ubuntu
    ```bash
    sudo update-alternatives --install "/usr/bin/java" "java" "/usr/lib/jvm/java-8-openjdk-s390x/bin/java" 20
    sudo update-alternatives --install "/usr/bin/javac" "javac" "/usr/lib/jvm/java-8-openjdk-s390x/bin/javac" 20
    sudo update-alternatives --set java "/usr/lib/jvm/java-8-openjdk-s390x/bin/java"
    sudo update-alternatives --set javac "/usr/lib/jvm/java-8-openjdk-s390x/bin/javac"
    export JAVA_HOME="$(readlink -f /etc/alternatives/javac | sed 's:/bin/javac::')"
    ```

* Build native jffi-1.2.22 jar

```bash
cd $SOURCE_ROOT
git clone https://github.com/jnr/jffi.git
cd jffi
git checkout jffi-1.2.22
ant jar && ant archive-platform-jar && mvn package
mkdir -p ~/.m2/repository/com/github/jnr/jffi/1.2.22
cp target/jffi-1.2.22-native.jar ~/.m2/repository/com/github/jnr/jffi/1.2.22
```

* Build native jffi-1.2.16 jar

```bash
cd $SOURCE_ROOT/jffi
git checkout .
git checkout jffi-1.2.16
ant jar && ant archive-platform-jar && mvn package
mkdir -p ~/.m2/repository/com/github/jnr/jffi/1.2.16
cp target/jffi-1.2.16-native.jar ~/.m2/repository/com/github/jnr/jffi/1.2.16
```

* Build native jffi-1.2.11 jar

```bash
cd $SOURCE_ROOT/jffi
git checkout .
git checkout 1.2.11
curl https://github.com/jnr/jffi/commit/e2c2a92d88b78b82f8803d7b16a19898ffdc8652.patch  | git apply
ant jar && ant archive-platform-jar && mvn package
mkdir -p ~/.m2/repository/com/github/jnr/jffi/1.2.11
cp target/jffi-1.2.11-native.jar ~/.m2/repository/com/github/jnr/jffi/1.2.11
```

* Revert to AdoptOpenJDK 11
```bash
sudo cp /lib64/libc-* /lib/  #Only for SLES 12 SP5 and RHEL 7.x

sudo update-alternatives --set java "/usr/lib/jvm/jdk-11.0.10+9/bin/java"
sudo update-alternatives --set javac "/usr/lib/jvm/jdk-11.0.10+9/bin/javac"
export JAVA_HOME="$(readlink -f /etc/alternatives/javac | sed 's:/bin/javac::')"
```

#### 3.4) Build alfresco-community-repo

```bash
cd $SOURCE_ROOT
git clone https://github.com/Alfresco/alfresco-community-repo.git
cd alfresco-community-repo
git checkout 8.423
curl -sSl "https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Alfresco/7.0.0/patch/alfresco-community-repo.diff" | patch -p1
mvn clean install -PcommunityDocker -DskipTests=true -Dversion.edition=Community -Dimage.tag=8.423
```

#### 3.5) Build acs-community-packaging

```bash
cd $SOURCE_ROOT
git clone https://github.com/Alfresco/acs-community-packaging.git
cd acs-community-packaging
git checkout 7.0.0
mvn clean install -PcommunityDocker -Dmaven.javadoc.skip=true -Dimage.tag=7.0.0
```

#### 3.6) Build Alfresco share

```bash
cd $SOURCE_ROOT
git clone https://github.com/Alfresco/share.git
cd share
git checkout alfresco-share-parent-7.0.0
cd packaging/docker
sed -i "s/9.0.41-java-11-openjdk-centos-8/latest/g" Dockerfile
mvn clean install -Dimage.tag=7.0.0 -Plocal
```

#### 3.7) Build Alfresco Search Services

```bash
cd $SOURCE_ROOT
git clone https://github.com/Alfresco/SearchServices.git
cd SearchServices
git checkout 2.0.1
sed -i "83 s/true/false/g" pom.xml
sed -i "s/11.0.8-openjdk-centos-7-d292b7de4cfb/latest/g" search-services/packaging/src/docker/Dockerfile
cd $SOURCE_ROOT/SearchServices/search-services
mvn clean install -DskipTests=true
cd packaging/target/docker-resources/
sed -i 's/YourKit-JavaProfiler-2019.8-docker/YourKit-JavaProfiler-2021.3-docker/g' Dockerfile
docker build -t alfresco/alfresco-search-services:2.0.1 .
```

#### 3.8) Build Alfresco Activemq

```bash
cd $SOURCE_ROOT
git clone https://github.com/Alfresco/alfresco-docker-activemq.git
cd alfresco-docker-activemq
git checkout c951d6bd2f9f4ab4fb3cd124c3182cacf663fc4c
sed -i "s/FROM.*/FROM alfresco\/alfresco-base-java:latest/g" Dockerfile
docker build -t alfresco/alfresco-activemq:5.16.1 .
```

#### 3.9) Build Alfresco acs-community-ingress

```bash
cd $SOURCE_ROOT
git clone https://github.com/Alfresco/acs-ingress.git
cd acs-ingress
git checkout alfresco-acs-nginx-3.1.1
docker build -t alfresco/alfresco-acs-nginx:3.1.1 .
```

## Step 4: Start Alfresco service

#### 4.1) Get Alfresco docker compose file
```bash
cd $SOURCE_ROOT
mkdir -p docker-compose-source
cd docker-compose-source
wget -O docker-compose.yml https://raw.githubusercontent.com/Alfresco/acs-deployment/v5.0.1/docker-compose/community-docker-compose.yml
```

_*Note:*_ _Third Party Alfresco transformers (alfresco-pdf-renderer, imagemagick, libreoffice etc. ) are not supported on s390x. Please follow the steps given below to remove code relevant to these transformer._

```bash
sed -i -e '44d' -e '49,56d' docker-compose.yml
```

#### 4.2) Start Alfresco
```bash
cd $SOURCE_ROOT/docker-compose-source
docker-compose up
```

### Reference:
- https://www.alfresco.com/
