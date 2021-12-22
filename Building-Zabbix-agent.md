# Building Zabbix agent

Below versions of Zabbix agent are available in respective distributions at the time of creation of these build instructions:

*   Ubuntu 18.04 has `3.0.12`
*   Ubuntu 20.04 has `4.0.17`
*   Ubuntu 21.04 has `5.0.8`
*   Ubuntu 21.10 has `5.0.8`
*   RHEL 8.x has `4.0.29`
*   SLES 12-SP5 has `4.0.12`
*   SLES 15-SP2 and 15-SP3 has `3.0.31`

The instructions provided below specify the steps to build Zabbix agent version 5.0.17 on Linux on IBM Z for following distributions:
*    RHEL (7.8, 7.9, 8.2, 8.4)
*    SLES (12 SP5, 15 SP2, 15 SP3)
*    Ubuntu (18.04, 20.04, 21.04, 21.10)


_**General Notes:**_ 	 

* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Build using script

If you want to build zabbix agent using manual steps, go to STEP 2.

Use the following commands to build zabbix agent using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Zabbix). Please make sure you have wget installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Zabbix/5.0.17/build_zabbixagent.sh

# Build zabbix agent
bash build_zabbixagent.sh
```
If the build completes successfully, Zabbix agent is started. In case of error, check `Note` at the end of this recipe or `logs` for more details or go to STEP 2 to follow manual build steps.

## Step 2: Install dependencies

  ```bash
  export SOURCE_ROOT=/<source_root>/
  ```

* RHEL (7.8, 7.9, 8.4)
  
  ```
  sudo yum install -y tar wget make gcc pcre-devel
  ```

* RHEL (8.2)
  
  ```
  sudo yum install -y tar wget make gcc-8.3.1-5.1.el8 pcre-devel
  ```

* SLES (12 SP5, 15 SP2, 15 SP3)

  ```
  sudo zypper install -y tar wget make gcc awk pcre-devel
  ```    

* Ubuntu (18.04, 20.04, 21.04, 21.10)

  ```
  sudo apt-get update
  sudo apt-get -y install tar wget make gcc libpcre3-dev
  ```  

## Step 3: Download and install Zabbix agent  

 * Download Zabbix agent

    ```
     cd $SOURCE_ROOT
     wget https://cdn.zabbix.com/zabbix/sources/stable/5.0/zabbix-5.0.17.tar.gz
     tar -xzf zabbix-5.0.17.tar.gz
    ```

 * Install Zabbix agent

    ```
     cd $SOURCE_ROOT/zabbix-5.0.17
     ./configure --enable-agent
     make
     sudo make install
    ```


## Step 4: Post installation steps

* Create a 'zabbix' user required to start Zabbix agent daemon

    ```
     sudo groupadd zabbix
     sudo useradd -g zabbix zabbix
    ```

* Edit Zabbix agent configuration file `/usr/local/etc/zabbix_agentd.conf`

* Add Zabbix server IP address beside `Server=` and enter server hostname beside `Hostname=`

* Start Zabbix agent  
    ```
     export PATH=$PATH:/usr/local/sbin/
     zabbix_agentd
    ```
_**Note:**_  If you get an error " cannot open "/tmp/zabbix_agentd.log" ", change file permissions of Zabbix agent log file using the command `sudo chmod 766 /tmp/zabbix_agentd.log` and start Zabbix agent again.

* Verify the installed Zabbix agent version with the following command:

    ```
     zabbix_get -s <host_ip> -k "agent.version"
    ```

#### Reference:
- https://www.zabbix.com/documentation/5.0/manual/installation
