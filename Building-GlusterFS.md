# Building GlusterFS

Following versions of GlusterFS are available in respective distributions at the time of creation of these build instructions:

* RHEL (8.10, 9.4, 9.6) have `6.0`
* SLES 15 SP6 has `9.3`
* Ubuntu 22.04 has `10.1`
* Ubuntu 24.04 has `11.1`

The instructions provided below specify the steps to build or install [GlusterFS](https://www.gluster.org) 11.1 on Linux on IBM Z for following distributions:

* RHEL (8.10, 9.4, 9.6)
* SLES 15 SP6

_**Note**: For Ubuntu (22.04, 24.04), please refer to this [link](https://docs.gluster.org/en/latest/Install-Guide/Install/) to install GlusterFS from the community GlusterFS PPA (`ppa:gluster/glusterfs-11`)._

## _**General Notes:**_

* _When following the steps below please use a super user unless otherwise specified_
* _A directory `/<source root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it_

## 1. Build and Install GlusterFS

### 1.1. Build using script

If you want to build GlusterFS using manual steps, go to Step 1.2.

Use the following commands to build GlusterFS using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/GlusterFS). Please make sure you have wget installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/GlusterFS/11.1/build_glusterfs.sh
# Build GlusterFS
bash build_glusterfs.sh    [Provide -h option to check usage,  -t for executing build with tests]
```

If the build completes successfully, go to STEP 3. In case of error, check `logs` for more details or go to STEP 1.2 to follow manual build steps.

### 1.2. Install the dependencies

* Set environment variables:

  ```bash
  export SOURCE_ROOT=/<source_root>/
  export PREFIX=/usr/local
  export PATCH_URL=https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/GlusterFS/11.1/patch
  
  PATH=${PREFIX}/bin:${PREFIX}/sbin${PATH:+:${PATH}}
  export PATH
  
  PKG_CONFIG_PATH=${PREFIX}/lib/pkgconfig:${PREFIX}/lib64/pkgconfig${PKG_CONFIG_PATH:+:${PKG_CONFIG_PATH}}
  export PKG_CONFIG_PATH
  
  LD_LIBRARY_PATH=${PREFIX}/lib:${PREFIX}/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
  export LD_LIBRARY_PATH
  
  LD_RUN_PATH=${PREFIX}/lib:${PREFIX}/lib64${LD_RUN_PATH:+:${LD_RUN_PATH}}
  export LD_RUN_PATH
  ```
* RHEL 8.10

  ```bash
  yum install -y curl autoconf automake bison dos2unix flex fuse-devel glib2-devel libacl-devel libaio-devel libattr-devel libcurl-devel libibverbs-devel librdmacm-devel libtirpc-devel libuuid-devel libtool libxml2-devel make openssl-devel pkgconfig xz-devel  python3-devel python3-netifaces  readline-devel rpm-build sqlite-devel systemtap-sdt-devel tar git lvm2-devel python3-paste-deploy python3-simplejson python3-sphinx python3-webob python3-pyxattr userspace-rcu-devel rpcgen liburing-devel gperf gperftools-devel
  ```

* RHEL (9.4, 9.6)

  ```bash
  yum install -y curl autoconf automake bison dos2unix flex fuse-devel glib2-devel libacl-devel libaio-devel libattr-devel libcurl-devel libibverbs-devel librdmacm-devel libtirpc-devel libuuid-devel libtool libxml2-devel make openssl-devel pkgconfig xz-devel  python3-devel python3-netifaces  readline-devel rpm-build sqlite-devel systemtap-sdt-devel tar git lvm2-devel python3-paste-deploy python3-simplejson python3-sphinx python3-webob python3-pyxattr userspace-rcu-devel rpcgen liburing-devel gperf gperftools-devel iproute
  ```

* SLES 15 SP6

  ```bash
  zypper install -y curl autoconf automake bison cmake flex fuse-devel gcc-c++ git-core glib2-devel libacl-devel libaio-devel librdmacm1 libtool liburcu-devel libuuid-devel libxml2-devel lvm2 make pkg-config python3 python3-xattr rdma-core-devel readline-devel openssl-devel zlib-devel which gawk dmraid popt-devel gperftools-devel gperf gperftools libtirpc-devel rpcgen liburing-devel util-linux hostname iproute util-linux-systemd keyutils-devel
  ```   

### 1.3. Build and install dependencies
* #### Install GCC 11
    * RHEL 8.10
      ```bash
      yum install -y gcc-toolset-11-gcc-c++
      scl enable gcc-toolset-11 bash
      ```

### 1.4. Download, Configure and Build GlusterFS


  ```bash
  cd $SOURCE_ROOT
  git clone https://github.com/gluster/glusterfs
  cd glusterfs
  git checkout v11.1
  curl -sSL $PATCH_URL/GFS_RH9.patch | git apply ##For RHEL 9.x
  ./autogen.sh
  ./configure --enable-gnfs  ##For RHEL 8.x, 9.x and SLES 15.x
  make 
  make install
  ```
_**Note**_ : _If `git clone` fails with SSL certificate issue, execute `git config --global http.sslVerify false` command and then do `git clone`._

## 2. Run the test cases (optional)

### 2.1. Install the testing dependencies

* RHEL (8.10, 9.4, 9.6)
  ```
  yum install -y dbench perl-Test-Harness yajl net-tools psmisc nfs-utils xfsprogs attr procps-ng gdb python3
  pip3 install prettytable
  ```

* SLES 15 SP6
  ```
  zypper install -y wget acl attr bc bind-utils gdb libxml2-tools net-tools-deprecated nfs-utils psmisc thin-provisioning-tools vim xfsprogs python3-PrettyTable libselinux-devel selinux-tools popt-devel libyajl2 libyajl-devel sysvinit-tools 
  pip3 install prettytable
  wget https://ftp.lysator.liu.se/pub/opensuse/ports/aarch64/distribution/leap/15.4/repo/oss/s390x/yajl-2.1.0-2.12.s390x.rpm
  rpm -ivh yajl-2.1.0-2.12.s390x.rpm
  ```

* Link pstack command (For SLES only)
    
  ```bash
  ln -sf `which gstack` /usr/bin/pstack
  ```

* Build DBENCH (For SLES only)

  ```bash
  cd $SOURCE_ROOT
  git clone https://github.com/sahlberg/dbench
  cd dbench
  git checkout caa52d347171f96eef5f8c2d6ab04a9152eaf113
  ./autogen.sh
  ./configure --datadir=/usr/local/share/doc/loadfiles/
  make
  make install
  ```
  
### 2.2. Run tests

* Apply patches 

  The following patch fixes the test case `./tests/00-geo-rep/00-georep-verify-non-root-setup.t` (For RHEL 8.x and SLES only) 
  ```
  cd $SOURCE_ROOT/glusterfs
  curl -sSL $PATCH_URL/test.patch | git apply 
  
  ## For RHEL 8.x
  ln -s /usr/local/lib/libgfchangelog.so.0 /lib64/libgfchangelog.so
  ldconfig /usr/local/lib
  ldconfig /usr/local/lib64
  ```
  
  The following patch fixes the test case `./tests/00-geo-rep/00-georep-verify-non-root-setup.t` (For RHEL 9.x) 
  ```
  cd $SOURCE_ROOT/glusterfs
  ln -s /usr/local/lib/libgfchangelog.so.0 /lib64/libgfchangelog.so
  ldconfig /usr/local/lib
  ldconfig /usr/local/lib64
  ```
  
  The following patch fixes the test cases `./tests/bugs/shard/bug-1468483.t` and `./tests/bugs/shard/bug-1251824.t` (For SLES only)
  ```
  cd $SOURCE_ROOT/glusterfs
  curl -sSL $PATCH_URL/test-sles.patch | git apply 
  ```
* Run the test cases:

  ```bash
  cd $SOURCE_ROOT/glusterfs
  ./run-tests.sh
  ```
_**Note:**_

* The following test cases fail on s390x and x86_64 both:

   * For RHEL
    
     * `./tests/basic/afr/split-brain-favorite-child-policy-client-side-healing.t`
     * `./tests/basic/afr/client-side-heal.t`
     * `./tests/basic/afr/ta-read.t`
     * `./tests/features/mandatory-lock-forced.t`
     * `./tests/00-geo-rep/00-georep-verify-non-root-setup.t`
     * `./tests/00-geo-rep/00-georep-verify-setup.t`
     * `./tests/00-geo-rep/01-georep-glusterd-tests.t`
     * `./tests/00-geo-rep/bug-1600145.t`
     * `./tests/00-geo-rep/georep-basic-dr-rsync-arbiter.t`
     * `./tests/00-geo-rep/georep-basic-dr-rsync.t`
     * `./tests/00-geo-rep/georep-basic-dr-tarssh-arbiter.t`
     * `./tests/00-geo-rep/georep-basic-dr-tarssh.t`
     * `./tests/00-geo-rep/georep-basic-rsync-ec.t`
     * `./tests/00-geo-rep/georep-basic-tarssh-ec.t`
     * `./tests/00-geo-rep/georep-config-upgrade.t`
     * `./tests/00-geo-rep/georep-stderr-hang.t`
   
   * For SLES
     
     * `./tests/basic/afr/arbiter-statfs.t`
     * `./tests/basic/op_errnos.t`
     * `./tests/basic/open-fd-snap-delete.t`
     * `./tests/basic/uss.t`
     * `./tests/basic/volume-snapshot-clone.t`
     * `./tests/basic/volume-snapshot-xml.t`
     * `./tests/basic/volume-snapshot.t`
     * `./tests/bugs/changelog/bug-1225542.t`
     * `./tests/bugs/cli/bug-1353156-get-state-cli-validations.t`
     * `./tests/bugs/distribute/bug-1099890.t`
     * `./tests/bugs/gfapi/bug-1447266/bug-1447266.t`
     * `./tests/bugs/glusterd/brick-order-check-add-brick.t`
     * `./tests/bugs/glusterd/bug-1091935-brick-order-check-from-cli-to-glusterd.t`
     * `./tests/bugs/glusterd/bug-1595320.t`
     * `./tests/bugs/glusterd/bug-948729/bug-948729-force.t`
     * `./tests/bugs/glusterd/bug-948729/bug-948729-mode-script.t`
     * `./tests/bugs/glusterd/bug-948729/bug-948729.t`
     * `./tests/bugs/glusterd/df-results-post-replace-brick-operations.t`
     * `./tests/bugs/glusterd/snapshot-operations.t`
     * `./tests/bugs/posix/bug-1651445.t`
     * `./tests/bugs/replicate/bug-1586020-mark-dirty-for-entry-txn-on-quorum-failure.t`
     * `./tests/bugs/replicate/bug-1728770-pass-xattrs.t`
     * `./tests/bugs/replicate/issue-1254-prioritize-enospc.t`
     * `./tests/bugs/snapshot/bug-1045333.t`
     * `./tests/bugs/snapshot/bug-1049834.t`
     * `./tests/bugs/snapshot/bug-1087203.t`
     * `./tests/bugs/snapshot/bug-1109770.t`
     * `./tests/bugs/snapshot/bug-1109889.t`
     * `./tests/bugs/snapshot/bug-1112613.t`
     * `./tests/bugs/snapshot/bug-1113975.t`
     * `./tests/bugs/snapshot/bug-1155042-dont-display-deactivated-snapshots.t`
     * `./tests/bugs/snapshot/bug-1157991.t`
     * `./tests/bugs/snapshot/bug-1162462.t`
     * `./tests/bugs/snapshot/bug-1162498.t`
     * `./tests/bugs/snapshot/bug-1166197.t`
     * `./tests/bugs/snapshot/bug-1168875.t`
     * `./tests/bugs/snapshot/bug-1202436-calculate-quota-cksum-during-snap-restore.t`
     * `./tests/bugs/snapshot/bug-1227646.t`
     * `./tests/bugs/snapshot/bug-1232430.t`
     * `./tests/bugs/snapshot/bug-1250387.t`
     * `./tests/bugs/snapshot/bug-1275616.t`
     * `./tests/bugs/snapshot/bug-1279327.t`
     * `./tests/bugs/snapshot/bug-1322772-real-path-fix-for-snapshot.t`
     * `./tests/bugs/snapshot/bug-1399598-uss-with-ssl.t`
     * `./tests/bugs/snapshot/bug-1512451-snapshot-creation-failed-after-brick-reset.t`
     * `./tests/bugs/snapshot/bug-1597662.t`
     * `./tests/bugs/snapshot/bug-1618004-fix-memory-corruption-in-snap-import.t`

* The following test cases are passing on master branch:

  * For RHEL
    
    * `./tests/bugs/glusterd/bug-1699339.t`

  * For SLES
    
     * `./tests/basic/afr/client-side-heal.t`
     * `./tests/basic/afr/split-brain-favorite-child-policy-client-side-healing.t`
     * `./tests/basic/afr/ta-read.t`
     * `./tests/basic/distribute/file-create.t`
     * `./tests/basic/posix/shared-statfs.t`
     * `./tests/basic/posix/zero-fill-enospace.t`
     * `./tests/bugs/fuse/bug-858488-min-free-disk.t`
     * `./tests/bugs/glusterd/brick-mux-validation-in-cluster.t`
     * `./tests/bugs/glusterd/bug-1699339.t`
     * `./tests/bugs/replicate/bug-1561129-enospc.t`
     * `./tests/features/mandatory-lock-forced.t`
     * `./tests/features/weighted-rebalance.t`

## 3. Run the GlusterFS Daemon (Optional)

```bash
glusterd
```
Similar logs should be output in `/var/log/glusterfs/glusterd.log`:

```bash
[2025-10-03 08:18:46.343505 +0000] I [MSGID: 100030] [glusterfsd.c:2874:main] 0-glusterd: Started running version [{arg=glusterd}, {version=11.1}, {cmdlinestr=glusterd}]

```

## 4. Test the GlusterFS volume (Optional)

Refer to [Documentation](https://docs.gluster.org/en/latest/Quick-Start-Guide/Quickstart/) for instructions.

## References

- <https://www.gluster.org>
- <https://github.com/gluster/glusterfs>
- <http://docs.gluster.org/en/latest/Developer-guide/Building-GlusterFS>
