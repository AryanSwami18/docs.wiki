# Building Minio

The instructions provided below specify the steps to build Minio version RELEASE.2020-03-09T18-26-53Z and Minio-Client (mc) version RELEASE.2020-03-06T23-29-45Z on Linux on IBM Z for the following distributions:
*	RHEL (7.6, 7.7, 7.8, 8.1, 8.2)
*	SLES (12 SP4, 12 SP5, 15 SP1)
*	Ubuntu (16.04, 18.04, 20.04)


_**General Notes:**_   
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Install dependencies

#### 1.1) Install dependencies
* RHEL (7.6, 7.7, 7.8)

        sudo yum install -y git make wget tar gcc curl which

* RHEL (8.1, 8.2)

        sudo yum install -y git make wget tar gcc curl which diffutils jq

* SLES (12 SP4, 12 SP5, 15 SP1)

        sudo zypper install -y git make wget tar gcc which curl gawk m4

* Ubuntu (16.04, 18.04, 20.04)

        sudo apt-get update
        sudo apt-get install -y git make wget tar gcc curl jq


* Install Go

  Follow the [Go build instructions](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go) to install Golang.

#### 1.2) Set environment variables   

   ```shell
      export SOURCE_ROOT=/<source_root>/
      export GOPATH=$SOURCE_ROOT
      export PATH=$PATH:$GOPATH/bin
   ```
## Step 2: Download, build and configure Minio

#### 2.1) Download Minio code

   ```shell
      mkdir -p $GOPATH/src/github.com/minio
      cd $GOPATH/src/github.com/minio
      git clone https://github.com/minio/minio.git
      cd minio/
      git checkout RELEASE.2020-03-09T18-26-53Z
   ```
#### 2.2) Build and Install Minio

Make below changes to the `$GOPATH/src/github.com/minio/minio/Makefile`:
```diff
@@ -20,7 +20,7 @@ getdeps:
 	@mkdir -p ${GOPATH}/bin
 	@which golint 1>/dev/null || (echo "Installing golint" && GO111MODULE=off go get -u golang.org/x/lint/golint)
 ifeq ($(GOARCH),s390x)
-	@which staticcheck 1>/dev/null || (echo "Installing staticcheck" && GO111MODULE=off go get honnef.co/go/tools/cmd/staticcheck)
+	@which staticcheck 1>/dev/null || (echo "Installing staticcheck" && GO111MODULE=on go get honnef.co/go/tools/cmd/staticcheck@2019.1)
 else
 	@which staticcheck 1>/dev/null || (echo "Installing staticcheck" && wget --quiet https://github.com/dominikh/go-tools/releases/download/2019.2.3/staticcheck_${GOOS}_${GOARCH}.tar.gz && tar xf staticcheck_${GOOS}_${GOARCH}.tar.gz && mv staticcheck/staticcheck ${GOPATH}/bin/staticcheck && chmod +x ${GOPATH}/bin/staticcheck && rm -f staticcheck_${GOOS}_${GOARCH}.tar.gz && rm -rf staticcheck)
 endif
@@ -62,7 +62,7 @@
 check: test
 test: verifiers build
 	@echo "Running unit tests"
-	@GO111MODULE=on CGO_ENABLED=0 go test -tags kqueue ./... 1>/dev/null
+	@GO111MODULE=on CGO_ENABLED=0 go test -tags kqueue ./...

 test-race: verifiers build
 	@echo "Running unit tests under -race"
```

   ```shell
      cd $GOPATH/src/github.com/minio/minio
      make
      make install
   ```   

#### 2.3) Run tests (Optional)

   ```shell
      cd $GOPATH/src/github.com/minio/minio
      make test
   ```   

   * Test case `TestNDJSON/parking-citations-10 at reader_test.go:73` in the pkg/s3select/simdj package is failing on s390x. This test code is platform specific and known to fail on s390x.

#### 2.4) Start Minio Server  

   ```shell
      minio server $SOURCE_ROOT/data
   ```

