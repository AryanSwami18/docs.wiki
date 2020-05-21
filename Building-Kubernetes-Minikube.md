# Building Kubernetes Minikube

[Kubernetes Minikube](https://github.com/kubernetes/minikube) binaries are available and the instructions provided below specify the steps to install the latest version on Linux on IBM Z.

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Installing Minikube

1. Install using script
   If you want to install Minikube using manual steps, go to STEP 2.
   Use the following commands to install Minikube using the installtion [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Minikube). Please make sure you have wget installed.

   ```bash
   wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Minikube/1.9.2/install_minikube.sh

   # Install Minikube
   bash install_minikube.sh
   ```

   If the installation completes successfully, go to STEP 6. In case of error, check `logs` for more details or go to STEP 2 to follow manual installation steps.

2. Install the build dependencies
   * RHEL (7.6, 7.7, 7.8, 8.1)

     ```bash
     sudo yum install wget curl conntrack
     ```

   * SLES (12 SP4, 12 SP5, 15 SP1)

     ```bash
     sudo zypper install wget curl conntrack-tools
     ```

   * Ubuntu (16.04, 18.04)

     ```bash
     sudo apt-get update
     sudo apt-get install wget curl conntrack
     ```

   * Docker packages are provided for SLES, Ubuntu and RHEL (7.6 or higher) in their respective repositories. Instructions for installing Docker on RHEL can be found [here](https://www.ibm.com/developerworks/linux/linux390/docker.html). You may use the same instructions for RHEL (7.6, 7.7, 7.8, 8.1) as the binaries are expected to be compatible. More information about Docker CE can be found [here](https://docs.docker.com/install/).
     * Docker needs to be configured correctly with systemd for minikube to successfully start.
     * Information on configuring the docker systemd unit files to map to the binaries can be found [here](https://docs.docker.com/config/daemon/systemd/)

## Install Minikube and Kubectl

```bash
export KUBERNETES_VERSION=`curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt`
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-s390x && sudo install minikube-linux-s390x /usr/bin/minikube && rm -rf minikube-linux-s390x
curl -LO https://storage.googleapis.com/kubernetes-release/release/$KUBERNETES_VERSION/bin/linux/s390x/kubectl && chmod +x kubectl && sudo cp kubectl /usr/bin/ && rm -rf kubectl
```

## Install missing iptables in kube-proxy images

```bash
docker build -t k8s.gcr.io/kube-proxy:$KUBERNETES_VERSION -<<EOF
    FROM k8s.gcr.io/kube-proxy:$KUBERNETES_VERSION
    RUN apt-get update && apt-get install -y iptables
EOF
```

_**Notes:**_ See <https://github.com/kubernetes/kubernetes/issues/87197> for the issue of this problem.

## Test Minikube service

```bash
export MINIKUBE_WANTUPDATENOTIFICATION=false
export MINIKUBE_WANTREPORTERRORPROMPT=false
export MINIKUBE_HOME=$HOME
export CHANGE_MINIKUBE_NONE_USER=true
mkdir $HOME/.kube
touch $HOME/.kube/config
export KUBECONFIG=$HOME/.kube/config
sudo -E minikube start --vm-driver=none --kubernetes-version=$KUBERNETES_VERSION
```

_**Note:**_: If minikube fails to start with the following:

```log
Unfortunately, an error has occurred:
                timed out waiting for the condition

        This error is likely caused by:
                - The kubelet is not running
                - The kubelet is unhealthy due to a misconfiguration of the node in some way (required cgroups disabled)
```

This is due to an SELinux permission issue, which can be temporarily disabled to start minikube then re-enabled via:

```bash
sudo setenforce 0
sudo -E minikube start --vm-driver=none --kubernetes-version=$KUBERNETES_VERSION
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
