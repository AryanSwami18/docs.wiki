# Building Kubernetes Minikube
The instructions provided below specify the steps to build [Minikube](https://github.com/kubernetes/minikube) version v1.2.0 on Linux on IBM Z for following distributions:

*	RHEL (7.5, 7.6, 8.0)  
*	SLES (12 SP4, 15)  
*	Ubuntu (16.04, 18.04, 19.04)  

_**General Notes:**_ 	 
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

### Building Minikube

1. Build using script

If you want to build Minikube using manual steps, go to STEP 2.

Use the following commands to build Minikube using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Minikube). Please make sure you have wget installed.
    
```
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Minikube/1.2.0/build_minikube.sh

# Build Minikube
bash build_minikube.sh   [Provide -t option for executing build with tests]

```	
	
If the build completes successfully, go to STEP 6. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

2. Install the build dependencies

    * RHEL (7.5, 7.6)
    ```shell
    sudo yum install tar wget gcc git make python curl libvirt-devel
    ```
	
	* RHEL (8.0)
    ```shell
    sudo yum install tar wget gcc git make python2 curl libvirt-devel patch
    ```

    * SLES 12 SP4
    ```shell
    sudo zypper install tar wget gcc git make python curl libvirt libvirt-devel libtasn1-devel which
    ```
    
	* SLES 15
    ```shell
    sudo zypper install tar wget gcc git make python curl libvirt-devel
    ```
	
    * Ubuntu (16.04, 18.04, 19.04)
    ```shell
    sudo apt-get update
    sudo apt-get install tar wget gcc git make python curl libvirt-dev
    ```
    * Docker packages are provided for SLES, Ubuntu and RHEL(7.5 or higher) in their respective repositories. Instructions for installing Docker on RHEL can be found [here](https://www.ibm.com/developerworks/linux/linux390/docker.html).You may use the same instructions for RHEL (7.5, 7.6, 8.0) as the binaries are expected to be compatible. More information about Docker CE can be found [here](https://docs.docker.com/install/).

3. Install Go - Instructions for building Go can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go).
  
4. Build the Minikube

    * Get Minikube source code
    	 ```shell
        export GOPATH=/<source_root>/
        export PATH=$GOPATH/bin:$PATH
        git clone https://github.com/kubernetes/minikube.git $GOPATH/src/k8s.io/minikube
        cd $GOPATH/src/k8s.io/minikube
        git checkout v1.2.0
        ```
        
    * Modify the `Makefile`
        ```diff
		@@ -176,7 +176,7 @@ integration: out/minikube

		 .PHONY: integration-none-driver
		 integration-none-driver: e2e-linux-$(GOARCH) out/minikube-linux-$(GOARCH)
		-       sudo -E out/e2e-linux-$(GOARCH) -testdata-dir "test/integration/testdata" -minikube-start-args="--vm-driver=none" -test.v -test.timeout=60m -binary=out/minikube-linux-amd64 $(TEST_ARGS)
		+       sudo -E out/e2e-linux-$(GOARCH) -testdata-dir "test/integration/testdata" -minikube-start-args="--vm-driver=none" -test.v -test.timeout=60m -binary=out/minikube-linux-s390x $(TEST_ARGS)

		 .PHONY: integration-versioned
		 integration-versioned: out/minikube
        ```
	
	* Modify `deploy/addons/addon-manager.yaml.tmpl`
        ```diff
		@@ -25,7 +25,7 @@ spec:
		   hostNetwork: true
		   containers:
		   - name: kube-addon-manager
		-    image: {{default "k8s.gcr.io" .ImageRepository}}/kube-addon-manager{{.ExoticArch}}:v9.0
		+    image: {{default "k8s.gcr.io" .ImageRepository}}/kube-addon-manager-{{.ExoticArch}}:v9.0
			 env:
			 - name: KUBECONFIG
			   value: /var/lib/minikube/kubeconfig
        ```
		
	* Modify `deploy/addons/storage-provisioner/storage-provisioner.yaml.tmpl`
        ```diff
		@@ -51,7 +51,7 @@ spec:
		   hostNetwork: true
		   containers:
		   - name: storage-provisioner
		-    image: {{default "gcr.io/k8s-minikube" .ImageRepository}}/storage-provisioner{{.ExoticArch}}:v1.8.1
		+    image: {{default "gcr.io/k8s-minikube" .ImageRepository}}/storage-provisioner-{{.ExoticArch}}:v1.8.1
			 command: ["/storage-provisioner"]
			 imagePullPolicy: IfNotPresent
			 volumeMounts:
        ```	
        
    * Modify `deploy/storage-provisioner/Dockerfile`
        ```diff
		@@ -12,6 +12,6 @@
		 # See the License for the specific language governing permissions and
		 # limitations under the License.

		-FROM scratch
		+FROM ubuntu:16.04
		 COPY out/storage-provisioner storage-provisioner
		 CMD ["/storage-provisioner"]
        ```
        
    * Build the Minikube
        ```shell
        cd $GOPATH/src/k8s.io/minikube
		sudo ln -s /usr/bin/gcc /usr/bin/s390x-linux-gnu-gcc (For RHEL and SLES only)
        make out/minikube-linux-s390x
		sudo cp ./out/minikube-linux-s390x /usr/bin/minikube
        ```

5. Execute test suite
   ```shell
   cd $GOPATH/src/k8s.io/minikube
   go get -u github.com/golangci/golangci-lint/cmd/golangci-lint
   mkdir -p $GOPATH/src/k8s.io/minikube/out/linters
   cp $GOPATH/bin/golangci-lint $GOPATH/src/k8s.io/minikube/out/linters/
   make test
   ```

6. Test Minikube service
    ```shell
    cd $GOPATH/src/k8s.io/minikube
    make storage-provisioner-image
    curl -Lo kubectl https://storage.googleapis.com/kubernetes-release/release/$(curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt)/bin/linux/s390x/kubectl && chmod +x kubectl && sudo cp kubectl /usr/local/bin/ && rm kubectl
    
    export MINIKUBE_WANTUPDATENOTIFICATION=false
    export MINIKUBE_WANTREPORTERRORPROMPT=false
    export MINIKUBE_HOME=$HOME
    export CHANGE_MINIKUBE_NONE_USER=true
    mkdir $HOME/.kube
    touch $HOME/.kube/config
    export KUBECONFIG=$HOME/.kube/config
    sudo -E ./out/minikube-linux-s390x start --vm-driver=none
    ```
    _**Note:**_
    * _Above command will bring the single kubernetes cluster. The cluster can be viewed using the following command:_
    
    ```shell
    kubectl get pods --all-namespaces
    ```
    Output should look similar to this:
    ```
	NAMESPACE     NAME                               READY   STATUS    RESTARTS   AGE
	kube-system   coredns-5c98db65d4-wlvdk           1/1     Running   0          93s
	kube-system   coredns-5c98db65d4-zn9lc           1/1     Running   0          93s
	kube-system   etcd-minikube                      1/1     Running   0          44s
	kube-system   kube-addon-manager-minikube        1/1     Running   0          22s
	kube-system   kube-apiserver-minikube            1/1     Running   0          32s
	kube-system   kube-controller-manager-minikube   1/1     Running   0          24s
	kube-system   kube-proxy-v6cdd                   1/1     Running   0          93s
	kube-system   kube-scheduler-minikube            1/1     Running   0          22s
	kube-system   storage-provisioner                1/1     Running   0          92s
    ```

### References:
https://github.com/kubernetes/minikube.git