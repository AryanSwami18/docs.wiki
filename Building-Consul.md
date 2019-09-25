# Building Consul

The following version of Consul are available in the respective distribution at the time of creation of these build instructions:

* Ubuntu 18.04 has `0.6.4`
* Ubuntu 19.04 has `1.0.7`

The instructions provided below specify the steps to build Consul v1.6.1 on Linux on IBM Z for following distributions:

* RHEL (7.5, 7.6, 7.7, 8.0)
* SLES (12 SP4, 15, 15 SP1)
* Ubuntu (16.04, 18.04, 19.04)

***General Notes:***

* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Building and Installing Consul

### 1.1) Build using script

   If you want to build consul using manual steps, go to STEP 1.2.

   Use the following commands to build consul using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Consul). Please make sure you have wget installed.

   ```bash
   wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Consul/1.6.1/build_consul.sh

   # Build consul
   bash build_consul.sh   [Provide -t option for executing build with tests]
   ```

If the build completes successfully, go to STEP 3. In case of error, check `logs` for more details or go to STEP 1.2 to follow manual build steps.

### 1.2) Install dependencies

  ```bash
  export SOURCE_ROOT=/<source_root>/
  ```

* RHEL (7.5, 7.6, 7.7, 8.0)
  
  ```bash
  sudo yum install -y curl gcc git make wget
  ```

* SLES (12 SP4, 15, 15 SP1)

  ```bash
  sudo zypper install -y curl gcc git make wget
  ```

* Ubuntu (16.04, 18.04, 19.04)

  ```bash
  sudo apt-get update
  sudo apt-get install -y curl gcc git make wget
  ```

* Install Go - Instructions for building Go can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go). Apply following commands to install go v1.12.5.
  ```bash
  wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Go/1.13/build_go.sh
  bash build_go.sh -y -v 1.12.5
  ```

### 1.3) Get the source code and build Consul

```bash
export GOPATH=$SOURCE_ROOT
export PATH=$GOPATH/bin:$PATH
mkdir -p $GOPATH/src/github.com/hashicorp
cd $GOPATH/src/github.com/hashicorp
git clone https://github.com/hashicorp/consul.git
cd consul
git checkout v1.6.1
go get -u github.com/SAP/go-hdb/...
mv $GOPATH/src/github.com/hashicorp/consul/vendor/github.com/SAP/go-hdb $GOPATH/src/github.com/hashicorp/consul/vendor/github.com/SAP/go-hdb_bkp
cp -r $GOPATH/src/github.com/SAP/go-hdb $GOPATH/src/github.com/hashicorp/consul/vendor/github.com/SAP/
make tools
make dev
```

### 1.4) Verifying the installation

```bash
cd $GOPATH/src/github.com/hashicorp/consul
consul -v
```

You will get a similar output to this:

```bash
Consul v1.6.1
Protocol 2 spoken by default, understands 2 to 3 (agent will automatically use protocol >2 when speaking to compatible agents)
```

## Step 2: Testing

### 2.1) Run test cases (Optional)


```bash
cd $GOPATH/src/github.com/hashicorp/consul/
make test
```

**Note:** There are few test case failures which are intermittent and may pass on multiple run or individual run by
```
    go test [-v] <test_case>
```
**Note:** Some test cases require IPv6 functionality, it can be enabled with the following commands:

```bash
sudo sysctl -w net.ipv6.conf.all.disable_ipv6=0
sudo sysctl -w net.ipv6.conf.default.disable_ipv6=0
```

## Step 3: Verification

### 3.1) Run Consul Agent

* Start the Consul agent in development mode

  ```bash
  cd $GOPATH/src/github.com/hashicorp/consul/
  nohup consul agent -dev &
  ```

* Check the members of the Consul cluster

  ```bash
  cd $GOPATH/src/github.com/hashicorp/consul/
  consul members
  ```

### 3.2) Defining and querying the service through Consul

* Define a service named "web" running on port 80. Additionally, we'll give it a tag we can use as an additional way to query the service:

  ```bash
  cd $GOPATH/src/github.com/hashicorp/consul/
  sudo mkdir /etc/consul.d
  echo '{"service": {"name": "web", "tags": ["web_service"], "port": 80}}' | sudo tee /etc/consul.d/web.json
  ```

* Restart the agent, providng the configuration directory

  ```bash
  cd $GOPATH/src/github.com/hashicorp/consul/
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
          "ID": "e6a4318b-a075-2e8a-080b-0439c7c28d8b",
          "Node": "nodename",
          "Address": "127.0.0.1",
          "Datacenter": "dc1",
          "TaggedAddresses": {
              "lan": "127.0.0.1",
              "wan": "127.0.0.1"
          },
          "NodeMeta": {
              "consul-network-segment": ""
          },
          "ServiceKind": "",
          "ServiceID": "web",
          "ServiceName": "web",
          "ServiceTags": [
              "web_service"
          ],
          "ServiceAddress": "",
          "ServiceWeights": {
              "Passing": 1,
              "Warning": 1
          },
          "ServiceMeta": {},
          "ServicePort": 80,
          "ServiceEnableTagOverride": false,
          "ServiceProxyDestination": "",
          "ServiceProxy": {},
          "ServiceConnect": {},
          "CreateIndex": 10,
          "ModifyIndex": 10
      }
  ]
  ```

**Note:** To start a Consul cluster,  please refer to Getting Started guide [here](https://www.consul.io/intro/getting-started/join.html).

### References:

[Consul Source Code](https://github.com/hashicorp/consul)  
[Consul Website](https://www.consul.io/)  
[Consul Getting Started](https://learn.hashicorp.com/consul/?track=getting-started#getting-started)
