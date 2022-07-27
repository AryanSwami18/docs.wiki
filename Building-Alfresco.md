# Building Alfresco

_**ATTENTION!!! This package uses Log4j. Please see details [here](https://hub.alfresco.com/t5/alfresco-content-services-blog/cve-2021-44228-related-to-apache-log4j-security-advisory/ba-p/310717), for the updates on security vulnerabilities.**_

The instructions provided below specify the steps to build [Alfresco](https://www.alfresco.com/) version 7.2.0 on Linux on IBM Z for following distributions:

*   RHEL (7.8, 7.9, 8.4, 8.5, 8.6)
*   SLES (12 SP5, 15 SP3, 15 SP4)
*   Ubuntu (18.04, 20.04, 21.10, 22.04)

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
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Alfresco/7.2.0/build_alfresco.sh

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
  * RHEL (8.4, 8.5, 8.6)
    ```bash
    sudo yum install -y git gcc maven make java-1.8.0-openjdk-devel wget ant iptables-services procps-ng xz curl patch
    ```
  * SLES (12 SP5, 15 SP3, 15 SP4)
    ```bash
    sudo zypper install -y git gcc make java-1_8_0-openjdk-devel wget ant iptables procps xz curl patch awk
    ```
  * Ubuntu (18.04, 20.04, 21.10, 22.04)
    ```bash
    sudo apt-get update
    sudo apt-get install -y git gcc maven make openjdk-8-jdk wget ant iptables procps xz-utils curl patch
    ```

#### 2.1) Download and Install Java
 * With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9)
    * Download and install IBM Semeru Runtime (Java 11) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).

