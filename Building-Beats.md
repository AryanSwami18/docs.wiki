# Building Beats

The instructions provided below specify the steps to build Beats 6.2.4 on Linux on IBM Z for the following distributions:

* RHEL (7.3, 7.4, 7.5)
* SLES (12 SP2, 12 SP3) 
* Ubuntu (16.04, 18.04)

_**General Notes:**_  

* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._



### Step 1 : Install the Dependencies 

* RHEL (7.3, 7.4, 7.5)

    ```
    sudo yum install -y git make wget tar gcc libpcap libpcap-devel openssl openssl-devel which acl zlib-devel
    ```
	
	* Python 2.7.14
 
   Python >=2.7.9 is required for running tests. But upgrading Python on RHEL breaks system tools like yum. So we will install Python 2.7.14 from source in `/usr/local` and switch back to old python after running tests. Instructions for building Python can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Python-2.7.x).
   
   After installing Python in /usr/local, set the newly installed Python as default.
   
    ```
	export PATH=/usr/local/bin:$PATH
	sudo /usr/sbin/update-alternatives --install /usr/bin/python python /usr/local/bin/python 10
	sudo /usr/sbin/update-alternatives --display python
	python -V
    ```
	
    * Install pip

   ``` 
	wget https://bootstrap.pypa.io/get-pip.py
	sudo python get-pip.py
	rm get-pip.py
   ```` 	
   
* SLES (12 SP2, 12 SP3)

    ```
    sudo zypper install -y git awk make wget tar gcc libpcap libpcap-devel  python-setuptools git python-xml python python-devel python-cffi openssl-devel libffi-devel acl 
    ```  

* Ubuntu (16.04, 18.04)

    ```
    sudo apt-get update
    sudo apt-get install -y git make wget tar gcc python python-setuptools libcap-dev libpcap0.8-dev openssl libssh-dev python-openssl acl rsync golang-1.9 tzdata
    ```

* Install required Python modules (RHEL, SLES and Ubuntu)

   ``` 
   sudo python -m easy_install pip
   sudo python -m pip install appdirs pyparsing six packaging setuptools wheel PyYAML termcolor ordereddict nose-timer MarkupSafe virtualenv
   ``` 
  
* Install GO v1.9.2 (For RHEL/SLES)

   ```
   cd /<source_root>/
   wget https://storage.googleapis.com/golang/go1.9.2.linux-s390x.tar.gz
   chmod ugo+r go1.9.2.linux-s390x.tar.gz
   sudo tar -C /usr/local -xzf go1.9.2.linux-s390x.tar.gz
   export PATH=$PATH:/usr/local/go/bin
   cd /usr/bin
   sudo ln gcc s390x-linux-gnu-gcc
   go version
   ```	

### Step 2 : Get Beats source

#### Step 2.1 : Set default permissions
  ```
    export GOPATH=/<source_root>/
  ```
  
  The default permissions of files in the `GOPATH` directory should not have write access for `group` or `others`. Check default permissions using the below commands
  
  ```
    cd $GOPATH
	touch test && ls -la test && rm test
  ```
  
  If `group` or `others` have write access to this test file, then we have to change the default permissions using ACL. 
  ```
    setfacl -dm u::rwx,g::r,o::r $GOPATH
	cd $GOPATH
	touch test && ls -la test && rm test
  ```

  If you get an error like `setfacl: Operation not supported`. ACL might be disabled on your filesystem. To enable ACL refer the below links:

  https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/6/html/Storage_Administration_Guide/ch-acls.html (RHEL)

  https://help.ubuntu.com/community/FilePermissionsACLs (Ubuntu)

  https://www.suse.com/documentation/sles10/stor_admin/data/devmntopt.html (SLES)
  
  Please note that ACL cannot be enabled or modified from NFS client.
  
#### Step 2.2 : Download Beats Source 
  ```
    mkdir -p $GOPATH/src/github.com/elastic
    cd $GOPATH/src/github.com/elastic
    git clone https://github.com/elastic/beats.git
    cd beats
    git checkout v6.2.4
  ```

### Step 3 : Compile, test and generate configuration files for Beats
Currently there are 6 Beats for linux: filebeat, packetbeat, metricbeat, libbeat, heartbeat and auditbeat.

##### Step 3.1 : Set environment variable (For Ubuntu only)
```bash
export PATH=$PATH:/usr/lib/go-1.9/bin/
```

##### Step 3.2 : Do following changes to fix socket test of metricbeat

* Edit file  `$GOPATH/src/github.com/elastic/beats/vendor/github.com/elastic/gosigar/sys/linux/inetdiag.go`
  
    ```diff
    @@ -12,6 +12,7 @@
			"os"
			"syscall"
			"unsafe"
  +              "runtime"

			"github.com/pkg/errors"
	 )
	@@ -194,11 +195,19 @@
	 func serialize(msg syscall.NetlinkMessage) []byte {
			msg.Header.Len = uint32(syscall.SizeofNlMsghdr + len(msg.Data))
			b := make([]byte, msg.Header.Len)
	-       binary.LittleEndian.PutUint32(b[0:4], msg.Header.Len)
	-       binary.LittleEndian.PutUint16(b[4:6], msg.Header.Type)
	-       binary.LittleEndian.PutUint16(b[6:8], msg.Header.Flags)
	-       binary.LittleEndian.PutUint32(b[8:12], msg.Header.Seq)
	-       binary.LittleEndian.PutUint32(b[12:16], msg.Header.Pid)
	+        if ( runtime.GOARCH == "s390x" ) {
	+                binary.BigEndian.PutUint32(b[0:4], msg.Header.Len)
	+                binary.BigEndian.PutUint16(b[4:6], msg.Header.Type)
	+                binary.BigEndian.PutUint16(b[6:8], msg.Header.Flags)
	+                binary.BigEndian.PutUint32(b[8:12], msg.Header.Seq)
	+                binary.BigEndian.PutUint32(b[12:16], msg.Header.Pid)
	+        } else {
	+                binary.LittleEndian.PutUint32(b[0:4], msg.Header.Len)
	+                binary.LittleEndian.PutUint16(b[4:6], msg.Header.Type)
	+                binary.LittleEndian.PutUint16(b[6:8], msg.Header.Flags)
	+                binary.LittleEndian.PutUint32(b[8:12], msg.Header.Seq)
	+                binary.LittleEndian.PutUint32(b[12:16], msg.Header.Pid)
	+        }
			copy(b[16:], msg.Data)
			return b
	 }

     
	@@ -315,7 +324,12 @@
	 func ParseInetDiagMsg(b []byte) (*InetDiagMsg, error) {
			r := bytes.NewReader(b)
			inetDiagMsg := &InetDiagMsg{}
	-       err := binary.Read(r, binary.LittleEndian, inetDiagMsg)
	+        var err error
	+        if ( runtime.GOARCH == "s390x" ) {
	+                err = binary.Read(r, binary.BigEndian, inetDiagMsg)
	+        } else {
	+                err = binary.Read(r, binary.LittleEndian, inetDiagMsg)
	+        }
			if err != nil {
					return nil, errors.Wrap(err, "failed to unmarshal inet_diag_msg")
			}
     ```

##### Step 3.3 : Do following changes to fix test failure of auditbeat
	 
* Edit file  `$GOPATH/src/github.com/elastic/beats/auditbeat/module/auditd/config_linux_test.go`
	
    ```diff
    @@ -14,7 +14,7 @@
    -w /etc/passwd -p wa -k auth

    -  -a always,exit -F arch=b64 -S execve -k exec`
    +  -a always,exit -F arch=s390x || arch=b64 -S execve -k exec`

	    config, err := parseConfig(t, data)
        if err != nil {
		
    @@ -26,7 +26,7 @@ 
            }
		    assert.EqualValues(t, []string{
		            "-w /etc/passwd -p wa -k auth",
    -               "-a always,exit -F arch=b64 -S execve -k exec",
    +               "-a always,exit -F arch=s390x || arch=b64 -S execve -k exec",
	        }, commands(rules))
    }

    @@ -35,7 +35,7 @@ 
 
    -x bad -F flag
    -a always,exit -w /etc/passwd
    -  -a always,exit -F arch=b64 -S fake -k exec`
    +  -a always,exit -F arch=s390x || arch=b64 -S fake -k exec`

    		_, err := parseConfig(t, data)
    		if err == nil {
    ```
##### Step 3.4 : Do following changes to fix error `failed to get audit status: failed to get audit status ack` with auditbeat service
	 
* Edit file  `$GOPATH/src/github.com/elastic/beats/vendor/github.com/elastic/go-libaudit/audit.go`
	
    ```diff
    @@ -29,7 +29,9 @@ import (
    
            "github.com/elastic/go-libaudit/auparse"
     )
    -
    +var (
    +       byteOrder = GetEndian()
    +)
     const (
            // AuditMessageMaxLength is the maximum length of an audit message (data
            // portion of a NetlinkMessage).
    @@ -488,7 +490,7 @@ func parseNetlinkAuditMessage(buf []byte) ([]syscall.NetlinkMessage, error) {
    
            r := bytes.NewReader(buf)
            m := syscall.NetlinkMessage{}
    -       if err := binary.Read(r, binary.LittleEndian, &m.Header); err != nil {
    +       if err := binary.Read(r, byteOrder, &m.Header); err != nil {
                    return nil, err
            }
            m.Data = buf[syscall.NLMSG_HDRLEN:]
    @@ -533,7 +535,7 @@ type AuditStatus struct {
     func (s AuditStatus) toWireFormat() []byte {
            buf := bytes.NewBuffer(make([]byte, sizeofAuditStatus))
            buf.Reset()
    -       if err := binary.Write(buf, binary.LittleEndian, s); err != nil {
    +       if err := binary.Write(buf, byteOrder , s); err != nil {
                    // This never returns an error.
                    panic(err)
            }
    @@ -568,7 +570,7 @@ func (s *AuditStatus) fromWireFormat(buf []byte) error {
                            return nil
                    }
    
    -               if err := binary.Read(r, binary.LittleEndian, f); err != nil {
    +               if err := binary.Read(r, byteOrder, f); err != nil {
                            return err
                    }
            }
    ```
* Edit file  `$GOPATH/src/github.com/elastic/beats/vendor/github.com/elastic/go-libaudit/netlink.go`
	
    ```diff
    @@ -17,7 +17,6 @@
     package libaudit
    
     import (
    -       "encoding/binary"
            "fmt"
            "io"
            "os"
    @@ -139,11 +138,11 @@ func (c *NetlinkClient) Send(msg syscall.NetlinkMessage) (uint32, error) {
     func serialize(msg syscall.NetlinkMessage) []byte {
            msg.Header.Len = uint32(syscall.SizeofNlMsghdr + len(msg.Data))
            b := make([]byte, msg.Header.Len)
    -       binary.LittleEndian.PutUint32(b[0:4], msg.Header.Len)
    -       binary.LittleEndian.PutUint16(b[4:6], msg.Header.Type)
    -       binary.LittleEndian.PutUint16(b[6:8], msg.Header.Flags)
    -       binary.LittleEndian.PutUint32(b[8:12], msg.Header.Seq)
    -       binary.LittleEndian.PutUint32(b[12:16], msg.Header.Pid)
    +        byteOrder.PutUint32(b[0:4], msg.Header.Len)
    +        byteOrder.PutUint16(b[4:6], msg.Header.Type)
    +        byteOrder.PutUint16(b[6:8], msg.Header.Flags)
    +        byteOrder.PutUint32(b[8:12], msg.Header.Seq)
    +        byteOrder.PutUint32(b[12:16], msg.Header.Pid)
            copy(b[16:], msg.Data)
            return b
     }
    @@ -202,7 +201,7 @@ func (c *NetlinkClient) Close() error {
     // describing the problem will be returned.
     func ParseNetlinkError(netlinkData []byte) error {
            if len(netlinkData) >= 4 {
    -               errno := -binary.LittleEndian.Uint32(netlinkData[:4])
    +               errno := -GetEndian().Uint32(netlinkData[:4])
                    if errno == 0 {
                            return nil
                    }
    ```
* Edit file  `$GOPATH/src/github.com/elastic/beats/vendor/github.com/elastic/go-libaudit/rule/binary.go`
	
    ```diff
    @@ -4,7 +4,7 @@ import (
        "bytes"
        "encoding/binary"
        "io"
    -
    +        "github.com/elastic/go-libaudit"
            "github.com/pkg/errors"
     )
    
    @@ -13,7 +13,7 @@ const (
            maxFields          = 64 // AUDIT_MAX_FIELDS
     )
    
    -var endianness = binary.LittleEndian
    +var endianness = libaudit.GetEndian()
    ```
* create new file `$GOPATH/src/github.com/elastic/beats/vendor/github.com/elastic/go-libaudit/endian.go` with below code
	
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
	
##### Step 3.5 : To compile, test and generate configuration files for a particular Beat use the commands as shown below.

  ```
  cd $GOPATH/src/github.com/elastic/beats/<beat_name>
  make
  make update 
  make unit
  make system-tests
  ```
For example, for Packetbeat:
   ```
   cd $GOPATH/src/github.com/elastic/beats/packetbeat
   make
   make update 
   make unit
   make system-tests
   ```
   
_**Note:**_ 

  * We are skipping integration-test as it uses dockerfiles and docker images specific to x86.
  * Following failures are observed for metricbeat and auditbeat, respectively:
    * test_process
    * test_start_stop

  The above failures are also observed on Intel x86 and can be ignored.


##### Step 3.6 : Revert to system python and check if yum is working (RHEL (7.3,7.4,7.5))

 ```
sudo /usr/sbin/update-alternatives --install /usr/bin/python python /usr/bin/python2.7 15
sudo /usr/sbin/update-alternatives --display python
yum info python
```

### Step 4 : To start individual Beats
To run a Beat use the command as shown below. 
  ```
  cd $GOPATH/src/github.com/elastic/beats/<beat_name>
  sudo ./<beat_name> -e -c <beat_name>.yml -d "publish" 
  ```
For example, for Packetbeat:
  ```
  cd $GOPATH/src/github.com/elastic/beats/packetbeat
  sudo ./packetbeat -e -c packetbeat.yml -d "publish"
  ```

_**Note:**_ Above command cannot be used for libbeat.
	
  
  If you get an error like `CRIT Exiting: error loading config file: config file ("<beat_name>.yml") must be owned by the beat user (uid=0) or root`, either change the owner of the yml file to root user 

  ```
   sudo chown root <beat_name>.yml
   sudo ./<beat_name> -e -c <beat_name>.yml -d "publish"
  ```
	
  or disable strict permission and ownership check from commandline
  
  ```
   sudo ./<beat_name> -strict.perms=false -e -c <beat_name>.yml -d "publish"
  ```
 
  
### Reference:
https://github.com/elastic/beats/blob/v6.2.4/CONTRIBUTING.md
https://www.elastic.co/guide/en/beats/auditbeat/6.2/running-on-docker.html