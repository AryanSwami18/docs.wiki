# Building Grafana v4.4.1

[Grafana](https://grafana.com/) is the tool for monitoring and metric analytics & dashboards for Graphite, InfluxDB & Prometheus & more. 

Below versions of Grafana are available in respective distributions at the time of creation of these build instructions:   

* Ubuntu 16.10 has `2.6.0`
* Ubuntu 17.04 has `2.6.0`

The instructions provided below specify the steps to build Grafana v4.4.1 on Linux on IBM Z for following distributions:
*    RHEL (7.1, 7.2, 7.3)
*    SLES (12, 12 SP1, 12 SP2)
*    Ubuntu (16.04, 16.10, 17.04)
### _**General Note:**_
* _When following the steps below please use a super permission user unless otherwise specified_
* _A directory \<source root\> will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it_

## Building and Installing Grafana v4.4.1

### Step 1: Install the dependencies
* Ubuntu (16.04, 16.10, 17.04)
  ```
  apt-get update
  apt-get install python openjdk-8-jdk build-essential gcc tar wget git make
  ```

* RHEL (7.1, 7.2, 7.3)
  ```
  yum install java-1.8.0-openjdk make gcc tar wget git
  ```
* SLES 12
  ```
  zypper update
  zypper install java-1_7_0-openjdk make gcc wget tar git 
  ```
* SLES (12 SP1, 12 SP2)
  ```
  zypper update
  zypper install java-1_8_0-openjdk make gcc wget tar git 
  ```

* Install Nodejs v4+
   ```
   wget http://public.dhe.ibm.com/ibmdl/export/pub/systems/cloud/runtimes/nodejs/6.10.0.0/linux/s390x/ibm-6.10.0.0-node-v6.10.0-linux-s390x.bin
   chmod +x ibm-6.10.0.0-node-v6.10.0-linux-s390x.bin
   ./ibm-6.10.0.0-node-v6.10.0-linux-s390x.bin
   export PATH=$PATH:/root/ibm/node/bin
   ```

* Install Go 

  Follow the [Go Recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go) to install Golang. Ensure that step 1.2 is followed to install Go for everyone's use. 
  
  Do remember to set your `GOPATH`.

### Step 2: Build Grafana backend
```
mkdir -p $GOPATH/src/github.com/grafana
cd $GOPATH/src/github.com/grafana
git clone https://github.com/grafana/grafana.git
cd grafana
git checkout v4.4.1
```

Make changes to `vendor/github.com/klauspost/compress/gzip/gunzip.go`
```diff
@@ -14,7 +14,7 @@ import (
        "time"

        "github.com/klauspost/compress/flate"
-       "github.com/klauspost/crc32"
+       "hash/crc32"
)
```

Make changes to `vendor/github.com/klauspost/compress/gzip/gzip.go`
```diff
@@ -11,7 +11,7 @@ import (
        "io"

        "github.com/klauspost/compress/flate"
-       "github.com/klauspost/crc32"
+       "hash/crc32"
)
```

Then
```
make deps-go
make build-go
```

Then the binary `grafana-server` and `grafana-cli` will be put at `$GOPATH/src/github.com/grafana/grafana/bin`

### Step 3: Build Grafana frontend assets
* Install `PhantomJS`
   
   	* Ubuntu (16.04, 16.10, 17.04)
   	  ```
   	  apt-get install phantomjs
	  export QT_QPA_PLATFORM=offscreen
   	  ```

   	* RHEL (7.1, 7.2, 7.3)
   	  Follow the [PhantomJS recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-PhantomJS). Make sure `PhantomJS` is available in `PATH` environment variable.
	  
	  Install  `gperf` from rpm as follows

   	  ```
   	  wget ftp://fr2.rpmfind.net/linux/fedora-secondary/releases/23/Everything/s390x/os/Packages/g/gperf-3.0.4-11.fc23.s390x.rpm
   	  rpm -Uvh gperf-3.0.4-11.fc23.s390x.rpm
   	  ```

   	* SLES (12, 12 SP1, 12 SP2)
   	  Follow the [PhantomJS recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-PhantomJS). Make sure `PhantomJS` is available in `PATH` environment variable

* Install `yarn`
```
cd /opt
wget https://github.com/yarnpkg/yarn/releases/download/v0.27.5/yarn-v0.27.5.tar.gz
tar zvxf yarn-v0.27.5.tar.gz
export PATH=$PATH:/opt/dist/bin
```

* Install `grunt`
```
cd $GOPATH/src/github.com/grafana/grafana
npm install grunt
```

Then
```
make deps-js
make build-js
```

### Step 4: Testing (Optional)
#### Test backend
```
make test-go
```
Backend tests should all pass

#### Test frontend
```
make test-js
```
There would be a failure on "karma:test", but this failure can be neglected since it happens between the javascript test runner and the browser chosen, which are both independent from Grafana itself. Therefor, it won't affect the installation and use of Grafana.

## Reference
http://grafana.org
