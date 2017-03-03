<!---PACKAGE:Consul--->
<!---DISTRO:SLES 11.x:0.7.5--->
<!---DISTRO:SLES 12.x:0.7.5--->
<!---DISTRO:RHEL 6.x:0.7.5--->
<!---DISTRO:RHEL 7.x:0.7.5--->
<!---DISTRO:Ubuntu 16.x:0.7.5--->

### Building Consul

The instructions provided below specify the steps to build Consul v0.7.5 on the IBM z Systems for following distributions:  

*	RHEL (6.8, 7.1, 7.2, 7.3)  
*	SLES (11 SP4, 12, 12 SP1, 12 SP2)  
*	Ubuntu (16.04, 16.10)

_**General Notes:**_ 	 

* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Building and Installing Consul
#### 1) Install dependencies

   * RHEL (6.8, 7.1, 7.2, 7.3)
   
    ```
    sudo yum install gcc git make tar unzip vim wget zip
    ```
   
   * SLES (12, 12-SP1, 12-SP2)
   
    ```
    sudo zypper install gcc git make tar unzip vim wget zip
    ```
   
   * SLES 11-SP4
   
    ```
    sudo zypper install gcc48-c++ git make tar unzip vim wget zip && \
    sudo ln -sf /usr/bin/gcc-4.8 /usr/bin/gcc
    ```
   
   * Ubuntu (16.04, 16.10)
   
    ```
    sudo apt-get update && \
    sudo apt-get install gcc git make tar unzip vim wget zip
    ```
   
#### 2) Install GO 1.7+ locally and Set GOPATH Environment Variables
   
```
cd /<source_root>/
wget https://storage.googleapis.com/golang/go1.7.5.linux-s390x.tar.gz
tar -xzf go1.7.5.linux-s390x.tar.gz
export GOPATH=/<source_root>
export PATH=$PATH:$GOPATH/go/bin
export GOROOT=$GOPATH/go
export CC=gcc
```

#### 3) Get the source code

```
mkdir -p $GOPATH/src/github.com/hashicorp
cd $GOPATH/src/github.com/hashicorp
git clone https://github.com/hashicorp/consul.git
cd consul
git checkout tags/v0.7.5
```

#### 4) Modify the file `$GOPATH/src/github.com/hashicorp/consul/scripts/build.sh` to use the native build tool of go:
   
```diff
@@ -37,14 +37,10 @@ fi
 
# Build!
echo "==> Building..."
- "`which gox`" \
-     -os="${XC_OS}" \
-     -arch="${XC_ARCH}" \
-     -osarch="!darwin/arm" \
-     -ldflags "-X ${GIT_IMPORT}.GitCommit='${GIT_COMMIT}${GIT_DIRTY}' -X ${GIT_IMPORT}.GitDescribe='${GIT_DESCRIBE}'" \
-     -output "pkg/{{.OS}}_{{.Arch}}/consul" \
-     -tags="${BUILD_TAGS}" \
-     .
+ cd $DIR
+ go build -o "pkg/$(go env GOOS)_$(go env GOARCH)/consul" -i \
+ -ldflags "-X ${GIT_IMPORT}.GitCommit='${GIT_COMMIT}${GIT_DIRTY}' -X ${GIT_IMPORT}.GitDescribe='${GIT_DESCRIBE}'" \
+ -tags="${BUILD_TAGS}"
 
# Move all the compiled things to the $GOPATH/bin
GOPATH=${GOPATH:-$(go env GOPATH)}
```

_**Note:**_ These lines invoke tool [gox](https://github.com/mitchellh/gox) and compile for different ARCH and OS combos.Unfortunately, [gox](https://github.com/mitchellh/gox) does not support s390x arch for now.Therefore, in order to build consul for z System, it is required to use the native build tool of go.

#### 5) Replace sys package

```
cd $GOPATH/src/github.com/hashicorp/consul/vendor/golang.org/x
mv sys sys.bak
git clone https://github.com/linux-on-ibm-z/sys.git
```

#### 6) Build consul

```
cd $GOPATH/src/github.com/hashicorp/consul/
make
```

#### 7) Verify build success
   
```
cd $GOPATH/bin
./consul
```

#### 8) Run test cases (Optional)

```
cd $GOPATH/src/github.com/hashicorp/consul/
make test
```

_**Note:**_ _There are few test case failures which are also observed on Intel x86 platform. These failures can be ignored._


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
      "rpc" : <RPC-port>,
      "serf_lan" : <LAN-port>,
      "serf_wan" : <WAN-port>,
      "server" : <internal-consul-port>
    }
}
```
_Click [here](https://www.consul.io/docs/agent/options.html) to read more about server configuration parameters_. Append _-bind public IP_ flag to the consul command below if there is no private IP on your machine but loopback exists.


```
sudo $GOPATH/bin/consul agent -config-dir=/<path-to-server.json-file>/server.json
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
      "rpc" : <RPC-port>,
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
sudo $GOPATH/bin/consul agent -config-dir=/<path-to-agent.json-file>/agent.json
```

#### 3) Access Consul web user interface from browser

```
http://<consul-agent-host-ip>:<http-port>/ui/ 
```

_**Note:**_ Click [here](http://www.mammatustech.com/consul-service-discovery-and-health-for-microservices-architecture-tutorial) to read more about how to register a new service.


### References:

  [How to write go code](https://golang.org/doc/code.html)  
  [Building Go for z System](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go)  
  [Consul Source Code](https://github.com/hashicorp/consul)  
  [Godeps](https://github.com/tools/godep)  
  [gox](https://github.com/mitchellh/gox)  
  [Consul Website](https://www.consul.io/)
