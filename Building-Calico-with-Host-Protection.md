# Host protection
Calico is able to secure the network interfaces of the host itself with  the security policy  model.


*    RHEL (7.5, 7.6)
*    Ubuntu (16.04, 18.04, 19.04)
*    SLES (12 SP4, 15, 15 SP1)


### 1. Build Calico basic components

Instructions for building the basic Calico components, which include `calicoctl` and `calico/node` can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Calico)

### 2. Install the dependencies

   * For RHEL (7.5, 7.6)
```shell
   sudo yum install ipset iptables
```

   * For SLES (12 SP4, 15, 15 SP1)
```shell
   sudo zypper install ipset iptables
```

   * For Ubuntu (16.04, 18.04, 19.04)
```shell
   sudo apt-get update
   sudo apt-get install ipset iptables
```

### 3. Run Calico to Secure Host Interfaces
After building `calictoctl` and `calico-felix`, it is ready to run [Using Calico to Secure Host Interfaces](https://docs.projectcalico.org/v3.7/security/host-endpoints/) which contains as follows:

- Creating basic connectivity and Calico policy
- Creating host endpoint objects
- Creating more security policy