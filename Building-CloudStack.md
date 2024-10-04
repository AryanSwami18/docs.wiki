# Building Apache CloudStack

## Building Apache CloudStack
The instructions provided below specify the steps to build [Apache CloudStack](https://cloudstack.apache.org/) version 4.19.1.1 on Linux on IBM Z for the following distributions:
- RHEL (8.8, 8.10, 9.2, 9.4)

_**General Notes:**_
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

We currently support only KVM hypervisor on Apache CloudStack for Linux on IBM Z.

_**Note:** Apache CloudStack(4.19.1.1) was verified with management-server, agent, UI and KVM(4.18.0-553.22.1) running on RHEL(8.10) at the time of creation of these instructions_

### 1. Build using script
If you want to build Apache CloudStack using manual steps, go to STEP 2.

Use the following commands to build Apache CloudStack using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/cloudstack). Please make sure you have wget installed.
```
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/cloudstack/4.19.1.1/build_cloudstack.sh

# Build Apache CloudStack
bash build_cloudsatck.sh [The script will use the distro provided Python version (i.e., Python 3.6.8 on RHEL 8.10 and Python 3.10 on RHEL 9).]
```
In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

### 2. Install Dependencies
```
export SOURCE_ROOT=/<source_root>/
export NVM_DIR="$SOURCE_ROOT/.nvm"
export LIBVIRT_PATCH_URL="https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/libvirt-java/0.5.3/patch/"
export PATCH_URL="https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/cloudstack/4.19.1.1/patch/"
```
#### 2.1. Install Basic Dependencies
- RHEL (8.8, 8.10, 9.2, 9.4)
    ```
    sudo yum groupinstall -y "Development Tools"
    sudo yum install -y git python3 python3-pip java-11-openjdk-devel maven genisoimage mysql mysql-server createrepo
    sudo yum install -y nfs-utils qemu-img ipmitool python3-devel python3-libvirt libvirt perl qemu-kvm
    sudo yum install -y rng-tools dhcp-server httpd syslinux-tftpboot tftp-server libffi-devel ant curl chkconfig
    ```

#### 2.2. Install Nodejs 12
```
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.4/install.sh | bash

[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
# Install and use Node.js version 12
nvm install 12
nvm use 12
sudo yum -y install nodejs 
```

#### 2.3. Install Java
- With OpenJDK 11
    - RHEL (8.8, 8.10, 9.2, 9.4)
      ```
      sudo yum -y install java-11-openjdk-devel
      ```

#### 2.4. Set JAVA_HOME and PATH
```
export JAVA_HOME=<Path to Java>
export PATH=$JAVA_HOME/bin:$PATH
```

#### 2.5 Set Java Conf
```
CONF_FILE="/etc/java/java.conf"
if grep -q "^JAVA_HOME=" "$CONF_FILE"; then
    echo "JAVA_HOME entry already exists in $CONF_FILE"
else
    echo "JAVA_HOME='$JAVA_HOME'" | sudo tee -a "$CONF_FILE" > /dev/null
    echo "JAVA_HOME has been added to $CONF_FILE"
fi
```
_**Note:**_ Revert the JAVA_HOME in java.conf once installation is done

#### 2.6. Install Maven
- RHEL (8.8, 8.10, 9.2, 9.4)
    ```
    sudo yum -y install maven
    
    sudo update-alternatives --install /usr/bin/java java $JAVA_HOME/bin/java 40
    sudo update-alternatives --set java $JAVA_HOME/bin/java
    
    sudo update-alternatives --install /usr/bin/javac javac $JAVA_HOME/bin/javac 40
    sudo update-alternatives --set javac $JAVA_HOME/bin/javac
  
    java -version
    javac -version
    ```

#### 2.7. Build and Install libvirt-java
```
mkdir -p /${SOURCE_ROOT}/.m2/repository/org/libvirt/libvirt/0.5.3/
cd $SOURCE_ROOT

git clone -b v0.5.3 https://github.com/libvirt/libvirt-java.git
cd libvirt-java
curl -sSL $LIBVIRT_PATCH_URL/libvirt_0_5_3_java_s390x.patch | git apply -
sudo bash autobuild.sh
sudo cp -f target/libvirt-0.5.3.jar /${SOURCE_ROOT}/.m2/repository/org/libvirt/libvirt/0.5.3/
```

