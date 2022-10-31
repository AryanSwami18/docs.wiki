# Building Beats

The instructions provided below specify the steps to build [Beats](https://www.elastic.co/products/beats) 8.4.3 on Linux on IBM Z for the following distributions:

* RHEL (7.8, 7.9, 8.4, 8.6)
* SLES (12 SP5, 15 SP3, 15 SP4)
* Ubuntu (18.04, 20.04, 22.04)

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._
## Step 1: Build using script

If you want to build Beats using manual steps, go to STEP 2.

Use the following commands to build Beats using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Beats). Please make sure you have wget installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Beats/8.4.3/build_beats.sh

# Build Beats
bash build_beats.sh   [Provide -t option for executing build with tests]
```

If the build completes successfully, go to STEP 4. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

## Step 2: Install the Dependencies

```bash
export SOURCE_ROOT=/<source_root>/
```

* RHEL (7.8, 7.9)

  ```bash
  sudo subscription-manager repos --enable=rhel-7-server-for-system-z-rhscl-rpms

  sudo yum install -y git curl make wget tar devtoolset-7-gcc-c++ devtoolset-7-gcc libpcap libpcap-devel which acl zlib-devel patch systemd-devel libjpeg-devel

  source /opt/rh/devtoolset-7/enable

  sudo ln -f -s /opt/rh/devtoolset-7/root/usr/bin/s390x-redhat-linux-gcc /opt/rh/devtoolset-7/root/usr/bin/s390x-linux-gnu-gcc
  sudo ln -f -s /opt/rh/devtoolset-7/root/usr/bin/s390x-redhat-linux-c++ /opt/rh/devtoolset-7/root/usr/bin/s390x-linux-gnu-c++
  sudo ln -f -s /opt/rh/devtoolset-7/root/usr/bin/s390x-redhat-linux-g++ /opt/rh/devtoolset-7/root/usr/bin/s390x-linux-gnu-g++
  ```

* RHEL (8.4, 8.6)

  ```bash
  sudo yum install -y git curl make wget tar gcc gcc-c++ libpcap-devel openssl openssl-devel which acl zlib-devel patch systemd-devel libjpeg-devel python39 python39-devel
  sudo update-alternatives --install /usr/bin/python3 python3 /usr/bin/python3.9 10
  sudo update-alternatives --set python3 /usr/bin/python3.9
  sudo update-alternatives --display python3
  python3 -V
  ```

* SLES 12 SP5

  ```bash
  sudo zypper install -y git curl gawk make wget tar gcc7 gcc7-c++ libpcap1 libpcap-devel libffi48-devel acl patch libsystemd0 systemd-devel libjpeg62-devel
  sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-7 100
  sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-7 100
  sudo update-alternatives --install /usr/bin/cpp cpp /usr/bin/cpp-7 100
  sudo ln -f -s /usr/bin/gcc /usr/bin/cc
  sudo ln -f -s /usr/bin/g++ /usr/bin/c++
  ```

* SLES 15 SP3

  ```bash
  sudo zypper install -y git curl gawk make wget tar gcc gcc-c++ libpcap libpcap-devel acl patch libsystemd0 systemd-devel libjpeg62-devel openssl libopenssl-devel zlib-devel python39 python39-devel gzip
  sudo update-alternatives --install /usr/bin/python3 python3 /usr/bin/python3.9 10
  sudo update-alternatives --set python3 /usr/bin/python3.9
  sudo update-alternatives --display python3
  python3 -V
  ```

* SLES 15 SP4

```bash
sudo zypper install -y git curl gawk make wget tar gcc gcc-c++ libpcap libpcap-devel acl patch libsystemd0 systemd-devel libjpeg62-devel openssl libopenssl-devel zlib-devel gzip
```

* Ubuntu (18.04, 22.04)

  ```bash
  sudo apt-get update
  sudo apt-get install -y git curl make wget tar gcc g++ libcap-dev libpcap0.8-dev openssl libssh-dev acl rsync tzdata patch fdclone libsystemd-dev libjpeg-dev libffi-dev
  ```

* Ubuntu 20.04

  ```bash
  sudo apt-get update
  sudo apt-get install -y git curl make wget tar gcc g++ libcap-dev libpcap0.8-dev openssl libssh-dev acl rsync tzdata patch fdclone libsystemd-dev libjpeg-dev libffi-dev libpython3-dev python3.9 python3.9-dev python3.9-venv python3.9-distutils python3-lib2to3 python3-testresources
  sudo update-alternatives --install /usr/bin/python3 python3 /usr/bin/python3.9 10
  sudo update-alternatives --set python3 /usr/bin/python3.9
  sudo update-alternatives --display python3
  python3 -V
  ```

### 2.1) Install and configure Python

  * Build and Install OpenSSL (For RHEL 7.x and SLES 12 SP5)
    ```bash
    cd $SOURCE_ROOT
    wget --no-check-certificate https://www.openssl.org/source/openssl-1.1.1q.tar.gz
    tar -xzf openssl-1.1.1q.tar.gz
    cd openssl-1.1.1q
    ./config --prefix=/usr/local --openssldir=/usr/local
    make
    sudo make install
    sudo ldconfig /usr/local/lib64
    export PATH=/usr/local/bin:$PATH
    export LDFLAGS="-L/usr/local/lib/ -L/usr/local/lib64/"
    export LD_LIBRARY_PATH="/usr/local/lib/:/usr/local/lib64/"
    export CPPFLAGS="-I/usr/local/include/ -I/usr/local/include/openssl"
    ```

  * Python 3.9.13 (For Ubuntu (18.04, 22.04), RHEL 7.x, SLES (12 SP5, 15 SP4))

    Python >= 3.7 is required for running tests. We will install Python 3.9.13 from source in `/usr/local`.
    Instructions for building Python can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Python-3.x).

    After installing Python in `/usr/local`, set the newly installed Python as default.

    ```bash
    sudo ln -fs /usr/bin/python3 /usr/bin/python # for RHEL 7.x
    sudo update-alternatives --install /usr/bin/python python /usr/local/bin/python3.9 10 # for Ubuntu (18.04, 22.04) and SLES (12 SP5, 15 SP4)

    sudo update-alternatives --install /usr/bin/python3 python3 /usr/local/bin/python3.9 10
    sudo update-alternatives --display python3
    python3 -V
    ```

  * Install pip (for Ubuntu 20.04, RHEL 8.x and SLES 15 SP3)

    ```bash
    wget --no-check-certificate https://bootstrap.pypa.io/get-pip.py
    sudo python3 get-pip.py
    rm get-pip.py
    ```

  * Install rustc

    ```bash
    cd $SOURCE_ROOT
    wget --no-check-certificate -O rustup-init.sh https://sh.rustup.rs
    bash rustup-init.sh -y
    export PATH=$PATH:$HOME/.cargo/bin
    rustup toolchain install 1.59.0
    rustup default 1.59.0
    ```


    _**Note:**_
    Upgrading Python on RHEL (7.8, 7.9) breaks system tools like yum. So we will switch back to original Python after running tests.  

### 2.2) Install Go

   ```bash
   cd $SOURCE_ROOT
   wget --no-check-certificate https://go.dev/dl/go1.17.12.linux-s390x.tar.gz
   chmod ugo+r go1.17.12.linux-s390x.tar.gz
   sudo tar -C /usr/local -xzf go1.17.12.linux-s390x.tar.gz
   export PATH=$PATH:/usr/local/go/bin
   sudo ln /usr/bin/gcc /usr/bin/s390x-linux-gnu-gcc     # For RHEL & SLES
   go version
   ```

### 2.3) Set default permissions

```bash
export GOPATH=$(go env GOPATH)
mkdir -p $GOPATH
export PATH=$GOPATH/bin:$PATH
```

The default permissions of files in the `GOPATH` directory should not have write access for `group` or `others`. Check default permissions using the below commands

```bash
cd $GOPATH
touch test && ls -la test && rm test
```

If `group` or `others` have write access to this test file, then we have to change the default permissions using ACL.

```bash
sudo setfacl -dm u::rwx,g::r,o::r $GOPATH
cd $GOPATH
touch test && ls -la test && rm test
```

If you get an error like `setfacl: Operation not supported`. ACL might be disabled on your filesystem. To enable ACL refer the below links:

<https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html/system_administrators_guide/ch-access_control_lists> (RHEL)  
<https://help.ubuntu.com/community/FilePermissionsACLs> (Ubuntu)  
<https://documentation.suse.com/sles/12-SP5/html/SLES-all/cha-security-acls.html> (SLES)  

Please note that ACL cannot be enabled or modified from NFS client.

## Step 3: Build and Test Beats
### 3.1) Download Beats Source

```bash
export GRPC_PYTHON_BUILD_SYSTEM_OPENSSL=true
export PYTHON_EXE=python3
export PYTHON_ENV=/tmp/venv3
mkdir -p $GOPATH/src/github.com/elastic
cd $GOPATH/src/github.com/elastic
git clone https://github.com/elastic/beats.git
cd beats
git checkout v8.4.3
```

### 3.2) Compile, test and generate configuration files for Beats

Currently Beats available for linux are: filebeat, packetbeat, metricbeat, heartbeat and auditbeat.

_**Notes:**_ Not all distros listed above are supported by each Beat, see https://www.elastic.co/support/matrix.

#### 3.2.1) To compile, test and generate configuration files for a particular Beat use the commands as shown below

* For filebeat, packetbeat, heartbeat and auditbeat

```bash
cd $GOPATH/src/github.com/elastic/beats/<beat_name>
make
make update
make fmt
make unit
make system-tests
```
* For metricbeat

```bash
cd $GOPATH/src/github.com/elastic/beats/metricbeat
mage build
mage update
mage fmt
mage test
```

* Adding to usr/bin

```bash
sudo cp "./<beat_name>" /usr/bin/
```

For example, for Packetbeat:

```bash
cd $GOPATH/src/github.com/elastic/beats/packetbeat
make packetbeat
make update
make fmt
make unit
make system-tests
```

* Adding Packetbeat to usr/bin

```bash
sudo cp "./packetbeat" /usr/bin/
```

_**Notes:**_

* We are skipping integration-test as it uses dockerfiles and docker images specific to x86.

* Unit test failures with traceback containing internal/syscall/unix.GetRandom
Although primarily seen on RHEL systems, executing a beat or generating unittests will block indefinitely.  The issue occurs when the system doesn't have enough entropy and `/dev/random` will block until it does.  The entropy available should be between 3000 and 3200.  To check execute `cat /proc/sys/kernel/random/entropy_avail`.  To improve entropy you can run rngd:

  ```bash
  sudo yum install -y rng-tools
  service rngd start
  chkconfig rngd on
  ```

* There are a number of test failures in `metricbeat` and they are currently being investigated:
  * `github.com/elastic/beats/v7/metricbeat/module/etcd/metrics`
  * `github.com/elastic/beats/v7/metricbeat/module/kubernetes/proxy`
  * `github.com/elastic/beats/v7/metricbeat/module/kubernetes/controllermanager`
  * `github.com/elastic/beats/v7/metricbeat/module/kubernetes/scheduler`
  * `github.com/elastic/beats/v7/metricbeat/module/kubernetes/apiserver`
  * `github.com/elastic/beats/v7/metricbeat/mb/testing/data`

* There maybe a few test failures as below, which are also observed on x86.
  * `test_base.Test.test_input_id`
  * `test_base.Test.test_read_events_with_existing_registry`
  * `test_base.Test.test_read_events_with_include_matches`
  * `test_base.Test.test_start_with_selected_journal_file`
  * `test_base.Test.test_start_with_selected_journal_file_with_cursor_fallback`
  * `test_umask.TestUmask.test_output_file_perms`

* Certain test cases fail occasionally for `filebeat` but pass on running tests again:
  * `test_json.py`
  * `test_keystore.py`
  * `test_multiline.py`
  * `test_input.py`
  * `test_registrar.py`

#### 3.2.2) Revert to system python and check if yum is working (RHEL (7.8, 7.9))

```bash
sudo /usr/sbin/update-alternatives --remove python /usr/local/bin/python3.9
sudo /usr/sbin/update-alternatives --display python
sudo ln -fs /usr/bin/python2 /usr/bin/python
yum info python
```

## Step 4: To start individual Beats

To run a Beat use the command as shown below.

```bash
cd $GOPATH/src/github.com/elastic/beats/<beat_name>
sudo ./<beat_name> -e -c <beat_name>.yml -d "publish"
```

For example, for Packetbeat:

```bash
cd $GOPATH/src/github.com/elastic/beats/packetbeat
sudo ./packetbeat -e -c packetbeat.yml -d "publish"
```

_**Notes:**_

If you get an error like `CRIT Exiting: error loading config file: config file ("<beat_name>.yml") must be owned by the beat user (uid=0) or root`,either change the owner of the yml file to root user

```bash
sudo chown root <beat_name>.yml
sudo ./<beat_name> -e -c <beat_name>.yml -d "publish"
```

or disable strict permission and ownership check from commandline

```bash
 sudo ./<beat_name> -strict.perms=false -e -c <beat_name>.yml -d "publish"
```

## Reference

- <https://www.elastic.co/guide/en/beats/devguide/current/beats-contributing.html>
- <https://www.elastic.co/guide/en/beats/auditbeat/8.4/running-on-docker.html>