```bash
cd $SOURCE_ROOT
curl -SL -o semeru.tar.gz https://github.com/ibmruntimes/semeru11-binaries/releases/download/jdk-11.0.14.1%2B1_openj9-0.30.1/ibm-semeru-open-jdk_s390x_linux_11.0.14.1_1_openj9-0.30.1.tar.gz
sudo mkdir -p /opt/java
sudo tar -zxvf  semeru.tar.gz -C /opt/java --strip-components 1
rm -rf semeru.tar.gz
export JAVA_HOME=/opt/java
```
    
  * With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)
    * Download and install Eclipse Adoptium Temurin Runtime (Java 11) from [here](https://adoptium.net/releases.html?variant=openjdk11&jvmVariant=hotspot).

```bash
cd $SOURCE_ROOT
curl -SL -o adoptium_temurin.tar.gz https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.14.1%2B1/OpenJDK11U-jdk_s390x_linux_hotspot_11.0.14.1_1.tar.gz
sudo mkdir -p /opt/java
sudo tar -zxvf  adoptium_temurin.tar.gz -C /opt/java --strip-components 1
rm -rf adoptium_temurin.tar.gz
export JAVA_HOME=/opt/java
```

```bash
export PATH=/usr/sbin:$PATH  #Only for RHEL and SLES
sudo update-alternatives --install "/usr/bin/java" "java" "/opt/java/bin/java" 40
sudo update-alternatives --install "/usr/bin/javac" "javac" "/opt/java/bin/javac" 40
sudo update-alternatives --set java "/opt/java/bin/java"
sudo update-alternatives --set javac "/opt/java/bin/javac"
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
sed -i "s/FROM.*/FROM registry.access.redhat.com\/ubi7\/ubi:7.9-681 AS ubi7/g" Dockerfile
cd $SOURCE_ROOT/alfresco-docker-base-java
cp $SOURCE_ROOT/adoptium_temurin.tar.gz .
export java_filename='adoptium_temurin.tar.gz'
docker build -t alfresco/alfresco-base-java .  --build-arg JAVA_PKG="${java_filename}" --no-cache
```

#### 3.2) Build alfresco-base-tomcat image

```bash
cd $SOURCE_ROOT
git clone https://github.com/Alfresco/alfresco-docker-base-tomcat
cd alfresco-docker-base-tomcat
git checkout 19ac8029da07aeda6e23b7656e763650c5727f31
sed -i "s/FROM.*/FROM alfresco\/alfresco-base-java:latest/g" java-11/centos-7/Dockerfile
(cd java-11/centos-7 && docker build -t java-11-centos-7 .)
cd $SOURCE_ROOT/alfresco-docker-base-tomcat
sed -i "s/openssl-1.0.2k-21.el7_9/openssl-devel/g" Dockerfile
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

    export JAVA_HOME=/opt/java

```

#### 3.4) Build alfresco-community-repo

```bash
cd $SOURCE_ROOT
git clone https://github.com/Alfresco/alfresco-community-repo.git
cd alfresco-community-repo
git checkout 14.145 
sed -i "s/FROM.*/FROM alfresco\/alfresco-base-tomcat:latest/g" packaging/docker-alfresco/Dockerfile
mvn clean install -DskipTests=true -Dversion.edition=Community -Pbuild-docker-images -Dimage.tag=14.145
```

#### 3.5) Build acs-community-packaging

```bash
cd $SOURCE_ROOT
git clone https://github.com/Alfresco/acs-community-packaging.git
cd acs-community-packaging
git checkout 7.2.0
mvn clean install -Pbuild-docker-images -Dmaven.javadoc.skip=true  -Dimage.tag=7.2.0
```

#### 3.6) Build Alfresco share

```bash
cd $SOURCE_ROOT
git clone https://github.com/Alfresco/share.git
cd share
git checkout alfresco-share-parent-7.0.0
cd packaging/docker
sed -i "s/9.0.41-java-11-openjdk-centos-8/latest/g" Dockerfile
mvn clean install -Dimage.tag=7.2.0 -Plocal
```

#### 3.7) Build Alfresco Search Services

```bash
cd $SOURCE_ROOT
git clone https://github.com/Alfresco/SearchServices.git
cd SearchServices
git checkout 2.0.3
sed -i "220 s/true/false/g" pom.xml
sed -i "s/11.0.13-centos-7@sha256:c1e399d1bbb5d08e0905f1a9ef915ee7c5ea0c0ede11cc9bd7ca98532a9b27fa/latest/g" search-services/packaging/src/docker/Dockerfile
cd $SOURCE_ROOT/SearchServices/search-services
mvn clean install -DskipTests=true
cd packaging/target/docker-resources/
sed -i "s/YourKit-JavaProfiler-2019.8-b142-docker/YourKit-JavaProfiler-2021.3-docker/g" Dockerfile
sed -i "220 s/download.yourkit.com\/yjp\/2019.8/www.yourkit.com\/download/docker/g" Dockerfile
sed -i "64 s/download.yourkit.com\/yjp\/2019.8/www.yourkit.com\/download/docker/g" Dockerfile

docker build -t alfresco/alfresco-search-services:2.0.3 .
```

#### 3.8) Build Alfresco Activemq

```bash
cd $SOURCE_ROOT
git clone https://github.com/Alfresco/alfresco-docker-activemq.git
cd alfresco-docker-activemq
git checkout 8794bf691f0e54dc30fa203d4e7f085297d33730
sed -i "s/FROM.*/FROM alfresco\/alfresco-base-java:latest/g" Dockerfile
docker build -t alfresco/alfresco-activemq:5.16.4 .
```

#### 3.9) Build Alfresco acs-community-ingress

```bash
cd $SOURCE_ROOT
git clone https://github.com/Alfresco/acs-ingress.git
cd acs-ingress
git checkout alfresco-acs-nginx-3.2.0
docker build -t alfresco/alfresco-acs-nginx:3.2.0 .
```

## Step 4: Start Alfresco service

#### 4.1) Get Alfresco docker compose file
```bash
cd $SOURCE_ROOT
mkdir -p docker-compose-source
cd docker-compose-source
wget -O docker-compose.yml https://raw.githubusercontent.com/Alfresco/acs-deployment/v5.2.0/docker-compose/community-docker-compose.yml
```

_*Note:*_ _Third Party Alfresco transformers (alfresco-pdf-renderer, imagemagick, libreoffice etc. ) are not supported on s390x. Please follow the steps given below to remove code relevant to these transformer._

```bash
sed -i -e '45d' -e '50,56d' docker-compose.yml
sed -i "s/5.16.4-jre11-centos7/5.16.4/g" docker-compose.yml
```

#### 4.2) Start Alfresco
```bash
cd $SOURCE_ROOT/docker-compose-source
docker-compose up
```

### Reference:
- https://www.alfresco.com/
