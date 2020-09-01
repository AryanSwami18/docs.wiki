# Building InfluxDB

Below version of [InfluxDB](https://www.influxdata.com/get-influxdb/) is available in respective distributions at the time of creation of these build instructions:

*   Ubuntu 18.04 have `1.1.1`
*   Ubuntu 20.04 have `1.6.4`


The DRAFT instructions provided below specify the steps to build InfluxDB version 1.8.2 on Linux on IBM Z for the following distributions:
*   RHEL (7.6, 7.7, 7.8, 8.1, 8.2)
*   SLES (12 SP5, 15 SP1, 15 SP2)
*   Ubuntu (18.04, 20.04)

_**General Notes:**_
*   _When following the steps below please use a standard permission user unless otherwise specified._
*   _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

### Building and Installing InfluxDB

#### Step 1: Build using script

If you want to build InfluxDB using manual steps, go to Step 2.

Use the following commands to build InfluxDB using the build script. Please make sure you have `wget` installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/InfluxDB/1.8.2/build_influxdb.sh
# Build InfluxDB
bash build_influxdb.sh   [Provide -t option for executing build with tests]
```

In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

#### Step 2: Install the Dependencies
```bash
export SOURCE_ROOT=/<source_root>/
```

*   RHEL (7.6, 7.7, 7.8, 8.1, 8.2)
    ```bash
    sudo yum install -y git gcc wget tar patch
    ```

*   SLES (12 SP5, 15 SP1, 15 SP2)
    ```bash
    sudo zypper install -y git gcc gcc-c++ wget tar gzip patch
    ```

*   Ubuntu (18.04, 20.04)
    ```bash
    sudo apt-get install -y git gcc g++ wget tar patch
    ```

*   Install Go 1.13.14
    ```bash
    wget https://storage.googleapis.com/golang/go1.13.14.linux-s390x.tar.gz
    sudo tar -C /usr/local -xzf go1.13.14.linux-s390x.tar.gz
    export PATH=/usr/local/go/bin:$PATH
    export PATH=$(go env GOPATH)/bin:$PATH

    # RHEL/SLES only
    sudo ln /usr/bin/gcc /usr/bin/s390x-linux-gnu-gcc
    ```

#### Step 3: Build and install InfluxDB

*   Download source code
    ```bash
    cd $SOURCE_ROOT
    export GO111MODULE=on
    git clone https://github.com/influxdata/influxdb.git
    cd influxdb
    git checkout v1.8.2
    ```

*   Create a patch file `patch_functions.diff` with the following contents:
    ```diff
    @@ -1433,10 +1433,10 @@

     // Using the recursive relations compute the next values
     func (r *FloatHoltWintersReducer) next(alpha, beta, gamma, phi, phiH, yT, lTp, bTp, sTm, sTmh float64) (yTh, lT, bT, sT float64) {
    -       lT = alpha*(yT/sTm) + (1-alpha)*(lTp+phi*bTp)
    -       bT = beta*(lT-lTp) + (1-beta)*phi*bTp
    -       sT = gamma*(yT/(lTp+phi*bTp)) + (1-gamma)*sTm
    -       yTh = (lT + phiH*bT) * sTmh
    +       lT = float64(alpha*(yT/sTm)) + float64((1-alpha)*(lTp+phi*bTp))
    +       bT = float64(beta*(lT-lTp)) + float64((1-beta)*phi*bTp)
    +       sT = float64(gamma*(yT/(lTp+phi*bTp))) + float64((1-gamma)*sTm)
    +       yTh = float64((lT + phiH*bT) * sTmh)
            return
     }

    ```

*   Build and install InfluxDB
    ```bash
    patch --ignore-whitespace query/functions.go < patch_functions.diff
    go clean ./...
    go build ./...
    go install -ldflags="-X main.version=v1.8.2" ./...
    influx -version
    ```

#### Step 4: Test (optional)
```bash
cd $SOURCE_ROOT/influxdb
go test ./...
```

#### References:
https://github.com/influxdata/influxdb/blob/1.8/CONTRIBUTING.md#build-and-test

https://docs.influxdata.com/influxdb/v1.8/introduction/getting-started/
