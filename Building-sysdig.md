# Building Sysdig

Below versions of Sysdig are available in respective distributions at the time of creation of these build instructions:
* Ubuntu 22.04 has `0.27.1`
* Ubuntu 24.04 has `0.36.0`

The instructions provided below specify the steps to build [Sysdig](https://sysdig.com/) version 0.41.4 on Linux on IBM Z for following distributions:
*    RHEL (8.10, 9.4, 9.6, 9.7, 10.0)
*    SLES 15 SP7
*    Ubuntu (22.04, 24.04)

_**General Notes:**_
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## 1. Build using script

If you want to build Sysdig using manual steps, go to step 2.

Use the following commands to build Sysdig using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Sysdig). Please make sure you have wget installed.

```
wget https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Sysdig/0.41.4/build_sysdig.sh

# Run bash build_sysdig.sh 
bash build_sysdig.sh  [Provide -t option for executing build with tests] 
```	
In case of error, check logs for more details or go to Step 2 to follow manual build steps.

## 2. Install dependencies
```sh
export SOURCE_ROOT=/<source_root>/
export PATCH_URL="https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Sysdig/0.41.4/patch/"
```

### 2.1.  Install Basic Dependencies
  * RHEL (8.10, 9.4, 9.6, 9.7)
    ```sh
    sudo yum install -y wget tar patch gcc gcc-c++ git bpftool clang pkg-config elfutils-libelf-devel kernel-devel kmod llvm perl libstdc++-static
    ```

  * RHEL (10.0)
    ```sh
    sudo yum install -y wget tar patch gcc gcc-c++ git bpftool clang cmake pkg-config elfutils-libelf-devel kernel-devel kmod llvm perl libstdc++-static
    ```

  * SLES 15 SP7
    ```sh
    udo zypper refresh GCC_Compilers
    sudo zypper install -y curl wget tar patch git gcc gcc-c++ gcc14 gcc14-c++ zlib-devel libelf-devel pkg-config kmod openssl-devel kernel-default-devel cmake llvm clang bpftool

    sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-7 70
    sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-7 70
    sudo update-alternatives --set gcc /usr/bin/gcc-7
    sudo update-alternatives --set g++ /usr/bin/g++-7
    ```

  * Ubuntu (22.04, 24.04)
    ```sh
    sudo apt-get update
    sudo apt-get install curl wget tar patch git g++ gcc g++-11 zlib1g clang llvm linux-headers-generic cmake libelf-dev pkg-config kmod libssl-dev
    sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-11 11
    sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-11 11
    ```

  * Create link for kernel build if does not exist: 
    ##### For RHEL
    ```
    sudo mkdir -p /lib/modules/$(uname -r)
    version=$(sudo yum info kernel-devel | grep Version | awk 'NR==1{print $3}')
    release=$(sudo yum info kernel-devel | grep Release | awk 'NR==1{print $3}')
    echo $version-$release.s390x
    if [ ! -e "/lib/modules/$(uname -r)/build" ]; then
        sudo ln -s "/usr/src/kernels/$version-$release.s390x" "/lib/modules/$(uname -r)/build"
    fi
    ```
    ##### For Ubuntu
    ```
    sudo mkdir -p /lib/modules/$(uname -r)
    version=$(ls /usr/src/ | grep generic | tail -1)
    if [ ! -e "/lib/modules/$(uname -r)/build" ]; then
        sudo ln -s /usr/src/$version /lib/modules/$(uname -r)/build
    fi
    ```
### 2.2.  Install bpftool (For Ubuntu only)
```sh
cd $SOURCE_ROOT
git clone --recurse-submodules https://github.com/libbpf/bpftool.git
cd bpftool && cd src
make
sudo make install
```

### 2.3.  Install CMake from source (For RHEL 8.10, RHEL 9.x and Ubuntu 22.04 only)
```sh
cd $SOURCE_ROOT
wget -q https://cmake.org/files/v3.28/cmake-3.28.3.tar.gz
tar -xf cmake-3.28.3.tar.gz
cd cmake-3.28.3
./bootstrap
make -j"$(nproc)"
sudo make install
hash -r
cmake --version
```

