# Building Kubernetes Minikube

[Kubernetes Minikube](https://github.com/kubernetes/minikube) binaries are available and the instructions provided below specify the steps to install the version 1.24.0 on Linux on IBM Z.

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

   * Instructions to install Docker can be found [here](https://docs.docker.com/engine/install/#server)
     * Docker needs to be configured correctly with systemd for minikube to successfully start.
     * Information on configuring the docker systemd unit files to map to the binaries can be found [here](https://docs.docker.com/config/daemon/systemd/)

## Step 1: Install dependencies

   * RHEL (7.8, 7.9, 8.2, 8.4, 8.5)

     ```bash
     sudo yum install wget curl conntrack git make
     ```

   * SLES (12 SP5, 15 SP2, 15 SP3)

     ```bash
     sudo zypper install wget curl conntrack-tools git make
     ```

   * Ubuntu (18.04, 20.04, 21.04, 21.10)

     ```bash
     sudo apt-get update
     sudo apt-get install wget curl conntrack git make
     ```

## Step 2: Install Minikube and Kubectl

```bash
cd $SOURCE_ROOT
export KUBERNETES_VERSION=v1.23.0
curl -LO https://github.com/kubernetes/minikube/releases/download/v1.24.0/minikube-linux-s390x && sudo install minikube-linux-s390x /usr/bin/minikube && rm -rf minikube-linux-s390x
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
kube-system   coredns-64897985d-bk4hj            1/1     Running   0          93s
kube-system   etcd-minikube                      1/1     Running   0          44s
kube-system   kube-apiserver-minikube            1/1     Running   0          32s
kube-system   kube-controller-manager-minikube   1/1     Running   0          24s
kube-system   kube-proxy-kv7rg                   1/1     Running   0          93s
kube-system   kube-scheduler-minikube            1/1     Running   0          22s
kube-system   storage-provisioner                1/1     Running   0          92s
```

For additional insight into your cluster state, minikube bundles the Kubernetes Dashboard, allowing you to get easily acclimated to your new environment:

```bash
minikube dashboard --url
```

The dashboard can also be accessed using Nodeport as below:
```bash
kubectl -n kubernetes-dashboard edit service kubernetes-dashboard
``` 
_Change `type: ClusterIP` to `type: NodePort` and save file._

```bash
kubectl -n kubernetes-dashboard get service kubernetes-dashboard
```
_Use the port number from output to view the dashboard at `http://<host_ip>:<port>`_.

## Step 4: Sample application deployment (optional)

### 4.1) Install `buildx` tool (Only for SLES 12 SP5)
```bash
cd $SOURCE_ROOT
wget https://github.com/docker/buildx/releases/download/v0.7.1/buildx-v0.7.1.linux-s390x
mkdir -p ~/.docker/cli-plugins
cp buildx-v0.7.1.linux-s390x ~/.docker/cli-plugins/docker-buildx
chmod a+x ~/.docker/cli-plugins/docker-buildx
````

### 4.2) Build `echoserver` image
```bash
cd $SOURCE_ROOT
git clone https://github.com/kubernetes/kubernetes.git
cd kubernetes/test/images/
make all WHAT=echoserver
docker tag k8s.gcr.io/e2e-test-images/echoserver:2.4-linux-s390x echoserver:2.4
```

### 4.3) Create a sample deployment:
```bash
kubectl create deployment hello-minikube --image=echoserver:2.4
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


### 4.4) LoadBalancer deployments
To access a LoadBalancer deployment, use the `minikube tunnel` command. Here is an example deployment:

```bash
kubectl create deployment balanced --image=echoserver:2.4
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

- https://github.com/kubernetes/minikube.git
- https://minikube.sigs.k8s.io/docs/start/
