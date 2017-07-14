# Building REX-Ray

The instructions provided below specify the steps to build REX-Ray version 0.9.0 on IBM z Systems for following distributions:
* Ubuntu (16.04)  


_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._


## Step 1: Building and Installing REX-Ray v0.9.0  
 
### 1.1) Install the dependencies
 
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
  cp glide /<source_root>/
  ``` 


### 1.3)  Build golang:1.7.5 image    
  
REX-Ray needs golang:1.7.5. Create image using below Dockerfile:  

  ```shell
   FROM s390x/ubuntu:16.04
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

 * Command to create image from Dockerfile is:  
  ```shell
   docker build -t golang:1.7.5 .
  ```  
 

### 1.4) Download and build REX-Ray 
#### 1.4.1) Clone source code  
  ```shell
   cd /<source_root>/
   git clone https://github.com/codedellemc/rexray
   cd rexray
   git checkout v0.9.0
  ```  

#### 1.4.2) Update `/<source_root>/rexray/Makefile`    
Make below changes to use the locally built glide in `Step No. 1.2`.  

   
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

#### 1.4.3) Build REX-Ray
  ```shell
   cd /<source_root>/rexray
   make
   sudo cp /<source_root>/rexray/rexray /usr/bin/
  ```  

_**Notes**:_  
1. _REX-Ray binary will be located at `/<source_root>/rexray/`_  
2. _Add  `/usr/bin` to PATH environment variable if not already present._  



## Step 2: Tests (Optional)

  ```shell
     cd /<source_root>/rexray
     docker-test
  ```  

## Step 3: Start REX-Ray   

### 3.1)  Create required directory  
Check if directory `/etc/rexray/` is available one each node. If not, create it using:
  ```shell
   sudo mkdir -p /etc/rexray/    
  ```  
   
### 3.2)  Configure Storage Backend (ceph cluster)
The information on setting up ceph storage cluster can be found [here](http://docs.ceph.com/docs/master/rados/). Once ceph cluster setup is ready, the OSD nodes will be available.   
  
 Create `config.yml` file in `/etc/rexray/` directory on ceph OSD nodes (minimum 2 nodes).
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


## Step 4: Verify REX-Ray (Optional) 

* Using Redis: Build redis image by using following dockerfile. 

   ```shell
    RUN apt-get update && apt-get install -y gcc g++ make tcl git
    RUN git clone https://github.com/antirez/redis.git && cd redis && git checkout 3.2.8
    RUN make distclean and make install
    RUN groupadd -r redis && useradd -r -g redis redis
    RUN mkdir /data && chown redis:redis /data
    VOLUME /data
    WORKDIR /data
    EXPOSE 6379
    CMD ["redis-server"]
   ```   

 * Command to create image from Dockerfile:  
  ```shell
   docker build -t redis .
  ```  

* On OSD Node 1:  

   Create the volume using one of the following (`size `is an optional parameter):  
   
   * Docker Volume  
     ```shell
      docker volume create --driver=rexray --name=redis_data --opt=size=1
     ```  

   * REX-Ray CLI  
     ```shell
      sudo rexray volume create redis_data --size=1
     ```  
   All hosts will have access to this volume.  
     ```shell
      docker volume ls
      docker volume inspect redis_data
     ```  

     After the volume is created, start and run the container:  

     ```shell
      docker run -d --volume-driver=rexray -v redis_data:/data --name test redis
     ``` 
     Using docker exec, go into the container and add a key-value pair using `redis-cli` command:  

     ```shell
      docker exec -it test sh
      # redis-cli set foo bar
      OK
     ```   

    Remove the container that was used to write the data to the persistent volume:  

     ```shell
      docker stop test
      docker rm -f test
     ```   

* On OSD node 2:  

   Create a new container that mounts the existing volume:  

   ```shell
      docker run -d --volume-driver=rexray -v redis_data:/data --name test redis   
   ```   
				 
   Verify the newly created data still exists:  

   ```shell
      docker exec -it test sh
      # redis-cli get foo
      "bar"    
   ```  

## References:  
   https://rexray.readthedocs.io/en/stable/  
   https://rexray.readthedocs.io/en/stable/user-guide/applications/  
   https://rexray.readthedocs.io/en/stable/user-guide/demo/  
   https://github.com/codedellemc/rexray        
   https://github.com/Masterminds/glide  
   http://docs.ceph.com/docs/master/rados/