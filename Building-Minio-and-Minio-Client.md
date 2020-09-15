# Building Minio

The instructions provided below specify the steps to build Minio version RELEASE.2020-06-22T03-12-50Z and Minio-Client (mc) version RELEASE.2020-06-26T19-56-55Z on Linux on IBM Z for the following distributions:
*	RHEL (7.6, 7.7, 7.8, 8.1, 8.2)
*	SLES (12 SP5, 15 SP1)
*	Ubuntu (18.04, 20.04)


_**General Notes:**_   
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Install dependencies

#### 1.1) Install dependencies
* RHEL (7.6, 7.7, 7.8)

        sudo yum install -y git make wget tar gcc curl which

* RHEL (8.1, 8.2)

        sudo yum install -y git make wget tar gcc curl which diffutils jq

* SLES (12 SP5)

        sudo zypper install -y git make wget tar gcc which curl gawk m4
        
* SLES (15 SP1)

        sudo zypper install -y git make wget tar gcc which curl gawk m4 jq

* Ubuntu (18.04, 20.04)

        sudo apt-get update
        sudo apt-get install -y git make wget tar gcc curl jq


* Install Go

        export SOURCE_ROOT=/<source_root>/
        export GOPATH=$SOURCE_ROOT
        export PATH=$PATH:$GOPATH/bin
        export GO_INSTALL_URL="https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Go/1.14.4/build_go.sh"
        cd $SOURCE_ROOT
        wget -O build_go.sh $GO_INSTALL_URL
        bash build_go.sh

## Step 2: Download, build and configure Minio

#### 2.1) Download Minio code

   ```shell
      mkdir -p $GOPATH/src/github.com/minio
      cd $GOPATH/src/github.com/minio
      git clone https://github.com/minio/minio.git
      cd minio/
      git checkout RELEASE.2020-06-22T03-12-50Z
   ```
#### 2.2) Build and Install Minio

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
_Note: Test case `pkg/disk/disk_test.go` may fail on SLES 15 SP1 with an error message "unexpected FStype UNKNOWN". Apply patch as mentioned below to resolve it._

   ```shell
      cd $GOPATH/src/github.com/minio/minio
   ```

Create a patch file `type_linux.patch` with the following content
```diff
diff --git a/pkg/disk/type_linux.go b/pkg/disk/type_linux.go
index 2c4e0b48..da2f483d 100644
--- a/pkg/disk/type_linux.go
+++ b/pkg/disk/type_linux.go
@@ -38,6 +38,7 @@ var fsType2StringMap = map[string]string{
 	"2fc12fc1": "zfs",
 	"ff534d42": "cifs",
 	"53464846": "wslfs",
+	"9123683e": "btrfs",
 }
 
 // getFSType returns the filesystem type of the underlying mounted filesystem

```
Apply the patch using the command below:
   ```
      git apply type_linux.patch
   ``` 
#### 2.4) Start Minio Server  

   ```shell
      minio server $SOURCE_ROOT/data
   ```

#### 2.5) Access Minio on browser

* Open ```http://<ip_address>:9000``` in your browser to access Web UI.  

## Step 3: Download, build and configure Minio-Client (mc)

#### 3.1) Install Bison 3.1 (For SLES 12.5 )

```shell
    cd $SOURCE_ROOT
    wget https://ftp.gnu.org/gnu/bison/bison-3.1.tar.gz
    tar -xzf bison-3.1.tar.gz
    cd bison-3.1
    ./configure
    sudo make install
```

#### 3.2) Install Jq (For RHEL 7.x, SLES 12.5 )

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
      git checkout RELEASE.2020-06-26T19-56-55Z
   ```

#### 3.4) Build and Install mc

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
* https://github.com/minio/minio/tree/RELEASE.2020-06-12T00-06-19Z
* https://docs.minio.io/docs/minio-client-quickstart-guide.html
* https://github.com/minio/mc/tree/RELEASE.2020-05-28T23-43-36Z  
