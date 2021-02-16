# Building Consul

The following version of Consul are available in the respective distribution at the time of creation of these build instructions:

* Ubuntu 18.04 has `0.6.4`
* Ubuntu 20.04 has `1.5.2`
* Ubuntu 20.10 has `1.7.4`

The instructions provided below specify the steps to build Consul v1.9.3 on Linux on IBM Z for following distributions:

* RHEL (7.8, 7.9, 8.1, 8.2, 8.3)
* SLES (12 SP5, 15 SP2)
* Ubuntu (18.04, 20.04, 20.10)

***General Notes:***

* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Build and Install Consul

### 1.1) Build using script

   If you want to build consul using manual steps, go to STEP 1.2.

   Use the following commands to build consul using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Consul). Please make sure you have wget installed.

   ```bash
   wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Consul/1.9.3/build_consul.sh

   # Build consul
   bash build_consul.sh   [Provide -t option for executing build with tests]
   ```

If the build completes successfully, go to STEP 3. In case of error, check `logs` for more details or go to STEP 1.2 to follow manual build steps.

### 1.2) Install dependencies

  ```bash
  export SOURCE_ROOT=/<source_root>/
  ```

* RHEL (7.8, 7.9, 8.1, 8.2, 8.3)
  
  ```bash
  sudo yum install -y curl gcc git make wget
  ```

* SLES (12 SP5, 15 SP2)

  ```bash
  sudo zypper install -y curl gcc git-core make wget awk
  ```

* Ubuntu (18.04, 20.04, 20.10)

  ```bash
  sudo apt-get update
  sudo apt-get install -y curl gcc git make wget
  ```

* Install Go 1.15.7
  ```bash
  cd $SOURCE_ROOT
  wget https://golang.org/dl/go1.15.7.linux-s390x.tar.gz
  sudo tar -C /usr/local -xvzf go1.15.7.linux-s390x.tar.gz
  export PATH=/usr/local/go/bin:$PATH
  sudo ln -sf /usr/bin/gcc /usr/bin/s390x-linux-gnu-gcc    # For RHEL and SLES only
  ```

### 1.3) Get the source code and build Consul

```bash
export GOPATH=$SOURCE_ROOT
export PATH=$GOPATH/bin:$PATH
mkdir -p $GOPATH/src/github.com/hashicorp
cd $GOPATH/src/github.com/hashicorp

git clone https://github.com/hashicorp/consul.git
cd consul
git checkout v1.9.3
make tools
make dev
```

### 1.4) Verifying the installation

```bash
$GOPATH/bin/consul -v
```

You will get a similar output to this:

```bash
Consul v1.9.3
Protocol 2 spoken by default, understands 2 to 3 (agent will automatically use protocol >2 when speaking to compatible agents)
```

## Step 2: Testing

### 2.1) Run test cases (Optional)

```bash
sudo sysctl -w net.ipv6.conf.all.disable_ipv6=0
sudo sysctl -w net.ipv6.conf.default.disable_ipv6=0
cd $GOPATH/src/github.com/hashicorp/consul/
make test
```
The `make test` command will run the tests.

_**Note:**_ In case of unexpected test failures try running the test individually using command: 

  ```bash
  go test -v <package_name> -run <failed_test_name>
  ```
  _**Note:**_ On RHEL 7.* distributions, The tests `TestTestCAAndLeaf_xc/TestTestCAAndLeaf_xc-ec-224` and `TestTestCAAndLeaf_xc/TestTestCAAndLeaf-ec-224` are known to fail. These tests also fail on x86_64 so the failures are not specific to s390x.

  If you encounter a failure in `TestTakeReturn` under `github.com/hashicorp/consul/sdk/freeport`, changing ulimit to a larger number could make the test pass. For example:
  ```
  ulimit -n 2048
  ```

## Step 3: Verification

### 3.1) Run Consul Agent

* Start the Consul agent in development mode

  ```bash
  cd $GOPATH/bin
  nohup consul agent -dev &
  ```

* Check the members of the Consul cluster

  ```bash
  cd $GOPATH/bin
  consul members
  ```

### 3.2) Defining and querying the service through Consul

* Define a service named "web" running on port 80. Additionally, we'll give it a tag we can use as an additional way to query the service:

  ```bash
  cd $GOPATH/bin
  sudo mkdir /etc/consul.d
  echo '{"service": {"name": "web", "tags": ["web_service"], "port": 80}}' | sudo tee /etc/consul.d/web.json
  ```

* Restart the agent, providing the configuration directory

  ```bash
  cd $GOPATH/bin
  nohup consul agent -dev -config-dir=/etc/consul.d &
  ```

* Use HTTP API to query services

  ```bash
  curl http://localhost:8500/v1/catalog/service/web
  ```

* You will get output similar to this:

  ```json
   [
      {
         "ID": "deb934e4-30b8-78dd-729b-b2997babd1b8",
         "Node": "nodename",
         "Address": "127.0.0.1",
         "Datacenter": "dc1",
         "TaggedAddresses": {
             "lan": "127.0.0.1",
             "lan_ipv4": "127.0.0.1",
             "wan": "127.0.0.1",
             "wan_ipv4": "127.0.0.1"
         },
         "NodeMeta": {
             "consul-network-segment": ""
         },
         "ServiceKind": "",
         "ServiceID": "web",
         "ServiceName": "web",
         "ServiceTags": [
             "rails"
         ],
         "ServiceAddress": "",
         "ServiceWeights": {
             "Passing": 1,
             "Warning": 1
         },
         "ServiceMeta": {},
         "ServicePort": 80,
         "ServiceEnableTagOverride": false,
         "ServiceProxy": {
             "MeshGateway": {},
             "Expose": {}
         },
         "ServiceConnect": {},
         "CreateIndex": 12,
         "ModifyIndex": 12
      }
   ]
  ```

**Note:** To start a Consul cluster,  please refer to Getting Started guide [here](https://www.consul.io/intro/getting-started/join.html).

### References:

[Consul Source Code](https://github.com/hashicorp/consul)  
[Consul Website](https://www.consul.io/)  
[Consul Getting Started](https://learn.hashicorp.com/consul/?track=getting-started#getting-started)
