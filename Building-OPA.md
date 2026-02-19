# Building OPA

The instructions specify the steps to build [OPA](https://www.openpolicyagent.org/) version 1.12.3 on Linux on IBM Z for following distributions:

* RHEL (8.10, 9.4, 9.6, 9.7)
* SLES (15 SP7, 16.0) 
* Ubuntu (22.04, 24.04, 25.10)

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## 1. Build environment set up
Ensure that [Docker-CE](https://docs.docker.com/engine/install/) is installed.

Ensure the current user belongs to group `docker`.

Use the below command to add group `docker` if it does not exist:
  ```bash
  sudo groupadd docker
  ```
Use the below command to add current user to group `docker` if it has not been done:
  ```bash
  sudo usermod -aG docker $USER && newgrp docker
  ```

## 2. Build using script

If you want to build OPA using manual steps, go to STEP 3.

Use the following commands to build OPA using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/OPA). Please make sure you have `wget` installed.

```bash
wget https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/OPA/1.12.3/build_opa.sh

# Build OPA
bash build_opa.sh   [Provide -t option for executing build with tests]
```

If the build and tests complete successfully, go to STEP 6. In case of error, check logs at `<source_root>/logs/` for more details or go to STEP 3 to follow manual build steps.


## 3. Install the system dependencies

```bash
export SOURCE_ROOT=/<source_root>/
export PATCH_URL="https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/OPA/1.12.3/patch"
```

* RHEL (8.10, 9.4, 9.6, 9.7)

  ```bash
  sudo yum install -y gcc git make python3 python3-pip tar wget xz
  ```

* SLES (15 SP7, 16.0) 

  ```bash
  sudo zypper refresh
  sudo zypper install -y gcc git make python3 python3-pip tar wget awk hostname
  ```

* Ubuntu (22.04, 24.04, 25.10)

  ```bash
  sudo apt-get update
  sudo apt-get install -y build-essential git python3 python3-pip tar wget
  ```

## 4. Install prerequisites

### 4.1. Install Go 1.25.5

```bash
cd $SOURCE_ROOT
GO_VERSION=1.25.5
wget -q https://go.dev/dl/go"${GO_VERSION}".linux-s390x.tar.gz
chmod ugo+r go"${GO_VERSION}".linux-s390x.tar.gz
sudo tar -C /usr/local -xzf go"${GO_VERSION}".linux-s390x.tar.gz
sudo ln -sf /usr/bin/gcc /usr/bin/s390x-linux-gnu-gcc  # Rhel and Sles only
export PATH=$PATH:/usr/local/go/bin
go version
```

### 4.2. Install `wasmtime` library

```bash
cd $SOURCE_ROOT
mkdir golang-wasmtime && cd golang-wasmtime
wget -q https://github.com/bytecodealliance/wasmtime/releases/download/v39.0.1/wasmtime-v39.0.1-s390x-linux-c-api.tar.xz
tar xf wasmtime-v39.0.1-s390x-linux-c-api.tar.xz
sudo cp wasmtime-v39.0.1-s390x-linux-c-api/lib/libwasmtime.a /usr/lib
```

### 4.3. Install golangci-lint docker image

```bash
cd $SOURCE_ROOT
export GOLANGCI_VERSION=v1.64.5
git clone -b $GOLANGCI_VERSION https://github.com/golangci/golangci-lint.git
cd golangci-lint/
./install.sh $GOLANGCI_VERSION
cd bin
docker build -t golangci/golangci-lint:v1.64.5 -f ../build/buildx.Dockerfile .
```

## 5. Build OPA

### 5.1. Build OPA from source
```bash
cd $SOURCE_ROOT
git clone -b v1.12.3 https://github.com/open-policy-agent/opa.git
cd opa
curl -sSL $PATCH_URL/opa.diff | git apply -
make build
```

**Note:** In case of errors encountered while cloning the OPA repository, you might try increasing the POST buffer size:
```bash
git config --global http.postBuffer 1048576000
git config --global https.postBuffer 1048576000
```

### 5.2. Build OPA Docker image
```bash
cd $SOURCE_ROOT/opa
make image-s390x  # For RHEL, SLES and Ubuntu 22.04
make image-s390x-static   # For Ubuntu (24.04, 25.10) due to glibc dependency
```

**Note:** Docker image uses the built OPA binary which internally depends on glibc library. Hence its possible that you could get this error `/opa: /lib/s390x-linux-gnu/libm.so.6: version 'GLIBC_2.XX' not found (required by /opa)` as glibc installed on base image **gcr.io/distroless/cc** could be of a _lesser_ version that the environment in which the binary was built. If that is the case, you can use _**image-s390x-static**_ which disables cgo and wasm, removing such dependencies from docker image. This is the reason we have used _**image-s390x-static**_ for Ubuntu (24.04, 25.10).

### 5.3. Run OPA tests (Optional)

#### 5.3.1. Run unit tests
```bash
cd $SOURCE_ROOT/opa
make test
```

#### 5.3.2. Run performance benchmarks
```bash
cd $SOURCE_ROOT/opa
make perf
```

#### 5.3.3. Run static analysis checks
```bash
cd $SOURCE_ROOT/opa
make check
```

#### 5.3.4. Run complete test suite
```bash
cd $SOURCE_ROOT/opa
make
```
_**Note:**_
* _Several timeout tests and related failures can be addressed by re-running tests after changing the timeout value as follows:_ 
```
sed -i "1855s,100,110,g" v1/runtime/runtime_test.go
```


## 6. Verify build is successful (Optional)
```bash
cd $SOURCE_ROOT/opa
./opa_linux_s390x run
```

Please refer to [Running OPA](https://www.openpolicyagent.org/docs/latest/#running-opa) for more information

## Reference:

- https://www.openpolicyagent.org/docs/latest/contrib-development/
