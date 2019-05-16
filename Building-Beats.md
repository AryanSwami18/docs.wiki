# Building Beats

The instructions provided below specify the steps to build Beats 6.6.0 on Linux on IBM Z for the following distributions:

* RHEL (7.4, 7.5, 7.6)
* SLES (12 SP4, 15)
* Ubuntu (16.04, 18.04)

_**General Notes:**_  

* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

### Step 1 : Build using script

If you want to build Beats using manual steps, go to STEP 2.

Use the following commands to build Beats using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Beats). Please make sure you have wget installed.
    
```
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Beats/6.6.0/build_beats.sh

# Build Beats
bash build_Beats.sh   [Provide -t option for executing build with tests]

```	
	
If the build completes successfully, go to STEP 5. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

### Step 2 : Install the Dependencies 

  ```bash
  export SOURCE_ROOT=/<source_root>/
  ```
  
* RHEL (7.4, 7.5, 7.6)
    ```bash
    sudo yum install -y git make wget tar gcc libpcap libpcap-devel openssl openssl-devel which acl zlib-devel patch
    ```
	
	* Python 2.7.14 
   Python >=2.7.9 is required for running tests. But upgrading Python on RHEL breaks system tools like yum. So we will install Python 2.7.14 from source in `/usr/local` and switch back to old python after running tests. Instructions for building Python can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Python-2.7.x).
   
   After installing Python in /usr/local, set the newly installed Python as default.   
    ```bash
	export PATH=/usr/local/bin:$PATH
	sudo /usr/sbin/update-alternatives --install /usr/bin/python python /usr/local/bin/python 10
	sudo /usr/sbin/update-alternatives --display python
	python -V
    ```
	
    * Install pip
   ```bash 
	wget https://bootstrap.pypa.io/get-pip.py
	sudo python get-pip.py
	rm get-pip.py
   ```
   
* SLES (12 SP4, 15)
    ```bash
    sudo zypper install -y git awk make wget tar gcc libpcap libpcap-devel  python-setuptools git python-xml python python-devel python-cffi openssl-devel libffi-devel acl patch
    ```  

* Ubuntu (16.04, 18.04)
    ```bash
    sudo apt-get update
    sudo apt-get install -y git make wget tar gcc python python-setuptools libcap-dev libpcap0.8-dev openssl libssh-dev python-openssl acl rsync tzdata patch fdclone
    ```

* Install required Python modules
   ```bash
   sudo python -m easy_install pip
   sudo python -m pip install appdirs pyparsing six packaging setuptools wheel PyYAML termcolor ordereddict nose-timer MarkupSafe virtualenv
   ```
  
* Install GO v1.10.8 
   ```bash
   cd $SOURCE_ROOT/
   wget https://storage.googleapis.com/golang/go1.10.8.linux-s390x.tar.gz
   chmod ugo+r go1.10.8.linux-s390x.tar.gz
   sudo tar -C /usr/local -xzf go1.10.8.linux-s390x.tar.gz
   export PATH=$PATH:/usr/local/go/bin
   sudo ln /usr/bin/gcc /usr/bin/s390x-linux-gnu-gcc     # For RHEL & SLES
   go version
   ```	

### Step 3 : Get Beats source

#### Step 3.1 : Set default permissions
  ```bash
    export GOPATH=$SOURCE_ROOT/
  ```
  
  The default permissions of files in the `GOPATH` directory should not have write access for `group` or `others`. Check default permissions using the below commands
  
  ```bash
    cd $GOPATH
	touch test && ls -la test && rm test
  ```
  
  If `group` or `others` have write access to this test file, then we have to change the default permissions using ACL. 
  ```bash
    setfacl -dm u::rwx,g::r,o::r $GOPATH
	cd $GOPATH
	touch test && ls -la test && rm test
  ```

  If you get an error like `setfacl: Operation not supported`. ACL might be disabled on your filesystem. To enable ACL refer the below links:

  https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/6/html/Storage_Administration_Guide/ch-acls.html (RHEL)

  https://help.ubuntu.com/community/FilePermissionsACLs (Ubuntu)

  https://www.suse.com/documentation/sles10/stor_admin/data/devmntopt.html (SLES)
  
  Please note that ACL cannot be enabled or modified from NFS client.
  
