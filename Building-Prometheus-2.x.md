# Building Prometheus

Below versions of Prometheus are available in respective distributions at the time of creation of these build instructions:   

* Ubuntu 18.04 has `2.1.0`
* Ubuntu 19.04 has `2.7.1`

_**General Notes:**_   
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

Prometheus binaries are available and can be downloaded from [here](https://prometheus.io/download/). Following are the dependencies to be installed.

* RHEL (7.4, 7.5, 7.6)
   ```
        sudo yum install -y wget tar 
   ```

* SLES (12 SP4, 15)
   ```
        sudo zypper install -y wget tar    
   ```
* Ubuntu (16.04, 18.04, 19.04)
   ```
        sudo apt-get update
        sudo apt-get install -y wget tar
   ```
* Install Go1.11 or greater

   ```  
        cd /<source_root>/
        wget https://dl.google.com/go/go1.11.4.linux-s390x.tar.gz
        sudo tar -C /usr/local -xzf  go1.11.4.linux-s390x.tar.gz
        export PATH=/usr/local/go/bin:$PATH
        go version
   ```

#### Run Prometheus 

   * Download and extract binary tar to /<source_root>/ and follow steps given below
   ```
        cd /<source_root>/prometheus-<version>.linux-s390x
        ./prometheus --config.file=prometheus.yml
   ```

   * Access Prometheus on browser

        http://<ip_address>:9090

### References
* https://prometheus.io/docs/introduction/getting_started/
* https://github.com/prometheus/prometheus/