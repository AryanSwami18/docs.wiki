# Building Helm
The instructions provided below specify the steps to build Helm version 2.14.2 on Linux on IBM Z for the following distributions:

* RHEL (7.5, 7.6, 8.0)
* SLES (12 SP4, 15, 15 SP1)
* Ubuntu (16.04, 18.04, 19.04)

_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified_

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it_

#### Step 1: Build using script

If you want to build Helm using manual steps, go to STEP 2.

Use the following commands to build Helm using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Helm). Please make sure you have wget installed.
    
```
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Helm/2.14.2/build_helm.sh

# Build Helm
bash build_helm.sh

```	
	
If the build completes successfully, go to STEP 4. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

#### Step 2: Install the Dependencies

* RHEL (7.5, 7.6, 8.0)
	```
	sudo yum install -y wget tar git make iptables-devel.s390x iptables-utils.s390x iptables.s390x patch socat
	```    

* SLES (12 SP4, 15, 15 SP1)
	```
	sudo zypper install -y wget tar git iptables patch curl device-mapper-devel bison make which socat gzip
	```
	
* Ubuntu (16.04, 18.04, 19.04)
	```
	sudo apt-get update
	sudo apt-get install -y wget tar git socat
	```
    
* Docker packages are provided for SLES, Ubuntu and RHEL (7.5 or higher) in their respective repositories. Instructions for installing Docker on RHEL(7.3) can be found [here](http://www.ibm.com/developerworks/linux/linux390/docker.html). You may use the same instructions for RHEL (7.5, 7.6, 8.0) as the binaries are expected to be compatible. More information about Docker CE can be found [here](https://docs.docker.com/install/).

#### Step 3: Building Helm's tiller image

 * Download Helm source code
	```
	mkdir -p $GOPATH/src/k8s.io
	cd $GOPATH/src/k8s.io
	git clone https://github.com/kubernetes/helm.git
	cd helm
	git checkout v2.14.2
    cd rootfs
    wget https://get.helm.sh/helm-v2.14.2-linux-s390x.tar.gz
    tar -xzvf helm-v2.14.2-linux-s390x.tar.gz
    mv linux-s390x/helm .
    mv linux-s390x/tiller .
	```
  
 * Create a patch file `patch_make.diff` with the following contents:
 
```diff
@@ -81,7 +81,7 @@ docker-binary:
        GOOS=linux GOARCH=amd64 CGO_ENABLED=0 $(GO) build -o $(BINDIR)/tiller $(GOFLAGS) -tags '$(TAGS)' -ldflags '$(LDFLAGS)' k8s.io/helm/cmd/tiller

 .PHONY: docker-build
-docker-build: check-docker docker-binary
+docker-build: check-docker
        docker build --rm -t ${IMAGE} rootfs
        docker tag ${IMAGE} ${MUTABLE_IMAGE}

```

Apply patch using command mentioned below:
	
```
cd $GOPATH/src/k8s.io/helm
patch --ignore-whitespace Makefile < patch_make.diff
```
	
 * Build tiller docker image for s390x
	```
	cd $GOPATH/src/k8s.io/helm
	make docker-build
	```
	After execution of above steps, `gcr.io/kubernetes-helm/tiller:canary` image will be created.


#### Step 4: Tiller Verification
Tiller, the server portion of Helm, typically runs inside of your Kubernetes cluster. But for development, it can also be run locally, and configured to talk to a remote Kubernetes cluster.

 * Running Tiller Locally (Using Binary)
	```
	cd $GOPATH/src/k8s.io/helm/rootfs
	./tiller &
	export HELM_HOST=localhost:44134
	./helm version
	```
 * In-Cluster Installation

	* Prerequisites 

	You must have Kubernetes installed. At the time of creation of these build instructions Helm was verified using  Kubernetes version 1.15.0.
	You should also have a local configured copy of kubectl.
	Download Kubernetes binary from [Kubernetes](https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG-1.13.md#v1132).

	* Configure Tiller with `cluster-admin` access
 	```
 	kubectl create clusterrolebinding tiller-cluster-admin \
 	 --clusterrole=cluster-admin \
 	 --serviceaccount=kube-system:default
 	```

	* Master Isolation
	```
 	kubectl taint nodes --all node-role.kubernetes.io/master-
 	``` 		
		
	* Initialize Helm
	```
 	export PATH=$GOPATH/src/k8s.io/helm/rootfs:$PATH
 	helm init --tiller-image gcr.io/kubernetes-helm/tiller:canary
 	```
 _**Note:** Once you have the Helm Client and Tiller successfully installed, you can move on to using Helm to manage charts._
	
#### References: 
[https://github.com/kubernetes/helm](https://github.com/kubernetes/helm)  
[https://docs.helm.sh/using_helm/#quickstart](https://docs.helm.sh/using_helm/#quickstart)