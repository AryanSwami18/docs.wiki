# Building Weave

The instructions provided below specify the steps to build [Weave](https://github.com/weaveworks/weave) version 2.6.0 on Linux on IBM Z for following distributions:
*    RHEL (7.5, 7.6, 7.7, 8.0)
*    SLES (12 SP4, 15 SP1)
*    Ubuntu (16.04, 18.04, 19.10)


_**General Notes:**_ 	 
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

* _Docker-ce versions between 17.06 and 18.02 have a known [issue](https://github.com/docker/for-linux/issues/238) on IBM Z. This has been fixed in version 18.03, refer to docker release [link](https://github.com/docker/docker-ce/releases) for most up to date information on which another version might contain this fix._

## Step 1: Install dependencies 

* RHEL (7.5, 7.6, 7.7, 8.0)
  ```shell
  sudo yum install git wget tar gcc make flex glibc-static.s390x patch.s390x byacc.s390x iptables-devel.s390x iptables-utils.s390x iptables.s390x 
  ```
  
* SLES (12 SP4, 15 SP1)
    ```shell
    sudo zypper install docker tar gcc git wget make flex glibc-devel-static patch bison
    ```
      
* Ubuntu (16.04, 18.04, 19.10)
    ```shell
    sudo apt-get update
    sudo apt-get install tar gcc git wget make libpcap-dev patch
    ```

## Step 2: Install Go
* Download source code
   ```shell
   cd /<source_root>/
   wget https://dl.google.com/go/go1.11.11.linux-s390x.tar.gz
   tar -xvzf go1.11.11.linux-s390x.tar.gz
   export PATH=/<source_root>/go/bin:$PATH
   ```

* Docker packages are provided for SLES, Ubuntu and RHEL (7.5 or higher) in their respective repositories.Instructions for installing Docker on RHEL(7.3) can be found [here](http://www.ibm.com/developerworks/linux/linux390/docker.html). You may use the same instructions for RHEL (7.5, 7.6, 7.7, 8.0) as the binaries are expected to be compatible. More information about Docker CE can be found [here](https://docs.docker.com/install/).

## Step 3: Build Weave
* Download source code
   ```shell
   export GOPATH=/<source_root>/
   git clone https://github.com/weaveworks/weave.git $GOPATH/src/github.com/weaveworks/weave
   cd $GOPATH/src/github.com/weaveworks/weave
   git checkout v2.6.0
   ```

* Build libpcap (RHEL/SLES):
   ```shell
   cd $GOPATH
   wget http://www.tcpdump.org/release/libpcap-1.5.3.tar.gz
   tar -xzvf libpcap-1.5.3.tar.gz
   cd libpcap-1.5.3
   ./configure
   make
   sudo make install
   sudo ln -s /usr/local/lib/libpcap.so /usr/lib64/libpcap.so.1
   sudo ln /usr/bin/gcc /usr/bin/s390x-linux-gnu-gcc
   ```

* Edit file `$GOPATH/src/github.com/weaveworks/weave/Makefile`

_**Note :**_ _Use tab space for allignment_

   ```diff
   @@ -9,7 +9,7 @@ RUN_FLAGS=-ti
   COVERAGE=

   # This specifies the architecture we're building for
   -ARCH?=amd64
   +ARCH?=s390x

   # We're using QEMU to be able to build Docker images for other architectures
   # from amd64 machines.
   @@ -97,6 +97,26 @@ ifeq ($(ARCH),ppc64le)
   # Tell the gcc linker to search for libpcap here
        CGO_LDFLAGS="-L/usr/local/lib/$(CC)"
   endif
   +ifeq ($(ARCH),s390x)
   +# The architecture to use when downloading the docker binary
   +       WEAVEEXEC_DOCKER_ARCH?=s390x 
   +
   +# Using the (semi-)official alpine image
   +       ALPINE_BASEIMAGE?=s390x/alpine:3.6
   +
   +# s390x images have the -s390x suffix, for instance weaveworks/weave-s390x:latest
   +       ARCH_EXT?=-s390x
   +
   +# The name of the gcc binary
   +       CC=s390x-linux-gnu-gcc
   +
   +# The architecture name to use when downloading a prebuilt QEMU binary
   +       QEMUARCH=s390x
   +
   +# In the weaveworks/build image; libpcap libraries for ppc64le are placed here
   +# # Tell the gcc linker to search for libpcap here
   +       CGO_LDFLAGS="-L/usr/local/lib/$(CC)"
   +endif

   # The name of the user that this Makefile should produce image artifacts for. Can/should be overridden
   DOCKERHUB_USER?=weaveworks
   @@ -264,7 +284,7 @@ else
   # When cross-building, only the placeholder "CROSS_BUILD_" should be removed
   # Register /usr/bin/qemu-ARCH-static as the handler for ARM and ppc64le binaries in the kernel
        curl -sSL https://github.com/multiarch/qemu-user-static/releases/download/$(QEMU_VERSION)/x86_64_qemu-$(QEMUARCH)-static.tar.gz | tar -xz -C $(shell dirname $@)
   -       cd $(shell dirname $@) && sha256sum -c $(shell pwd)/build/shasums/qemu-$(QEMUARCH)-static.sha256sum
   +       cd $(shell dirname $@)
        sed -i.bak "s/CROSS_BUILD_//g" $@
   endif
 
   ```

* Create patch `weavedb_Dockerfile.diff` with following content:
   ```diff
   @@ -1,5 +1,5 @@
   # This is a nearly-empty image that we use to create a data-only container for persistence
   -FROM scratch
   +FROM s390x/ubuntu:16.04

   # These labels are pretty static, and can therefore be added early on:
   LABEL works.weave.role="system" \
   ```
Apply patch using command mention below:
   ```shell
   patch --ignore-whitespace prog/weavedb/Dockerfile < weavedb_Dockerfile.diff
   ```

* Create patch `tester_Dockerfile.diff` with following content:
   ```diff
   @@ -12,7 +12,7 @@
   # See the License for the specific language governing permissions and
   # limitations under the License.

   -FROM bash
   +FROM s390x/bash
   RUN apk add --no-cache curl bind-tools
   ADD webserver webserver
   EXPOSE 8080
   ```
Apply patch using command mention below:
   ```shell
   patch --ignore-whitespace test/images/network-tester/Dockerfile < tester_Dockerfile.diff
   ```

* Build
   ```shell
   cd $GOPATH/src/github.com/weaveworks/weave
   make BUILD_IN_CONTAINER=false
   ```
As part of build process following images are gererated:
   ```bash
   weaveworks/weave-s390x:latest
   weaveworks/weaveexec-s390x:latest
   weaveworks/weave-kube-s390x:latest
   weaveworks/weave-npc-s390x:latest
   weaveworks/weavedb:latest
   weaveworks/network-tester:latest
   ```

## Step 3: Run UnitTest (Optional)
   ```shell
   cd $GOPATH/src/github.com/weaveworks/weave
   make BUILD_IN_CONTAINER=false tests
   ```
 
## Step 4: Launching Weave Net
   ```shell
   export PATH=$GOPATH/src/github.com/weaveworks/weave:$PATH
   docker tag weaveworks/weave-s390x weaveworks/weave
   docker tag weaveworks/weaveexec-s390x weaveworks/weaveexec
   docker tag weaveworks/weave-kube-s390x weaveworks/weave-kube
   docker tag weaveworks/weave-npc-s390x weaveworks/weave-npc
   weave launch
   ```
_**Note:**_ _Further information on launching weave net can be found [here](https://www.weave.works/docs/net/latest/install/using-weave/)_
    
### References:
https://github.com/weaveworks/weave/
