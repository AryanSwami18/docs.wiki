### Building Consul

The instructions provided below specify the steps to build Consul v0.8.3 on the IBM z Systems for following distributions:  

*	RHEL (6.9, 7.1, 7.2, 7.3)  
*	SLES (11 SP4, 12, 12 SP1, 12 SP2)  
*	Ubuntu (16.04, 16.10)


_**General Notes:**_ 	 

* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._


## Step 1: Building and Installing Consul

#### 1) Install dependencies

*	RHEL (6.9, 7.1, 7.2, 7.3)
		
	```
	sudo yum install -y gcc git make tar unzip vim wget zip
	```

*	SLES 11 SP4
		
	```
	sudo zypper install -y gcc48-c++ git make tar unzip vim wget zip
	```
	
*	SLES (12, 12 SP1, 12 SP2)
   
	```
	sudo zypper install -y gcc git make tar unzip vim wget zip
	```
	
*	Ubuntu (16.04, 16.10)
   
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
export GOROOT=$GOPATH/go
export CC=gcc (For RHEL, SLES (12, 12 SP1, 12 SP2), and Ubuntu only)
export CC=/usr/bin/gcc-4.8 (For SLES 11 SP4 only)
```

#### 3) Get the source code

```
mkdir -p $GOPATH/src/github.com/hashicorp
cd $GOPATH/src/github.com/hashicorp
git clone https://github.com/hashicorp/consul.git
cd consul && git checkout tags/v0.8.3
go get github.com/mitchellh/gox
cp vendor/github.com/go-ole/go-ole/variant_amd64.go vendor/github.com/go-ole/go-ole/variant_s390x.go
```

#### 4) Modify below files to add `s390x` support to `$GOPATH/src/github.com/mitchellh/gox` tool:

  * `$GOPATH/src/github.com/mitchellh/gox/go_test.go`:  
  
	```diff
	@@ -14,6 +14,7 @@ func TestGoVersion(t *testing.T) {
  	      acceptable := []string{
  	              "devel", "go1.0", "go1.1", "go1.2", "go1.3", "go1.4.2", "go1.5",
                "go1.5.1",
	+               "go1.7",
   	     }
    	    found := false
    	    for _, expected := range acceptable 
	```
 
  * `$GOPATH/src/github.com/mitchellh/gox/platform.go`:
  
	```diff
	@@ -42,6 +42,7 @@ var (
 	               "arm64",
  	              "ppc64",
   	             "ppc64le",
	+               "s390x",
     	   }
	
      	  Platforms_1_0 = []Platform{
	@@ -87,6 +88,10 @@ var (
         	       {"linux", "ppc64", false},
          	      {"linux", "ppc64le", false},
       	 }...)
	+
	+       Platforms_1_7 = append(Platforms_1_5, []Platform{
	+               {"linux", "s390x", false},
	+       }...)
 	)

	 // SupportedPlatforms returns the full list of supported platforms for
	@@ -102,8 +107,10 @@ func SupportedPlatforms(v string) []Platform {
 	               return Platforms_1_4
	        } else if strings.HasPrefix(v, "go1.5") {
	                return Platforms_1_5
	+       } else if strings.HasPrefix(v, "go1.7") {
	+               return Platforms_1_7
	        }
	
        	// Assume latest
	-       return Platforms_1_5
	+       return Platforms_1_7
	 }
	```
	
  * `$GOPATH/src/github.com/mitchellh/gox/platform_test.go`:
    
	```diff
	@@ -28,9 +28,14 @@ func TestSupportedPlatforms(t *testing.T) {
 	               t.Fatalf("bad: %#v", ps)
 	       }
	
	+       ps = SupportedPlatforms("go1.7")
	+       if !reflect.DeepEqual(ps, Platforms_1_7) {
	+               t.Fatalf("bad: %#v", ps)
	+       }
	+
	        // Unknown
  	      ps = SupportedPlatforms("foo")
	-       if !reflect.DeepEqual(ps, Platforms_1_4) {
	+       if reflect.DeepEqual(ps, Platforms_1_4) {
 	               t.Fatalf("bad: %#v", ps)
 	       }
 	}
	```

_**Note**: A PR is already created which includes changes mentioned above. Those are expected to get removed in later versions of Consul._

#### 5) Reinstall `gox` tool

```
	cd $GOPATH/src/github.com/mitchellh/
	go install ./... 
```
 
#### 6) `$GOPATH/src/github.com/hashicorp/consul/vendor/github.com/go-ole/go-ole/variant_s390x.go` to avoid go-ole error during `make test`:
	
```diff
@@ -1,4 +1,4 @@
- // +build amd64
+ // +build s390x
 
 package ole
```

_**Note**: The above file is merged to Consul master branch so above step is expected to get removed in later versions of Consul._

#### 7) Build consul

```

cd $GOPATH/src/github.com/hashicorp/consul
gox -os=linux -arch=s390x -output=s390x/consul
```

#### 8) Verify build success
   
```
cd $GOPATH/src/github.com/hashicorp/consul/s390x/
./consul
```

#### 9) Run test cases (Optional)

```
cd $GOPATH/src/github.com/hashicorp/consul/
make test
```

_**Note:** There are few test case failures which are also observed on Intel x86 platform. These failures can be ignored. Also few tests cases are intermittent and may pass on multiple run._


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
sudo $GOPATH/bin/consul agent -config-dir=/<path-to-agent.json-file>/agent.json -node-id=$(cat /proc/sys/kernel/random/uuid)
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
