# Building Alfresco

The instructions provided below specify the steps to build [Alfresco](https://www.alfresco.com/) version 6.2 on Linux on IBM Z for following distributions:

*   RHEL (7.8, 8.1, 8.2)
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
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Alfresco/6.2/build_alfresco.sh

# Build Alfresco
bash build_alfresco.sh
```

### Step 2: Install dependencies
  ```bash
  export SOURCE_ROOT=/<source_root>/
  ``` 

  * RHEL 7.8
    ```bash
    sudo yum install -y ant git gcc make sudo wget curl java-1.8.0-openjdk.s390x java-1.8.0-openjdk-devel.s390x unzip
    ```
  * RHEL (8.1, 8.2)
	  ```bash		
  	sudo yum install -y ant git gcc make sudo wget curl texinfo maven java-1.8.0-openjdk.s390x java-1.8.0-openjdk-devel.s390x unzip
  	```
  * SLES (12 SP5, 15 SP2)
  	```bash		
	  sudo zypper install -y ant awk texinfo git gcc make sudo wget curl java-1_8_0-openjdk-devel unzip
	  ```  
  * Ubuntu (18.04, 20.04)
    ```bash		
    sudo apt-get update
    sudo apt-get install -y ant git gcc make sudo wget curl maven openjdk-8-jdk unzip
    ```

#### 2.1) Download and install Java
```bash
cd $SOURCE_ROOT
wget https://github.com/AdoptOpenJDK/openjdk11-binaries/releases/download/jdk-11.0.9%2B11_openj9-0.23.0/OpenJDK11U-jdk_s390x_linux_openj9_11.0.9_11_openj9-0.23.0.tar.gz
tar -xf OpenJDK11U-jdk_s390x_linux_openj9_11.0.9_11_openj9-0.23.0.tar.gz
sudo mkdir -p /usr/lib/jvm
sudo cp -r jdk-11.0.9+11 /usr/lib/jvm/

export PATH=/usr/sbin:$PATH  #Only for RHEL and SLES
sudo update-alternatives --install "/usr/bin/java" "java" "/usr/lib/jvm/jdk-11.0.9+11/bin/java" 0
sudo update-alternatives --install "/usr/bin/javac" "javac" "/usr/lib/jvm/jdk-11.0.9+11/bin/javac" 0
sudo update-alternatives --set java "/usr/lib/jvm/jdk-11.0.9+11/bin/java"
sudo update-alternatives --set javac "/usr/lib/jvm/jdk-11.0.9+11/bin/javac"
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
git checkout 95a01c3757124936aaa33abda91bb6a8914e66e4
sed -i "s/centos/s390x\/clefos/g" Dockerfile
cp $SOURCE_ROOT/OpenJDK11U-jdk_s390x_linux_openj9_11.0.9_11_openj9-0.23.0.tar.gz .
export java_filename='OpenJDK11U-jdk_s390x_linux_openj9_11.0.9_11_openj9-0.23.0.tar.gz'
docker build --build-arg JAVA_PKG="${java_filename}" -t alfresco/alfresco-base-java .
```

#### 3.2) Build alfresco-base-tomcat image

```bash
cd $SOURCE_ROOT
git clone https://github.com/Alfresco/alfresco-docker-base-tomcat
cd alfresco-docker-base-tomcat
git checkout 78b79bab6dd6f0b96dfa2ecc4afb90af821167c4
sed -i -e '47,47s/apr-1.4.8-5.el7/apr/g' -e '54,54s/gcc-4.8.5-39.el7/gcc/g' Dockerfile
docker build -t alfresco/alfresco-base-tomcat:8.5.43-java-11-openjdk-centos-7 --build-arg ALFRESCO_BASE_JAVA=alfresco/alfresco-base-java:latest .
```

#### 3.3) Build acs-community-packaging

```bash
cd $SOURCE_ROOT
git clone https://github.com/Alfresco/acs-community-packaging.git
cd acs-community-packaging
git checkout acs-community-packaging-6.2.0-ga
cd docker-alfresco 
mvn clean install
docker build --tag alfresco/alfresco-content-repository-community:6.2.0-ga .
```

#### 3.4) Build Alfresco share

* Switch jdk to use Openjdk 
    * RHEL
    ```bash
    sudo update-alternatives --set java "java-1.8.0-openjdk.s390x"
    sudo update-alternatives --set javac "java-1.8.0-openjdk.s390x"
    export JAVA_HOME="$(readlink -f /etc/alternatives/javac | sed 's:/bin/javac::')"
    ```
    * SLES
    ```bash
    sudo update-alternatives --set java "/usr/lib64/jvm/jre-1.8.0-openjdk/bin/java"
    sudo update-alternatives --set javac "/usr/lib64/jvm/java-1.8.0-openjdk/bin/javac"
    export JAVA_HOME="$(readlink -f /etc/alternatives/javac | sed 's:/bin/javac::')"
    ```
    * ubuntu
    ```bash
    sudo update-alternatives --set java "/usr/lib/jvm/java-8-openjdk-s390x/jre/bin/java"
    sudo update-alternatives --set javac "/usr/lib/jvm/java-8-openjdk-s390x/bin/javac"
    export JAVA_HOME="$(readlink -f /etc/alternatives/javac | sed 's:/bin/javac::')"
    ```

* Build native jffi jar

```bash
cd $SOURCE_ROOT
git clone https://github.com/jnr/jffi.git
cd jffi
git checkout 1.2.11
curl https://github.com/jnr/jffi/commit/e2c2a92d88b78b82f8803d7b16a19898ffdc8652.patch  | git apply
ant jar && ant archive-platform-jar && mvn package
mkdir -p ~/.m2/repository/com/github/jnr/jffi/1.2.11
cp target/jffi-1.2.11-native.jar ~/.m2/repository/com/github/jnr/jffi/1.2.11

sudo cp /lib64/libc-* /lib/  #Only for SLES 12 SP5 and RHEL 7.8

#Revert to Adoptopenjdk 11
sudo update-alternatives --set java "/usr/lib/jvm/jdk-11.0.9+11/bin/java"
sudo update-alternatives --set javac "/usr/lib/jvm/jdk-11.0.9+11/bin/javac"
export JAVA_HOME="$(readlink -f /etc/alternatives/javac | sed 's:/bin/javac::')"
```

* Build share docker image
```bash
cd $SOURCE_ROOT
git clone https://github.com/Alfresco/share.git
cd share
git checkout alfresco-share-parent-6.2.0
cd packaging/docker
mvn install -Dimage.tag=6.2.0 -Plocal
```

#### 3.5) Build Alfresco Search Services

```bash
cd $SOURCE_ROOT
git clone https://github.com/Alfresco/SearchServices.git
cd SearchServices
git checkout 1.4.0
sed  -i "/yum update/d" search-services/packaging/src/docker/Dockerfile
sed -i "s/11.0.1-openjdk-centos-7-3e4e9f4e5d6a/latest/g" search-services/packaging/src/docker/Dockerfile
cd $SOURCE_ROOT/SearchServices/search-services
mvn clean install -DskipTests=true
cd packaging/target/docker-resources/
docker build -t alfresco/alfresco-search-services:1.4.0 .
```

#### 3.6) Build Alfresco Activemq

```bash
cd $SOURCE_ROOT
git clone https://github.com/Alfresco/alfresco-docker-activemq.git
git checkout 0cda3a177857ce379155cfe7421f33cddd2ad2ba
cd alfresco-docker-activemq
sed -i "s/FROM.*/FROM alfresco\/alfresco-base-java:latest/g" Dockerfile
docker build -t alfresco/alfresco-activemq:5.15.8 .
```

#### 3.7) Build Alfresco acs-community-ingress

```bash
cd $SOURCE_ROOT
git clone https://github.com/Alfresco/acs-ingress.git
cd acs-ingress
git checkout acs-community-ngnix-1.0.0
docker build -t alfresco/acs-community-ngnix:1.0.0 .
```


## Step 4: Start Alfresco service

#### 4.1) Get Alfresco docker compose file
```bash
cd $SOURCE_ROOT
mkdir -p docker-compose-source
cd docker-compose-source
wget https://www.alfresco.com/system/files_force/docker-compose-6.2-ga.zip
unzip docker-compose-6.2-ga.zip
```

_*Note:*_ _Third Party Alfresco transformers (alfresco-pdf-renderer, imagemagick, libreoffice etc. ) are not supported on s390x. Please follow the steps given below to remove code relevant to these transformer._

```bash
sed -i -e '34,41s/true/false/g' -e '35,39d' -e '42,46d' -e '52,90d' docker-compose.yml
```

#### 4.2) Start Alfresco
```bash
cd $SOURCE_ROOT/docker-compose-source
docker-compose up
```
	
### Reference:

https://www.alfresco.com/	
