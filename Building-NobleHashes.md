# Building noble-hashes

The instructions provided below specify the steps to install [noble-hashes](https://github.com/paulmillr/noble-hashes) 1.5.0 on Linux on IBM Z for following distributions:

* RHEL (8.8, 8.10, 9.2, 9.4)
* SLES (12 SP5, 15 SP5, 15 SP6)
* Ubuntu (20.04, 22.04, 24.04)

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Install noble-hashes

### 1) Install build dependencies

```bash
export SOURCE_ROOT=/<source_root>/
```

* RHEL (8.8, 8.10, 9.2, 9.4)

  ```bash
  sudo yum install -y --allowerasing tar xz wget curl git nodejs npm
  ```

* SLES (12 SP5, 15 SP5)

  ```bash
  sudo zypper install -y nodejs18 npm18 tar xz wget curl git
  ```

* SLES 15 SP6

  ```bash
  sudo zypper install -y nodejs20 npm20 tar xz wget curl git
  ```

* Ubuntu (20.04, 22.04, 24.04)

  ```bash
  sudo apt-get update
  sudo apt-get install -y tar xz-utils wget curl git nodejs npm
  ```

### 2) Download noble-hashes

```bash
sudo npm install @noble/hashes
```

### 3) Verification(Optional)

```bash
npm show @noble/hashes version
```
The output should be similar to:
```bash
1.5.0
```

## References

* https://paulmillr.com/noble
* https://github.com/paulmillr/noble-hashes
