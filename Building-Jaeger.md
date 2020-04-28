## Building Jaeger


These instructions will not be maintained. Binaries for Jaeger v1.17.0 and above are available [here](https://github.com/jaegertracing/jaeger/releases).  

The instructions provided below specify the steps to build [Jaeger](https://www.jaegertracing.io/) version 1.16.0 on Linux on IBM Z for the following distributions:
* RHEL (7.5, 7.6, 7.7, 8.0)
* SLES (12 SP4, 15 SP1)
* Ubuntu (16.04, 18.04, 19.10)

_**General Notes:**_ 	 
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Building and Installing Jaeger

### Step 1: Build using script

If you want to build Jaeger using manual steps, go to Step 2.

Use the following commands to build Jaeger using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Jaeger). Please make sure you have wget installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Jaeger/1.16.0/build_jaeger.sh
# Build Jaeger
bash build_jaeger.sh   [Provide -t option for executing build with tests]
```

If the build completes successfully, go to STEP 5. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

### Step 2: Install dependencies

#### 2.1) Install dependencies  
```bash
export SOURCE_ROOT=/<source_root>/
```
* RHEL (7.5, 7.6, 7.7)
   ```shell
    sudo yum install -y git make wget python3-devel tar gcc which patch
   ``` 
   
* RHEL 8.0
   ```shell
    sudo yum install -y git make wget python3-devel tar gcc which patch nodejs npm
   ```  
   
* SLES (12 SP4, 15 SP1)
   ```shell
    sudo zypper install -y git make wget python3-devel tar gcc which gzip patch 
   ```  

* Ubuntu (16.04, 18.04)
   ```shell
    sudo apt-get update
    sudo apt-get install -y git make wget python3 tar gcc patch 
   ```
   
* Ubuntu 19.10
   ```shell
    sudo apt-get update
    sudo apt-get install -y git make wget python3 tar gcc patch nodejs npm
   ```
   
* Install Go
   
   Follow the [Go build instructions](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go) to install Golang.


* Install nodejs (Except RHEL 8.0 and Ubuntu 19.10)

   ```shell
    cd $SOURCE_ROOT
    wget https://nodejs.org/dist/v13.8.0/node-v13.8.0-linux-s390x.tar.gz
    tar -xvf node-v13.8.0-linux-s390x.tar.gz
    export PATH=$SOURCE_ROOT/node-v13.8.0-linux-s390x/bin:$PATH
   ```

* Install yarn

   ```shell
    npm install -g yarn
   ```
   **Note:** In case of `permission error` on `RHEL 8.0` and `Ubuntu 19.10`, run command as `sudo npm install -g yarn` 

#### 2.2) Set Environment variables

  ```shell
    cd $SOURCE_ROOT
    export GOPATH=$SOURCE_ROOT
    export PATH=$GOPATH/bin:$PATH                     
  ```

### Step 3: Download, build and configure

#### 3.1) Clone Jaeger source and get Jaeger modules:
   ```shell
	cd $SOURCE_ROOT
    mkdir -p $GOPATH/src/github.com/jaegertracing
    cd $GOPATH/src/github.com/jaegertracing
    git clone https://github.com/jaegertracing/jaeger.git
    cd jaeger/
    git checkout v1.16.0
	git submodule update --init --recursive
 ```

#### 3.2) Install build tools

   ```shell
	go get -d -u github.com/golang/dep
	cd $GOPATH/src/github.com/golang/dep
	DEP_LATEST=$(git describe --abbrev=0 --tags)
	git checkout $DEP_LATEST
	go install -ldflags="-X main.version=$DEP_LATEST" ./cmd/dep
	cd $GOPATH/src/github.com/jaegertracing/jaeger/
	make install-ci     # run dep ensure, install build tools
   ```

   
#### 3.3) Create a patch file `status_linux.go.diff`  with below contents:

  ```diff
  @@ -30,8 +30,8 @@ func (f *Factory) diskStatisticsUpdate() error {
          _ = unix.Statfs(f.Options.GetPrimary().ValueDirectory, &valDirStatfs)

          // Using Bavail instead of Bfree to get non-priviledged user space available
  -       f.metrics.ValueLogSpaceAvailable.Update(int64(valDirStatfs.Bavail) * valDirStatfs.Bsize)
  -       f.metrics.KeyLogSpaceAvailable.Update(int64(keyDirStatfs.Bavail) * keyDirStatfs.Bsize)
  +       f.metrics.ValueLogSpaceAvailable.Update(int64(valDirStatfs.Bavail) * int64(valDirStatfs.Bsize))
  +       f.metrics.KeyLogSpaceAvailable.Update(int64(keyDirStatfs.Bavail) * int64(keyDirStatfs.Bsize))

          /*
           TODO If we wanted to clean up oldest data to free up diskspace, we need at a minimum an index to the StartTime
  ```
  ```
  Apply patch file using below command : 
	patch -l $GOPATH/src/github.com/jaegertracing/jaeger/plugin/storage/badger/stats_linux.go status_linux.go.diff
``` 
#### 3.4) Build Jaeger

   ```shell
	make build-all-in-one-linux
   ```
### Step 4: Testing (Optional)

#### 4.1) Create patch file `Makefile.diff` with below contents:
  ```diff
  @@ -23,7 +23,7 @@ ALL_SRC := $(shell find . -name '*.go' \
   # ALL_PKGS is used with 'go cover' and 'golint'
   ALL_PKGS := $(shell go list $(sort $(dir $(ALL_SRC))))

  -RACE=-race
  +RACE=
   GOTEST=go test -v $(RACE)
   GOLINT=golint
   GOVET=go vet
   ```
 ```
  Apply patch file 
	patch -l $GOPATH/src/github.com/jaegertracing/jaeger/Makefile Makefile.diff
```
		
#### 4.2) Run Tests
 ```shell                
	make test
 ```
### Step 5: Verification

#### 5.1) Run Jaeger
 ```shell  
	cd $GOPATH/src/github.com/jaegertracing/jaeger             
	go run -tags ui ./cmd/all-in-one/main.go &
 ```

#### 5.2) Run Hot R.O.D. Sample application
 ```shell
	cd examples/hotrod
	go run ./main.go all &
 ```

#### 5.3) Access Jaeger UI on browser

* Open ```http://<ip_address>:16686``` in your browser to access Jaeger UI.  
* Open ```http://<ip_address>:8080``` in your browser to access Hot R.O.D. application UI.  


## References  
https://github.com/jaegertracing/jaeger/blob/master/CONTRIBUTING.md  
https://www.jaegertracing.io/docs/getting-started/