#### Step 3.2 : Download Beats Source 
  ```bash
    mkdir -p $GOPATH/src/github.com/elastic
    cd $GOPATH/src/github.com/elastic
    git clone https://github.com/elastic/beats.git
    cd beats
    git checkout v6.6.0
  ```

### Step 4 : Compile, test and generate configuration files for Beats
Currently there are 6 Beats for linux: filebeat, packetbeat, metricbeat, libbeat, heartbeat and auditbeat.

##### Step 4.1 : Apply below patches to fix error `failed to get audit status: failed to get audit status ack` with auditbeat service
	
* Create a patch file `patch_audit.go.diff` with the following contents:
```diff
--- vendor/github.com/elastic/go-libaudit/audit.go.ori  2018-10-24 10:59:16.873149000 +0000
+++ vendor/github.com/elastic/go-libaudit/audit.go      2018-10-24 11:06:55.819291000 +0000
@@ -30,6 +30,10 @@
        "github.com/elastic/go-libaudit/auparse"
 )

+var (
+       byteOrder = GetEndian()
+)
+
 const (
        // AuditMessageMaxLength is the maximum length of an audit message (data
        // portion of a NetlinkMessage).
@@ -488,7 +492,7 @@

        r := bytes.NewReader(buf)
        m := syscall.NetlinkMessage{}
-       if err := binary.Read(r, binary.LittleEndian, &m.Header); err != nil {
+       if err := binary.Read(r, byteOrder, &m.Header); err != nil {
                return nil, err
        }
        m.Data = buf[syscall.NLMSG_HDRLEN:]
@@ -533,7 +537,7 @@
 func (s AuditStatus) toWireFormat() []byte {
        buf := bytes.NewBuffer(make([]byte, sizeofAuditStatus))
        buf.Reset()
-       if err := binary.Write(buf, binary.LittleEndian, s); err != nil {
+       if err := binary.Write(buf, byteOrder, s); err != nil {
                // This never returns an error.
                panic(err)
        }
@@ -568,7 +572,7 @@
                        return nil
                }

-               if err := binary.Read(r, binary.LittleEndian, f); err != nil {
+               if err := binary.Read(r, byteOrder, f); err != nil {
                        return err
                }
        }
```
Apply patch using below command:
```
patch --ignore-whitespace vendor/github.com/elastic/go-libaudit/audit.go < patch_audit.go.diff
```

