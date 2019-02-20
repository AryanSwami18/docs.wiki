# Building Helm
The instructions provided below specify the steps to build Helm version 2.11.0 on Linux on IBM Z for the following distributions:

* RHEL (7.4, 7.5, 7.6)
* SLES (12 SP3, 15)
* Ubuntu (16.04, 18.04)

_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified_

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it_

#### Step 1: Build using script

If you want to build Helm using manual steps, go to STEP 2.

Use the following commands to build Helm using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Helm). Please make sure you have wget installed.
    
```
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Helm/build_helm.sh

# Build Helm
bash build_helm.sh   [Provide -t option for executing build with tests]

```	
	
If the build completes successfully, go to STEP 5. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

#### Step 2: Install the Dependencies

* RHEL (7.4, 7.5, 7.6)
	```
	sudo yum install -y wget tar git make patch gcc
	```         

* SLES (12 SP3, 15)
	```
	sudo zypper install -y wget tar git make patch gcc
	```
	
* Ubuntu (16.04, 18.04)
	```
	sudo apt-get update
	sudo apt-get install -y wget tar git make golang-1.10 patch
	export PATH=/usr/lib/go-1.10/bin:$PATH
	```

* Go 1.10.4 (Only for RHEL and SLES)    
    ```
       cd /<source_root>/
       wget https://dl.google.com/go/go1.10.4.linux-s390x.tar.gz
       chmod ugo+r go1.10.4.linux-s390x.tar.gz
       sudo tar -C /usr/local -xzf go1.10.4.linux-s390x.tar.gz
       export PATH=/usr/local/go/bin:$PATH
       cd /usr/bin
       sudo ln gcc s390x-linux-gnu-gcc
    ```
* Install glide 
	```
	export GOPATH=/<source_root>/
	cd $GOPATH
	wget https://github.com/Masterminds/glide/releases/download/v0.13.1/glide-v0.13.1-linux-s390x.tar.gz
	tar -xzf glide-v0.13.1-linux-s390x.tar.gz
	export PATH=$GOPATH/linux-s390x:$PATH:$GOPATH/bin
	```

#### Step 3: Building Helm

 * Download Helm source code
	```
	mkdir -p $GOPATH/src/k8s.io
	cd $GOPATH/src/k8s.io
	git clone https://github.com/kubernetes/helm.git
	cd helm
	git checkout v2.11.0
	```
  
 * Create a patch file `patch_make.diff` with the following contents:
	```diff
	--- Makefile.oldfile    2018-12-13 04:34:24.650351849 -0500
	+++ Makefile.newfile    2018-12-13 04:35:17.100386722 -0500
	@@ -61,8 +61,8 @@
	 docker-binary: BINDIR = ./rootfs
	 docker-binary: GOFLAGS += -a -installsuffix cgo
	 docker-binary:
	-       GOOS=linux GOARCH=amd64 CGO_ENABLED=0 $(GO) build -o $(BINDIR)/helm $(GOFLAGS) -tags '$(TAGS)' -ldflags '$(LDFLAGS)' k8s.io/helm/cmd/helm
	-       GOOS=linux GOARCH=amd64 CGO_ENABLED=0 $(GO) build -o $(BINDIR)/tiller $(GOFLAGS) -tags '$(TAGS)' -ldflags '$(LDFLAGS)' k8s.io/helm/cmd/tiller
	+       GOOS=linux GOARCH=s390x CGO_ENABLED=0 $(GO) build -o $(BINDIR)/helm $(GOFLAGS) -tags '$(TAGS)' -ldflags '$(LDFLAGS)' k8s.io/helm/cmd/helm
	+       GOOS=linux GOARCH=s390x CGO_ENABLED=0 $(GO) build -o $(BINDIR)/tiller $(GOFLAGS) -tags '$(TAGS)' -ldflags '$(LDFLAGS)' k8s.io/helm/cmd/tiller

	 .PHONY: docker-build
	 docker-build: check-docker docker-binary
	```
	Apply patch using command mention below:
	```
	patch Makefile < patch_make.diff
	```
 * Build Helm and create Tiller docker image for s390x
	```
	cd $GOPATH/src/k8s.io/helm
	make bootstrap build
	make docker-build
	```
 * Copy binaries to /usr/bin
	```
	sudo cp $GOPATH/src/k8s.io/helm/bin/* /usr/bin
	```
	After execution of above steps, `gcr.io/kubernetes-helm/tiller:canary` image will be created.

#### Step 4: Testing (Optional)

 * Create a patch file `patch_test.diff` with the following contents:
	```diff
	--- Makefile.oldfile    2018-12-13 04:34:24.650351849 -0500
	+++ Makefile.newfile    2018-12-13 04:47:04.052018424 -0500
	@@ -84,7 +84,7 @@

	 .PHONY: test
	 test: build
	-test: TESTFLAGS += -race -v
	+test: TESTFLAGS += -v
	 test: test-style
	 test: test-unit
	```
	Apply patch using command mention below:
	```
	patch Makefile < patch_test.diff
	```
 * Run test cases
	```
	cd $GOPATH/src/k8s.io/helm/
	make test
	```

#### Step 5: Tiller Installation

Tiller, the server portion of Helm, typically runs inside of your Kubernetes cluster. But for development, it can also be run locally, and configured to talk to a remote Kubernetes cluster.

Tiller can be installed either from source, or from pre-built binary releases.

 * Running Tiller Locally (Using Binary)
	```
	mkdir -p /<source_root>/helm-bin && cd /<source_root>/helm-bin
	wget https://storage.googleapis.com/kubernetes-helm/helm-v2.11.0-linux-s390x.tar.gz
	tar -xzvf helm-v2.11.0-linux-s390x.tar.gz 
	cd /<source_root>/helm-bin/linux-s390x
	./tiller &
	export HELM_HOST=localhost:44134
	./helm version
	```
 * In-Cluster Installation

	* Prerequisites 

	You must have Kubernetes installed. At the time of creation of these build instructions Helm was verified using  Kubernetes version 1.12.3.
	You should also have a local configured copy of kubectl.
	Download Kubernetes binary from [Kubernetes](https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG-1.12.md#v1123).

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
 	export PATH=$GOPATH/src/k8s.io/helm/bin:$PATH
 	helm init --tiller-image gcr.io/kubernetes-helm/tiller:canary
 	```
 _**Note:** Once you have the Helm Client and Tiller successfully installed, you can move on to using Helm to manage charts._
	
#### References: 
[https://github.com/kubernetes/helm](https://github.com/kubernetes/helm)  
[https://docs.helm.sh/using_helm/#quickstart](https://docs.helm.sh/using_helm/#quickstart)