# Building Helm

The instructions provided below specify the steps to build [Helm](https://helm.sh/) version 3.0.0 on Linux on IBM Z for the following distributions:

* RHEL (7.5, 7.6, 7.7, 8.0)
* SLES (12 SP4, 15, 15 SP1)
* Ubuntu (16.04, 18.04, 19.10)

_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified_

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it_

#### Step 1: Build using script

If you want to build Helm using manual steps, go to STEP 2.

Use the following commands to build Helm using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/3.0.0/Helm). Please make sure you have wget installed.

```
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Helm/3.0.0/build_helm.sh

# Build Helm
bash build_helm.sh

```

If the build completes successfully, go to STEP 4. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

#### Step 2: Install the Dependencies

* RHEL (7.5, 7.6, 7.7, 8.0)
	```
	sudo yum install -y wget tar git make iptables-devel.s390x iptables-utils.s390x iptables.s390x patch socat
	```    

* SLES (12 SP4, 15, 15 SP1)
	```
	sudo zypper install -y wget tar git iptables patch curl device-mapper-devel bison make which socat gzip
	```

* Ubuntu (16.04, 18.04, 19.10)
	```
	sudo apt-get update
	sudo apt-get install -y wget tar git socat make
	```
* Install `go` - https://github.com/linux-on-ibm-z/docs/wiki/Building-Go


#### Step 3: Building Helm

 * Download Helm source code and build
	```
	export SOURCE_ROOT=/<source_root>/
    export GOPATH=$SOURCE_ROOT/go
	mkdir -p $GOPATH
	cd $GOPATH
	mkdir -p src/helm.sh
	cd src/helm.sh
	git clone https://github.com/kubernetes/helm.git
	cd helm
	git checkout v3.0.0
    make
	sudo cp bin/helm /usr/local/bin
	helm version
	```


#### Step 4: Testing (Optional)

 * Install prerequisite
	```
	cd $SOURCE_ROOT
	wget https://github.com/golangci/golangci-lint/releases/download/v1.21.0/golangci-lint-1.21.0-linux-s390x.tar.gz
	tar zxf golangci-lint-1.21.0-linux-s390x.tar.gz
	sudo cp golangci-lint-1.21.0-linux-s390x/golangci-lint /usr/local/bin
	```

 * Make the following changes to `$GOPATH/src/helm.sh/helm/Makefile` and `$GOPATH/pkg/plugin/plugin_test.go`

 ```diff
 diff --git a/Makefile b/Makefile
 index e48a20fd..6a7d866b 100644
 --- a/Makefile
 +++ b/Makefile
 @@ -7,6 +7,7 @@ GOPATH        = $(shell go env GOPATH)
  DEP           = $(GOPATH)/bin/dep
  GOX           = $(GOPATH)/bin/gox
  GOIMPORTS     = $(GOPATH)/bin/goimports
 +ARCH          = $(shell uname -p)

  ACCEPTANCE_DIR:=$(GOPATH)/src/helm.sh/acceptance-testing
  # To specify the subset of acceptance tests to run. '.' means all tests
 @@ -63,7 +64,11 @@ $(BINDIR)/$(BINNAME): $(SRC)

  .PHONY: test
  test: build
 +ifeq ($(ARCH),s390x)
 +test: TESTFLAGS += -v
 +else
  test: TESTFLAGS += -race -v
 +endif
  test: test-style
  test: test-unit

 diff --git a/pkg/plugin/plugin_test.go b/pkg/plugin/plugin_test.go
 index f637eca2..076ae118 100644
 --- a/pkg/plugin/plugin_test.go
 +++ b/pkg/plugin/plugin_test.go
 @@ -87,6 +87,7 @@ func TestPlatformPrepareCommand(t *testing.T) {
                         PlatformCommand: []PlatformCommand{
                                 {OperatingSystem: "linux", Architecture: "i386", Command: "echo -n linux-i386"},
                                 {OperatingSystem: "linux", Architecture: "amd64", Command: "echo -n linux-amd64"},
 +                               {OperatingSystem: "linux", Architecture: "s390x", Command: "echo -n linux-s390x"},
                                 {OperatingSystem: "windows", Architecture: "amd64", Command: "echo -n win-64"},
                         },
                 },
 @@ -98,6 +99,8 @@ func TestPlatformPrepareCommand(t *testing.T) {
                 osStrCmp = "linux-i386"
         } else if os == "linux" && arch == "amd64" {
                 osStrCmp = "linux-amd64"
 +       } else if os == "linux" && arch == "s390x" {
 +               osStrCmp = "linux-s390x"
         } else if os == "windows" && arch == "amd64" {
                 osStrCmp = "win-64"
         } else {
 ```


 * Run tests
 ```
 cd $GOPATH/src/helm.sh/helm
 make test
 ```

#### References:
https://helm.sh/docs/intro/quickstart/
https://helm.sh/docs/intro/install/
