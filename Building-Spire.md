# Building SPIRE
The instructions provided below specify the steps to build [SPIRE](https://spiffe.io/) version 1.9.1 on Linux on IBM Z for the following distributions:
*   RHEL (7.8, 7.9, 8.6, 8.8, 8.9, 9.0, 9.2, 9.3)
*   SLES (12 SP5, 15 SP5)
*   Ubuntu (20.04, 22.04, 23.10)

_**General Notes:**_
*   _When following the steps below please use a standard permission user unless otherwise specified._
*   _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Build using script

If you want to build SPIRE using manual steps, go to Step 2.

Use the following commands to build SPIRE using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Spire). Please make sure you have `wget` installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Spire/1.9.1/build_spire.sh
# Build SPIRE
bash build_spire.sh   [Provide -t option for executing build with tests]
```

In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

## Step 2: Install Dependencies
```bash
export SOURCE_ROOT=/<source_root>/
export PATCH_URL="https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Spire/1.9.1/patch/spire.patch"
```

*   RHEL (7.8, 7.9)
    ```bash
    sudo yum install -y curl wget git make gcc openssl-devel openssl 
    ```

*   RHEL (8.6, 8.8, 8.9)
    ```bash
    sudo yum install -y curl wget git make gcc openssl-devel 
    ```

*   RHEL (9.0, 9.2, 9.3)
    ```bash
    sudo yum install --allowerasing -y curl wget git make gcc openssl-deve 
    ```
    
*   SLES (12 SP5, 15 SP5)
    ```bash
    sudo zypper install -y curl wget git-core make gcc openssl-devel which tar gzip awk
    ```


*   Ubuntu (20.04, 22.04, 23.10)
    ```bash
    sudo apt-get update
    sudo apt-get install -y curl wget git make gcc libssl-dev
    ```
    
## Step 3: Build and Install SPIRE
```bash
cd $SOURCE_ROOT
git clone https://github.com/spiffe/spire.git
cd spire/
git checkout v1.9.1
wget -O spire.patch $PATCH_URL/spire.patch
git apply spire.patch
make
```

_**Notes:**_
- Above command generates `spire-server`, `spire-agent` and `oidc-discovery-provider` binaries under `$SOURCE_ROOT/spire/bin` folder. 
- Follow instructions provided [here](https://spiffe.io/docs/latest/try/getting-started-linux-macos-x/#starting-the-spire-server) to get SPIRE running.


## Step 4: Run Unit Tests (Optional)
```bash
cd $SOURCE_ROOT/spire
make test
```

## References:
- https://spiffe.io/docs/latest/try/getting-started-linux-macos-x
- https://spiffe.io/docs/latest/spire-about/
