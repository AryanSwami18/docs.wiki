# Building Grafana

[Grafana](https://grafana.com/) is the tool for monitoring and metric analytics & dashboards for Graphite, InfluxDB & Prometheus & more. 

Below versions of Grafana are available in respective distributions at the time of creation of these build instructions:   
* Ubuntu 16.04 has `2.6.0`

The instructions provided below specify the steps to build Grafana v5.1.3 on Linux on IBM Z for following distributions:
*    RHEL (7.3, 7.4, 7.5)
*    SLES (12 SP2, 12 SP3)
*    Ubuntu (16.04, 18.04)

### _**General Note:**_
* _When following the steps below please use a super permission user unless otherwise specified_
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

## Building and Installing Grafana

### Step 1: Install the dependencies
* Ubuntu (16.04, 18.04)
  ```
  apt-get update
  apt-get install python build-essential gcc tar wget git make unzip golang-1.10
  export PATH=/usr/lib/go-1.10/bin:$PATH
  ```

* RHEL (7.3, 7.4, 7.5)
  ```
  yum install make gcc tar wget git unzip 
  ```
  
* SLES (12 SP2, 12 SP3)
  ```
  zypper install make gcc wget tar git unzip
  ```

* Install Nodejs v4+
   ```
   cd /<source_root>/
   wget http://nodejs.org/dist/v8.9.0/node-v8.9.0-linux-s390x.tar.gz
   chmod ugo+r node-v8.9.0-linux-s390x.tar.gz
   sudo tar -C /usr/local -xzf node-v8.9.0-linux-s390x.tar.gz
   export PATH=$PATH:/usr/local/node-v8.9.0-linux-s390x/bin
   ```

* Install Go (For RHEL/SLES)

  Follow the [Go Recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go) to install Golang. Ensure that step 1.2 is followed to install Go for everyone's use. 

### Step 2: Build Grafana backend
```
export GOPATH=/<source_root>/
mkdir -p $GOPATH/src/github.com/grafana
cd $GOPATH/src/github.com/grafana
git clone https://github.com/grafana/grafana.git
cd grafana
git checkout v5.1.3
```

Then
```
make deps-go
make build-go
```

Then the binary `grafana-server` and `grafana-cli` will be created in folder `$GOPATH/src/github.com/grafana/grafana/bin`

### Step 3: Build Grafana frontend assets
* Install `PhantomJS`
   
   	* Ubuntu (16.04, 18.04)
   	  ```
   	  apt-get install phantomjs
	  export QT_QPA_PLATFORM=offscreen
   	  ```

   	* RHEL (7.3, 7.4, 7.5)
   	  Follow the [PhantomJS recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-PhantomJS). Make sure `PhantomJS` is available in `PATH` environment variable.
	  ```
	  export PATH=$PATH:/<source_root>/phantomjs/bin/
	  ```
	  Install  `gperf` from rpm as follows

   	  ```
   	  wget http://archives.fedoraproject.org/pub/archive/fedora-secondary/releases/23/Everything/s390x/os/Packages/g/gperf-3.0.4-11.fc23.s390x.rpm
   	  rpm -Uvh gperf-3.0.4-11.fc23.s390x.rpm
   	  ```

   	* SLES (12 SP2, 12 SP3)
   	  Follow the [PhantomJS recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-PhantomJS). Make sure `PhantomJS` is available in `PATH` environment variable.
   	  ```
	  export PATH=$PATH:/<source_root>/phantomjs/bin/
	  ```

* Install `yarn`
```
cd /opt
wget https://github.com/yarnpkg/yarn/releases/download/v1.3.2/yarn-v1.3.2.tar.gz
tar zvxf yarn-v1.3.2.tar.gz
export PATH=$PATH:/opt/yarn-v1.3.2/bin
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

* Start Grafana server
```
cd $GOPATH/src/github.com/grafana/grafana
./bin/grafana-server
```

_**Note:** After starting Grafana server, direct your web browser to the Grafana Console at `http://<HOST_IP>:<PORT>/`._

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
There would be a failure on "karma:test", but this failure can be neglected since it happens between the javascript test runner and the browser chosen, which are both independent from Grafana itself. Therefore, it won't affect the installation and use of Grafana.

## Reference
http://grafana.org
