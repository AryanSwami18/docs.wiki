<!---PACKAGE:Apache Mesos--->
<!---DISTRO:SLES 12.x:1.0.1--->
<!---DISTRO:RHEL 7.x:1.0.1--->
<!---DISTRO:Ubuntu 16.x:1.0.1--->

# Building Apache Mesos
The instructions provided below specify the steps to build Apache Mesos version 1.0.1 on IBM z Systems for following distributions:
* RHEL (7.1, 7.2, 7.3) 
* SLES (12 SP1, 12 SP2)
* Ubuntu (16.04, 16.10) 


_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified_

* _A directory /\<source_root\>/ will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it_


## Step 1: Building and Installing Apache Mesos
##### 1.1) Install dependencies
* RHEL (7.1, 7.2, 7.3) 

    ```
     sudo yum install -y make git tar wget java-1.8.0-openjdk-devel gcc gcc-c++ patch libzip-devel zlib-devel libcurl-devel apr apr-util apr-devel subversion subversion-devel cyrus-sasl-md5 cyrus-sasl-devel python-devel which autoconf automake libtool bzip2
    ```
  
    ##### Set environment variables
    ```
    export JAVA_HOME=/usr/lib/jvm/java-1.8.0
    export PATH=/usr/lib/jvm/java-1.8.0/bin:$PATH
    ```
* SLES (12 SP1, 12 SP2) 

    ```
    sudo zypper install -y wget tar gcc gcc-c++ git patch java-1_8_0-openjdk-devel libzypp-devel libapr1 libapr1-devel subversion subversion-devel cyrus-sasl-devel cyrus-sasl-crammd5 python-devel libclang autoconf automake libtool bzip2
    ```
    ##### Set environment variables
    ```
    export JAVA_HOME=/usr/lib64/jvm/java-1.8.0
    export PATH=/usr/lib64/jvm/java-1.8.0/bin:$PATH
    ```
* Ubuntu (16.04, 16.10)

    ```
    sudo apt-get update
    sudo apt-get install -y tar wget git build-essential python-dev openjdk-8-jdk libcurl4-nss-dev libsasl2-dev libsasl2-modules maven libapr1-dev libsvn-dev zlib1g-dev libssl-dev autoconf automake libtool bzip2
    ```

    ##### Set environment variables
    ```
    export JAVA_HOME=/usr/lib/jvm/java-1.8.0-openjdk-s390x/
    export PATH=/usr/lib/jvm/java-1.8.0-openjdk-s390x/bin:$PATH
    ```

*  Install Maven using the following steps (on RHEL and SLES only)

    ```
    cd /<source_root>/
    wget http://www-us.apache.org/dist/maven/maven-3/3.3.9/binaries/apache-maven-3.3.9-bin.tar.gz
    tar zxvf apache-maven-3.3.9-bin.tar.gz
    export PATH=/<source_root>/apache-maven-3.3.9/bin:$PATH
    ```
