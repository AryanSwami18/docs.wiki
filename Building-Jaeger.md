## Building Jaeger

The instructions provided below specify the steps to build [Jaeger](https://www.jaegertracing.io/) version 1.13.1 on Linux on IBM Z for the following distributions:
* RHEL (7.4, 7.5, 7.6)
* SLES (12 SP4, 15)
* Ubuntu (16.04, 18.04, 19.04)

_**General Notes:**_ 	 
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Building and Installing Jaeger

### Step 1: Build using script

If you want to build Jaeger using manual steps, go to Step 2.

Use the following commands to build Jaeger using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Jaeger). Please make sure you have wget installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Jaeger/1.13.1/build_jaeger.sh
# Build Jaeger
bash build_jaeger.sh   [Provide -t option for executing build with tests]
```

If the build completes successfully, go to STEP 5. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

### Step 2: Install dependencies

#### 2.1) Install dependencies  

* RHEL (7.4, 7.5, 7.6)

   ```shell
    sudo yum install -y git make wget python tar gcc which
   ```

* SLES (12 SP4, 15)
   ```shell
    sudo zypper install -y git make wget python tar gcc which
   ```

* Ubuntu (16.04, 18.04, 19.04)
   ```shell
    sudo apt-get update
    sudo apt-get install -y git make wget python tar gcc
   ```

* Install Go
   ```shell
    export SOURCE_ROOT=/<source_root>/
    cd $SOURCE_ROOT
    wget https://dl.google.com/go/go1.11.4.linux-s390x.tar.gz
    chmod ugo+r go1.11.4.linux-s390x.tar.gz
    sudo tar -C /usr/local -xzf go1.11.4.linux-s390x.tar.gz
    export PATH=$PATH:/usr/local/go/bin
    sudo ln /usr/bin/gcc /usr/bin/s390x-linux-gnu-gcc      ### Only for RHEL and SLES
   ```

* Install nodejs

   ```shell
    cd $SOURCE_ROOT
    wget https://nodejs.org/dist/v8.16.0/node-v8.16.0-linux-s390x.tar.gz
    tar -xvf node-v8.16.0-linux-s390x.tar.gz
    export PATH=$SOURCE_ROOT/node-v8.16.0-linux-s390x/bin:$PATH
   ```

* Install yarn

   ```shell
    npm install -g yarn
   ```

* Install `PhantomJS`

  * Ubuntu  
    ```
    sudo apt-get install -y phantomjs
    export QT_QPA_PLATFORM=offscreen
    ```

  * RHEL and SLES  

    Follow the [PhantomJS recipe](https://github.com/linux-on-ibm-z/docs/wiki/Building-PhantomJS). Make sure `PhantomJS` is available in `PATH` environment variable.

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
    git checkout v1.13.1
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

   
#### 3.3) Make changes to the file `plugin/storage/badger/stats_linux.go`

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
   
#### 3.4) Build Jaeger

   ```shell
         make build-all-in-one-linux
   ```
### Step 4: Testing (Optional)

#### 4.1) Make changes to the Makefile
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
