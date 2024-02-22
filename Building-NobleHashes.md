# Building noble-hashes

The instructions provided below specify the steps to install [noble-hashes](https://github.com/paulmillr/noble-hashes) 1.3.3 on Linux on IBM Z for following distributions:

* RHEL (8.6, 8.8, 8.9, 9.0, 9.2, 9.3)
* SLES (12 SP5, 15 SP5)
* Ubuntu (20.04, 22.04, 23.10)

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Build and Install noble-hashes

### 1) Build using script

If you want to build noble-hashes using manual steps, go to STEP 2.

Use the following commands to build noble-hashes using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/NobleHashes). Please make sure you have wget installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/NobleHashes/1.3.3/build_noble-hashes.sh

# Build noble-hashes
bash build_noble-hashes.sh
```

In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

### 2) Install build dependencies

```bash
export SOURCE_ROOT=/<source_root>/
```

* RHEL (8.6, 8.8, 8.9)

  ```bash
  sudo yum install -y tar xz wget curl git
  ```

* RHEL (9.0, 9.2, 9.3)

  ```bash
  sudo yum install -y --allowerasing tar xz wget curl git
  ```

* SLES 15 SP5

  ```bash
  sudo zypper install -y tar xz wget curl git
  ```

* SLES 12 SP5

  ```bash
  sudo zypper install -y nodejs18 npm18 tar xz wget curl git
  ```

* Ubuntu (20.04, 22.04, 23.10)

  ```bash
  sudo apt-get update
  sudo apt-get install -y tar xz-utils wget curl git
  ```

### 3) Install Nodejs (not required for SLES 12 SP5)

```bash
cd "${SOURCE_ROOT}"
export NODE_JS_VERSION="20.11.0"
sudo mkdir -p /usr/local/lib/nodejs
wget https://nodejs.org/dist/v${NODE_JS_VERSION}/node-v${NODE_JS_VERSION}-linux-s390x.tar.xz
sudo tar xf node-v${NODE_JS_VERSION}-linux-s390x.tar.xz -C /usr/local/lib/nodejs
export PATH=/usr/local/lib/nodejs/node-v${NODE_JS_VERSION}-linux-s390x/bin:$PATH
rm node-v${NODE_JS_VERSION}-linux-s390x.tar.xz
```

### 4) Build noble-hashes

* Download noble-hashes

  ```bash
  cd "${SOURCE_ROOT}"
  git clone https://github.com/paulmillr/noble-hashes.git
  cd noble-hashes
  git checkout 1.3.3
  ```

* Apply source code patch

  ```bash
  curl -sSL "https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/NobleHashes/1.3.3/patch/noble-hashes.patch" | git apply -
  ```

* Build noble-hashes

  ```bash
  npm install
  npm run build
  ```

### 5) Test (Optional)

```bash
cd "${SOURCE_ROOT}"/noble-hashes
npm run test
```

All tests should pass.

## References

* https://paulmillr.com/noble
* https://github.com/paulmillr/noble-hashes
