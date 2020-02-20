# Building Kubernetes Minikube

The instructions provided below specify the steps to build [Minikube](https://github.com/kubernetes/minikube) version v1.6.2 on Linux on IBM Z for following distributions:

* RHEL (7.5, 7.6, 7.7, 8.0)
* SLES (12 SP4, 15 SP1)
* Ubuntu (16.04, 18.04, 19.10)

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Building Minikube

1. Build using script
   If you want to build Minikube using manual steps, go to STEP 2.
   Use the following commands to build Minikube using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Minikube). Please make sure you have wget installed.

   ```bash
   wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Minikube/1.6.2/build_minikube.sh

   # Build Minikube
   bash build_minikube.sh   [Provide -t option for executing build with tests]
   ```

   If the build completes successfully, go to STEP 6. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

2. Install the build dependencies
   * RHEL (7.5, 7.6, 7.7)

     ```bash
     sudo yum install tar wget gcc git make python curl libvirt-devel
     ```

   * RHEL 8.0

     ```bash
     sudo yum install tar wget gcc git make python2 curl libvirt-devel patch
     ```

   * SLES 12 SP4

     ```bash
     sudo zypper install tar wget gcc git-core make python curl libvirt libvirt-devel libtasn1-devel which
     ```

   * SLES (15 SP1)

     ```bash
     sudo zypper install tar wget gcc git make python curl libvirt-devel
     ```

   * Ubuntu (16.04, 18.04, 19.10)

     ```bash
     sudo apt-get update
     sudo apt-get install tar wget gcc git make python curl libvirt-dev
     ```

   * Docker packages are provided for SLES, Ubuntu and RHEL (7.5 or higher) in their respective repositories. Instructions for installing Docker on RHEL can be found [here](https://www.ibm.com/developerworks/linux/linux390/docker.html). You may use the same instructions for RHEL (7.5, 7.6, 7.7, 8.0) as the binaries are expected to be compatible. More information about Docker CE can be found [here](https://docs.docker.com/install/).

3. Install Go - Instructions for building Go can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go).

