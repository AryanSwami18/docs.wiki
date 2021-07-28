# Building Kubernetes Minikube

[Kubernetes Minikube](https://github.com/kubernetes/minikube) binaries are available and the instructions provided below specify the steps to install the version 1.21.0 on Linux on IBM Z.

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

   * Instructions to install Docker can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Installing-Docker)
     * Docker needs to be configured correctly with systemd for minikube to successfully start.
     * Information on configuring the docker systemd unit files to map to the binaries can be found [here](https://docs.docker.com/config/daemon/systemd/)

## Step 1: Install dependencies

   * RHEL (7.8, 7.9, 8.2, 8.3, 8.4)

     ```bash
     sudo yum install wget curl conntrack
     ```

   * SLES (12 SP5, 15 SP2)

     ```bash
     sudo zypper install wget curl conntrack-tools
     ```

   * Ubuntu (18.04, 20.04, 21.04)

     ```bash
     sudo apt-get update
     sudo apt-get install wget curl conntrack
     ```

## Step 2: Install Minikube and Kubectl

```bash
export KUBERNETES_VERSION=`curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt`
curl -LO https://github.com/kubernetes/minikube/releases/download/v1.21.0/minikube-linux-s390x && sudo install minikube-linux-s390x /usr/bin/minikube && rm -rf minikube-linux-s390x
curl -LO https://storage.googleapis.com/kubernetes-release/release/$KUBERNETES_VERSION/bin/linux/s390x/kubectl && chmod +x kubectl && sudo cp kubectl /usr/bin/ && rm -rf kubectl
```

## Step 3: Start Minikube

```bash
minikube start --vm-driver=none --kubernetes-version=$KUBERNETES_VERSION
```

_**Note:**_
1. On SLES, run `minikube` and `kubectl` as `sudo`.  `iptables` is only available for the `root` user.  System verification check needs to be turned off.
    ```bash
    sudo minikube start --vm-driver=none --kubernetes-version=$KUBERNETES_VERSION --extra-config=kubeadm.ignore-preflight-errors=SystemVerification
    ```

2. If minikube fails to start with the following:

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
    minikube start --vm-driver=none --kubernetes-version=$KUBERNETES_VERSION
    ```

_**Note:**_

* _Above command will start a single kubernetes cluster. The cluster can be viewed using the following command:_

```bash
kubectl get pods --all-namespaces
```

Output should look similar to this:

```bash
NAMESPACE     NAME                               READY   STATUS    RESTARTS   AGE
kube-system   coredns-5c98db65d4-zn9lc           1/1     Running   0          93s
kube-system   etcd-minikube                      1/1     Running   0          44s
kube-system   kube-addon-manager-minikube        1/1     Running   0          22s
kube-system   kube-apiserver-minikube            1/1     Running   0          32s
kube-system   kube-controller-manager-minikube   1/1     Running   0          24s
kube-system   kube-proxy-v6cdd                   1/1     Running   0          93s
kube-system   kube-scheduler-minikube            1/1     Running   0          22s
kube-system   storage-provisioner                1/1     Running   0          92s
```

For additional insight into your cluster state, minikube bundles the Kubernetes Dashboard, allowing you to get easily acclimated to your new environment:

```bash
minikube dashboard --url
```

If accessing the dashboard remotely, a local proxy server needs to be started:
```bash
kubectl proxy --address='0.0.0.0' --disable-filter=true &
```
The dashboard can then be accessed via `http://<host_ip>:8001/api/v1/namespaces/kubernetes-dashboard/services/http:kubernetes-dashboard:/proxy/`.


## Step 4: Sample application deployment (optional)

### 4.1) Build `echoserver` image

```bash
wget https://github.com/docker/buildx/releases/download/v0.5.1/buildx-v0.5.1.linux-s390x
mkdir -p ~/.docker/cli-plugins
cp buildx-v0.5.1.linux-s390x ~/.docker/cli-plugins/docker-buildx
chmod a+x ~/.docker/cli-plugins/docker-buildx

git clone https://github.com/kubernetes/kubernetes.git
cd kubernetes/test/images/
make all WHAT=echoserver
docker tag gcr.io/kubernetes-e2e-test-images/echoserver:2.3-linux-s390x echoserver:2.3
```

### 4.2) Create a sample deployment:
```bash
kubectl create deployment hello-minikube --image=echoserver:2.3
kubectl expose deployment hello-minikube --type=NodePort --port=8080
```

It may take a moment, but your deployment will soon show up when you run:
```bash
kubectl get services hello-minikube
```

To access this service, run the following command:
```bash
minikube service hello-minikube --url
```

You can see the application's response using `curl` via the URL listed.


### 4.3) LoadBalancer deployments
To access a LoadBalancer deployment, use the `minikube tunnel` command. Here is an example deployment:

```bash
kubectl create deployment balanced --image=echoserver:2.3
kubectl expose deployment balanced --type=LoadBalancer --port=8080
```

In another window, start the tunnel to create a routable IP for the ‘balanced’ deployment:
```bash
minikube tunnel
```

To access this service, run the following command:
```bash
kubectl get services balanced
```

You can see the application's response using `curl` via `http://<host_ip>:<port>` where `<port>` is found under `PORT(S)`.

## References

<https://github.com/kubernetes/minikube.git>  
<https://minikube.sigs.k8s.io/docs/start/>
