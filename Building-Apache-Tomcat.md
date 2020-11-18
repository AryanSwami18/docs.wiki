# Building Apache Tomcat

Below versions of Apache Tomcat are available in respective distributions at the time of creation of these build instructions:

*    RHEL (7.7, 7.8, 7.9) have `7.0.76`
*    SLES 12 SP5 has `9.0.36-3.50.1`
*    SLES 15 SP1 has `9.0.36-4.44.3`
*    Ubuntu 18.04 has `9.0.16-3ubuntu0.18.04.1`
*    Ubuntu 20.04 has `9.0.31-1` 
*    Ubuntu 20.10 has `9.0.37-3`

#### _General Notes:_  
*   _When following the steps below please use a standard permission user unless otherwise specified._
*   _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

Apache Tomcat binaries are available and can be downloaded from [here](http://tomcat.apache.org/). To use these binaries, different Java flavors can be installed on mentioned distributions.

#### 1. Install Java

*   RHEL (7.7, 7.8, 7.9, 8.1, 8.2)

    *   With OpenJDK11:  
        ```shell
        sudo yum install -y java-11-openjdk-devel
        ```
	
    *   With AdoptOpenJDK11:

        * Download and install AdoptOpenJDK 11 (with OpenJ9) from [here](https://github.com/AdoptOpenJDK/openjdk11-binaries/releases/download/jdk-11.0.8%2B10_openj9-0.21.0/OpenJDK11U-jdk_s390x_linux_openj9_11.0.8_10_openj9-0.21.0.tar.gz).

        * Download and install AdoptOpenJDK 11 (with hotspot) from [here](https://github.com/AdoptOpenJDK/openjdk11-binaries/releases/download/jdk-11.0.8%2B10/OpenJDK11U-jdk_s390x_linux_hotspot_11.0.8_10.tar.gz).

*   SLES (12 SP5, 15 SP1, 15 SP2)
	
    *   With OpenJDK11:  
        ```shell
        sudo zypper install -y java-11-openjdk-devel
        ```

    *   With AdoptOpenJDK11:

        * Download and install AdoptOpenJDK 11 (with OpenJ9) from [here](https://github.com/AdoptOpenJDK/openjdk11-binaries/releases/download/jdk-11.0.8%2B10_openj9-0.21.0/OpenJDK11U-jdk_s390x_linux_openj9_11.0.8_10_openj9-0.21.0.tar.gz).

        * Download and install AdoptOpenJDK 11 (with hotspot) from [here](https://github.com/AdoptOpenJDK/openjdk11-binaries/releases/download/jdk-11.0.8%2B10/OpenJDK11U-jdk_s390x_linux_hotspot_11.0.8_10.tar.gz).
    
*   Ubuntu (18.04, 20.04, 20.10)

    *	With OpenJDK11:
        ```shell
        sudo apt-get update
        sudo apt-get install -y openjdk-11-jdk
        ```
    
    *   With AdoptOpenJDK11:

        * Download and install AdoptOpenJDK 11 (with OpenJ9) from [here](https://github.com/AdoptOpenJDK/openjdk11-binaries/releases/download/jdk-11.0.8%2B10_openj9-0.21.0/OpenJDK11U-jdk_s390x_linux_openj9_11.0.8_10_openj9-0.21.0.tar.gz).

        * Download and install AdoptOpenJDK 11 (with hotspot) from [here](https://github.com/AdoptOpenJDK/openjdk11-binaries/releases/download/jdk-11.0.8%2B10/OpenJDK11U-jdk_s390x_linux_hotspot_11.0.8_10.tar.gz).


#### 2. Set environment variables

```shell
export JAVA_HOME=<Path to Java>
export PATH=$JAVA_HOME/bin:$PATH
```

#### 3. Start server  
 
To start the server, extract the binary tar to `/<source_root>/` and follow steps given below:
```shell
cd /<source_root>/<apache_tomcat_binary_folder>/
bin/startup.sh
```

Open ```http://<ip_address>:8080/``` in your browser to access Web UI.

#### References:
*   [http://tomcat.apache.org/](http://tomcat.apache.org/)
