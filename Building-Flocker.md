# Building Flocker

The instructions provided below specify the steps to build Flocker version 1.15.0 on IBM z Systems for following distributions:
* RHEL (7.1, 7.2, 7.3)  
* Ubuntu (16.04, 16.10)  


_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Prerequisites:
Before you begin to install the Flocker services, you will need the following:

* A minimum of 3 nodes: 1 node as Flocker admin, 1 node as control node, 1 node for agent node.  
* Depending on your usage of Flocker, you will require access to a range of ports. 
* Flocker’s container management features depend on Docker. You will need to make sure Docker (at least 1.10) is installed and running.  
* The `hostname` used in below steps should be resolvable by DNS.  


## Step 1: Building and Installing Flocker v1.15.0
 
### 1.1) Install the dependencies

  * RHEL (7.1, 7.2, 7.3)
  ```shell
   sudo yum install -y git gcc-c++ python python-devel python-setuptools libffi-devel openssl-devel 
   sudo easy_install pip  
  ```
 
  * Ubuntu (16.04, 16.10)
  ```shell
  sudo apt-get update
  sudo apt-get install git g++ python python-dev python-setuptools python-docutils libffi-dev libssl-dev
  sudo easy_install pip
  ```

### 1.2)  Build and install Flocker Client and Node services
  
  ```shell  
  cd /<source_root>/
  git clone https://github.com/ClusterHQ/flocker
  cd flocker/
  git checkout 1.15.0
  sudo pip install --requirement requirements/all.txt
  sudo pip install -e .   
  ``` 

_**Notes:**_
1. _Complete step 1.1 and 1.2 on all the control and agent nodes in your cluster._
2. _Flocker admin node can be used as agent or control node._  


### 1.3)  Configuring cluster authentication  
 Before you begin to configure authentication, you will need to have completed the following:  
 * Chosen on which of your node you want to host the Flocker control service.
 * Chosen on which of your nodes you want to host the Flocker agent service.  
 

#### 1.3.1) Create a directory for certificates on control as well as agent nodes  

  ```shell
   sudo mkdir -p /etc/flocker
  ```  
_**Note**: Provide required permissions for `/etc/flocker` directory._  

#### 1.3.2) Generate cluster certificates
   On Flocker admin node, run the following command to generate cluster’s certificates, replacing `<mycluster>` with the name you will use to uniquely identify this cluster:  
  ```shell
   flocker-ca initialize <mycluster>
  ```  
_**Note**: You should now find `cluster.key` and `cluster.crt` in your working directory._  

#### 1.3.3) Generate control service certificates    
   Run below command on Flocker admin node:  
  ```shell
   flocker-ca create-control-certificate <hostname>
  ```  
_**Notes**:_ 
1. _You should now find `control-<hostname>.key` and `control-<hostname>.crt` in your working directory._  
2. _You should replace `hostname` with the hostname of your control service node._  

#### 1.3.4) Copy certificates to the control service node  
   Copy the following files to the `/etc/flocker` directory on the control service node.  

  ```shell
   control-<hostname>.crt  
   control-<hostname>.key  
   cluster.crt (as created by the flocker-ca initialize)  
  ```  
  For example:
  ```shell
   scp control-<hostname>.crt root@<control-node-hostname>:/etc/flocker/  
   scp control-<hostname>.key root@<control-node-hostname>:/etc/flocker/    
   scp cluster.crt root@<control-node-hostname>:/etc/flocker/    
  ```  

#### 1.3.5) Rename the files that are now on the control service node  
 Rename `control-<hostname>.crt` to `control-service.crt`  
 Rename `control-<hostname>.key` to `control-service.key`  

#### 1.3.6) Generate node authentication certificates  
  Run the following command on Flocker admin node in the same directory containing the certificate files you generated in the Step 1.3.2.  

  ```shell
   flocker-ca create-node-certificate
  ```  
_**Notes**:_  
    _1. This will create a .crt file and a .key file, which will look like UUID.crt and UUID.key._  
    _2. The UUID for a node is generated to uniquely identify it on the cluster and the files produced are named with that UUID._  

