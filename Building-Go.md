# Building Go

_**Note**_: These instructions are no longer maintained. Please refer [here](https://www.ibm.com/community/z/open-source-software/) for latest information.

Below versions of Go are available in respective distributions at the time of creation of these build instructions:
* RHEL (7.8, 7.9) have `1.9.4`
* RHEL (8.4, 8.6, 9.0) have `1.17.12`
* SLES (15 SP3, 15 SP4) have `1.18.5`
* Ubuntu 18.04 has `1.13.8`
* Ubuntu 20.04 has `1.16.2`
* Ubuntu 22.04 has `1.18.1`

[Go](https://go.dev/) can be installed on Linux on IBM Z in any of following distributions:
*    RHEL (7.8, 7.9, 8.4, 8.6, 9.0)
*    SLES (12 SP5, 15 SP3, 15 SP4)
*    Ubuntu (18.04, 20.04, 22.04)

_**General Notes:**_
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

_**Note:** Go v1.18.4 was verified at the time of creation of these instructions_
### 1) Build using script

If you want to build Go using manual steps, go to STEP 2.

Use the following commands to build Go using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Go). Please make sure you have wget installed.

```
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Go/1.18.4/build_go.sh

# Build Go
bash build_go.sh # Provide -v <package_version> option for building specific version of Go
```

If the build completes successfully, go to STEP 3. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

### 2) Install Go

Latest version of Go can be installed by following the instructions outlined at https://golang.org/doc/install

* **For everyone's use**

  Download the archive and extract it into `/usr/local`.

  For SLES or RHEL perform below mentioned step. ``cd`` to the directory where gcc is installed, usually ``/usr/bin``, then execute

   ```shell
   sudo ln gcc s390x-linux-gnu-gcc
   ```
  This step is not necessary on Ubuntu as the link is already created.

* **For private use**

  Download the archive and extract it into `/<source_root>/`. Redirect the `GOROOT` environment variable to `/<source_root>/go`:
   ```shell
   export GOROOT=/<source_root>/go
   ```
 
  Add `Go` to `/usr/bin/`
   ```shell
   sudo cp <source_root>/go/bin/go /usr/bin/
   sudo cp <source_root>/go/bin/gofmt /usr/bin/
   export CC=gcc
   ```

* **Docker image**

  A docker image of the latest version of Go for Linux on IBM Z can be obtained by executing this docker command:
   ```shell
   docker pull golang
   ```

### 3) Verify installation

   ```shell
   go version
   ```

### References:
- https://golang.org/
- https://hub.docker.com/_/golang/
