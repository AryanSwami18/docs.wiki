# Building Beats

The instructions provided below specify the steps to build [Beats](https://www.elastic.co/products/beats) 7.8.1 on Linux on IBM Z for the following distributions:

* RHEL (7.6, 7.7, 7.8, 8.1, 8.2)
* SLES 12 SP5
* Ubuntu 18.04

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._
## Step 1: Build using script

If you want to build Beats using manual steps, go to STEP 2.

Use the following commands to build Beats using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Beats). Please make sure you have wget installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Beats/7.8.1/build_beats.sh

# Build Beats
bash build_beats.sh   [Provide -t option for executing build with tests]
```

If the build completes successfully, go to STEP 6. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

## Step 2: Install the Dependencies

```bash
export SOURCE_ROOT=/<source_root>/
```

* RHEL (7.6, 7.7, 7.8)

  ```bash
  sudo yum install -y git curl make wget tar gcc libpcap libpcap-devel openssl openssl-devel which acl zlib-devel patch systemd-devel libjpeg-devel
  ```

* RHEL (8.1, 8.2)

  ```bash
  sudo yum install -y git curl make wget tar gcc libpcap libpcap-devel openssl openssl-devel which acl zlib-devel patch systemd-devel libjpeg-devel
  ```

* SLES 12 SP5

  ```bash
  sudo zypper install -y git curl gawk make wget tar gcc libpcap libpcap-devel libopenssl-devel libffi48-devel acl patch libsystemd0 systemd-devel==228-157.9.1 libjpeg62-devel
  ```

* Ubuntu 18.04

  ```bash
  sudo apt-get update
  sudo apt-get install -y git curl make wget tar gcc libcap-dev libpcap0.8-dev openssl libssh-dev acl rsync tzdata patch fdclone libsystemd-dev libjpeg-dev python3.8 python3.8-dev python3.8-venv python3-lib2to3
  ```

### 2.1) Install and configure python
  * Python 3.8.3
    Python >= 3.7 is required for running tests. We will install Python 3.8.3 from source in `/usr/local`. 
    Instructions for building Python can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Python-3.x ).

    After installing Python in `/usr/local`, set the newly installed Python as default.

    For RHEL 7.x and SLES 
    ```bash
    export PATH=/usr/local/bin:$PATH
    sudo /usr/sbin/update-alternatives --install /usr/bin/python python3 /usr/local/bin/python3.8 10
    sudo /usr/sbin/update-alternatives --display python3
    python3 -V
    ```

    For RHEL 8.x
    ```bash
    export PATH=/usr/local/bin:$PATH
    sudo /usr/sbin/update-alternatives --install /usr/bin/python3 python3 /usr/local/bin/python3.8 10
    sudo /usr/sbin/update-alternatives --set python3 /usr/local/bin/python3.8
    sudo /usr/sbin/update-alternatives --display python3
    python3 -V
    ```
    
    For Ubuntu 
    ```bash
    sudo /usr/bin/update-alternatives --install /usr/bin/python3 python3 /usr/bin/python3.8 10
    sudo /usr/bin/update-alternatives --set python3 /usr/bin/python3.8
    sudo /usr/bin/update-alternatives --display python3
    python3 -V
    ```

  * Install pip
  
    ```bash
    wget https://bootstrap.pypa.io/get-pip.py
    sudo python3 get-pip.py
    rm get-pip.py
    ```

  _**Notes:**_
   Upgrading Python on RHEL 7.6, 7.7, 7.8 breaks system tools like yum. So we will switch back to original Python after running tests.
   
  * Install required Python modules

   ```bash
   sudo python3 -m pip install appdirs pyparsing packaging setuptools wheel PyYAML termcolor ordereddict nose-timer MarkupSafe virtualenv pillow
   sudo python3 -m pip install --upgrade six
   ```
   If sudo cannot find python path, add installed python path (like /usr/local/bin) to sudoers file
   Open file using `visudo` and append path to `secure_path`
   
### 2.2) Install Go

   ```bash
   cd $SOURCE_ROOT/
   wget https://dl.google.com/go/go1.13.9.linux-s390x.tar.gz
   chmod ugo+r go1.13.9.linux-s390x.tar.gz
   sudo tar -C /usr/local -xzf go1.13.9.linux-s390x.tar.gz
   export PATH=$PATH:/usr/local/go/bin
   sudo ln /usr/bin/gcc /usr/bin/s390x-linux-gnu-gcc     # For RHEL & SLES
   go version
   ```

### 2.3) Set default permissions

```bash
export GOPATH=$SOURCE_ROOT/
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