#### 1.3.7) Copy certificates onto the Flocker agent node.  
   Copy the following files to the `/etc/flocker` directory on the agent node.  
  ```shell
   <UUID>.crt  
   <UUID>.key  
   cluster.crt (as created by the flocker-ca initialize)  
  ```  
  For example:
  ```shell
   scp <UUID>.crt root@<hostname>:/etc/flocker/    
   scp <UUID>.key root@<hostname>:/etc/flocker/      
   scp cluster.crt root@<hostname>:/etc/flocker/      
  ```  

#### 1.3.8) Rename the files that are now on the Flocker agent  
 Rename `<UUID>.crt` to `node.crt`  
 Rename `<UUID>.key` to `node.key`  

_**Note**: Repeat the node authentication steps (from step 1.3.6 to step 1.3.8) for each agent node._


### 1.4)  Generate an API Certificates     

#### 1.4.1) Generate an API client certificate for a user named plugin (On Flocker admin node)   

  ```shell
   flocker-ca create-api-certificate plugin
  ```  
_**Note**: You should now find `plugin.key` and `plugin.crt` in your working directory._  

#### 1.4.2) Copy certificates: plugin.key and plugin.crt
   Copy the plugin.key and plugin.crt file to the `/etc/flocker/` folder on each node (control as well as agent node).    
  ```shell
   scp plugin.crt root@<hostname>:/etc/flocker/plugin.crt  
   scp plugin.key root@<hostname>:/etc/flocker/plugin.key  
  ```  

#### 1.4.3) Generate an API client certificate for current user (On Flocker admin node)
 
  ```shell
   flocker-ca create-api-certificate <user>
  ```  
_**Note**: You should now find `<user>.key` and `<user>.crt` in your working directory._  

#### 1.4.4) Copy certificates: <user>.key and <user>.crt
   Copy the <user>.key and <user>.crt file, to the `/etc/flocker/` folder on control node.  
  ```shell
   scp <user>.crt root@<hostname>:/etc/flocker/<user>.crt  
   scp <user>.key root@<hostname>:/etc/flocker/<user>.key  
  ```  

### 1.5)  Create service files
 Check if directory `/usr/lib/systemd/system/` and `/etc/ufw/applications.d/` is available one each node. If not, create it using:
  ```shell
   sudo mkdir -p /usr/lib/systemd/system/ 
   sudo mkdir -p /etc/ufw/applications.d/      
  ```  
 Create required files on control and agent node:  

   * /usr/lib/systemd/system/flocker-control.service (Only on control node)  
   ```shell
      [Unit]
      Description=Flocker Control Service

      [Service]
      ExecStart=${PATH}/flocker-control --port tcp:4523 --agent-port tcp:4524 --journald
      Restart=always

      PrivateTmp=true
      PrivateDev=true
      ProtectSystem=true
      ProtectHome=true
      ReadonlyDirectories=/
      ReadWriteDirectories=/var/lib/flocker

      [Install]
      WantedBy=multi-user.target 
   ```  

   * /usr/lib/systemd/system/flocker-dataset-agent.service  
   ```shell
      [Unit]
      Description=Flocker Dataset Agent

      [Service]
      ExecStart=${PATH}/flocker-dataset-agent --journald
      Restart=always   
 
      [Install]
      WantedBy=multi-user.target 
   ```  

   * /usr/lib/systemd/system/flocker-docker-plugin.service  
   ```shell
      [Unit]
      Description=Flocker Docker Plugin

      [Service]
      ExecStart=${PATH}/flocker-docker-plugin --journald
      Restart=always
       
      [Install]
      WantedBy=multi-user.target 
   ```  

  * /etc/ufw/applications.d/flocker-control-api  
   ```shell
      [flocker-control-api]
      title=Flocker Control Service REST API
      description=The Flocker control service manages the state of a flocker cluster.
      ports=4523/tcp
   ```  

  * /etc/ufw/applications.d/flocker-control-agent  
   ```shell
      [flocker-control-agent]
      title=Flocker Control Service Agent Port
      description=The Flocker control service manages the state of a flocker cluster.
      ports=4524/tcp
   ```  

_**Notes**:_
 1. _Replace `${PATH}` with the directory where Flocker services are installed._  
 2. _Provide required permissions for `/var/lib/flocker` directory._  

