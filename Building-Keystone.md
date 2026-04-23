# Building Keystone

Below versions of Keystone are available in respective distributions at the time of creation of these build instructions:

* Ubuntu 22.04 has `21.0.1`
* Ubuntu 24.04 has `25.0.0`
* Ubuntu 25.10 has `28.0.0`

The instructions provided below specify the steps to build [Keystone](https://docs.openstack.org/keystone/latest/) latest version on Linux on IBM Z for following distributions:

* RHEL (8.10, 9.4, 9.6, 9.7, 10.0, 10.1)
* SLES (15 SP7, 16.0)
* Ubuntu (22.04, 24.04, 25.10)

_**General notes:**_

* When following the steps below please use a standard permission user unless otherwise specified

_**Note**:_ 
* _Keystone(v29.0.0) was verified at the time of creation of these instructions_

## 1. Build using script

If you want to build and install Keystone using manual steps, go to step 2.

Use the following commands to build Keystone using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Keystone). Please make sure you have wget installed.

```bash
wget https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Keystone/29.0.0/build_keystone.sh

# Run bash build_keystone.sh -h to see all available options
bash build_keystone.sh
```

## 2. Install the dependencies

```bash
export PACKAGE_NAME="keystone"
export PACKAGE_VERSION="29.0.0"
export SOURCE_ROOT="$(pwd)"
export PATH="$HOME/.local/bin:$PATH"
```

* RHEL
  
  ```bash
  sudo dnf install -y python3.12 python3.12-pip python3.12-devel gcc gcc-c++ make rust cargo openssl-devel libffi-devel
  ```

* SLES

  ```bash
  sudo zypper -n in python313 python313-devel python313-pip gcc gcc-c++ make cmake git wget gawk libopenssl-devel libffi-devel rust cargo
  ```

* Ubuntu

   ```bash
  sudo apt update && sudo apt-get install -y python3-pip python3-dev wget curl rustc cargo librust-openssl-dev
  sudo apt-get remove -y --ignore-missing python3-bcrypt
  ```

## 3. Configure Libexpat (For SLES)

* Clone, Build and Install 

    ```bash
  local SRC_DIR="${SRC_DIR:-$HOME/src}"
  local REPO_DIR="$SRC_DIR/libexpat"
  local BUILD_DIR="$REPO_DIR/expat/build"

  mkdir -p "$SRC_DIR" && cd "$SRC_DIR"
  git clone https://github.com/libexpat/libexpat.git "$REPO_DIR"
  rm -rf "$BUILD_DIR" && mkdir -p "$BUILD_DIR" && cd "$BUILD_DIR"
  cmake .. \
    -DCMAKE_INSTALL_PREFIX=/usr/local \
    -DEXPAT_BUILD_TESTS=OFF \
    -DEXPAT_BUILD_EXAMPLES=OFF

  make -j"$(nproc)"
  sudo make install
  echo "/usr/local/lib64" | sudo tee /etc/ld.so.conf.d/00-local-expat.conf >/dev/null
  sudo /sbin/ldconfig || sudo /usr/sbin/ldconfig
   ```
  
## 4. Install additional python packages

* RHEL

  ```bash
  python3.12 -m pip install -U pip setuptools wheel
  python3.12 -m pip install keystone==${PACKAGE_VERSION} uwsgi python-openstackclient
  ```
* SLES

  ```bash
  python3.13 -m pip install -U pip setuptools wheel
  python3.13 -m pip install keystone==${PACKAGE_VERSION} uwsgi python-openstackclient
  ```
* Ubuntu
  
  ```bash
  sudo mkdir -p /opt/openstack
  sudo chown -R "$(whoami):$(id -gn)" /opt/openstack

  #Activate the python env
  python3 -m venv /opt/openstack/venv

  source /opt/openstack/venv/bin/activate

  pip install -U pip setuptools wheel
  pip install bcrypt==4.0.1 keystone==${PACKAGE_VERSION} python-openstackclient uwsgi

  deactivate

  echo "export PATH=/opt/openstack/venv/bin:\$PATH" | sudo tee /etc/profile.d/openstack-venv.sh >/dev/null

  export PATH="/opt/openstack/venv/bin:$PATH"
  ```

## 5. Verify Keystone installation

  
  ```bash
 keystone-manage --version
  ```
  

### References:
- https://docs.openstack.org/keystone/latest/
- https://docs.openstack.org/developer/keystone/installing.html
