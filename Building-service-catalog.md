# Building service-catalog

The instructions provided below specify the steps to build [service-catalog client](https://github.com/kubernetes-incubator/service-catalog.git)  version 0.1.38 and deploy service catalog on k8s cluster on Linux on IBM Z for the following distributions:

* RHEL (7.4, 7.5, 7.6)
* SLES (12 SP3, 15)
* Ubuntu (16.04, 18.04)

_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified_

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it_

#### Step 1: Install the Dependencies

* RHEL (7.4, 7.5, 7.6)
    ```
    sudo yum install -y git make       
    ```
* SLES (12 SP3, 15)
    ```
    sudo zypper install -y git make  
    ```
* Ubuntu (16.04, 18.04)
    ```    
    sudo apt-get update
    sudo apt-get install -y git make 
    ```
* Docker packages are provided for SLES, Ubuntu and RHEL (7.5 or higher) in their respective repositories. Instructions for installing Docker on RHEL(7.3) can be found [here](http://www.ibm.com/developerworks/linux/linux390/docker.html). You may use the same instructions for RHEL (7.4, 7.5) as the binaries are expected to be compatible. More information about Docker CE can be found [here](https://docs.docker.com/install/).

* Install Go - Instructions for building Go can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go).

#### Step 2: Build and install service-catalog client

* Download service-catalog source code
    ```
    export GOPATH=/<source_root>/
    mkdir $GOPATH/bin
    mkdir -p $GOPATH/src/github.com/kubernetes-incubator
    cd $GOPATH/src/github.com/kubernetes-incubator
    git clone https://github.com/kubernetes-incubator/service-catalog.git
    cd service-catalog
    git checkout v0.1.38
    ```
   
* Create patch `Dockerfile.diff` with following content:

    ```diff
    @@ -12,16 +12,24 @@
     # See the License for the specific language governing permissions and
     # limitations under the License.

    -FROM golang:GO_VERSION
    +FROM s390x/golang:GO_VERSION

     # Install dep as root
     ENV DEP_VERSION=v0.5.0
    -RUN curl -sSL -o /usr/local/bin/dep https://github.com/golang/dep/releases/download/$DEP_VERSION/dep-linux-amd64 && \
    -    chmod +x /usr/local/bin/dep
    +RUN go get -u -v github.com/golang/dep/cmd/dep && \
    +    ln -s /go/bin/dep /usr/local/bin/dep

     # Install etcd
    -RUN curl -sSL https://github.com/coreos/etcd/releases/download/v3.2.24/etcd-v3.2.24-linux-amd64.tar.gz \
    -    | tar -vxz -C /usr/local/bin --strip=1 etcd-v3.2.24-linux-amd64/etcd
    +ENV ETCD_DATA_DIR=/data ETCD_UNSUPPORTED_ARCH=s390x
    +RUN mkdir -p /src/github.com/coreos && \
    +    cd /src/github.com/coreos && \
    +    rm -rf etcd && \
    +    git clone https://github.com/coreos/etcd && \
    +    cd etcd && \
    +    git checkout v3.2.24 && \
    +    mkdir -p /data && \
    +    ./build && \
    +    cd bin && cp -rf etcd etcdctl /usr/bin/

     # Install the golint, use this to check our source for niceness
     COPY vendor/golang.org /go/src/golang.org
    @@ -33,7 +41,11 @@

     # Install the azure client, used to publish svcat binaries
     ENV AZCLI_VERSION=v0.3.1
    -RUN curl -sLo /usr/local/bin/az https://github.com/carolynvs/az-cli/releases/download/$AZCLI_VERSION/az-linux-amd64 && \
    +RUN go get github.com/carolynvs/az-cli && \
    +    cd $GOPATH/src/github.com/carolynvs/az-cli/ && \
    +    git checkout $AZCLI_VERSION && \
    +    make build && \
    +    cp ./bin/az /usr/local/bin/az && \
         chmod +x /usr/local/bin/az

     # Create the full dir tree that we'll mount our src into when we run the image
    You have new mail in /var/spool/mail/root

    ```
    
    Apply patch using command mention below:
    
    ```
    patch --ignore-whitespace build/build-image/Dockerfile < Dockerfile.diff
    ```

* Build and install service-catalog client, svcat:
    ```
    cd $GOPATH/src/github.com/kubernetes-incubator/service-catalog
    make svcat-install ARCH=s390x
    export PATH=$GOPATH/src/github.com/kubernetes-incubator/service-catalog/bin/svcat:$PATH
    ```		  

#### Step 3: Test service-catalog (Optional)
* Make changes to `$GOPATH/src/github.com/kubernetes-incubator/service-catalog/Makefile`
    ```diff
    @@ -262,7 +262,7 @@

     test-unit: .init build
            @echo Running tests:
    -       $(DOCKER_CMD) go test -race $(UNIT_TEST_FLAGS) \
    +       $(DOCKER_CMD) go test $(UNIT_TEST_FLAGS) \
              $(addprefix $(SC_PKG)/,$(TEST_DIRS)) $(UNIT_TEST_LOG_FLAGS)

     test-update-goldenfiles: .init
    ```
    
* Run test cases
    ```
    cd $GOPATH/src/github.com/kubernetes-incubator/service-catalog
    make build ARCH=s390x
    make test-unit ARCH=s390x
    ```

#### Step 4: Deploy service-catalog to Kubernetes

Use the catalog chart to deploy the service-catalog into your cluster.
		
* Prerequisites 

     * Helm -- Instructions for install Helm can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Helm). Ensure that Step 4: Tiller Installation (In-Cluster Installation) is followed to install Helm inside kubernetes cluster .

* Install service-catalog

    * Create patch `values_yaml.diff` with following content:
    ```diff
    @@ -1,6 +1,6 @@
     # Default values for Service Catalog
     # service-catalog image to use
    -image: quay.io/kubernetes-service-catalog/service-catalog:v0.1.38
    +image: quay.io/kubernetes-service-catalog/service-catalog-s390x:v0.1.38
     # imagePullPolicy for the service-catalog; valid values are "IfNotPresent",
     # "Never", and "Always"
     imagePullPolicy: Always
    @@ -76,7 +76,7 @@
           # etcd URL(s); override this if NOT using embedded etcd
           servers: http://localhost:2379
           # etcd image to use
    -      image: quay.io/coreos/etcd:latest
    +      image: gcr.io/google_containers/etcd-s390x:3.2.24
           # imagePullPolicy for the etcd; valid values are "IfNotPresent",
           # "Never", and "Always"
           imagePullPolicy: Always
    ```
    
    Apply patch using command mention below:
    ```
    patch --ignore-whitespace charts/catalog/values.yaml < values_yaml.diff
    ```
    

    * Install service-catalog using Helm
    ```
    cd $GOPATH/src/github.com/kubernetes-incubator/service-catalog
    helm install charts/catalog \
    --name catalog --namespace catalog
    ```

    _**Note:** The helm chart will launch service-catalog controller-manager and an etcd server in the same pod as the service-catalog API server._
    
After execution of above steps, below images will be available:  
* quay.io/kubernetes-service-catalog/service-catalog-s390x
* gcr.io/google_containers/etcd-s390x
* scbuildimage
	
#### References: 
https://github.com/kubernetes-incubator/service-catalog/
