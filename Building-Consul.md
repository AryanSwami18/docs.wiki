### Building Consul

The instructions provided below specify the steps to build Consul v0.8.5 on the IBM z Systems for following distributions:  

*	RHEL (7.1, 7.2, 7.3)  
*	SLES (12, 12 SP1, 12 SP2)  
*	Ubuntu (16.04, 16.10, 17.04)


_**General Notes:**_ 	 

* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._


## Step 1: Building and Installing Consul

#### 1) Install dependencies

*	RHEL (7.1, 7.2, 7.3)
		
	```
	sudo yum install -y gcc git make tar unzip vim wget zip
	```

*	SLES (12, 12 SP1, 12 SP2)
   
	```
	sudo zypper install -y gcc git make tar unzip vim wget zip
	```
	
*	Ubuntu (16.04, 16.10, 17.04)
   
	```
	sudo apt-get update && \
	sudo apt-get install -y gcc git make tar unzip vim wget zip
	```

#### 2) Install GO 1.8+ locally and Set GOPATH Environment Variables
   
```
cd /<source_root>/
wget https://storage.googleapis.com/golang/go1.8.3.linux-s390x.tar.gz
tar -xzf go1.8.3.linux-s390x.tar.gz
export GOPATH=/<source_root>
export PATH=$PATH:$GOPATH/bin:$GOPATH/go/bin
export GOROOT=/<source_root>/go
export CC=gcc
```

#### 3) Get the source code

```
mkdir -p $GOPATH/src/github.com/hashicorp
cd $GOPATH/src/github.com/hashicorp
git clone https://github.com/hashicorp/consul.git
cd consul && git checkout tags/v0.8.5
go get github.com/mitchellh/gox
```

#### 4) Apply below git patch to add `s390x` support to `$GOPATH/src/github.com/mitchellh/gox` tool:

```
cd $GOPATH/src/github.com/mitchellh/gox
wget https://github.com/mitchellh/gox/pull/85.patch
git am 85.patch
```

_**Note**: A PR is already created which includes changes mentioned in above patch and expected to get merged in later versions of Consul._

#### 5) Reinstall `gox` tool

```
cd $GOPATH/src/github.com/mitchellh/
go install ./... 
```

#### 6) Build consul

```
cd $GOPATH/src/github.com/hashicorp/consul
gox -os=linux -arch=s390x -output=s390x/consul
```

#### 7) Verify build success
   
```
cd $GOPATH/src/github.com/hashicorp/consul/s390x/
./consul
```

#### 8) Replace `sys` package

```
cd $GOPATH/src/github.com/hashicorp/consul/vendor/golang.org/x
rm -rf sys
git clone https://github.com/linux-on-ibm-z/sys.git
```
_**Note:** `sys` package is now updated inside `~/vendor/golang.org/x/` folder and expected to be available in later versions of Consul._

#### 9) Run test cases (Optional)

```
cd $GOPATH/src/github.com/hashicorp/consul/
make test
```

_**Note:** There are few test case failures which are intermittent and may pass on multiple run._

## Step 2: Running and Accessing Consul web user interface from browser

#### 1) Run Consul Server

_**Note:**_ To start a Consul server, you need to pass few mandatory configuration parameters while starting a server. It can be passed using _server.json_ file. The sample _server.json_ file looks like following :

```
{
    "datacenter": "<your-datacenter-name>",
    "data_dir": "/opt/consulserver",
    "log_level": "INFO",
    "node_name": "<your-server-node-name>",
    "server": true,
    "bootstrap": true,
    "ports" : {

      "dns" : -1,
      "http" : <http-port>,
      "serf_lan" : <LAN-port>,
      "serf_wan" : <WAN-port>,
      "server" : <internal-consul-port>
    }
}
```
_Click [here](https://www.consul.io/docs/agent/options.html) to read more about server configuration parameters_. Append _-bind public IP_ flag to the consul command below if there is no private IP on your machine but loopback exists.

```
cd $GOPATH/src/github.com/hashicorp/consul/s390x/
sudo ./consul agent -config-dir=/<path-to-server.json-file>/server.json
```

#### 2) Run Consul Agent

_**Note:**_ To start a Consul agent, you need to pass few mandatory configuration parameters while starting an agent. It can be passed using _agent.json_ file. The sample _agent.json_ file looks like following :

```
{
    "datacenter": "<your-datacenter-name>",
    "data_dir": "/opt/consulclient",
    "log_level": "INFO",
    "node_name": "<your-client-node-name>",
    "ui": true,
    "client_addr": "0.0.0.0",
    "ports" : {

      "dns" : -1,
      "http" : <http-port>,
      "serf_lan" : <LAN-port>,
      "serf_wan" : <WAN-port>,
      "server" : <internal-consul-port>
    },
    "start_join" : [
     "<consul-server-ip-address>:<LAN-port-of-consul-server>"
     ]
}
```
_Click [here](https://www.consul.io/docs/agent/options.html) to read more about agent configuration parameters_. Append _-bind public IP_ flag to the consul command below if there is no private IP on your machine but loopback exists.

```
cd $GOPATH/src/github.com/hashicorp/consul/s390x/
sudo ./consul agent -config-dir=/<path-to-agent.json-file>/agent.json -node-id=$(cat /proc/sys/kernel/random/uuid)
```

#### 3) Access Consul web user interface from browser

```
http://<consul-agent-host-ip>:<http-port>/ui/ 
```

### References:

  [How to write go code](https://golang.org/doc/code.html)  
  [Building Go for z System](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go)  
  [Consul Source Code](https://github.com/hashicorp/consul)  
  [Godeps](https://github.com/tools/godep)  
  [gox](https://github.com/mitchellh/gox)  
  [Consul Website](https://www.consul.io/)
