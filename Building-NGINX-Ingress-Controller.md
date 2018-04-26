# Building NGINX Ingress Controller

The instructions provided below specify the steps to build [NGINX Ingress Controller](https://github.com/kubernetes/ingress-nginx) version 0.13.0 on Linux on IBM Z for following distributions:  

*    RHEL (7.3, 7.4)
*    SLES (12 SP2, 12 SP3)
*    Ubuntu (16.04, 17.10, 18.04)

### Prerequisites:
  * For testing and deploying NGINX Ingress Controller, you must have Kubernetes installed. At the time of creation of these build instructions NGINX Ingress Controller was verified using Kubernetes version 1.9.6.
  * You should also have a local configured copy of kubectl.
 Download Kubernetes binary from [Kubernetes](https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG-1.9.md#v196).

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._


### Step 1: Install dependencies

*    RHEL (7.3, 7.4)

     ```
     sudo yum install -y git make 
     ```

*    SLES (12 SP2, 12 SP3)

     ```
     sudo zypper install -y git make 
     ```
    
*    Ubuntu (16.04, 17.10, 18.04)

     ```
     sudo apt-get update
     sudo apt-get install git make golang-1.10
     export PATH=/usr/lib/go-1.10/bin:$PATH 
     ```

* Go ( Only for RHEL and SLES )
  -- Instructions for building Go can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go)


### Step 2: Build NGINX Ingress Controller

```
export GOPATH=/<source_root>/
export DOCKER=docker
mkdir -p $GOPATH/src/k8s.io/
cd $GOPATH/src/k8s.io/
git clone https://github.com/kubernetes/ingress-nginx.git
cd ingress-nginx/
git checkout nginx-0.13.0
make build
```

### Step 3: Testing (Optional)

* Make changes to `$GOPATH/src/k8s.io/ingress-nginx/Makefile`

```diff
@@ -149,7 +149,7 @@ verify-all:

 .PHONY: test
 test:
-       @go test -v -race -tags "$(BUILDTAGS) cgo" $(shell go list ${PKG}/... | grep -v vendor | grep -v '/test/e2e')
+       @go test -v -tags "$(BUILDTAGS) cgo" $(shell go list ${PKG}/... | grep -v vendor | grep -v '/test/e2e')

 .PHONY: e2e-image
 e2e-image: sub-container-amd64
```

* Run test cases
```
cd $GOPATH/src/k8s.io/ingress-nginx/
make test
```
_**Note:**_ `TestCreateApiserverClient` , `TestHandleSigterm` and `TestStore` test cases pass on setting up Kubernetes cluster.


### Step 4: Deploying
The following resources are required to deploy the ingress controller onto a cluster.
* Make changes to `$GOPATH/src/k8s.io/ingress-nginx/deploy/default-backend.yaml`
```diff
@@ -21,7 +21,7 @@ spec:
         # Any image is permissible as long as:
         # 1. It serves a 404 page at /
         # 2. It serves 200 on a /healthz endpoint
-        image: gcr.io/google_containers/defaultbackend:1.4
+        image: gcr.io/google_containers/defaultbackend-s390x:1.4
         livenessProbe:
           httpGet:
             path: /healthz
```

* Make changes to `$GOPATH/src/k8s.io/ingress-nginx/deploy/with-rbac.yaml`
```diff
@@ -19,7 +19,7 @@ spec:
       serviceAccountName: nginx-ingress-serviceaccount
       containers:
         - name: nginx-ingress-controller
-          image: quay.io/kubernetes-ingress-controller/nginx-ingress-controller:0.13.0
+          image: quay.io/kubernetes-ingress-controller/nginx-ingress-controller-s390x:0.13.0
           args:
             - /nginx-ingress-controller
             - --default-backend-service=$(POD_NAMESPACE)/default-http-backend

```
* Make changes to `$GOPATH/src/k8s.io/ingress-nginx/deploy/without-rbac.yaml`
```diff
@@ -18,7 +18,7 @@ spec:
     spec:
       containers:
         - name: nginx-ingress-controller
-          image: quay.io/kubernetes-ingress-controller/nginx-ingress-controller:0.13.0
+          image: quay.io/kubernetes-ingress-controller/nginx-ingress-controller-s390x:0.13.0
           args:
             - /nginx-ingress-controller
             - --default-backend-service=$(POD_NAMESPACE)/default-http-backend
```

* Deployment
   ```
   cd $GOPATH/src/k8s.io/ingress-nginx/deploy/
   kubectl apply -f namespace.yaml
   kubectl apply -f default-backend.yaml
   kubectl apply -f configmap.yaml
   kubectl apply -f tcp-services-configmap.yaml
   kubectl apply -f udp-services-configmap.yaml
   ```

   * Install without RBAC roles
	 ```
	 cd $GOPATH/src/k8s.io/ingress-nginx/deploy/
	 kubectl apply -f without-rbac.yaml
	 ```

   * Install with RBAC roles
	 ```
	 cd $GOPATH/src/k8s.io/ingress-nginx/deploy/
	 kubectl apply -f rbac.yaml
	 kubectl apply -f with-rbac.yaml
	 ```

### Step 5: Verify installed version

```
POD_NAMESPACE=ingress-nginx
POD_NAME=$(kubectl get pods -n $POD_NAMESPACE -l app=ingress-nginx -o jsonpath={.items[0].metadata.name})
kubectl exec -it $POD_NAME -n $POD_NAMESPACE -- /nginx-ingress-controller --version
```

### References:
  [NGINX Ingress Controller source code](https://github.com/kubernetes/ingress-nginx)