### 1.6)  Configure Storage Backend as Loopback
 Create agent.yml file in `/etc/flocker` directory on control as well as on agent nodes.
  ```shell
   "version": 1
   "control-service":
      "hostname": "${CONTROL_NODE}"
      "port": 4524

  "dataset":
     "backend": "loopback"
     "root_path": "/var/lib/flocker/loopback"     
  ```  

_**Note**: ${CONTROL_NODE} should be replaced with the address of the control node._
 
### 1.7)  Enable and start the Flocker Control service
   ```shell
      sudo systemctl enable flocker-control
      sudo systemctl start flocker-control
   ```  

   Configure FirewallD (Optional)  
   For security reasons, we need to turn on the firewall on the nodes.  
*    On RHEL  
   ```shell
      sudo firewall-cmd --reload
      sudo firewall-cmd --permanent --add-service flocker-control-api
      sudo firewall-cmd --add-service flocker-control-api
      sudo firewall-cmd --reload
      sudo firewall-cmd --permanent --add-service flocker-control-agent
      sudo firewall-cmd --add-service flocker-control-agent
   ```  

* On Ubuntu  

  ```shell
      sudo ufw allow flocker-control-api
      sudo ufw allow flocker-control-agent
  ```  
 

### 1.8)  Enable and start the Flocker agent node services

* Run the following commands to enable the agent service:
  ```shell
     sudo systemctl enable flocker-dataset-agent
     sudo systemctl start flocker-dataset-agent
  ```  

* Run the following commands to enable the Flocker plugin for Docker:
  ```shell
     sudo systemctl enable flocker-docker-plugin
     sudo systemctl restart flocker-docker-plugin
  ```  

## Step 2: Build and install Flockerctl ( Only on control node)

  ```shell
     cd /<source_root>/  
     git clone https://github.com/ClusterHQ/unofficial-flocker-tools
     cd unofficial-flocker-tools
     sudo pip install .
  ```  

Set Environment variables  
  ```shell
     export FLOCKER_CERTS_PATH=/etc/flocker  
     export FLOCKER_USER=<user>(The name of a Flocker user which has .key and .crt file generated in step no. 1.4.3)
     export FLOCKER_CONTROL_SERVICE=${CONTROL_NODE} (The DNS name or IP address of the control service)
  ```  

## Step 3: Tests (Optional)

  ```shell
     cd /<source_root>/flocker
     sudo tox
  ```  
_**Note**: Few tests are expected to fail as it uses x86 docker images._  

## Step 4: Verify Loopback approach (Optional)

* List all nodes (On control node)  

  ```shell
     flockerctl list-nodes     
  ```  

  It will produce output like this: 
    ```shell
     SERVER     ADDRESS
     1acbab49   <ip>
     5d74f5be   <ip>
    ```  

* Create a volume (On control node)  

  ```shell
     flockerctl create --node 1acbab49 --size 100MB --metadata "name=volume1,size=medium"
  ```  

* Listing volumes (On control node)  

  ```shell
     flockerctl list
  ```  
  It will produce output like this: 
    ```shell
     DATASET                                SIZE      METADATA                  STATUS         SERVER
     17fffbac-577f-4c9f-ad93-5073874ba10d   0.10G    name=volume1,size=medium   detached       1acbab49(<ip>)
    ```

* Test the Flocker Plugin for Docker (On agent node)  

     Run the following command, which uses the Flocker plugin for Docker as the volume driver to create a named volume called apples:
    ```shell
       docker run -v apples:/data --volume-driver flocker s390x/busybox sh -c "echo hello > /data/file.txt"
    ```  
  
     Run the following command to reattach the same volume, and verify that the data (hello) has been preserved.
    ```shell
       docker run -v apples:/data --volume-driver flocker s390x/busybox sh -c "cat /data/file.txt"
    ```  

## References:
   https://clusterhq.com/flocker/introduction/   
   https://flocker.readthedocs.io/en/latest/flocker-features/flockerctl.html  
   https://flocker.readthedocs.io/en/latest/docker-integration/manual-install.html   
   https://flocker.readthedocs.io/en/latest/flocker-features/loopback-configuration.html  
   https://github.com/ClusterHQ/flocker  
   https://github.com/ClusterHQ/unofficial-flocker-tools  