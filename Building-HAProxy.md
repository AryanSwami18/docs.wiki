# Building HAProxy

Below versions of HAProxy are available in respective distributions at the time of creation of these build instructions:

*   RHEL (8.4, 8.6, 8.7) have `1.8.27`
*   RHEL (9.0, 9.1) has `2.4.7`
*   SLES 12 SP5 has `1.6.15`
*   SLES 15 SP3 has `2.0.14`
*   SLES 15 SP4 has `2.4.8`
*   Ubuntu 18.04 has `1.8.8`
*   Ubuntu 20.04 has `2.0.29`
*   Ubuntu (22.04, 22.10) has `2.4.2`

The instructions provided below specify the steps to build [HAProxy](https://www.haproxy.org/) version 2.7.0 on Linux on IBM Z for following distributions:
*   RHEL (7.8, 7.9, 8.4, 8.6, 8.7, 9.0, 9.1)
*   SLES (12 SP5, 15 SP3, 15 SP4)
*   Ubuntu (18.04, 20.04, 22.04, 22.10)

_**General Notes:**_
*   _When following the steps below please use a standard permission user unless otherwise specified._
*   _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Build and Install HAProxy

#### 1.1) Build using script

If you want to build haproxy using manual steps, go to STEP 1.2

Use the following commands to build HAProxy using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/HAProxy). Please make sure you have wget installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/HAProxy/2.7.0/build_haproxy.sh

# Build haproxy, skipping test cases
bash build_haproxy.sh
```
If the build completes successfully, go to STEP 2. In case of error, check `logs` for more details or go to STEP 1.2 to follow manual build steps.


#### 1.2) Install the build dependencies
```bash
export SOURCE_ROOT=/<source_root>/
```

*   RHEL (7.8, 7.9, 8.4, 8.6, 8.7, 9.0, 9.1)
    ```bash
    sudo yum install -y gcc gzip make tar wget
    ```

*   SLES (12 SP5, 15 SP3, 15 SP4)
    ```bash
    sudo zypper install -y awk gcc gzip make tar wget
    ```

*   Ubuntu (18.04, 20.04, 22.04, 22.10)
    ```bash
    sudo apt-get update
    sudo apt-get install -y gcc gzip make tar wget
    ```

#### 1.3) Download HAProxy source package

```bash
cd $SOURCE_ROOT
wget https://www.haproxy.org/download/2.7/src/haproxy-2.7.0.tar.gz
tar xzvf haproxy-2.7.0.tar.gz
cd haproxy-2.7.0
```

#### 1.4) Build and Install HAProxy

```bash
make TARGET=linux-glibc
sudo make install
```
_**Note:** For more advanced build options, please visit the installation [documention](https://github.com/haproxy/haproxy/blob/master/INSTALL) for HAProxy._

```
haproxy -v
```
You will get output similar to this:
```
HAProxy version 2.7.0-437fd28 2022/12/01 - https://haproxy.org/
```

_**Note:** If you encounter `bash: haproxy: command not found` error, please make sure `/usr/local/sbin` is in the system's `$PATH`._

## Step 2: Testing - Simple Round-Robin Load Balancing Test

_Adapted from [Servers for Hackers](https://serversforhackers.com/load-balancing-with-haproxy)._

#### 2.1) Prepare a simple set of servers serving the same webpage

For example, this simple `server.js` script will serve a small text page, including the serving address and port, on the machine's ports 9000-9002:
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
_**Note:** You can download the latest Node.js binaries from [here](https://nodejs.org/en/download/). For RHEL 8, SLES and Ubuntu, you may also install Node.js in their own respective repo._

#### 2.2) Create a config file `haproxy.cfg` to serve as the configuration file for this test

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
    option httpchk HEAD / HTTP/1.1
    http-check send meth HEAD ver HTTP/1.1 hdr Host localhost
    server s1 127.0.0.1:9000 maxconn 32
    server s2 127.0.0.1:9001 maxconn 32
    server s3 127.0.0.1:9002 maxconn 32

listen admin
    bind *:8080
    stats enable
```
_**Note:** This assumes that `server.js` from Step 2.1 is being run on the same machine, serving three almost-identical webpages on ports 9000-9002. If this is not the case, replace the server declarations for s1-s3 accordingly._

#### 2.3) Run HAProxy and the Node server

```bash
haproxy -f haproxy.cfg
```
_**Note:** This will normally need to be done as root, or HAProxy will not have authority to access one or more ports, such as 80 and 8080._

```bash
node server.js
```

#### 2.4) Navigate to the URL address of the server running HAProxy

The browser displays the webpage from the list of servers in `haproxy.cfg`. If the browser is refreshed, it should cycle through the provided servers `server.js` in a round-robin fashion.

## References:
- [HAProxy.org](http://www.haproxy.org/)