*  Docker is a prerequisite for Apache Mesos test cases. Instructions for installing Docker can be found [here](https://www.ibm.com/developerworks/linux/linux390/docker.html). 
   

##### 1.2) Download source code and apply patch as given below
```
    cd /<source_root>/
    git clone https://github.com/linux-on-ibm-z/mesos
    cd mesos/
    git checkout 1.0.1-s390x
    wget https://reviews.apache.org/r/51053/diff/raw/ -O patch
    git apply patch
```      
##### 1.3) Apply patches (only on Ubuntu 16.10)
```
    wget https://reviews.apache.org/r/51324/diff/raw/ -O patch1
    git apply patch1
    wget https://reviews.apache.org/r/51325/diff/raw/ -O patch2
    git apply patch2
```

##### 1.4) Build and Install Apache Mesos
```
    cd /<source_root>/mesos
    ./bootstrap
    mkdir build
    cd build
    ../configure
    make
    # Install (Optional).
    sudo make install
```

## Step 2: Testing (Optional)
_**NOTE:**_
_Test cases need to be executed as root user._

##### 2.1)  Steps to prepare images required for Apache Mesos test cases

Test cases of Apache Mesos uses the following images: alpine, mesosphere/alpine-expect, mesosphere/inky, mesosphere/test-executor and tnachen/test-executor. Dockerfiles for each of these images is given below 

* Dockerfile for image **alpine**
    ```
    FROM s390x/busybox

    RUN mkdir /sbin
    RUN ln -s /bin/ifconfig /sbin/ifconfig

    ```
* Dockerfile for image **mesosphere/alpine-expect**
    ```
    FROM s390x/debian

    RUN apt-get update
    RUN apt-get install -y expect
    ```
* Dockerfile for image **mesosphere/inky**
    ```
    FROM s390x/busybox

    CMD ["inky"]
    ENTRYPOINT ["echo"]
    ```
* Dockerfile for both the images **mesosphere/test-executor** and **tnachen/test-executor** 

    ```
    FROM s390x/debian
    RUN apt-get update
    RUN apt-get install -y wget tar git make libnss-myhostname
    WORKDIR /root
    RUN wget https://storage.googleapis.com/golang/go1.7.1.linux-s390x.tar.gz
    RUN tar -xzf go1.7.1.linux-s390x.tar.gz
    ENV PATH $PATH:/root/go/bin
    ENV GOROOT /root/go
    ENV GOPATH /root
    ENV CC gcc
    RUN mkdir -p src/github.com/mesos/mesos-go
    WORKDIR /root/src
    RUN git clone https://github.com/tnachen/go-mesos.git github.com/mesos/mesos-go
    WORKDIR /root/src/github.com/mesos/mesos-go/examples/
    RUN go get github.com/tools/godep
    ENV PATH $PATH:/root/bin
    RUN godep restore && go install ./...
    RUN sed -i 's/RACE := -race//g' Makefile
    RUN sed -i 's/$(RACE)//g' Makefile
    RUN make
    RUN cp /root/src/github.com/mesos/mesos-go/examples/_output/executor /bin/test-executor
    ```

* Command to create image from Dockerfile is
    ```
    docker build -t <name_of_image> .
    ```

##### 2.2) Modify docker_registry flag
In file ```/<source_root>/mesos/src/slave/flags.cpp```, docker_registry flag is by default set to local path ```/opt/docker/images```, where images are expected to be saved using docker save as given below. This flag can either be modified to any other local path or docker registry server URL as follows
```diff
@@ -136,7 +136,7 @@ mesos::internal::slave::Flags::Flags()
       "registry server url (i.e: `https://registry.docker.io`), or a local\n"
       "path (i.e: `/tmp/docker/images`) in which Docker image archives\n"
       "(result of `docker save`) are stored.",
-      "/opt/docker/images");
+      "<docker_registry_url/any_local_path>");

``` 
 Steps to save images to ```/opt/docker/images```
```
mkdir -p /opt/docker/images
docker pull s390x/debian
mkdir -p /opt/docker/images/s390x
docker save s390x/debian >> /opt/docker/images/s390x/debian.tar
# Save alpine image created in previous step
docker save alpine >> /opt/docker/images/alpine.tar
# Save the mesosphere/inky image created in previous step
mkdir -p /opt/docker/images/mesosphere
docker save mesosphere/inky >> /opt/docker/images/mesosphere/inky.tar
``` 
##### 2.3) Modify ```/<source_root>/mesos/src/tests/containerizer/rootfs.hpp``` file 
* RHEL (7.1, 7.2, 7.3) 

    ```diff
    @@ -107,8 +107,11 @@ public:
           "/bin/sh",
           "/bin/sleep",
           "/usr/bin/sh",
    -      "/lib/x86_64-linux-gnu",
    -      "/lib64/ld-linux-x86-64.so.2",
    +      "/usr/lib",
    +      "/usr/lib64",
    +      "/lib",
    +      "/lib64",
    +      "/lib64/ld64.so.1",
           "/lib64/libc.so.6",
           "/lib64/libdl.so.2",
           "/lib64/libtinfo.so.5",
    ```
* SLES (12 SP1, 12 SP2) 

    ```diff
    @@ -107,8 +107,10 @@ public:
           "/bin/sh",
           "/bin/sleep",
           "/usr/bin/sh",
    -      "/lib/x86_64-linux-gnu",
    -      "/lib64/ld-linux-x86-64.so.2",
    +      "/usr/lib64/libpcre.so.1",
    +      "/lib",
    +      "/lib64",
    +      "/lib64/ld64.so.1",
           "/lib64/libc.so.6",
           "/lib64/libdl.so.2",
           "/lib64/libtinfo.so.5",
    ```

* Ubuntu (16.04, 16.10)

    ```diff
    @@ -107,8 +107,8 @@ public:
           "/bin/sh",
           "/bin/sleep",
           "/usr/bin/sh",
    -      "/lib/x86_64-linux-gnu",
    -      "/lib64/ld-linux-x86-64.so.2",
    +      "/lib",
    +      "/lib64/",
           "/lib64/libc.so.6",
           "/lib64/libdl.so.2",
           "/lib64/libtinfo.so.5",

    ```

##### 2.4) Modify ```/<source_root>/mesos/src/tests/health_check_tests.cpp``` file (Only for RHEL 7.1, 7.2). This docker_registry flag should have same value as that used in section 2.2

```diff
@@ -313,7 +313,7 @@ TEST_F(HealthCheckTest, ROOT_HealthyTaskWithContainerImage)
   slave::Flags flags = CreateSlaveFlags();
   flags.isolation = "docker/runtime,filesystem/linux";
   flags.image_providers = "docker";
