# Building Istio

The instructions provided below specify the steps to build [Istio](https://github.com/istio/istio) version 1.3.4 on Linux on IBM Z for following distributions:

* RHEL (7.5, 7.6, 7.7, 8.0)  
* SLES (12 SP4, 15 SP1)
* Ubuntu (16.04, 18.04, 19.10)

### _**General Note:**_
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory /<source_root>/ will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Build using script

If you want to build Istio using manual steps, go to step 2.

Use the following commands to build Istio using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Istio). Please make sure you have wget and Docker installed.
    
```
wget https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Istio/1.3.4/build_istio.sh

# Build Istio
bash build_istio.sh  
```	
If the build completes successfully, go to Step 4. In case of error, check logs for more details or go to Step 2 to follow manual build steps.


## Step 2: Install the dependencies   
  ```
  export SOURCE_ROOT=/<source_root>/
  ```

* Istio Proxy - v1.3.4 (RHEL, SLES, Ubuntu)      
  Instructions for building Istio Proxy are provided [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Istio-Proxy) 

* RHEL (7.5, 7.6, 7.7, 8.0)
  ```
  sudo yum install -y wget tar make zip unzip git vim binutils-devel bzip2 which automake autoconf libtool zlib pkgconfig zlib-devel curl bison libcurl-devel mercurial
  ```

* SLES (12 SP4, 15 SP1)
  ```  
   sudo zypper install -y wget tar make zip unzip git vim binutils-devel bzip2 glibc-devel makeinfo zlib-devel curl which automake autoconf libtool zlib pkg-config libcurl-devel mercurial patch
   ```

* Ubuntu (16.04, 18.04, 19.10)  
  ```
  sudo apt-get update  
  sudo apt-get install -y pkg-config zip tar zlib1g-dev unzip git vim tar wget automake autoconf libtool make curl libcurl3-dev bzip2 mercurial patch
  ```	

* Install Go - v1.13 
 
  ```
  cd $SOURCE_ROOT
  wget https://storage.googleapis.com/golang/go1.13.linux-s390x.tar.gz
  tar -xzf go1.13.linux-s390x.tar.gz
  sudo ln -sf /usr/bin/gcc /usr/bin/s390x-linux-gnu-gcc (Only for RHEL and SLES)
  export PATH=$SOURCE_ROOT/go/bin:$PATH
  export GOROOT=$SOURCE_ROOT/go
  go version
  ``` 

* Install Helm - v2.9.1
 
  ```
  export GOPATH=$SOURCE_ROOT
  cd $GOPATH
  wget https://github.com/Masterminds/glide/releases/download/v0.13.0/glide-v0.13.0-linux-s390x.tar.gz
  tar -xzf glide-v0.13.0-linux-s390x.tar.gz
  export PATH=$GOPATH/linux-s390x:$PATH
  git clone https://github.com/kubernetes/helm.git $GOPATH/src/k8s.io/helm
  cd $GOPATH/src/k8s.io/helm
  git checkout v2.9.1
  make bootstrap build
  ``` 
  _**Note:**_ The `helm` binary will be created in `$GOPATH/src/k8s.io/helm/bin/` folder .
    

## Step 3: Download, configure and build Istio

#### 3.1)  Download Istio
  ```
  cd $GOPATH
  export PATH=$PATH:$GOPATH/bin
  mkdir -p $GOPATH/src/istio.io && cd $GOPATH/src/istio.io
  git clone https://github.com/istio/istio.git
  cd istio
  git checkout 1.3.4
  ```

#### 3.2)  Edit `$GOPATH/src/istio.io/istio/bin/init.sh` file to refer to local Envoy binaries:

  ```diff
  --- a/bin/init.sh
  +++ b/bin/init.sh
  @@ -96,13 +96,17 @@ function download_envoy_if_necessary () {

       # Download and extract the binary to the output directory.
       echo "Downloading Envoy: ${DOWNLOAD_COMMAND} $1 to $2"
  -    time ${DOWNLOAD_COMMAND} "$1" | tar xz
  +    #time ${DOWNLOAD_COMMAND} "$1" | tar xz

       # Copy the extracted binary to the output location
  -    cp usr/local/bin/envoy "$2"
  +    if [[ "$2" ==  "$ISTIO_ENVOY_LINUX_DEBUG_PATH" ]] ; then
  +      cp /local-debug-envoy-directory/bin/debug/envoy "$2"
  +    else
  +      cp /local-release-envoy-directory/bin/release/envoy "$2"
  +    fi

       # Remove the extracted binary.
  -    rm -rf usr
  +    #rm -rf usr

       # Make a copy named just "envoy" in the same directory (overwrite if necessary).
       echo "Copying $2 to $(dirname "$2")/envoy"
  ```  

#### 3.3)  Edit file `$GOPATH/src/istio.io/istio/bin/init_helm.sh` to refer to local Helm binary: 

  ```diff
  --- a/bin/init_helm.sh
  +++ b/bin/init_helm.sh
  @@ -67,10 +67,11 @@ if [ ! -f "${ISTIO_OUT}/version.helm.${HELM_VER}" ] ; then
       TD=$(mktemp -d)
       # Install helm. Please keep it in sync with .circleci
       cd "${TD}" && \
  -        curl -Lo "${TD}/helm.tgz" "https://storage.googleapis.com/kubernetes-helm/helm-${HELM_VER}-${LOCAL_OS}-amd64.tar.gz" && \
  -        tar xfz helm.tgz && \
  -        mv ${LOCAL_OS}-amd64/helm "${ISTIO_OUT}/helm-${HELM_VER}" && \
  -        cp "${ISTIO_OUT}/helm-${HELM_VER}" "${ISTIO_OUT}/helm" && \
  +        #curl -Lo "${TD}/helm.tgz" "https://storage.googleapis.com/kubernetes-helm/helm-${HELM_VER}-${LOCAL_OS}-amd64.tar.gz" && \
  +        #tar xfz helm.tgz && \
  +        #mv ${LOCAL_OS}-amd64/helm "${ISTIO_OUT}/helm-${HELM_VER}" && \
  +        #cp "${ISTIO_OUT}/helm-${HELM_VER}" "${ISTIO_OUT}/helm" && \
  +        cp $GOPATH/src/k8s.io/helm/bin/helm "${ISTIO_OUT}/helm" && \
           rm -rf "${TD}" && \
           touch "${ISTIO_OUT}/version.helm.${HELM_VER}"
   fi
  ``` 	
	
#### 3.4) Build Istio

  ```
  cd $GOPATH/src/istio.io/istio
  sudo env PATH=$PATH make build
  ```
   
## Step 4: Run the test cases (optional)
  
  ```
  cd $GOPATH/src/istio.io/istio
  sudo env PATH=$PATH make test
  ```
  _**Note:** Test cases ( `TestEnvoy/envoyInit` ) and ( `TestEnvoy/service` ) are failing on both x86 and s390x ._

## Step 5: Istio Integration 
      
  *  [Istio with Kubernetes](https://github.com/linux-on-ibm-z/docs/wiki/Building-Istio-with-Kubernetes) 

## Reference
https://istio.io/