#### 2.5) Access Minio on browser

* Open ```http://<ip_address>:9000``` in your browser to access Web UI.  

## Step 3: Download, build and configure Minio-Client (mc)

#### 3.1) Install Bison 3.1 (For SLES 12 SP4, SLES 12 SP5)

```shell
    cd $SOURCE_ROOT
    wget https://ftp.gnu.org/gnu/bison/bison-3.1.tar.gz
    tar -xzf bison-3.1.tar.gz
    cd bison-3.1
    ./configure
    sudo make install
```

#### 3.2) Install Jq (For RHEL 7.x, SLES 12 SP4, SLES 12 SP5, SLES 15 SP1)

```shell
    cd $SOURCE_ROOT
    wget -O jq-1.5.tar.gz  https://github.com/stedolan/jq/releases/download/jq-1.5/jq-1.5.tar.gz
    tar -xzf jq-1.5.tar.gz
    cd jq-1.5/
    ./configure
    make
    sudo make install
  ```

#### 3.3) Download mc code

   ```shell
      mkdir -p $GOPATH/src/github.com/minio
      cd $GOPATH/src/github.com/minio
      git clone https://github.com/minio/mc.git
      cd mc/
      git checkout RELEASE.2020-03-06T23-29-45Z
   ```

#### 3.4) Build and Install mc

Make below changes to the `$GOPATH/src/github.com/minio/mc/Makefile`:
```diff
@@ -20,7 +20,7 @@ getdeps:
 	@mkdir -p ${GOPATH}/bin
 	@which golint 1>/dev/null || (echo "Installing golint" && GO111MODULE=off go get -u golang.org/x/lint/golint)
 ifeq ($(GOARCH),s390x)
-	@which staticcheck 1>/dev/null || (echo "Installing staticcheck" && GO111MODULE=off go get honnef.co/go/tools/cmd/staticcheck)
+	@which staticcheck 1>/dev/null || (echo "Installing staticcheck" && GO111MODULE=on go get honnef.co/go/tools/cmd/staticcheck@2019.1)
 else
 	@which staticcheck 1>/dev/null || (echo "Installing staticcheck" && wget --quiet https://github.com/dominikh/go-tools/releases/download/2019.2.3/staticcheck_${GOOS}_${GOARCH}.tar.gz && tar xf staticcheck_${GOOS}_${GOARCH}.tar.gz && mv staticcheck/staticcheck ${GOPATH}/bin/staticcheck && chmod +x ${GOPATH}/bin/staticcheck && rm -f staticcheck_${GOOS}_${GOARCH}.tar.gz && rm -rf staticcheck)
 endif
@@ -62,7 +62,7 @@ spelling:
 check: test
 test: verifiers build
 	@echo "Running unit tests"
-	@GO111MODULE=on CGO_ENABLED=0 go test -tags kqueue ./... 1>/dev/null
+	@GO111MODULE=on CGO_ENABLED=0 go test -tags kqueue ./...
 	@echo "Running functional tests"
 	@(env bash $(PWD)/functional-tests.sh)
```

   ```shell
      cd $GOPATH/src/github.com/minio/mc
      make
      make install
   ```   

#### 3.6) Run tests (Optional)

   ```shell
      cd $GOPATH/src/github.com/minio/mc
      make test
   ```   

#### 3.7) Verification  

   ```shell
      cd $GOPATH/src/github.com/minio/mc
      ADM=minioadmin
      minio server $SOURCE_ROOT/data &
      sleep 10
      mc config host add myminio http://127.0.0.1:9000 ${ADM} ${ADM}
      mc admin info myminio
      mc admin service stop myminio
   ```


### References
* https://docs.minio.io/docs/minio-quickstart-guide.html
* https://github.com/minio/minio/tree/RELEASE.2020-03-09T18-26-53Z
* https://docs.minio.io/docs/minio-client-quickstart-guide.html
* https://github.com/minio/mc/tree/RELEASE.2020-03-06T23-29-45Z
