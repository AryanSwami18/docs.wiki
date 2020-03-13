# Building Docker Swarm

**Note:** These build instructions will not be maintained.

Docker Swarm 1.2.9 is the final release and will no longer be maintained. For more details, click [here]( https://docs.docker.com/swarm/overview/ ).

The instructions provided below specify the steps to build Docker Swarm 1.2.9 on Linux on IBM Z for the following distributions:
*    RHEL (7.5, 7.6, 8.0)
*    SLES (12 SP4, 15)
*    Ubuntu (16.04, 18.04, 19.04)

_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified._  
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._
* _Docker version 1.12 and above has inbuilt swarm._   

## Step 1: Install dependencies 
  ```bash
  export SOURCE_ROOT=/<source_root>/
  ```
* RHEL (7.5, 7.6, 8.0)

   ```shell
    sudo yum install git tar wget
   ```
* SLES (12 SP4, 15)
   ```shell
    sudo zypper install git tar wget
   ```

* Ubuntu (16.04, 18.04, 19.04)
   ```shell
    sudo apt-get update
    sudo apt-get install git tar wget
   ```

* #### Other dependencies  

  * Go

    * SLES 

      * Go (Refer [go](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go) recipe) 
    * RHEL

       ```shell
        sudo yum install gcc golang
        sudo ln /usr/bin/gcc /usr/bin/s390x-linux-gnu-gcc
       ```
    * Ubuntu

       ```shell
        sudo apt-get install golang-1.10
       ```
  * git (For RHEL-7.5, 7.6)

     1. Check the version of existing git executable.
       
         ```shell
          git --version
         ```   
       _**Note:**_ Git version 1.8.5 or greater is compatible with Go version >= 1.8.3. Check installed git version and if above command gives git version lesser than 1.8.5, then follow below steps, else jump to Section 2, i.e. **'Set GOPATH environment variable'.**  

     2. Install build dependencies for git.
    
         ```shell
          sudo yum install -y asciidoc-8.6.8-5.el7.noarch openssl-devel curl-devel expat-devel perl-ExtUtils-MakeMaker gettext-devel tar make
         ```  
     3. Download the source from github.

         ```shell
          cd $SOURCE_ROOT
          git clone https://github.com/git/git.git
          cd $SOURCE_ROOT/git/
          git checkout v1.8.5
         ```

     4. Build and Install git.

         ```shell
          make prefix=/usr/local && sudo make prefix=/usr/local install 
         ```

     5. Export git binary path to PATH environment variable.

         ```shell
          export PATH=/usr/local/bin:$PATH  
         ```

## Section 2:  Set GOPATH environment variable

   ```shell
    export GOPATH=$SOURCE_ROOT
    export PATH=$HOME/go/bin:$PATH:$GOPATH/bin                  ### for SLES only
    export PATH=$PATH:$GOPATH/bin                               ### for RHEL only
    export PATH=/usr/lib/go-1.10/bin:$PATH:$GOPATH/bin          ### for Ubuntu only
    export GOPATH=$GOPATH:$GOPATH/src/github.com/docker/swarm/Godeps/_workspace/
   ```
## Section 3: Download the source and install Docker Swarm

1.  Get dependent tools

     ```shell 
      cd $SOURCE_ROOT
      go get github.com/tools/godep
     ```
2.  Download the source from github

     ```shell
      mkdir -p $SOURCE_ROOT/src/github.com/docker
      cd $SOURCE_ROOT/src/github.com/docker
      git clone https://github.com/docker/swarm.git
      cd swarm 
      git checkout v1.2.9
     ```

3.  Install Docker Swarm

     ```shell
      go install github.com/docker/swarm/
     ```

## Section 4: Starting the swarm manager and registering nodes
 
 1. A node should be listening to the tcp port of swarm manager. First start docker with -H flag on the node
     
     ```shell
     docker -H tcp://0.0.0.0:2375 -d  
     ```
      _**Note:**_ Docker option `-d` is removed from docker 1.10 onwards. If you get the error `Flag provided but not defined: -d`,  refer [this] (https://github.com/docker/docker/issues/20081).
 2. Create a static file 'mycluster' in `<source_root>` on the swarm manager, containing the IP address and docker port of the nodes. Keep the file contents in the following format:

         node-ip1:port
         node-ip2:port
         node-ip3:port
        
  
 3. Start the swarm manager
      ```shell
       swarm manage --host=0.0.0.0:2375  file://<source_root>/mycluster
      ```	
    You should see log messages like:
      ```
    Listening for HTTP                        addr=0.0.0.0:2375 proto=tcp

    Registered engine	                      at <node-ip>
      ```
	on the stdout
	
 4. Once the Setup is complete You can check if you are able to manage the nodes using regular docker commands
	```
	docker -H tcp://<swarm_ip:swarm_port> ps
	docker -H tcp://<swarm_ip:swarm_port> info
	```
	where *swarm_ip* is the ip on which manager has been started and *swarm_port* is the port used while starting the manager

## References:

https://github.com/docker/swarm.git

                                                                                                                                        
