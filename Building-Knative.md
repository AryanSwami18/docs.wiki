# Building Knative

The DRAFT instructions provided below specify the steps to build [Knative](https://knative.dev/) version 0.16.0 on Linux on IBM Z for following distributions:
* RHEL (8.1, 8.2)
* SLES (15 SP1)
* Ubuntu (18.04, 20.04)

### _General Notes:_
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory /<source_root>/ will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

### Prerequisites:
*    Docker packages are provided for RHEL, SLES and Ubuntu in their respective repositories. You can also use the static binaries provided [here](https://docs.docker.com/engine/install/binaries/#install-static-binaries/). More information about Docker CE can be found [here](https://docs.docker.com/install/).

*    Istioctl and its associated binaries -- Instructions for building can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Istio)

*    Istio integrated with Kubernetes -- Instructions can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Istio-with-Kubernetes)

### Step 1: Build using script

If you want to build Knative using manual steps, go to Step 2. Note that the build script will only work for a single node cluster because it uses the local docker registry.

Use the following commands to build Knative using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Knative). Please make sure you have wget installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Knative/0.16.0/build_knative.sh
# Build Knative
bash build_knative.sh # provide -t option to execute build with tests
```

In case of error, check `logs` for more details or go to Step 2 to follow manual build steps.

### Step 2: Install the dependencies

Following the build instructions to build Istio and integrate with Kubernetes gets all necessary dependency packages installed.

- Check all Istio and Kubernetes pods are up (pods in 'istio-system' and 'kube-system' should be in Running state):
     ```bash
     kubectl get pods --all-namespaces
     ```

- Install Go (these instructions were validated with version 1.14.7 but use the latest if you can):
     ```bash
     cd </source_root>/
     wget https://dl.google.com/go/go1.14.7.linux-s390x.tar.gz
     tar -xf go1.14.7.linux-s390x.tar.gz --one-top-level=go1.14.7 --strip-components 1
     export PATH="$(pwd)"/go1.14.7/bin:"${PATH}"
     ```

- Set up the Go development environment:
     ```bash
     cd /<source_root>/
     mkdir gopath
     export GOPATH="$(pwd)"/gopath
     export PATH="${GOPATH}/bin:${PATH}"
     export GOARCH=s390x # override the architecture when ko builds images
     unset GOROOT        # avoid interference with other installations of go
     ```

- Install ko and make it use the local docker registry:
     ```bash
     go get -u github.com/google/ko/cmd/ko
     export KO_DOCKER_REPO=ko.local
     ```

     Warning: the local container registry is suitable for running Knative on a single machine. If you would like to use a multi-node cluster then you will need to provide a network accessible container registry service. See [here](https://github.com/knative/serving/blob/release-0.16/DEVELOPMENT.md#create-a-cluster-and-a-repo) for more information about how to set up a third party container registry. The `KO_DOCKER_REPO` should point to this repository rather than `ko.local`.

## Build Knative

### Step 3: Build knative-net-istio
- Download the code:
     ```bash
     mkdir -p "${GOPATH}/src/knative.dev/net-istio"
     cd "${GOPATH}/src/knative.dev/net-istio"
     git clone --branch v0.16.0 https://github.com/knative/net-istio.git .
     ```

- Execute unit tests (optional):
     ```bash
     cd "${GOPATH}/src/knative.dev/net-istio"
     go test ./...
     ```

- Build net-istio release:
     ```bash
     sudo -E env PATH="${PATH}" ./hack/release.sh --skip-tests --nopublish --notag-release
     ```

### Step 4: Build and deploy knative-serving
- Download the code:
     ```bash
     mkdir -p "${GOPATH}/src/knative.dev/serving"
     cd "${GOPATH}/src/knative.dev/serving"
     git clone --branch v0.16.0 https://github.com/knative/serving.git .
     ```

- Execute unit tests (optional):
     ```bash
     cd "${GOPATH}/src/knative.dev/serving"
     go test ./...
     ```

- Build serving release and deploy:
     ```bash
     sudo -E env PATH="${PATH}" ./hack/release.sh --skip-tests --nopublish --notag-release
     kubectl apply -f serving-crds.yaml
     kubectl apply -f serving-core.yaml
     kubectl apply -f ../net-istio/release.yaml
     ```

- Check all knative-serving pods are running:
     ```bash
     kubectl -n knative-serving get pods
     ```

### Step 5: Build and deploy knative-eventing
- Download the code:
     ```bash
     mkdir -p "${GOPATH}/src/knative.dev/eventing"
     cd "${GOPATH}/src/knative.dev/eventing"
     git clone --branch v0.16.0 https://github.com/knative/eventing.git .
     ```

- Execute unit tests (optional):
     ```bash
     sudo chown -R "$(id -un):$(id -gn)" ~/.config # avoid EPERM crash in tests
     cd "${GOPATH}/src/knative.dev/eventing"
     go test ./...
     ```

- Build eventing release and deploy:
     ```bash
     sudo -E env PATH="${PATH}" ./hack/release.sh --skip-tests --nopublish --notag-release
     kubectl apply -f eventing-crds.yaml
     kubectl apply -f eventing-core.yaml
     kubectl apply -f in-memory-channel.yaml
     kubectl apply -f mt-channel-broker.yaml
     ```

- Check all knative-eventing pods are up:
     ```bash
     kubectl -n knative-eventing get pods
     ```

## Reference
* [Getting Started with Knative Serving](https://knative.dev/v0.16-docs/serving/getting-started-knative-app/)
* [Getting Started with Knative Eventing](https://knative.dev/v0.16-docs/eventing/getting-started/)
* [https://knative.dev](https://knative.dev)
* [https://www.ibm.com/cloud/learn/knative](https://www.ibm.com/cloud/learn/knative)
