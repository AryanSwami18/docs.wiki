# Building Minio

The instructions provided below specify the steps to build Minio version RELEASE.2019-08-14T20-37-41Z and Minio-Client (mc) version RELEASE.2019-08-14T20-49-49Z on Linux on IBM Z for the following distributions:
*	RHEL (7.5, 7.6, 7.7, 8.0)
*	SLES (12 SP4, 15, 15 SP1)
*	Ubuntu (16.04, 18.04, 19.04)


_**General Notes:**_   
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Install dependencies

#### 1.1) Install dependencies
* RHEL (7.5, 7.6, 7.7)

        sudo yum install -y git make wget tar gcc curl which
        sudo ln /usr/bin/gcc /usr/bin/s390x-linux-gnu-gcc


* RHEL (8.0)

        sudo yum install -y git make wget tar gcc curl which diffutils
        sudo ln /usr/bin/gcc /usr/bin/s390x-linux-gnu-gcc


* SLES (12 SP4, 15, 15 SP1)

        sudo zypper install -y git make wget tar gcc which curl gawk
        sudo ln /usr/bin/gcc /usr/bin/s390x-linux-gnu-gcc

* Ubuntu (16.04, 18.04, 19.04)

        sudo apt-get update
        sudo apt-get install -y git make wget tar gcc curl jq


* Install Go

  Follow the [Go build instructions](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go) to install Golang.



#### 1.2) Set environment variables   

   ```shell
      export SOURCE_PATH=/<source_root>/
      export GOPATH=$SOURCE_PATH
      export PATH=$PATH:$GOPATH/bin
   ```
## Step 2: Download, build and configure Minio

#### 2.1) Download Minio code

   ```shell
      mkdir -p $GOPATH/src/github.com/minio
      cd $GOPATH/src/github.com/minio
      git clone https://github.com/minio/minio.git
      cd minio/
      git checkout RELEASE.2019-08-14T20-37-41Z
   ```
#### 2.2) Build and Install Minio

Make below changes to the `$GOPATH/src/github.com/minio/minio/Makefile`:
```diff
diff --git a/Makefile b/Makefile
index 76f755f0..0a9d485e 100644
--- a/Makefile
+++ b/Makefile
@@ -7,6 +7,7 @@ GOOSALT ?= 'linux'
 ifeq ($(GOOS),'darwin')
   GOOSALT = 'mac'
 endif
+GOARCH ?= $(shell go env GOARCH)
 
 TAG ?= $(USER)
 BUILD_LDFLAGS := '$(LDFLAGS)'
@@ -20,8 +21,13 @@ checks:
 getdeps:
 	@mkdir -p ${GOPATH}/bin
 	@which golint 1>/dev/null || (echo "Installing golint" && go get -u golang.org/x/lint/golint)
+ifeq ($(GOARCH),s390x)
+	@which staticcheck 1>/dev/null || (echo "Installing staticcheck" && GO111MODULE=on go get honnef.co/go/tools/cmd/staticcheck@2019.1)
+	@which misspell 1>/dev/null || (echo "Installing misspell" && GO111MODULE=on go get github.com/client9/misspell/cmd/misspell@v0.3.4)
+else
 	@which staticcheck 1>/dev/null || (echo "Installing staticcheck" && wget --quiet -O ${GOPATH}/bin/staticcheck https://github.com/dominikh/go-tools/releases/download/2019.1/staticcheck_${GOOS}_amd64 && chmod +x ${GOPATH}/bin/staticcheck)
 	@which misspell 1>/dev/null || (echo "Installing misspell" && wget --quiet https://github.com/client9/misspell/releases/download/v0.3.4/misspell_0.3.4_${GOOSALT}_64bit.tar.gz && tar xf misspell_0.3.4_${GOOSALT}_64bit.tar.gz && mv misspell ${GOPATH}/bin/misspell && chmod +x ${GOPATH}/bin/misspell && rm -f misspell_0.3.4_${GOOSALT}_64bit.tar.gz)
+endif
 
 crosscompile:
 	@(env bash $(PWD)/buildscripts/cross-compile.sh)
@@ -58,7 +64,7 @@ spelling:
 check: test
 test: verifiers build
 	@echo "Running unit tests"
-	@GOPROXY=https://proxy.golang.org GO111MODULE=on CGO_ENABLED=0 go test -tags kqueue ./... 1>/dev/null
+	@GOPROXY=https://proxy.golang.org GO111MODULE=on CGO_ENABLED=0 go test -tags kqueue ./...
 
 verify: build
 	@echo "Verifying build"
```
   
   ```shell
      cd $GOPATH/src/github.com/minio/minio
      make
      make install
   ```   

#### 2.3) Run tests (Optional)
      
