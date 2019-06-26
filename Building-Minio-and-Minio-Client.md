# Building Minio

The instructions provided below specify the steps to build Minio version RELEASE.2018-07-31T02-11-47Z and Minio-Client (mc) version RELEASE.2018-07-31T02-28-53Z on Linux on IBM Z for the following distributions:
*	RHEL (7.4, 7.5, 7.6, 8.0)
*	SLES (12 SP4, 15)
*	Ubuntu (16.04, 18.04, 19.04)


_**General Notes:**_   
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Install dependencies

#### 1.1) Install dependencies
* RHEL (7.4, 7.5, 7.6)

        sudo yum install -y git make wget tar gcc curl which


* RHEL (8.0)

        sudo yum install -y git make wget tar gcc curl which diffutils

		
* SLES (12 SP4, 15)

        sudo zypper install -y git make wget tar gcc which curl  

* Ubuntu (16.04 , 18.04, 19.04)

        sudo apt-get update
        sudo apt-get install -y git make wget tar gcc curl jq


* Install Go 

  Follow the [Go build instructions](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go) to install Golang. 



#### 1.2) Set environment variables   

   ```shell
      export GOPATH=/<source_root>/
      export PATH=$PATH:$GOPATH/bin                       
   ```
## Step 2: Download, build and configure Minio

#### 2.1) Download Minio code

   ```shell
      mkdir -p $GOPATH/src/github.com/minio
      cd $GOPATH/src/github.com/minio
      git clone https://github.com/minio/minio.git
      cd minio/
      git checkout RELEASE.2018-07-31T02-11-47Z
   ```
#### 2.2) Build and Install Minio

Make below changes to the `$GOPATH/src/github.com/minio/minio/buildscripts/checkdeps.sh`:
   ```diff
   @@ -89,7 +89,7 @@ check_minimum_version() {

   assert_is_supported_arch() {
        case "${ARCH}" in
   -        x86_64 | amd64 | aarch64 | ppc64le | arm* )
   +        x86_64 | amd64 | aarch64 | ppc64le | arm* | s390x )
                return
                ;;
            *)
   ```
   
Make below changes to the `$GOPATH/src/github.com/minio/minio/Makefile`:
   ```diff
	diff --git a/Makefile b/Makefile
	index a29b7b2..b88f5e6 100644
	--- a/Makefile
	+++ b/Makefile
	@@ -13,7 +13,7 @@ checks:
			@(env bash $(PWD)/buildscripts/checkgopath.sh)

	 getdeps:
	-       @echo "Installing golint" && go get -u github.com/golang/lint/golint
	+       @echo "Installing golint" && go get -u golang.org/x/lint/golint
			@echo "Installing gocyclo" && go get -u github.com/fzipp/gocyclo
			@echo "Installing deadcode" && go get -u github.com/remyoudompheng/go-misc/deadcode
			@echo "Installing misspell" && go get -u github.com/client9/misspell/cmd/misspell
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
**Note:** `github.com/minio/minio/cmd` test case failure is also seen on x86 and can be ignored.
		
#### 2.4) Start Minio Server  

   ```shell
      minio server /<source_root>/data
   ```

#### 2.5) Access Minio on browser

* Open ```http://<ip_address>:9000``` in your browser to access Web UI.  

## Step 3: Download, build and configure Minio-Client (mc)

#### 3.1) Install Jq (For RHEL and SLES)

```shell
    cd /<source_root>/
    wget -O jq-1.5.tar.gz  https://github.com/stedolan/jq/releases/download/jq-1.5/jq-1.5.tar.gz
    sudo tar -xzf jq-1.5.tar.gz
    cd jq-1.5/
    sudo ./configure
    sudo make
    sudo make install
  ```

#### 3.2) Download mc code

   ```shell
      mkdir -p $GOPATH/src/github.com/minio
      cd $GOPATH/src/github.com/minio
      git clone https://github.com/minio/mc.git
      cd mc/
      git checkout RELEASE.2018-07-31T02-28-53Z
   ```

#### 3.3) Build and Install mc

Make below changes to the `$GOPATH/src/github.com/minio/mc/buildscripts/checkdeps.sh`:
   ```diff
   @@ -89,7 +89,7 @@ check_minimum_version() {

   assert_is_supported_arch() {
        case "${ARCH}" in
   -        x86_64 | amd64 | aarch64 | ppc64le | arm* )
   +        x86_64 | amd64 | aarch64 | ppc64le | arm* | s390x )
                return
                ;;
            *)
   ```
   
Make below changes to the `$GOPATH/src/github.com/minio/mc/Makefile`:
   ```diff
	diff --git a/Makefile b/Makefile
	index 5f2c774..5e9cba9 100644
	--- a/Makefile
	+++ b/Makefile
	@@ -13,7 +13,7 @@ checks:
			@(env bash $(PWD)/buildscripts/checkgopath.sh)

	 getdeps:
	-       @echo "Installing golint" && go get -u github.com/golang/lint/golint
	+       @echo "Installing golint" && go get -u golang.org/x/lint/golint
			@echo "Installing gocyclo" && go get -u github.com/fzipp/gocyclo
			@echo "Installing deadcode" && go get -u github.com/remyoudompheng/go-misc/deadcode
			@echo "Installing misspell" && go get -u github.com/client9/misspell/cmd/misspell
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
* https://github.com/minio/minio/tree/RELEASE.2018-07-31T02-11-47Z
* https://docs.minio.io/docs/minio-client-quickstart-guide.html
* https://github.com/minio/mc/tree/RELEASE.2018-07-31T02-28-53Z