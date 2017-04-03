<!---PACKAGE:HAProxy--->
<!---DISTRO:SLES 12:1.7--->
<!---DISTRO:SLES 11:1.7--->
<!---DISTRO:RHEL 7.1:1.7--->
<!---DISTRO:RHEL 6.6:1.7--->
<!---DISTRO:Ubuntu 16.x:Distro, 1.7--->

# Building HAProxy

Below versions of HAProxy are available in respective distributions at the time of this recipe creation:

* SLES 12 SP1 and SP2 have `1.6.5`
* Ubuntu 16.04 has `1.6.3`
* Ubuntu 16.10 has `1.6.8`

The instructions provided below specify the steps to build HAProxy version 1.7.2 on IBM z Systems for following distributions:
* RHEL (6.8, 7.1, 7.2, 7.3)
* SLES (11 SP4, 12, 12 SP1, 12 SP2)
* Ubuntu (16.04, 16.10)

_**General Notes:**_ 	 
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

## Step 1: Building and Installing HAProxy
#### 1.1) Install the build dependencies
* RHEL (6.8, 7.1, 7.2, 7.3)
  ```bash
  sudo yum install wget tar make gcc
  ```

* SLES (11 SP4, 12, 12 SP1, 12 SP2)
  ```bash
  sudo zypper install wget tar make gcc
  ```

* Ubuntu (16.04, 16.10)
  ```bash
  sudo apt-get update
  sudo apt-get install wget tar make gcc
  ```
  
#### 1.2) Download and unpack the required HAProxy source package
```bash
cd /<source_root>/
wget http://www.haproxy.org/download/1.7/src/haproxy-1.7.2.tar.gz
tar xzvf haproxy-1.7.2.tar.gz
cd haproxy-1.7.2
```

#### 1.3) Build and install HAProxy 
```bash
make TARGET=linux26
sudo make install
```

_**Note:** HAProxy will be installed in `/usr/local/sbin`. Depending upon user preferences and conventions, it may be necessary to either update PATH or create links to the executable files._

## Step 2: Testing - Simple Round-Robin Load Balancing Test

_Adapted from [Servers for Hackers](https://serversforhackers.com/load-balancing-with-haproxy)_

#### 2.1) Prepare a simple set of servers serving the same webpage

For example, this simple `node.js` script will serve a small text page, including the serving address and port, on the machine's ports 9000-9002:
```js
var http = require('http');

function serve(ip, port){
    http.createServer(function (req, res){
        res.writeHead(200, {'Content-Type': 'text/plain'});
        res.write(JSON.stringify(req.headers));
        res.end("\nThere's no place like "+ip+":"+port+"\n");
    }).listen(port, ip);
    console.log('Server running at http://'+ip+':'+port+'/');
}

// Create three servers for
// the load balancer, listening on any
// network on the following three ports
serve('0.0.0.0', 9000);
serve('0.0.0.0', 9001);
serve('0.0.0.0', 9002);
```
_**Note:** To install Node.js, click [here](http://developer.ibm.com/node/sdk/), for Ubuntu run `sudo apt-get install nodejs` to install Node.js._

_**Note:** Node.js requires GCC 4.8 or newer. RHEL 6.8 ship older versions of GCC, so it is necessary to build and install a newer GCC. Refer the "Building and Installing GCC" part of the [GCCGO](https://github.com/linux-on-ibm-z/docs/wiki/Building-gccgo) recipe._

#### 2.2) Create a file `haproxy.config` to serve as the configuration file for the test in the  `/<source_root>/` directory

This is a simple round-robin configuration using three servers:

```config
global
    daemon
    maxconn 256

defaults
    mode http
    timeout connect 5000ms
    timeout client 50000ms
    timeout server 50000ms

frontend http-in
    bind *:80
    default_backend neo4j

backend neo4j
    mode http
    balance roundrobin
    option forwardfor
    http-request set-header X-Forwarded-Port %[dst_port]
    option httpchk HEAD / HTTP/1.1\r\nHost:localhost
    server s1 127.0.0.1:9000 maxconn 32
    server s2 127.0.0.1:9001 maxconn 32
    server s3 127.0.0.1:9002 maxconn 32

listen admin
    bind *:8080
    stats enable
```

_**Note:** This assumes that the node.js script from step 2.1 is being run on the same machine, serving three almost-identical webpages on ports 9000-9002. If this is not the case, replace the declarations for s1-s3 accordingly._

#### 2.3) Run HAProxy with the provided configuration

```    
cd /<source_root>/
haproxy -f haproxy.config
```

_**Note:** This will normally need to be done as root, or HAProxy will not have authority to access one or more ports, such as 80 and 8080._

#### 2.4) Navigate a web browser to the address of the server running HAProxy 

The browser displays the webpage from the list of the servers in `haproxy.config`. If the browser is refreshed, it should cycle through the provided servers in a round-robin fashion. If the node.js script from step 2.1 was used, the serving port number should change visibly with these refreshes.

## References:
* [HAProxy.org](http://www.haproxy.org/)
* [Servers for Hackers - Load Balancing with HAProxy](https://serversforhackers.com/load-balancing-with-haproxy)
