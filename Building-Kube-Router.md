## Building Kube-Router

**Note:** These build instructions will not be maintained.

The instructions provided below specify the steps to build [Kube-Router](https://github.com/cloudnativelabs/kube-router) version v0.4.0 on Linux on IBM Z for the following distributions:
*    RHEL (7.5, 7.6, 7.7, 8.0, 8.1)
*    SLES (12 SP4, 15 SP1)
*    Ubuntu (16.04, 18.04, 19.10)

_**General Notes:**_ 	 
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

* _Docker-ce versions between 17.06 and 18.02 have a known [issue](https://github.com/docker/for-linux/issues/238) on IBM Z. This has been fixed in version 18.03, refer to docker release [link](https://github.com/docker/docker-ce/releases) for most up to date information on which another version might contain this fix._

## Step 1: Building and Installing Kube-Router
### 1.1) Install dependencies

* RHEL (7.5, 7.6, 7.7, 8.0, 8.1)
  ```
  sudo yum install -y vim git make wget tar gcc file golang procps
  ```

* SLES (12 SP4, 15 SP1)
  ```
  sudo zypper install -y vim git make wget tar gcc gzip
  ```
  * Install Go - Instructions for building Go can be found [here.](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go) 
  
* Ubuntu (16.04, 18.04. 19.10)
  ```
  sudo apt-get update && sudo apt-get install -y vim git make wget tar gcc golang
  ```
* Docker packages are provided for SLES, Ubuntu and RHEL (7.5 or higher) in their respective repositories. Instructions for installing Docker on RHEL(7.3) can be found [here](http://www.ibm.com/developerworks/linux/linux390/docker.html). You may use the same instructions for RHEL (7.x, 8.x) as the binaries are expected to be compatible. More information about Docker CE can be found [here](https://docs.docker.com/install/).
  

### 1.2) Build kube-router
```
export GOPATH=$SOURCE_ROOT
git clone https://github.com/cloudnativelabs/kube-router.git  $GOPATH/src/github.com/cloudnativelabs/kube-router
cd $GOPATH/src/github.com/cloudnativelabs/kube-router
git checkout v0.4.0
```

* Build image and binary
```
cd $GOPATH/src/github.com/cloudnativelabs/kube-router
make container
```

After execution of above steps, below images will be created:  
* cloudnativelabs/kube-router-git:s390x-HEAD

### 1.3) Run Tests (Optional)
```
cd $GOPATH/src/github.com/cloudnativelabs/kube-router
make test
```


### References:
https://github.com/cloudnativelabs/kube-router