4. Build the Minikube
   * Get Minikube source code

     ```bash
     export GOPATH=/<source_root>/
     export PATH=$GOPATH/bin:$PATH
     git clone https://github.com/kubernetes/minikube.git $GOPATH/src/k8s.io/minikube
     cd $GOPATH/src/k8s.io/minikube
     git checkout v1.6.2
     ```

    * Create a patch file `Makefile.diff` with the following contents:

        ```diff
        diff --git a/Makefile b/Makefile
        index 4d250bac5..8af22a2ce 100755
        --- a/Makefile
        +++ b/Makefile
        @@ -330,8 +330,8 @@ gocyclo:
         
         out/linters/golangci-lint-$(GOLINT_VERSION):
         	mkdir -p out/linters
        -	curl -sfL https://raw.githubusercontent.com/golangci/golangci-lint/master/install.sh | sh -s -- -b out/linters $(GOLINT_VERSION)
        -	mv out/linters/golangci-lint out/linters/golangci-lint-$(GOLINT_VERSION)
        +	go get github.com/golangci/golangci-lint/cmd/golangci-lint@$(GOLINT_VERSION)
        +	cp $(GOPATH)/bin/golangci-lint out/linters/golangci-lint-$(GOLINT_VERSION)
         
         # this one is meant for local use
         .PHONY: lint
        
        ```
      Apply patch using command mentioned below:
      ```
      cd $GOPATH/src/k8s.io/minikube
      git apply --ignore-space-change --ignore-whitespace  Makefile.diff
      ```


    * Create a patch file `kubeadm.go.diff` with the following contents:

        ```diff
        diff --git a/pkg/minikube/bootstrapper/images/kubeadm.go b/pkg/minikube/bootstrapper/images/kubeadm.go
        index 7f1071a3f..1979fd0ed 100644
        --- a/pkg/minikube/bootstrapper/images/kubeadm.go
        +++ b/pkg/minikube/bootstrapper/images/kubeadm.go
        @@ -73,7 +73,8 @@ func coreDNS(v semver.Version, mirror string) string {
         	case 11:
         		cv = "1.1.3"
         	}
        -	return path.Join(KubernetesRepo(mirror), "coredns"+ArchTag(false)+cv)
        +	return path.Join(KubernetesRepo(mirror), "coredns:"+cv)
        +
         }
         
         // etcd returns the image used for etcd
        
        ```
      Apply patch using command mentioned below:
      ```
      cd $GOPATH/src/k8s.io/minikube
      git apply --ignore-space-change --ignore-whitespace  kubeadm.go.diff
      ```
    * Create a patch file `images.go.diff` with the following contents:

        ```diff
        diff --git a/pkg/minikube/bootstrapper/images/images.go b/pkg/minikube/bootstrapper/images/images.go
        index b80e17f37..0b0a57a74 100644
        --- a/pkg/minikube/bootstrapper/images/images.go
        +++ b/pkg/minikube/bootstrapper/images/images.go
        @@ -63,7 +63,7 @@ func dashboardFrontend(repo string) string {
         		repo = "kubernetesui"
         	}
         	// See 'kubernetes-dashboard' in deploy/addons/dashboard/dashboard-dp.yaml
        -	return path.Join(repo, "dashboard:v2.0.0-beta8")
        +	return path.Join(repo, "dashboard-s390x:v2.0.0-beta8")
         }
         
         // dashboardMetrics returns the image used for the dashboard metrics scraper
        @@ -72,5 +72,5 @@ func dashboardMetrics(repo string) string {
         		repo = "kubernetesui"
         	}
         	// See 'dashboard-metrics-scraper' in deploy/addons/dashboard/dashboard-dp.yaml
        -	return path.Join(repo, "metrics-scraper:v1.0.2")
        +	return path.Join(repo, "metrics-scraper-s390x:v1.0.2")
         }
        
        ```
      Apply patch using command mentioned below:
      ```
      cd $GOPATH/src/k8s.io/minikube
      git apply --ignore-space-change --ignore-whitespace  images.go.diff
      ```



   * Build the Minikube

     ```bash
     cd $GOPATH/src/k8s.io/minikube
     make
     sudo cp ./out/minikube /usr/bin/minikube
     ```

