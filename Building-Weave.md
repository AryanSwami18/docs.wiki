# Building Weave

The instructions provided below specify the steps to build [Weave](https://github.com/weaveworks/weave) version 2.6.5 on Linux on IBM Z for following distributions:
*    RHEL (7.6, 7.7, 7.8, 8.1, 8.2)
*    SLES (12 SP4, 12 SP5, 15 SP1)
*    Ubuntu (16.04, 18.04, 20.04)


_**General Notes:**_ 	 
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

* _Docker-ce versions between 17.06 and 18.02 have a known [issue](https://github.com/docker/for-linux/issues/238) on IBM Z. This has been fixed in version 18.03, refer to docker release [link](https://github.com/docker/docker-ce/releases) for most up to date information on which another version might contain this fix._

## Step 1: Install dependencies 

* Docker packages are provided for SLES, Ubuntu and RHEL (7.5 or higher) in their respective repositories. Instructions for installing Docker on RHEL(7.3) can be found [here](http://www.ibm.com/developerworks/linux/linux390/docker.html). You may use the same instructions for RHEL (7.6, 7.7, 7.8, 8.1, 8.2) as the binaries are expected to be compatible. More information about Docker CE can be found [here](https://docs.docker.com/install/).  

 
## Step 2: Install & Launch Weave Net

   ```shell
   sudo curl -L git.io/weave -o /usr/local/bin/weave
   sudo chmod a+x /usr/local/bin/weave
   weave launch
   eval $(weave env)
   weave status
   ```
   ```
            Version: 2.6.5 (up to date; next check at 2020/06/26 12:12:44)
    
            Service: router
           Protocol: weave 1..2
               Name: 2e:a2:21:73:59:18(<hostname>)
         Encryption: disabled
      PeerDiscovery: enabled
            Targets: 0
        Connections: 0
              Peers: 1
     TrustedSubnets: none
    
            Service: ipam
             Status: ready
              Range: 10.32.0.0/12
      DefaultSubnet: 10.32.0.0/12
    
            Service: dns
             Domain: weave.local.
           Upstream: 127.0.0.53
                TTL: 1
            Entries: 0
    
            Service: proxy
            Address: unix:///var/run/weave/weave.sock
    
            Service: plugin (legacy)
         DriverName: weave

   ```
   
    Following images are pulled for the weave launch:
   ```
   weaveworks/weaveexec:2.6.5
   weaveworks/weave:2.6.5
   weaveworks/weavedb:latest
   ```
  _**Note:**_ _Further information on launching weave net can be found [here](https://www.weave.works/docs/net/latest/install/using-weave/) and information on running weave daemonset with k8s can be found [here](https://www.weave.works/docs/net/latest/kubernetes/kube-addon/#daemon-sets)_
    
### References:
https://github.com/weaveworks/weave/