Make below changes to the `$GOPATH/src/github.com/minio/minio/cmd/gateway/s3/gateway-s3.go` :
```diff
diff --git a/cmd/gateway/s3/gateway-s3.go b/cmd/gateway/s3/gateway-s3.go
index 8b141e9..f0525c9 100644
--- a/cmd/gateway/s3/gateway-s3.go
+++ b/cmd/gateway/s3/gateway-s3.go
@@ -442,7 +442,7 @@ func (l *s3Objects) GetObject(ctx context.Context, bucket string, key string, st
 			return minio.ErrorRespToObjectError(err, bucket, key)
 		}
 	}
-	object, _, err := l.Client.GetObject(bucket, key, opts)
+	object, _, _, err := l.Client.GetObject(bucket, key, opts)
 	if err != nil {
 		return minio.ErrorRespToObjectError(err, bucket, key)
 	}
 ```
      
   ```shell
      cd $GOPATH/src/github.com/minio/minio
      make test
   ```   
**Note:** `github.com/minio/minio/cmd` test case failure is also seen on x86 and can be ignored.

#### 2.4) Start Minio Server  

   ```shell
      minio server $SOURCE_PATH/data
   ```

#### 2.5) Access Minio on browser

* Open ```http://<ip_address>:9000``` in your browser to access Web UI.  

## Step 3: Download, build and configure Minio-Client (mc)

#### 3.1) Install Jq (For RHEL and SLES)

```shell
    cd $SOURCE_PATH
    wget -O jq-1.5.tar.gz  https://github.com/stedolan/jq/releases/download/jq-1.5/jq-1.5.tar.gz
    tar -xzf jq-1.5.tar.gz
    cd jq-1.5/
    ./configure
    make
    sudo make install
  ```

#### 3.2) Download mc code

   ```shell
      mkdir -p $GOPATH/src/github.com/minio
      cd $GOPATH/src/github.com/minio
      git clone https://github.com/minio/mc.git
      cd mc/
      git checkout RELEASE.2019-08-14T20-49-49Z
   ```

#### 3.3) Build and Install mc

Make below changes to the `$GOPATH/src/github.com/minio/mc/Makefile`:
```diff
diff --git a/Makefile b/Makefile
index 65fdce4d..e3c3f6ab 100644
--- a/Makefile
+++ b/Makefile
@@ -7,6 +7,7 @@ GOOSALT ?= 'linux'
 ifeq ($(GOOS),'darwin')
   GOOSALT = 'mac'
 endif
+GOARCH ?= $(shell go env GOARCH)
 
 BUILD_LDFLAGS := '$(LDFLAGS)'
 
@@ -20,7 +21,12 @@ getdeps:
 	@mkdir -p ${GOPATH}/bin
 	@which golint 1>/dev/null || (echo "Installing golint" && go get -u golang.org/x/lint/golint)
 	@which staticcheck 1>/dev/null || (echo "Installing staticcheck" && wget --quiet -O ${GOPATH}/bin/staticcheck https://github.com/dominikh/go-tools/releases/download/2019.1/staticcheck_linux_amd64 && chmod +x ${GOPATH}/bin/staticcheck)
+ifeq ($(GOARCH),s390x)
+	@which staticcheck 1>/dev/null || (echo "Installing staticcheck" && GO111MODULE=on go get honnef.co/go/tools/cmd/staticcheck@2019.1)
+	@which misspell 1>/dev/null || (echo "Installing misspell" && GO111MODULE=on go get github.com/client9/misspell/cmd/misspell@v0.3.4)
+else
 	@which misspell 1>/dev/null || (echo "Installing misspell" && wget --quiet https://github.com/client9/misspell/releases/download/v0.3.4/misspell_0.3.4_${GOOSALT}_64bit.tar.gz && tar xf misspell_0.3.4_${GOOSALT}_64bit.tar.gz && mv misspell ${GOPATH}/bin/misspell && chmod +x ${GOPATH}/bin/misspell && rm -f misspell_0.3.4_${GOOSALT}_64bit.tar.gz)
+endif
 
 crosscompile:
 	@(env bash $(PWD)/buildscripts/cross-compile.sh)
```
   
   ```shell
      cd $GOPATH/src/github.com/minio/mc
      make
      make install
   ```   

#### 3.4) Run tests (Optional)

   ```shell
      cd $GOPATH/src/github.com/minio/mc
      make test
   ```   

#### 3.5) Verification  

   ```shell
      mc version
   ```


### References
* https://docs.minio.io/docs/minio-quickstart-guide.html
* https://github.com/minio/minio/tree/RELEASE.2019-08-14T20-37-41Z
* https://docs.minio.io/docs/minio-client-quickstart-guide.html
* https://github.com/minio/mc/tree/RELEASE.2019-08-14T20-49-49Z
