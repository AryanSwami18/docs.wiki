# Building Alertmanager

Below versions of Alertmanager are available in respective distributions at the time of creation of these build instructions:
*    Ubuntu (17.10, 18.04) has `0.6.2`

The instructions provided below specify the steps to build [Alertmanager](https://github.com/prometheus/alertmanager)   version 0.14.0 on Linux on IBM Z for following distributions:  

*    RHEL (7.3, 7.4)
*    SLES (12 SP2, 12 SP3)
*    Ubuntu (16.04, 17.10, 18.04)

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._


### Step 1: Install dependencies

*    RHEL (7.3, 7.4)

     ```
     sudo yum install -y git make curl glibc-static
     ```

*    SLES (12 SP2, 12 SP3)

     ```
     sudo zypper install -y git make curl
     ```
    
*    Ubuntu (16.04, 17.10, 18.04)

     ```
     sudo apt-get update
     sudo apt-get install build-essential libc6-dev git make golang-1.9 curl
     export PATH=/usr/lib/go-1.9/bin:$PATH 
     ```

* Go ( Only for RHEL and SLES )
  -- Instructions for building Go can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go)


### Step 2: Build Alertmanager

```
export GOPATH=/<source_root>/
mkdir -p $GOPATH/src/github.com/prometheus
cd $GOPATH/src/github.com/prometheus
git clone https://github.com/prometheus/alertmanager.git
cd alertmanager/
git checkout v0.14.0
make build
```
The `make build` command will create binaries for `alertmanager` and `amtool` in folder `$GOPATH/src/github.com/prometheus/alertmanager`.

### Step 3: Start Alertmanager
```
cd $GOPATH/src/github.com/prometheus/alertmanager
./alertmanager --config.file=<your_file>
```
_**Note:** After starting Alertmanager, direct your web browser to the Alertmanager Console at `http://<HOST_IP>:<PORT>/`._

### Step 4: Testing (Optional)

```
cd $GOPATH/src/github.com/prometheus/alertmanager
make test
```
_**Note:** There are few test case failures which are intermittent and may pass on multiple run._

### References:
  [Alertmanager Source Code](https://github.com/prometheus/alertmanager)  