### 3. Build and Install
```
cd $SOURCE_ROOT
git clone -b 4.19.1.1 https://github.com/apache/cloudstack.git
cd cloudstack
curl -sSL $PATCH_URL/master.patch | git apply -
cd packaging/
replace_line_in_file() {
    if [[ ! -f "$1" ]]; then
        echo "Error: File '$1' not found!"
        return 1
    fi

    sed -i.bak "/$2/c\\$3" "$1"
    if [[ $? -eq 0 ]]; then
        echo "Line replaced successfully in $1."
        rm -f "$1.bak"
    else
        echo "Error: Failed to replace the line in $1."
    fi
}

# RHEL 8
replacement_line='cd ui && sudo rm -rf /${SOURCE_ROOT}/cloudstack/dist/rpmbuild/BUILD/cloudstack-4.19.1.1/ui/node_modules && npm install --force && NODE_OPTIONS="--max-old-space-size=4096" npm run build && cd ..'
# RHEL 9
replacement_line='cd ui && sudo rm -rf /${SOURCE_ROOT}/cloudstack/dist/rpmbuild/BUILD/cloudstack-4.19.1.1/ui/node_modules && npm install --force && NODE_OPTIONS="--max-old-space-size=4096 --openssl-legacy-provider" npm run build && cd ..'

replace_line_in_file "centos8/cloud.spec" "cd ui && npm install && npm run build && cd .." "$replacement_line"

sudo ./package.sh -d centos8

cd ../dist/rpmbuild/RPMS/s390x/
```
- Host Machine
    ```
    sudo rpm -i cloudstack-common-4.19.1.1-1.s390x.rpm cloudstack-agent-4.19.1.1-1.s390x.rpm
    ```
- Management Server
    ```
    sudo rpm -i cloudstack-common-4.19.1.1-1.s390x.rpm cloudstack-management-4.19.1.1-1.s390x.rpm cloudstack-ui-4.19.1.1-1.s390x.rpm cloudstack-usage-4.19.1.1-1.s390x.rpm
    ```

_**Note:**_ Apache CloudStack build is resource intensive and will take time to build

## 4. Verification (optional)
#### 4.1. Version check
```
version=$(echo "$(rpm -qa cloudstack-agent*)" | grep -oP '\d+\.\d+\.\d+\.\d+')
if [ "$version" == "4.19.1.1" ]; then
    printf -- "CloudStack ${version} Successfully Installed .\n"
fi
```
#### 4.2 Setup

_**Notes:**_
* _Follow this [quick installation guide](https://docs.cloudstack.apache.org/en/latest/quickinstallationguide/qig.html) for setup_
* _Make sure sql server is setup before installation of `cloudstack-management`_
* _Once installed check status of `cloudstack-management` using `systemctl status cloudstack-management`_
* _Verify UI on `<management-server-ip:8080>` login and add `Host Machine` in `Hosts`_

## 5. SystemVM Image Setup

#### 5.1. Create a VM on KVM Hypervisor
```
# Create disk image
cd $SOURCE_ROOT
qemu-img create -f qcow2 <systemvm-image-name.img> 20G

# wget -q https://cdimage.debian.org/mirror/cdimage/archive/11.10.0/s390x/iso-cd/debian-11.10.0-s390x-netinst.iso 
wget -q <s390x-based-image.iso>

virt-install --name=<systemvm-template-name> --ram=2048 --vcpus=2 --disk path=<systemvm-image-name.img>,size=20 --os-type=linux --os-variant=<os-variant> --network bridge=<bridge-name> --console pty,target_type=serial --location <s390x-based-image.iso> --import
```
#### 5.2. Copy Tools and SystemVM
```
virsh console <systemvm-template-name>
# login as root
scp -r <user>@<host-ip>:/path-to-cloudstack-repo-home/tools .
scp -r <user>@<host-ip>:/path-to-cloudstack-repo-home/systemvm .
```
#### 5.3. Configure SystemVM
```
cd tools/appliance/systemvmtemplate/scripts
chmod +x build_s390x_systemvm.sh
./build_s390x_systemvm.sh
exit
```
#### 5.4. Convert Image
```
virsh shutdowm <systemvm-template-name>
cd <image-path>
qemu-img convert -O qcow2 <systemvm-image-name.img> /<output-path>/<systemvm-template-name.qcow2>
```

_**Notes:**_
* _Output `.qcow2` file is system vm template for s390x and can be registered on `CloudStack UI > Images > Templates`_
* _Follow the steps mentioned under KVM in this [link](https://docs.cloudstack.apache.org/en/latest/installguide/management-server/_systemvm.html#prepare-the-system-vm-template) to configure this template as default systemvm template_
* _For creating Guest Templates go through this [link](https://docs.cloudstack.apache.org/en/latest/adminguide/templates.html#creating-templates-overview)_
## 6. Cleanup
```
rm -rf $SOURCE_ROOT/libvirt-java
rm -rf $SOURCE_ROOT/rpmbuild
```

## References:
- https://cloudstack.apache.org/
- https://docs.cloudstack.apache.org/en/latest/quickinstallationguide/qig.html
- https://cwiki.apache.org/confluence/display/CLOUDSTACK/Marvin+-+Testing+with+Python#MarvinTestingwithPython-Installation
- https://github.com/libvirt/libvirt-java
