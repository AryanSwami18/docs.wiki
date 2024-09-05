# Building Sysdig

Below versions of Sysdig are available in respective distributions at the time of creation of these build instructions:
* Ubuntu 20.04 has `0.26.4`
* Ubuntu 22.04 has `0.27.1`
* Ubuntu 24.04 has `0.36.0`

The instructions provided below specify the steps to build [Sysdig](https://sysdig.com/) version 0.38.1 on Linux on IBM Z for following distributions:
*    RHEL (8.8, 8.10, 9.2, 9.4)
*    Ubuntu (20.04, 22.04, 24.04)

_**General Notes:**_
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Build using script

If you want to build Sysdig using manual steps, go to step 2.

Use the following commands to build Sysdig using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Sysdig). Please make sure you have wget installed.

```
wget https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Sysdig/0.38.1/build_sysdig.sh

# Run bash build_sysdig.sh 
bash build_sysdig.sh  [Provide -t option for executing build with tests] 
```	
In case of error, check logs for more details or go to Step 2 to follow manual build steps.

## Step 2: Install dependencies
```sh
export SOURCE_ROOT=/<source_root>/
```

  * RHEL (8.8, 8.10, 9.2, 9.4)
    ```sh
    sudo yum install -y wget tar patch gcc gcc-c++ git bpftool clang cmake pkg-config elfutils-libelf-devel kernel-devel kmod llvm perl
    ```

  * Ubuntu (20.04)
    ```sh
    sudo apt-get update
    sudo apt-get install -y git g++ linux-headers-generic cmake libelf-dev pkg-config kmod patch wget
    ```
  * Ubuntu (22.04, 24.04)
    ```sh
    sudo apt-get update
    sudo apt-get install -y git g++ linux-headers-generic cmake libelf-dev pkg-config kmod g++-11 clang llvm wget zlib1g patch wget
    sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-11 11
    sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-11 11
    ```
   
  * Install clang-14 and llvm-14 (For Ubuntu-20.04 only)
    ```sh
    cd $SOURCE_ROOT
    sudo apt-get update 
    sudo apt install -y lsb-release wget software-properties-common gnupg
    wget https://apt.llvm.org/llvm.sh
    sed -i 's,add-apt-repository "${REPO_NAME}",add-apt-repository "${REPO_NAME}" -y,g' llvm.sh
    chmod +x llvm.sh
    sudo ./llvm.sh 14
    rm ./llvm.sh
   
    export CC=clang-14
    export CXX=clang++-14
    sudo ln -sf /usr/bin/clang-14 /usr/bin/clang
    sudo ln -sf /usr/bin/clang++-14 /usr/bin/clang++
    sudo update-alternatives --install /usr/bin/llvm-config llvm-config /usr/bin/llvm-config-14 200
    sudo update-alternatives --install /usr/bin/llvm-strip  llvm-strip  /usr/bin/llvm-strip-14 200 
    ```

  * Create link for kernel build if does not exist: 
    ##### For Rhel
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

  * Install bpftool (For Ubuntu only)
    ```sh
    cd $SOURCE_ROOT
    git clone --recurse-submodules https://github.com/libbpf/bpftool.git
    cd bpftool && cd src
    CLANG=Nope make   #For Ubuntu 20.04
    make              #For Ubuntu 22.04, 24.04
    sudo make install
    ```

_Some features uses "skeletons" (feature-clang-bpf-co-re compilation option) which require kernel 5.15 or more recent, to compile bpftool, hence CLANG-flag is set to CLANG=Nope while compiling for Kernel versions < 5.15. Refer to [this](https://github.com/libbpf/bpftool/releases/tag/v7.2.0#:~:text=Some%20features%20requiring%20the%20use%20of%20%E2%80%9Cskeletons%E2%80%9D%20(feature%2Dclang%2Dbpf%2Dco%2Dre%20compilation%20option)%20require%20kernel%205.15%20or%20more%20recent%2C%20with%20CONFIG_PERF_EVENTS%20set%2C%20to%20compile%20bpftool)._    
    
## Step 3: Download source code
```sh
cd $SOURCE_ROOT
git clone https://github.com/draios/sysdig.git
cd sysdig
git checkout 0.38.1
mkdir build
```

## Step 4: Configure, build and install Sysdig
### Step 4.1: Configure
```sh
cd $SOURCE_ROOT/sysdig/build
cmake -DCREATE_TEST_TARGETS=ON -DUSE_BUNDLED_DEPS=ON -DSYSDIG_VERSION=0.38.1 ..
```

### Step 4.2: Build Sysdig
```sh
cd $SOURCE_ROOT/sysdig/build
make
sudo make install
```

## Step 5: Insert Sysdig driver module
```sh
#Unload any existing module
sudo rmmod scap || true

#Insert Sysdig kernel module
cd $SOURCE_ROOT/sysdig/build/driver/
sudo insmod scap.ko
```

## Step 6: Testing (Optional) 
* Some test cases may fail due to big-endian architecture of s390x. Apply patch - 
```sh
cd $SOURCE_ROOT/sysdig/build/falcosecurity-libs-repo/falcosecurity-libs-prefix/src/falcosecurity-libs
wget https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Sysdig/0.38.1/patch/sysdig.patch
patch -p1 < sysdig.patch
rm -f sysdig.patch
```
* To run the whole unit test suite
```sh
cd $SOURCE_ROOT/sysdig/build/
make run-unit-test-libsinsp
```
All the test cases should pass.

## Step 7: Validate installation (optional)

* Validate Sysdig's version
    ```sh
    sysdig --version
    ```
  The output should be:
     ```sh
    sysdig version 0.38.1
    ```

* Validate sysdig and csysdig binaries
  ```sh
  sudo /usr/local/bin/sysdig
  sudo /usr/local/bin/csysdig
  ```

_**Note:**_
* _Refer to [this](https://github.com/draios/sysdig/wiki/How-to-Install-Sysdig-for-Linux#user-content-use-sysdig-as-non-root) for more information on running Sysdig as a non-root user._

## Reference:
- http://www.sysdig.com/
- https://github.com/draios/sysdig
- https://github.com/draios/sysdig/wiki/How-to-Install-Sysdig-from-the-Source-Code
