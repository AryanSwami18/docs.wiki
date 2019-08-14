# Building Zabbix agent

Below versions of Zabbix agent are available in respective distributions at the time of creation of these build instructions:

*    Ubuntu 16.04 has `2.4.7`
*    Ubuntu 18.04 has `3.0.12`
*    Ubuntu 19.04 has `4.0.4`

The instructions provided below specify the steps to build Zabbix agent version 4.2.5 on Linux on IBM Z for following distributions:
*    RHEL (6.10, 7.5, 7.6)
*    SLES (12 SP4, 15, 15 SP1)
*    Ubuntu (16.04, 18.04, 19.04)


_**General Notes:**_ 	 

* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Build using script

If you want to build zabbix agent using manual steps, go to STEP 2.

Use the following commands to build zabbix agent using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Zabbix). Please make sure you have wget installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Zabbix/4.2.5/build_zabbixagent.sh

# Build zabbix agent
bash build_zabbixagent.sh
```
If the build completes successfully, Zabbix agent is started. In case of error, check `Note` at the end of this recipe or `logs` for more details or go to STEP 2 to follow manual build steps.

## Step 2: Install dependencies

  ```bash
  export SOURCE_ROOT=/<source_root>/
  ```

* RHEL (6.10, 7.5, 7.6)
  ```
  sudo yum install -y tar wget make gcc pcre-devel
  ```

* SLES (12 SP4, 15, 15 SP1)

  ```
  sudo zypper install -y tar wget make gcc awk pcre-devel
  ```    

* Ubuntu (16.04, 18.04, 19.04)

  ```
  sudo apt-get update
  sudo apt-get -y install tar wget make gcc libpcre3-dev
  ```  

## Step 3: Download and install Zabbix agent  

 * Download Zabbix agent

    ```
     cd $SOURCE_ROOT
     wget https://versaweb.dl.sourceforge.net/project/zabbix/ZABBIX%20Latest%20Stable/4.2.5/zabbix-4.2.5.tar.gz
     tar -xzf zabbix-4.2.5.tar.gz
    ```

 * Install Zabbix agent

    ```
     cd $SOURCE_ROOT/zabbix-4.2.5
     ./configure --enable-agent
     make
     sudo make install
    ```


## Step 4: Post installation steps

* Create a 'zabbix' user required to start Zabbix agent daemon

    ```
     sudo /usr/sbin/groupadd zabbix
     sudo /usr/sbin/useradd -g zabbix zabbix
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
https://www.zabbix.com/documentation/4.2/manual/installation