<https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/6/html/Storage_Administration_Guide/ch-acls.html> (RHEL)  
<https://help.ubuntu.com/community/FilePermissionsACLs> (Ubuntu)  
<https://www.suse.com/documentation/sles10/stor_admin/data/devmntopt.html> (SLES)  

Please note that ACL cannot be enabled or modified from NFS client.

## Step 3: Build and Test Beats
### 3.1) Download Beats Source

```bash
mkdir -p $GOPATH/src/github.com/elastic
cd $GOPATH/src/github.com/elastic
git clone https://github.com/elastic/beats.git
cd beats
git checkout v7.8.1
```

### 3.2) Compile, test and generate configuration files for Beats

Currently there are 7 Beats for linux: filebeat, packetbeat, metricbeat, libbeat, heartbeat, journalbeat, and auditbeat.

#### 3.2.1) Apply patches

The following patch fixes the `can't load package` error with `make fmt` and `Exiting: Sniffer main loop failed: Error starting sniffer` error with the packetbeat service.
Download the files and apply them by executing the following commands:

```bash
export PATCH_URL=https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Beats/7.8.1/patch
wget $PATCH_URL/beats.patch -O - | git apply
```

The following patch fixes the `failed to get audit status: failed to get audit status ack` error with the auditbeat service.
This patch needs to be applied after `make auditbeat` command as the patch is applied on files downloaded during make command.
Once the patch is applied, run `make clean` and compile auditbeat again.

Download the files and apply them by executing the following commands:

```bash
export PATCH_URL=https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Beats/7.8.1/patch
wget $PATCH_URL/endian.go -P $GOPATH/pkg/mod/github.com/elastic/go-libaudit@v0.4.0

cd $GOPATH/pkg/mod/github.com/elastic/go-libaudit@v0.4.0
wget $PATCH_URL/audit.patch -O - | patch

cd $GOPATH/pkg/mod/github.com/elastic/go-libaudit@v0.4.0/rule
wget $PATCH_URL/binary.patch -O - | patch
```

#### 3.2.2) To compile, test and generate configuration files for a particular Beat use the commands as shown below

* For filebeat, packetbeat, libbeat, heartbeat, journalbeat, and auditbeat

```bash
cd $GOPATH/src/github.com/elastic/beats/<beat_name>
make <beat_name>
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
Although primarly seen on RHEL systems, executing a beat or generating unittests will block indefinitely.  The issue occurs when the system doesn't have enough entropy and `/dev/random` will block until it does.  The entropy available should be between 3000 and 3200.  To check execute `cat /proc/sys/kernel/random/entropy_avail`.  To improve entropy you can run rngd:

  ```bash
  sudo yum install -y rng-tools
  service rngd start
  chkconfig rngd on
  ```

* There maybe a few test failures as below, which are also observed on x86.
  * `test_base.Test.test_read_events_with_existing_registry`
  * `test_base.Test.test_start_with_selected_journal_file_with_cursor_fallback`
  * `test_base.Test.test_read_events_with_include_matches`
  * `test_base.Test.test_start_with_selected_journal_file`
  * `test_umask.TestUmask.test_output_file_perms`

* Certain test cases fail occasionally:
  * `test_monitor.Test.test_tcp_1:`

#### 3.2.3) Revert to system python and check if yum is working (RHEL (7.6, 7.7, 7.8))

```bash
sudo /usr/sbin/update-alternatives --install /usr/bin/python python /usr/bin/python2.7 15
sudo /usr/sbin/update-alternatives --display python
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

<https://github.com/elastic/beats/blob/v7.8.1/CONTRIBUTING.md>  
<https://www.elastic.co/guide/en/beats/auditbeat/7.8/running-on-docker.html>  