5. Execute test suite
    * Create a patch file `images_test.go.diff` with the following contents:

        ```diff
        diff --git a/pkg/minikube/bootstrapper/images/images_test.go b/pkg/minikube/bootstrapper/images/images_test.go
        index 31a487e4c..4ecb51db3 100644
        --- a/pkg/minikube/bootstrapper/images/images_test.go
        +++ b/pkg/minikube/bootstrapper/images/images_test.go
        @@ -24,10 +24,10 @@ import (
         
         func TestAuxiliary(t *testing.T) {
         	want := []string{
        -		"k8s.gcr.io/kube-addon-manager:v9.0.2",
        -		"gcr.io/k8s-minikube/storage-provisioner:v1.8.1",
        -		"kubernetesui/dashboard:v2.0.0-beta8",
        -		"kubernetesui/metrics-scraper:v1.0.2",
        +		"k8s.gcr.io/kube-addon-manager-s390x:v9.0.2",
        +		"gcr.io/k8s-minikube/storage-provisioner-s390x:v1.8.1",
        +		"kubernetesui/dashboard-s390x:v2.0.0-beta8",
        +		"kubernetesui/metrics-scraper-s390x:v1.0.2",
         	}
         	got := Auxiliary("")
         	if diff := cmp.Diff(want, got); diff != "" {
        @@ -37,10 +37,10 @@ func TestAuxiliary(t *testing.T) {
         
         func TestAuxiliaryMirror(t *testing.T) {
         	want := []string{
        -		"test.mirror/kube-addon-manager:v9.0.2",
        -		"test.mirror/storage-provisioner:v1.8.1",
        -		"test.mirror/dashboard:v2.0.0-beta8",
        -		"test.mirror/metrics-scraper:v1.0.2",
        +		"test.mirror/kube-addon-manager-s390x:v9.0.2",
        +		"test.mirror/storage-provisioner-s390x:v1.8.1",
        +		"test.mirror/dashboard-s390x:v2.0.0-beta8",
        +		"test.mirror/metrics-scraper-s390x:v1.0.2",
         	}
         	got := Auxiliary("test.mirror")
         	if diff := cmp.Diff(want, got); diff != "" {
        
        ```
      Apply patch using command mentioned below:
      ```
      cd $GOPATH/src/k8s.io/minikube
      git apply --ignore-space-change --ignore-whitespace  images_test.go.diff
      ```


    * Create a patch file `kube_kubeadm_test.go.diff` with the following contents:

        ```diff
        diff --git a/pkg/minikube/bootstrapper/kubeadm/kubeadm_test.go b/pkg/minikube/bootstrapper/kubeadm/kubeadm_test.go
        index a387d7193..aef1b71b6 100644
        --- a/pkg/minikube/bootstrapper/kubeadm/kubeadm_test.go
        +++ b/pkg/minikube/bootstrapper/kubeadm/kubeadm_test.go
        @@ -128,7 +128,7 @@ Wants=docker.socket
         
         [Service]
         ExecStart=
        -ExecStart=/var/lib/minikube/binaries/v1.17.0/kubelet --authorization-mode=Webhook --bootstrap-kubeconfig=/etc/kubernetes/bootstrap-kubelet.conf --cgroup-driver=cgroupfs --client-ca-file=/var/lib/minikube/certs/ca.crt --cluster-dns=10.96.0.10 --cluster-domain=cluster.local --config=/var/lib/kubelet/config.yaml --container-runtime=docker --fail-swap-on=false --hostname-override=minikube --kubeconfig=/etc/kubernetes/kubelet.conf --node-ip=192.168.1.100 --pod-infra-container-image=docker-proxy-image.io/google_containers/pause:3.1 --pod-manifest-path=/etc/kubernetes/manifests
        +ExecStart=/var/lib/minikube/binaries/v1.17.0/kubelet --authorization-mode=Webhook --bootstrap-kubeconfig=/etc/kubernetes/bootstrap-kubelet.conf --cgroup-driver=cgroupfs --client-ca-file=/var/lib/minikube/certs/ca.crt --cluster-dns=10.96.0.10 --cluster-domain=cluster.local --config=/var/lib/kubelet/config.yaml --container-runtime=docker --fail-swap-on=false --hostname-override=minikube --kubeconfig=/etc/kubernetes/kubelet.conf --node-ip=192.168.1.100 --pod-infra-container-image=docker-proxy-image.io/google_containers/pause-s390x:3.1 --pod-manifest-path=/etc/kubernetes/manifests
         
         [Install]
         `,
        
        ```
      Apply patch using command mentioned below:
      ```
      cd $GOPATH/src/k8s.io/minikube
      git apply --ignore-space-change --ignore-whitespace  kube_kubeadm_test.go.diff
      ```

    * Create a patch file `kubeadm_test.go.diff` with the following contents:

        ```diff
        diff --git a/pkg/minikube/bootstrapper/images/kubeadm_test.go b/pkg/minikube/bootstrapper/images/kubeadm_test.go
        index d20a05bc5..c324bf228 100644
        --- a/pkg/minikube/bootstrapper/images/kubeadm_test.go
        +++ b/pkg/minikube/bootstrapper/images/kubeadm_test.go
        @@ -30,95 +30,95 @@ func TestKubeadmImages(t *testing.T) {
         		want    []string
         	}{
         		{"v1.17.0", "", []string{
        -			"k8s.gcr.io/kube-proxy:v1.17.0",
        -			"k8s.gcr.io/kube-scheduler:v1.17.0",
        -			"k8s.gcr.io/kube-controller-manager:v1.17.0",
        -			"k8s.gcr.io/kube-apiserver:v1.17.0",
        +			"k8s.gcr.io/kube-proxy-s390x:v1.17.0",
        +			"k8s.gcr.io/kube-scheduler-s390x:v1.17.0",
        +			"k8s.gcr.io/kube-controller-manager-s390x:v1.17.0",
        +			"k8s.gcr.io/kube-apiserver-s390x:v1.17.0",
         			"k8s.gcr.io/coredns:1.6.5",
        -			"k8s.gcr.io/etcd:3.4.3-0",
        -			"k8s.gcr.io/pause:3.1",
        -			"k8s.gcr.io/kube-addon-manager:v9.0.2",
        -			"gcr.io/k8s-minikube/storage-provisioner:v1.8.1",
        -			"kubernetesui/dashboard:v2.0.0-beta8",
        -			"kubernetesui/metrics-scraper:v1.0.2",
        +			"k8s.gcr.io/etcd-s390x:3.4.3-0",
        +			"k8s.gcr.io/pause-s390x:3.1",
        +			"k8s.gcr.io/kube-addon-manager-s390x:v9.0.2",
        +			"gcr.io/k8s-minikube/storage-provisioner-s390x:v1.8.1",
        +			"kubernetesui/dashboard-s390x:v2.0.0-beta8",
        +			"kubernetesui/metrics-scraper-s390x:v1.0.2",
         		}},
         		{"v1.16.1", "mirror.k8s.io", []string{
        -			"mirror.k8s.io/kube-proxy:v1.16.1",
        -			"mirror.k8s.io/kube-scheduler:v1.16.1",
        -			"mirror.k8s.io/kube-controller-manager:v1.16.1",
        -			"mirror.k8s.io/kube-apiserver:v1.16.1",
        +			"mirror.k8s.io/kube-proxy-s390x:v1.16.1",
        +			"mirror.k8s.io/kube-scheduler-s390x:v1.16.1",
        +			"mirror.k8s.io/kube-controller-manager-s390x:v1.16.1",
        +			"mirror.k8s.io/kube-apiserver-s390x:v1.16.1",
         			"mirror.k8s.io/coredns:1.6.2",
        -			"mirror.k8s.io/etcd:3.3.15-0",
        -			"mirror.k8s.io/pause:3.1",
        -			"mirror.k8s.io/kube-addon-manager:v9.0.2",
        -			"mirror.k8s.io/storage-provisioner:v1.8.1",
        -			"mirror.k8s.io/dashboard:v2.0.0-beta8",
        -			"mirror.k8s.io/metrics-scraper:v1.0.2",
        +			"mirror.k8s.io/etcd-s390x:3.3.15-0",
        +			"mirror.k8s.io/pause-s390x:3.1",
        +			"mirror.k8s.io/kube-addon-manager-s390x:v9.0.2",
        +			"mirror.k8s.io/storage-provisioner-s390x:v1.8.1",
        +			"mirror.k8s.io/dashboard-s390x:v2.0.0-beta8",
        +			"mirror.k8s.io/metrics-scraper-s390x:v1.0.2",
         		}},
         		{"v1.15.0", "", []string{
        -			"k8s.gcr.io/kube-proxy:v1.15.0",
        -			"k8s.gcr.io/kube-scheduler:v1.15.0",
        -			"k8s.gcr.io/kube-controller-manager:v1.15.0",
        -			"k8s.gcr.io/kube-apiserver:v1.15.0",
        +			"k8s.gcr.io/kube-proxy-s390x:v1.15.0",
        +			"k8s.gcr.io/kube-scheduler-s390x:v1.15.0",
        +			"k8s.gcr.io/kube-controller-manager-s390x:v1.15.0",
        +			"k8s.gcr.io/kube-apiserver-s390x:v1.15.0",
         			"k8s.gcr.io/coredns:1.3.1",
        -			"k8s.gcr.io/etcd:3.3.10",
        -			"k8s.gcr.io/pause:3.1",
        -			"k8s.gcr.io/kube-addon-manager:v9.0.2",
        -			"gcr.io/k8s-minikube/storage-provisioner:v1.8.1",
        -			"kubernetesui/dashboard:v2.0.0-beta8",
        -			"kubernetesui/metrics-scraper:v1.0.2",
        +			"k8s.gcr.io/etcd-s390x:3.3.10",
        +			"k8s.gcr.io/pause-s390x:3.1",
        +			"k8s.gcr.io/kube-addon-manager-s390x:v9.0.2",
        +			"gcr.io/k8s-minikube/storage-provisioner-s390x:v1.8.1",
        +			"kubernetesui/dashboard-s390x:v2.0.0-beta8",
        +			"kubernetesui/metrics-scraper-s390x:v1.0.2",
         		}},
         		{"v1.14.0", "", []string{
        -			"k8s.gcr.io/kube-proxy:v1.14.0",
        -			"k8s.gcr.io/kube-scheduler:v1.14.0",
        -			"k8s.gcr.io/kube-controller-manager:v1.14.0",
        -			"k8s.gcr.io/kube-apiserver:v1.14.0",
        +			"k8s.gcr.io/kube-proxy-s390x:v1.14.0",
        +			"k8s.gcr.io/kube-scheduler-s390x:v1.14.0",
        +			"k8s.gcr.io/kube-controller-manager-s390x:v1.14.0",
        +			"k8s.gcr.io/kube-apiserver-s390x:v1.14.0",
         			"k8s.gcr.io/coredns:1.3.1",
        -			"k8s.gcr.io/etcd:3.3.10",
        -			"k8s.gcr.io/pause:3.1",
        -			"k8s.gcr.io/kube-addon-manager:v9.0.2",
        -			"gcr.io/k8s-minikube/storage-provisioner:v1.8.1",
        -			"kubernetesui/dashboard:v2.0.0-beta8",
        -			"kubernetesui/metrics-scraper:v1.0.2",
        +			"k8s.gcr.io/etcd-s390x:3.3.10",
        +			"k8s.gcr.io/pause-s390x:3.1",
        +			"k8s.gcr.io/kube-addon-manager-s390x:v9.0.2",
        +			"gcr.io/k8s-minikube/storage-provisioner-s390x:v1.8.1",
        +			"kubernetesui/dashboard-s390x:v2.0.0-beta8",
        +			"kubernetesui/metrics-scraper-s390x:v1.0.2",
         		}},
         		{"v1.13.0", "", []string{
        -			"k8s.gcr.io/kube-proxy:v1.13.0",
        -			"k8s.gcr.io/kube-scheduler:v1.13.0",
        -			"k8s.gcr.io/kube-controller-manager:v1.13.0",
        -			"k8s.gcr.io/kube-apiserver:v1.13.0",
        +			"k8s.gcr.io/kube-proxy-s390x:v1.13.0",
        +			"k8s.gcr.io/kube-scheduler-s390x:v1.13.0",
        +			"k8s.gcr.io/kube-controller-manager-s390x:v1.13.0",
        +			"k8s.gcr.io/kube-apiserver-s390x:v1.13.0",
         			"k8s.gcr.io/coredns:1.2.6",
        -			"k8s.gcr.io/etcd:3.2.24",
        -			"k8s.gcr.io/pause:3.1",
        -			"k8s.gcr.io/kube-addon-manager:v9.0.2",
        -			"gcr.io/k8s-minikube/storage-provisioner:v1.8.1",
        -			"kubernetesui/dashboard:v2.0.0-beta8",
        -			"kubernetesui/metrics-scraper:v1.0.2",
        +			"k8s.gcr.io/etcd-s390x:3.2.24",
        +			"k8s.gcr.io/pause-s390x:3.1",
        +			"k8s.gcr.io/kube-addon-manager-s390x:v9.0.2",
        +			"gcr.io/k8s-minikube/storage-provisioner-s390x:v1.8.1",
        +			"kubernetesui/dashboard-s390x:v2.0.0-beta8",
        +			"kubernetesui/metrics-scraper-s390x:v1.0.2",
         		}},
         		{"v1.12.0", "", []string{
        -			"k8s.gcr.io/kube-proxy:v1.12.0",
        -			"k8s.gcr.io/kube-scheduler:v1.12.0",
        -			"k8s.gcr.io/kube-controller-manager:v1.12.0",
        -			"k8s.gcr.io/kube-apiserver:v1.12.0",
        +			"k8s.gcr.io/kube-proxy-s390x:v1.12.0",
        +			"k8s.gcr.io/kube-scheduler-s390x:v1.12.0",
        +			"k8s.gcr.io/kube-controller-manager-s390x:v1.12.0",
        +			"k8s.gcr.io/kube-apiserver-s390x:v1.12.0",
         			"k8s.gcr.io/coredns:1.2.2",
        -			"k8s.gcr.io/etcd:3.2.24",
        -			"k8s.gcr.io/pause:3.1",
        -			"k8s.gcr.io/kube-addon-manager:v9.0.2",
        -			"gcr.io/k8s-minikube/storage-provisioner:v1.8.1",
        -			"kubernetesui/dashboard:v2.0.0-beta8",
        -			"kubernetesui/metrics-scraper:v1.0.2",
        +			"k8s.gcr.io/etcd-s390x:3.2.24",
        +			"k8s.gcr.io/pause-s390x:3.1",
        +			"k8s.gcr.io/kube-addon-manager-s390x:v9.0.2",
        +			"gcr.io/k8s-minikube/storage-provisioner-s390x:v1.8.1",
        +			"kubernetesui/dashboard-s390x:v2.0.0-beta8",
        +			"kubernetesui/metrics-scraper-s390x:v1.0.2",
         		}},
         		{"v1.11.10", "", []string{
        -			"k8s.gcr.io/kube-proxy-amd64:v1.11.10",
        -			"k8s.gcr.io/kube-scheduler-amd64:v1.11.10",
        -			"k8s.gcr.io/kube-controller-manager-amd64:v1.11.10",
        -			"k8s.gcr.io/kube-apiserver-amd64:v1.11.10",
        +			"k8s.gcr.io/kube-proxy-s390x:v1.11.10",
        +			"k8s.gcr.io/kube-scheduler-s390x:v1.11.10",
        +			"k8s.gcr.io/kube-controller-manager-s390x:v1.11.10",
        +			"k8s.gcr.io/kube-apiserver-s390x:v1.11.10",
         			"k8s.gcr.io/coredns:1.1.3",
        -			"k8s.gcr.io/etcd-amd64:3.2.18",
        -			"k8s.gcr.io/pause:3.1",
        -			"k8s.gcr.io/kube-addon-manager:v9.0.2",
        -			"gcr.io/k8s-minikube/storage-provisioner:v1.8.1",
        -			"kubernetesui/dashboard:v2.0.0-beta8",
        -			"kubernetesui/metrics-scraper:v1.0.2",
        +			"k8s.gcr.io/etcd-s390x:3.2.18",
        +			"k8s.gcr.io/pause-s390x:3.1",
        +			"k8s.gcr.io/kube-addon-manager-s390x:v9.0.2",
        +			"gcr.io/k8s-minikube/storage-provisioner-s390x:v1.8.1",
        +			"kubernetesui/dashboard-s390x:v2.0.0-beta8",
        +			"kubernetesui/metrics-scraper-s390x:v1.0.2",
         		}},
         	}
         	for _, tc := range tests {

        ```
      Apply patch using command mentioned below:
      ```
      cd $GOPATH/src/k8s.io/minikube
      git apply --ignore-space-change --ignore-whitespace  kubeadm_test.go.diff
      ```

   ```bash
   cd $GOPATH/src/k8s.io/minikube
   make test
   ```

6. Test Minikube service

   ```bash
   cd $GOPATH/src/k8s.io/minikube
   make storage-provisioner-image
   curl -Lo kubectl https://storage.googleapis.com/kubernetes-release/release/v1.17.0/bin/linux/s390x/kubectl && chmod +x kubectl && sudo cp kubectl /usr/local/bin/ && rm kubectl

   export MINIKUBE_WANTUPDATENOTIFICATION=false
   export MINIKUBE_WANTREPORTERRORPROMPT=false
   export MINIKUBE_HOME=$HOME
   export CHANGE_MINIKUBE_NONE_USER=true
   mkdir $HOME/.kube
   touch $HOME/.kube/config
   export KUBECONFIG=$HOME/.kube/config
   sudo -E minikube start --vm-driver=none --kubernetes-version=1.17.0
   ```

   _**Note:**_
   * _Above command will bring the single kubernetes cluster. The cluster can be viewed using the following command:_

   ```bash
   kubectl get pods --all-namespaces
   ```

   Output should look similar to this:

   ```bash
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

## References

<https://github.com/kubernetes/minikube.git>