* Create a patch file `patch_netlink.go.diff` with the following contents:
```diff
--- vendor/github.com/elastic/go-libaudit/netlink.go.ori        2018-10-24 12:04:55.223093000 +0000
+++ vendor/github.com/elastic/go-libaudit/netlink.go    2018-10-24 12:07:14.721158000 +0000
@@ -17,7 +17,6 @@
 package libaudit

 import (
-       "encoding/binary"
        "fmt"
        "io"
        "os"
@@ -139,11 +138,11 @@
 func serialize(msg syscall.NetlinkMessage) []byte {
        msg.Header.Len = uint32(syscall.SizeofNlMsghdr + len(msg.Data))
        b := make([]byte, msg.Header.Len)
-       binary.LittleEndian.PutUint32(b[0:4], msg.Header.Len)
-       binary.LittleEndian.PutUint16(b[4:6], msg.Header.Type)
-       binary.LittleEndian.PutUint16(b[6:8], msg.Header.Flags)
-       binary.LittleEndian.PutUint32(b[8:12], msg.Header.Seq)
-       binary.LittleEndian.PutUint32(b[12:16], msg.Header.Pid)
+       byteOrder.PutUint32(b[0:4], msg.Header.Len)
+       byteOrder.PutUint16(b[4:6], msg.Header.Type)
+       byteOrder.PutUint16(b[6:8], msg.Header.Flags)
+       byteOrder.PutUint32(b[8:12], msg.Header.Seq)
+       byteOrder.PutUint32(b[12:16], msg.Header.Pid)
        copy(b[16:], msg.Data)
        return b
 }
@@ -202,7 +201,7 @@
 // describing the problem will be returned.
 func ParseNetlinkError(netlinkData []byte) error {
        if len(netlinkData) >= 4 {
-               errno := -binary.LittleEndian.Uint32(netlinkData[:4])
+               errno := -GetEndian().Uint32(netlinkData[:4])
                if errno == 0 {
                        return nil
                }
```
Apply patch using below command:
```
patch --ignore-whitespace vendor/github.com/elastic/go-libaudit/netlink.go < patch_netlink.go.diff
```
* Create a patch file `patch_binary.go.diff` with the following contents:
```diff
--- vendor/github.com/elastic/go-libaudit/rule/binary.go.ori    2018-10-24 12:12:53.813738000 +0000
+++ vendor/github.com/elastic/go-libaudit/rule/binary.go        2018-10-24 12:14:17.858406000 +0000
@@ -5,6 +5,7 @@
        "encoding/binary"
        "io"

+       "github.com/elastic/go-libaudit"
        "github.com/pkg/errors"
 )

@@ -13,7 +14,7 @@
        maxFields          = 64 // AUDIT_MAX_FIELDS
 )

-var endianness = binary.LittleEndian
+var endianness = libaudit.GetEndian()

 // WireFormat is the binary representation of a rule as used to exchange rules
 // (commands) with the kernel.
```
Apply patch using below command:
```
patch --ignore-whitespace vendor/github.com/elastic/go-libaudit/rule/binary.go < patch_binary.go.diff
```
* Create new file `$GOPATH/src/github.com/elastic/beats/vendor/github.com/elastic/go-libaudit/endian.go` with below code:
```
package libaudit

 import (
        "encoding/binary"
        "unsafe"
)
 func GetEndian() binary.ByteOrder {
        var i int32 = 0x1
        v := (*[4]byte)(unsafe.Pointer(&i))
        if v[0] == 0 {
                return binary.BigEndian
        } else {
                return binary.LittleEndian
        }
}
```

##### Step 4.2 : Apply below patches to fix error `TimeoutError: Timeout waiting for 'cond' to be true. Waited 5 seconds.` with filebeat service

* Create a patch file `patch_test_harvester.py.diff` with the following contents:
```diff
--- filebeat/tests/system/test_harvester.py
+++ filebeat/tests/system/test_harvester.py
@@ -794,12 +794,12 @@ class Test(BaseTest):

         logfile = self.working_dir + "/log/test.log"

-        with io.open(logfile, 'w', encoding="utf-16") as file:
+        with io.open(logfile, 'w', encoding="utf-16le") as file:
             file.write(u'hello world1')
             file.write(u"\n")
-        with io.open(logfile, 'a', encoding="utf-16") as file:
+        with io.open(logfile, 'a', encoding="utf-16le") as file:
             file.write(u"\U00012345=Ra")
-        with io.open(logfile, 'a', encoding="utf-16") as file:
+        with io.open(logfile, 'a', encoding="utf-16le") as file:
             file.write(u"\n")
             file.write(u"hello world2")
             file.write(u"\n")
```
Apply patch using below command:
```
patch --ignore-whitespace filebeat/tests/system/test_harvester.py < patch_test_harvester.py.diff
```

##### Step 4.3 : Apply below patches to fix incorrect hash error with auditbeat service

