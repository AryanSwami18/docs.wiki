# Building REX-Ray

The instructions provided below specify the steps to build REX-Ray version 0.9.0 on Linux on IBM Z for following distributions:
* RHEL 7.3  
* Ubuntu (16.04, 17.04)


_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._


## Step 1: Building and Installing REX-Ray v0.9.0  
 
### 1.1) Install the dependencies
  
  * RHEL 7.3

    ```shell
    sudo yum install -y git make golang
    ```
    * Install Docker: Instructions for installing Docker can be found [here](https://www.ibm.com/developerworks/linux/linux390/docker.html).   

  * Ubuntu (16.04, 17.04)  

    ```shell
    sudo apt-get update
    sudo apt-get install git make golang docker
    ```

### 1.2)  Build and install glide  
  
   ```shell  
   cd /<source_root>/
   mkdir -p glide_dir/bin
   export GOPATH=/<source_root>/glide_dir
   mkdir -p $GOPATH/src/github.com/Masterminds
   cd $GOPATH/src/github.com/Masterminds
   git clone https://github.com/Masterminds/glide
   cd glide
   git checkout v0.11.1
   make build 
   make test
   cp glide /<source_root>/
   ``` 


### 1.3)  Build golang:1.7.5 image    
  * RHEL 7.3 

    * Dockerfile to create image for RHEL 7.3 ( _rhel:7.3_ should be valid s390x RHEL image):  

      ```shell
      FROM rhel:7.3
      RUN yum install -y wget tar make git curl which && \
      wget https://storage.googleapis.com/golang/go1.7.5.linux-s390x.tar.gz && \
      chmod ugo+r go1.7.5.linux-s390x.tar.gz && \
      tar -C /usr/local -xzf go1.7.5.linux-s390x.tar.gz && \
      rm -rf go1.7.5.linux-s390x.tar.gz
      ENV GOPATH /go
      RUN mkdir -p $GOPATH/bin
      ENV PATH $GOPATH:/usr/local/go/bin:$PATH
      RUN cd /go
      ```  


  * Ubuntu (16.04, 17.04)

    * Dockerfile to create image for Ubuntu (16.04, 17.04):  

      ```shell
      FROM s390x/ubuntu:16.04    # Replace s390x/ubuntu:17.04 for Ubuntu 17.04 distribution
      RUN apt-get update && apt-get install -y wget tar make git curl && \
      wget https://storage.googleapis.com/golang/go1.7.5.linux-s390x.tar.gz && \
      chmod ugo+r go1.7.5.linux-s390x.tar.gz && \
      tar -C /usr/local -xzf go1.7.5.linux-s390x.tar.gz && \
      rm -rf go1.7.5.linux-s390x.tar.gz
      ENV GOPATH /go
      RUN mkdir -p $GOPATH/bin
      ENV PATH $GOPATH:/usr/local/go/bin:$PATH
      RUN cd /go
      ```  

  * Command to create image from Dockerfile:  

      ```shell
      docker build -t golang:1.7.5 .
      ```  


### 1.4) Download and build REX-Ray 
#### 1.4.1) Clone source code  
  ```shell
   cd /<source_root>/
   git clone https://github.com/thecodeteam/rexray
   cd rexray
   git checkout v0.9.0   
  ```  

#### 1.4.2) Replace/delete glide files to overcome [Sirupsen rename issue](https://github.com/thecodeteam/rexray/issues/1092). 
  ```shell
   cd /<source_root>/rexray   
   mv glide.yaml glide.yaml.old
   mv glide.lock glide.lock.old
   wget https://gist.githubusercontent.com/akutz/dac9cc6e3cca8e09788063477b24cb41/raw/48d48a44ffb099e7ff274c10ea3f16cbd2ccf42d/glide.yaml
  ```  

#### 1.4.3) Update `/<source_root>/rexray/Makefile`    
Make below changes to use the locally built glide in Step 1.2  

   
```diff
@@ -93,7 +93,12 @@ DGOHOSTOS := $(shell uname -s | tr A-Z a-z)
 ifeq (undefined,$(origin DGOOS))
 DGOOS := $(DGOHOSTOS)
 endif
+BASEARCH := $(shell uname -m | tr A-Z a-z)
+ifeq (s390x,$(BASEARCH))
+DGOARCH := s390x
+else
 DGOARCH := amd64
+endif
 DPRFX := build-rexray
 DNAME := build-$(PROG)
 ifeq (1,$(DBUILD_ONCE))
@@ -136,6 +141,7 @@ docker-init:
        @docker run --name $(DNAME) -d $(DIMG) /sbin/init -D &> /dev/null || true && \
                docker exec $(DNAME) mkdir -p $(DPATH) && \
                tar -c $(DTARC) .git $(DSRCS) | docker cp - $(DNAME):$(DPATH)
+       @docker cp /<source_root>/glide $(DNAME):/go/bin/
 ifneq (,$(DGLIDE_YAML))
        @docker cp $(DGLIDE_YAML) $(DNAME):$(DPATH)/glide.yaml
 endif
@@ -324,6 +330,10 @@ ifeq ($(GOARCH),386)
 endif
 ifeq ($(GOARCH),amd64)
        ARCH ?= x86_64
+ifeq ($(GOARCH),s390x)
+        ARCH ?= s390x
+endif
+
 endif

 export OS
@@ -476,7 +486,8 @@ ALL_EXT_DEPS_SRCS := $(sort $(EXT_DEPS_SRCS) $(TEST_EXT_DEPS_SRCS))

 ifneq (1,$(VENDORED))
 $(GLIDE):
-       @curl -SLO $(GLIDE_URL) && \
+       $(GOPATH)/bin
+#      @curl -SLO $(GLIDE_URL) && \
                tar xzf $(GLIDE_TGZ) && \
                rm -f $(GLIDE_TGZ) && \
                mkdir -p $(GOPATH)/bin && \
@@ -924,7 +935,7 @@ build-cli-windows: $(CLI_WINDOWS)
 define CLI_RULES
 ifneq ($2,$$(GOOS))
 $1:
-       GOOS=$2 GOARCH=amd64 $$(MAKE) $$@
+       GOOS=$2 GOARCH=$(GOARCH) $$(MAKE) $$@
 $1-clean:
        rm -f $1
 GO_PHONY += $1-clean
```  

#### 1.4.4) Build REX-Ray
  ```shell
   cd /<source_root>/rexray
   make docker-build
   sudo cp /<source_root>/rexray/rexray /usr/bin/
  ```  

_**Notes**:_  
1. _REX-Ray binary should get created at `/<source_root>/rexray/`_  
2. _Add  `/usr/bin` to PATH environment variable if not already present._  



## Step 2: Testing (Optional)

  ```shell
     cd /<source_root>/rexray
     make docker-clean
     make docker-test
  ```  

## Step 3: Verify REX-Ray   
REX-Ray supports various [storage platforms](https://rexray.readthedocs.io/en/stable/). Below steps are using [ceph storage cluster](http://docs.ceph.com/docs/master/rados/) to verify REX-Ray.  
For Ubuntu distribution, ceph is available in repository. For RHEL, instructions to build and install ceph can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Ceph).

### 3.1)  Create required directory  
Check if directory `/etc/rexray/` is available on each node. If not, create it using:
  ```shell
   sudo mkdir -p /etc/rexray/    
  ```  
   
### 3.2)  Configure  
  
 Create `config.yml` file in `/etc/rexray/` directory on ceph OSD nodes  
  ```shell
   libstorage:
      logging:
        level:         info
        httpRequests:  true
        httpResponses: true
      integration:
        volume:
          operations:
            mount:
              preempt: true
      service: rbd
      server:
        logging:
          level: info
      services:
        rbd:
          driver: rbd
          rbd:
          defaultPool: rbd   
  ```  

### 3.3)  Enable and start the REX-Ray service  
   ```shell
      sudo rexray start 
   ```  

### 3.4)  Print Rex-Ray version and help option
   ```shell
      rexray version
      rexray --help
   ```  


## Step 4: Verify Docker with REX-Ray (Optional) 

* On OSD Node 1:  

   Create the volume using one of the following (_size_ is an optional parameter):  
   
   * Docker Volume  
     ```shell
      docker volume create --driver rexray --opt size=1 --name hellopersistence
     ```  

   * REX-Ray CLI  
     ```shell
      sudo rexray volume create hellopersistence --size=1
     ```  

   All nodes will have access to this volume.  
     ```shell
      docker volume ls
      docker volume inspect hellopersistence
     ```  

     After the volume is created, start and run the container:  

     ```shell
      docker run -tid --volume-driver=rexray -v hellopersistence:/mystore --name temp01 s390x/busybox
     ``` 
     Create a new file named myfile on the file system backed by the persistent volume using docker exec:

     ```shell
      docker exec temp01 touch /mystore/myfile      
     ```   

     Verify the file was successfully created by listing the contents of the persistent volume:

     ```shell
      docker exec temp01 ls /mystore
     ```   

     Add some contents to file named myfile:  

     ```shell
      docker exec temp01 sh -c "echo Verifying REX-Ray > /mystore/myfile"
     ```   

    Remove the container that was used to write the data to the persistent volume:  

     ```shell
      docker rm -f temp01
     ```   

* On OSD node 2:  

   Create a new container that mounts the existing volume:  

   ```shell
      docker run -tid --volume-driver=rexray -v hellopersistence:/mystore --name temp02 s390x/busybox
   ```   
				 
   Validate the file myfile created on OSD Node 1 in the previous section has persisted inside the volume across nodes:  

   ```shell
      docker exec temp02 ls /mystore
      docker exec temp02 sh -c "cat /mystore/myfile"   
   ```  

## References:  
   https://rexray.thecodeteam.com/  
   https://rexray.readthedocs.io/en/stable/user-guide/examples/demo/  
   https://github.com/thecodeteam/rexray    
   https://github.com/Masterminds/glide  
   http://docs.ceph.com/docs/master/rados/  