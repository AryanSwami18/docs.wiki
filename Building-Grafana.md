# Building Grafana

[Grafana](https://grafana.com/) is the tool for monitoring and metric analytics & dashboards for Graphite, InfluxDB & Prometheus & more.

The instructions provided below specify the steps to build Grafana v5.4.3 on Linux on IBM Z for following distributions:
*    RHEL (7.4, 7.5, 7.6)
*    SLES (12 SP3, 15)
*    Ubuntu (16.04, 18.04)

### _**General Note:**_
* _When following the steps below please use a standard permission user unless otherwise specified_
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._


## Building and Installing Grafana

### Step 1: Build using script

   If you want to build Grafana using manual steps, go to STEP 2.

   Use the following commands to build Grafana using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Grafana). Please make sure you have wget installed.
    
   ```shell
   wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Grafana/build_grafana.sh

   # Build Grafana
   bash build_grafana.sh   [Provide -t option for executing build with tests]
   ```	
	
If the build completes successfully, go to STEP 5. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

### Step 2: Install the dependencies
* Ubuntu (16.04, 18.04)
  ```
  sudo apt-get update
  sudo apt-get install -y python build-essential gcc tar wget git make unzip
  ```

* RHEL (7.4, 7.5, 7.6)
  ```
  sudo yum install -y make gcc tar wget git unzip
  ```

* SLES (12 SP3, 15)
  ```
  sudo zypper install -y make gcc wget tar git unzip
  ```

* Install Nodejs  
   ```bash
   export SOURCE_ROOT=/<source_root>/
   cd $SOURCE_ROOT
   wget https://nodejs.org/dist/v8.15.0/node-v8.15.0-linux-s390x.tar.xz
   chmod ugo+r node-v8.15.0-linux-s390x.tar.xz
   sudo tar -C /usr/local -xf node-v8.15.0-linux-s390x.tar.xz
   export PATH=$PATH:/usr/local/node-v8.15.0-linux-s390x/bin
   ```

* Install Go

  Follow the [Go Recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go) to install Golang. Ensure that step 1.2 is followed to install Go for everyone's use.

### Step 3: Build Grafana backend
```bash
export GOPATH=$SOURCE_ROOT
mkdir -p $GOPATH/src/github.com/grafana
cd $GOPATH/src/github.com/grafana
git clone https://github.com/grafana/grafana.git
cd grafana
git checkout v5.4.3
make deps-go
make build-go
```

Then the binary `grafana-server` and `grafana-cli` will be created in folder `$GOPATH/src/github.com/grafana/grafana/bin/linux-s390x`

Add grafana to /usr/bin
```bash
sudo cp $GOPATH/src/github.com/grafana/grafana/bin/linux-s390x/grafana-server /usr/bin/
sudo cp $GOPATH/src/github.com/grafana/grafana/bin/linux-s390x/grafana-cli /usr/bin/
```


### Step 4: Build Grafana frontend assets
* Install `PhantomJS`

   	* Ubuntu  
   	  ```bash
   	  sudo apt-get install -y phantomjs
	  export QT_QPA_PLATFORM=offscreen
   	  ```

   	* RHEL and SLES  
   	  Follow the [PhantomJS recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-PhantomJS). Make sure `PhantomJS` is available in `PATH` environment variable.
   	  ```bash
	  export PATH=$PATH:$SOURCE_ROOT/phantomjs/bin/
	  ```

* Install `yarn` & Build Grafana frontend
```bash
sudo env PATH=$PATH npm install -g yarn
cd $GOPATH/src/github.com/grafana/grafana
make deps-js
make build-js
```
_**Note:** In case of an error `An unexpected error occurred: "EACCES: permission denied, scandir '/home/<user_name>/.config/yarn/link'".Run below commands (only for Ubuntu)._
```bash
    sudo chown -R $USER:$GROUP ~/.npm
    sudo chown -R $USER:$GROUP ~/.config
```

### Step 5: Start Grafana server
```bash
cd $GOPATH/src/github.com/grafana/grafana
./bin/linux-s390x/grafana-server
```

_**Note:** After starting Grafana server, direct your web browser to the Grafana Console at `http://<HOST_IP>:<PORT>/`._

### Step 6: Testing (Optional)
#### Test backend
```bash
cd $GOPATH/src/github.com/grafana/grafana
make test-go
```
Backend tests should all pass

#### Test frontend
```
make test-js
```
Frontend tests should all pass

## Reference
http://grafana.org
