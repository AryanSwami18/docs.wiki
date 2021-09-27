# Building NGINX Ingress Controller
These instructions will not be maintained. Images for Nginx Ingress Controller v1.0.1 and above are available [here](https://github.com/kubernetes/ingress-nginx/releases). Refer document [here](https://kubernetes.github.io/ingress-nginx/deploy/#bare-metal) for deployment.

The instructions provided below specify the steps to build [NGINX Ingress Controller](https://github.com/kubernetes/ingress-nginx) version 0.48.1 on Linux on IBM Z for following distributions:

*    RHEL (7.8, 7.9, 8.2, 8.3, 8.4)
*    SLES (12 SP5, 15 SP2, 15 SP3)
*    Ubuntu (18.04, 20.04, 21.04)

### Prerequisites:
*	Kubernetes. For deploying NGINX Ingress Controller, you must have Kubernetes installed. Download Kubernetes binary from [Kubernetes](https://github.com/kubernetes/kubernetes/releases). 
*	Docker 19.03+ is required to build the NGINX Ingress Controller docker image. And Kubernetes 1.19+ is required for deployment
*	Docker packages are provided for RHEL, SLES and Ubuntu in their respective repositories. You can also use the static binaries provided [here](https://docs.docker.com/engine/install/binaries/#install-static-binaries/). More information about Docker CE can be found [here](https://docs.docker.com/get-docker/).
*	Additional tips on installing Docker on Linux on IBM Z can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Installing-Docker).
*	At the time of creation of these build instructions NGINX Ingress Controller was verified using Kubernetes version 1.21.0 and Docker 20.10.7.

_**General Notes:**_
*	_When following the steps below please use a standard permission user unless otherwise specified._
*	_A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._
*	_You may need to manage docker as a non-root user in order to build NGINX Ingress Controller. See [here](https://docs.docker.com/install/linux/linux-postinstall/) for instructions if needed._

### Step 1: Build using script

If you want to build nginx-ingress-controller using manual steps, go to STEP 2.

Use the following commands to build nginx-ingress-controller using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/NGINX-ingress-controller). Please make sure you have `wget` and `Docker` installed.

```
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/NGINX-ingress-controller/0.48.1/build_nginx-ingress-controller.sh

# Build nginx-ingress-controller
bash build_nginx-ingress-controller.sh   [Provide -t option for executing build with tests]
```	
	
If the build completes successfully, go to STEP 5. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

### Step 2: Install dependencies

  ```bash
  export SOURCE_ROOT=/<source_root>/
  export PATCH_URL=https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/NGINX-ingress-controller/0.48.1/patch
  ```

*	RHEL (7.8, 7.9)
	 ```bash
	 sudo yum install -y make curl tar wget
	 ```

	* Build Git 
		```bash
		sudo yum groupinstall "Development Tools"
		sudo yum install -y gettext-devel openssl-devel perl-devel perl-CPAN zlib-devel curl-devel
		wget https://github.com/git/git/archive/refs/tags/v2.26.3.tar.gz
		tar -xvzf v2.26.3.tar.gz
		cd git-2.26.3
		make configure
		./configure --prefix=/usr/local
		sudo make install
		export PATH=/usr/local/bin:$PATH
		```
		_**Note:** RHEL (7.8, 7.9) has older version of git in repo because of which commit SHA is not generated properly_ 

*	RHEL (8.2, 8.3, 8.4)
	 ```bash
	 sudo yum install -y git make curl wget
	 ```

*	SLES (12 SP5, 15 SP2, 15 SP3)
	 ```bash
	 sudo zypper install -y git make curl which wget
	 ```

*	Ubuntu (18.04, 20.04, 21.04)
	 ```bash
	 sudo apt-get update
	 sudo apt-get install -y git make curl wget
	 ```

### 2.1) Install Go

- Instructions for building latest Go can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go)


### Step 3: Build NGINX Ingress Controller

*	Set environment variables

	```bash
	export GOPATH=$SOURCE_ROOT
	```

*	Clone the `ingress-nginx` github repository.
	```bash
	cd $SOURCE_ROOT
	mkdir -p $GOPATH/src/k8s.io/
	cd $GOPATH/src/k8s.io/
	git clone https://github.com/kubernetes/ingress-nginx.git
	cd ingress-nginx/
	git checkout controller-v0.48.1
	```

*	Apply patch. This patch is needed to downgrade lua modules to build `nginx` docker image.

	```bash
	wget https://patch-diff.githubusercontent.com/raw/kubernetes/ingress-nginx/pull/7355.diff
	git apply 7355.diff
	```

*	Apply patch. This patch is needed to build nginx base image which is used to build `nginx-ingress-controller-s390x` docker image.

	```bash
	curl -o nginx_ingress_code_patch.diff $PATCH_URL/nginx_ingress_code_patch.diff
	git apply nginx_ingress_code_patch.diff
	```

*	Build nginx image

	```bash
	cd $GOPATH/src/k8s.io/ingress-nginx/images/nginx/
	make build
	```

* Build test-runner image
	
	```bash
	cd $GOPATH/src/k8s.io/ingress-nginx/images/test-runner/
	make build
	docker tag local/e2e-test-runner:"v$(date +%m%d%Y)-1de9a24b2" gcr.io/ingress-nginx/e2e-test-runner:v0.48.1
	```

*	Build NGINX Ingress Controller image

	```bash
	cd $GOPATH/src/k8s.io/ingress-nginx
	sudo make build image
	```

	After executing the above steps, these docker images should have been created:
	```bash
	gcr.io/k8s-staging-ingress-nginx/nginx
	gcr.io/ingress-nginx/e2e-test-runner
	gcr.io/k8s-staging-ingress-nginx/controller
	```

### Step 4: Testing (Optional)

```bash
cd $GOPATH/src/k8s.io/ingress-nginx/
sudo make test
```

### Step 5: Deployment

```bash
cd $GOPATH/src/k8s.io/ingress-nginx/
kubectl apply -f deploy/static/provider/baremetal/deploy.yaml
```

### Step 6: Verify NGINX Ingress controller

```bash
POD_NAMESPACE=ingress-nginx
POD_NAME=$(kubectl get pods --all-namespaces | grep ingress-nginx-controller | awk '{print $2}')
kubectl exec -it $POD_NAME -n $POD_NAMESPACE -- /nginx-ingress-controller --version
```

Output should be:
```bash
-------------------------------------------------------------------------------
NGINX Ingress controller
  Release:       v0.48.1
  Build:         git-1de9a24b2
  Repository:    https://github.com/kubernetes/ingress-nginx.git
  nginx version: nginx/1.20.1

-------------------------------------------------------------------------------
```

### References:
-	[NGINX Ingress Controller GitHub](https://github.com/kubernetes/ingress-nginx)
-	[Installation guide](https://kubernetes.github.io/ingress-nginx/deploy/)