* Create a patch file `patch_xxhash_safe.go.diff` with the following contents:
```diff
--- vendor/github.com/OneOfOne/xxhash/xxhash_safe.go
+++ vendor/github.com/OneOfOne/xxhash/xxhash_safe.go
@@ -1,4 +1,4 @@
-// +build appengine safe ppc64le ppc64be mipsle mips
+// +build appengine safe ppc64le ppc64be mipsle mips s390x

 package xxhash
```
Apply patch using below command:
```
patch --ignore-whitespace vendor/github.com/OneOfOne/xxhash/xxhash_safe.go < patch_xxhash_safe.go.diff
```

* Create a patch file `patch_xxhash_unsafe.go.diff` with the following contents:
```diff
--- vendor/github.com/OneOfOne/xxhash/xxhash_unsafe.go
+++ vendor/github.com/OneOfOne/xxhash/xxhash_unsafe.go
@@ -4,6 +4,7 @@
 // +build !mipsle
 // +build !ppc64be
 // +build !mips
+// +build !s390x

 package xxhash
```
Apply patch using below command:
```
patch --ignore-whitespace vendor/github.com/OneOfOne/xxhash/xxhash_unsafe.go < patch_xxhash_unsafe.go.diff
```

##### Step 4.4 : Install mage build dependency as such below.
  ```bash
  cd $GOPATH
  go get -u -d github.com/magefile/mage
  cd $GOPATH/src/github.com/magefile/mage
  go run bootstrap.go
  export PATH=$PATH:$GOPATH/bin
  ```

##### Step 4.5 : To compile, test and generate configuration files for a particular Beat use the commands as shown below.
  ```bash
  cd $GOPATH/src/github.com/elastic/beats/<beat_name>
  make
  make update 
  make unit
  make system-tests
  ```
  * adding to usr/bin
  ```
    sudo cp "./<beat_name>" /usr/bin/
  ```

For example, for Packetbeat:
   ```bash
   cd $GOPATH/src/github.com/elastic/beats/packetbeat
   make
   make update 
   make unit
   make system-tests
   ```
   * adding Packetbeat to usr/bin
   ```bash
    sudo cp "./packetbeat" /usr/bin/
   ```
_**Note:**_ 
  * We are skipping integration-test as it uses dockerfiles and docker images specific to x86.

  * Unit test failures with traceback containing internal/syscall/unix.GetRandom
Although primarly seen on RHEL systems, executing a beat or generating unittests will block indefinitely.  The issue occurs when the system doesn't have enough entropy and `/dev/random` will block until it does.  The entropy available should be between 3000 and 3200.  To check execute `cat /proc/sys/kernel/random/entropy_avail`.  To improve entropy you can run rngd:
  ```bash
     sudo yum install -y rng-tools
     service rngd start
     chkconfig rngd on
  ```

  * auditbeat TestRecursiveSubdirPermissions unit test failure
TestRecursiveSubdirPermissions will rely on correct permissions for correctness.  Ensure to run as a regular user (not root) and follow instructions in STEP 3.1.

##### Step 4.6 : Revert to system python and check if yum is working (RHEL (7.4, 7.5, 7.6))
  ```bash
  sudo /usr/sbin/update-alternatives --install /usr/bin/python python /usr/bin/python2.7 15
  sudo /usr/sbin/update-alternatives --display python
  yum info python
  ```

### Step 5 : To start individual Beats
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

_**Note:**_ Above command cannot be used for libbeat.
	  
  If you get an error like `CRIT Exiting: error loading config file: config file ("<beat_name>.yml") must be owned by the beat user (uid=0) or root`, either change the owner of the yml file to root user 

  ```bash
   sudo chown root <beat_name>.yml
   sudo ./<beat_name> -e -c <beat_name>.yml -d "publish"
  ```
	
  or disable strict permission and ownership check from commandline
  
  ```bash
   sudo ./<beat_name> -strict.perms=false -e -c <beat_name>.yml -d "publish"
  ```
  
### Reference:
https://github.com/elastic/beats/blob/6.6/CONTRIBUTING.md
https://www.elastic.co/guide/en/beats/auditbeat/6.6/running-on-docker.html