### 2.4.  Build container plugin
```sh
GO_VERSION="1.25.0"
PLUGINS_VERSION="0.6.0"

# Install GO
cd $SOURCE_ROOT
wget -q https://go.dev/dl/go"${GO_VERSION}".linux-s390x.tar.gz
chmod ugo+r go"$GO_VERSION".linux-s390x.tar.gz
sudo tar -C /usr/local -xzf go"$GO_VERSION".linux-s390x.tar.gz
sudo ln -sf /usr/local/go/bin/go /usr/bin/
sudo ln -sf /usr/local/go/bin/gofmt /usr/bin/
export GOPATH=$SOURCE_ROOT
export PATH=$GOPATH/bin:$PATH
export CC=$(which gcc)
export CXX=$(which g++)
go version

cd $SOURCE_ROOT
git clone --depth 1 -b plugins/container/v${PLUGINS_VERSION} https://github.com/falcosecurity/plugins.git
cd plugins/plugins/container

# For SLES 15 SP7 only
make CC=/usr/bin/gcc-14 CXX=/usr/bin/g++-14 libcontainer.so

# For all other distros
make libcontainer.so

tar zcf $SOURCE_ROOT/container-${PLUGINS_VERSION}-linux-s390x.tar.gz libcontainer.so
```

## 3. Build and Install
### 3.1.  Download source code and patch
```sh
cd $SOURCE_ROOT
git clone -b 0.41.4 https://github.com/draios/sysdig.git
cd sysdig

wget -O $SOURCE_ROOT/container_plugin_cmake.patch $PATCH_URL/container_plugin_cmake.patch
sed -i "s#SOURCE_ROOT_PATH#$SOURCE_ROOT#g" $SOURCE_ROOT/container_plugin_cmake.patch
git apply $SOURCE_ROOT/container_plugin_cmake.patch

mkdir build
```

### 3.2. Configure

  * RHEL 8.10
    ```sh
    cd $SOURCE_ROOT/sysdig/build
    cmake -DCREATE_TEST_TARGETS=ON -DUSE_BUNDLED_DEPS=ON -DBUILD_SYSDIG_MODERN_BPF=OFF -DSYSDIG_VERSION=0.41.4 ..
    ```

  * RHEL (9.4, 9.6, 9.7, 10.0)
    ```sh
    cd $SOURCE_ROOT/sysdig/build
    cmake -DCREATE_TEST_TARGETS=ON -DUSE_BUNDLED_DEPS=ON -DSYSDIG_VERSION=0.41.4 ..
    ```

  * SLES 15 SP7
    ```sh
    cd $SOURCE_ROOT/sysdig/build
    cmake -DCMAKE_C_COMPILER=/usr/bin/gcc-14 -DCMAKE_CXX_COMPILER=/usr/bin/g++-14 -DCREATE_TEST_TARGETS=ON -DUSE_BUNDLED_DEPS=ON -DSYSDIG_VERSION=0.41.4 ..
    ```

  * Ubuntu (22.04, 24.04)
    ```sh
    cd $SOURCE_ROOT/sysdig/build

    cmake -DCREATE_TEST_TARGETS=ON -DUSE_BUNDLED_DEPS=ON -DSYSDIG_VERSION=0.41.4 ..
    ```

### 3.3. Build Sysdig
```sh
cd $SOURCE_ROOT/sysdig/build
make
sudo make install
```
## 4. Testing (Optional)

* To run the whole unit test suite
```sh
cd $SOURCE_ROOT/sysdig/build/
make run-unit-test-libsinsp
```
All the test cases should pass.

## 6. Insert Sysdig driver module
```sh
#Unload any existing module
sudo rmmod scap || true

#Insert Sysdig kernel module
cd $SOURCE_ROOT/sysdig/build/driver/
sudo insmod scap.ko
```

## 7. Validate installation (optional)

* Validate Sysdig's version
    ```sh
    sysdig --version
    ```
  The output should be:
     ```sh
    sysdig version 0.41.4
    ```

* Validate sysdig and csysdig binaries
  ```sh
  sudo /usr/local/bin/sysdig
  sudo /usr/local/bin/csysdig
  ```

_**Note:**_
* _Refer to [this](https://github.com/draios/sysdig/wiki/How-to-Install-Sysdig-for-Linux#user-content-use-sysdig-as-non-root) for more information on running Sysdig as a non-root user._

## References:
- http://www.sysdig.com/
- https://github.com/draios/sysdig
- https://github.com/draios/sysdig/wiki/How-to-Install-Sysdig-from-the-Source-Code