-  flags.docker_registry = directory;
+  flags.docker_registry = "/opt/docker/images";
   flags.docker_store_dir = path::join(os::getcwd(), "store");

```

##### 2.5) Run test cases
```
cd /<source_root>/mesos/build
make check -k
```

_**NOTE:**_ 
 
_1. In case of any test case failures, execute the failed test case individually as given below_

```
cd /<source_root>/mesos/build
./bin/mesos-tests.sh --gtest_filter=<test_case>
```

_2. If the docker containers on your machine takes longer time to release the resources after exiting, then are chances of following 2 test case failures: ```DockerContainerizerTest.ROOT_DOCKER_NC_PortMapping, DockerTest.ROOT_DOCKER_CheckPortResource```_

_3. In case of the following test case failures: ```CgroupsAnyHierarchyWithCpuMemoryTest.ROOT_CGROUPS_Listen, CgroupsAnyHierarchyMemoryPressureTest.ROOT_IncreaseRSS``` execute ```swapoff -a``` command on your machine._

_4. If many test case failures related to ```LinuxFilesystemIsolatorTest``` occurs, there will be folders with patterns like ```dRmDeG```, ```p2Bc9U```, ```mesos-ALxExf``` accumulated in ```/tmp``` folder. Please delete such folders and execute the failed test cases individually._

_5. If you find test case failure related to slave showing following error message, this could be because of slow response of docker, try to restart docker service and try executing these test case individually._
```
    Value of: (response).get().status
    Actual: "503 Service Unavailable"
    Expected: OK().status
    Which is: "200 OK"
    Agent has not finished recovery
```

_6. Make sure ```/etc/hosts``` file have entry with following details: 
```<ipaddress> <Fully Qualified Domain Name> <hostname>```_

_7.```ContainerizerTest.ROOT_CGROUPS_BalloonFramework``` test case fails if 5432 port is already in use. Port can be changed in file ```/<source_root>/mesos/src/tests/balloon_framework_test.sh```_

_8. There are chances that ```CgroupsAnyHierarchyMemoryPressureTest.ROOT_IncreaseRSS``` test case might fail.
https://issues.apache.org/jira/browse/MESOS-3160_

## Step 3: Run Apache Mesos
##### 3.1) Start master
```
cd /<source_root>/mesos/build
sudo ./bin/mesos-master.sh --ip=<ip_address> --work_dir=/var/lib/mesos
```
_**NOTE:**  Ensure work directory exists and has required permissions_

##### 3.2) Start slave
```
cd /<source_root>/mesos/build
sudo ./bin/mesos-agent.sh --master=<ip_address>:5050 --work_dir=/var/lib/mesos
```

##### 3.3) Web UI

Open "http://\<ip_address\>:5050" in your browser.

## Reference:

[http://mesos.apache.org/](http://mesos.apache.org/)