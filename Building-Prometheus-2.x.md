# Building Prometheus

Below versions of Prometheus are available in respective distributions at the time of creation of these build instructions:   

* Ubuntu 18.04 has `2.1.0`

The instructions provided below specify the steps to build [Prometheus](https://prometheus.io/) version 2.4.3 on Linux on IBM Z for the following distributions:
*	RHEL (7.3, 7.4, 7.5)
*	SLES (12 SP3, 15)
*	Ubuntu (16.04, 18.04)


_**General Notes:**_   
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

#### 1) Build using script

If you want to build Prometheus using manual steps, go to STEP 2.
    
Use the following commands to build Prometheus using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Prometheus). Please make sure you have wget installed.
    
```
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Prometheus/build_prometheus.sh

# Build Prometheus, skipping test cases
bash build_prometheus.sh    [Provide -t option for executing build with tests]
```
If the build completes successfully, go to STEP 6. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.
	

#### 2) Install dependencies
* RHEL (7.3, 7.4, 7.5)
   ```
        sudo yum install -y make cmake gcc wget tar git  
   ```

* SLES (12 SP3, 15)
   ```
        sudo zypper install -y make cmake gcc gcc-c++ wget tar git    
   ```
* Ubuntu (16.04, 18.04)
   ```
        sudo apt-get update
        sudo apt-get install -y make cmake gcc g++ wget tar git curl golang-1.10
        export PATH=/usr/lib/go-1.10/bin:$PATH 
   ```

* Install Go (Only for RHEL and SLES) -- Instructions for building Go can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go). 

#### 3) Set environment variables   

   ```shell
      export GOPATH=/<source_root>/
      export PATH=$PATH:$GOPATH/bin 
   ```

#### 4) Download Prometheus code and build

   ```shell
      mkdir -p $GOPATH/src/github.com/prometheus
      cd $GOPATH/src/github.com/prometheus
      git clone https://github.com/prometheus/prometheus.git
      cd prometheus
      git checkout v2.4.3
      make build
      sudo cp $GOPATH/src/github.com/prometheus/prometheus/prometheus /usr/bin/
   ```
#### 5) Run tests (Optional)

Make below changes to the `Makefile.common`:
   ```diff
   @@ -75,7 +75,7 @@ common-test-short:
   .PHONY: common-test
   common-test:
           @echo ">> running all tests"
   -       $(GO) test -race $(pkgs)
   +       $(GO) test $(pkgs)
   
   .PHONY: common-format
   common-format:
   ```
   ```shell
      make test 
   ```   
		
#### 6) Configure and run Prometheus  

* Create a `prometheus.yml` config file with below content:

```shell
global:
  scrape_interval:     15s # By default, scrape targets every 15 seconds.

  # Attach these labels to any time series or alerts when communicating with
  # external systems (federation, remote storage, Alertmanager).
  external_labels:
    monitor: 'codelab-monitor'

# A scrape configuration containing exactly one endpoint to scrape:
# Here it's Prometheus itself.
scrape_configs:
  # The job name is added as a label `job=<job_name>` to any timeseries scraped from this config.
  - job_name: 'prometheus'

    # Override the global default and scrape targets from this job every 5 seconds.
    scrape_interval: 5s

    static_configs:
      - targets: ['localhost:9090']
```

* Start Prometheus:

        ./prometheus --config.file=prometheus.yml

* Access Prometheus on browser

        http://<ip_address>:9090


### References
* https://prometheus.io/docs/introduction/getting_started/
* https://github.com/prometheus/prometheus/