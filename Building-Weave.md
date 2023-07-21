# Building Weave

The instructions provided below specify the steps to build [Weave](https://github.com/weaveworks/weave) version 2.8.1 on Linux on IBM Z for following distributions:
*    RHEL (7.8, 7.9, 8.6, 8.8, 9.0, 9.2)
*    SLES (12 SP5, 15 SP4, 15 SP5)
*    Ubuntu (20.04, 22.04, 23.04)


_**General Notes:**_ 	 
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

* _Docker-ce versions between 17.06 and 18.02 have a known [issue](https://github.com/docker/for-linux/issues/238) on IBM Z. This has been fixed in version 18.03, refer to docker release [link](https://github.com/docker/docker-ce/releases) for most up to date information on which another version might contain this fix._

## Step 1: Install Docker

* _Docker packages are provided for RHEL, SLES and Ubuntu in their respective repositories. You can also use the static binaries provided [here](https://docs.docker.com/engine/install/binaries/#install-static-binaries/). More information about Docker CE can be found [here](https://docs.docker.com/get-docker/)._  

 
## Step 2: Install & Launch Weave Net

   ```shell
   sudo curl -L git.io/weave -o /usr/local/bin/weave
   sudo chmod a+x /usr/local/bin/weave
   weave launch
   eval $(weave env)
   weave status
   ```
   ```
       Version: 2.8.1 (up to date; next check at 2021/02/09 13:53:46)

        Service: router
       Protocol: weave 1..2
           Name: 72:6b:a0:2d:4d:29(ecos0022)
     Encryption: disabled
  PeerDiscovery: enabled
        Targets: 0
    Connections: 0
          Peers: 1
 TrustedSubnets: none

        Service: ipam
         Status: idle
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
   weaveworks/weaveexec:2.8.1
   weaveworks/weave:2.8.1
   weaveworks/weavedb:latest
   ```
  _**Note:**_ _Further information on launching weave net can be found [here](https://www.weave.works/docs/net/latest/install/using-weave/) and information on running weave daemonset with k8s can be found [here](https://www.weave.works/docs/net/latest/kubernetes/kube-addon/#daemon-sets)_
    
### References:
https://github.com/weaveworks/weave/
