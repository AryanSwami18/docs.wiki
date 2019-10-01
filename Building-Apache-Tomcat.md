# Building Apache Tomcat

Below versions of Apache Tomcat are available in respective distributions at the time of creation of these build instructions:

*    RHEL 6.10 has `6.0.24`
*    RHEL (7.5, 7.6, 7.7) have `7.0.76`
*    SLES (12 SP4, 15) has `9.0.21-3.13.2`
*    SLES 15 SP1 has `9.0.14-2.16`
*    Ubuntu 16.04 has `8.0.32-1ubuntu1.10`
*    Ubuntu 18.04 has `8.5.39-1ubuntu1~18.04.3`

#### _General Notes:_  
*   _When following the steps below please use a standard permission user unless otherwise specified._
*   _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

Apache Tomcat binaries are available and can be downloaded from [here](http://tomcat.apache.org/). To use these binaries, different Java flavors can be installed on mentioned distributions.

#### 1. Install Java

*   RHEL 6.10

    *   With IBM SDK
        ```shell
        sudo yum install -y java-1.8.0-ibm
        ```

*   RHEL (7.5, 7.6, 7.7)

    *   With IBM SDK:
        ```shell
        sudo yum install -y java-1.8.0-ibm
        ```

    *   With OpenJDK:  
        ```shell
        sudo yum install -y java-1.8.0-openjdk
        ```
	
*   RHEL 8.0
    
    *   With IBM SDK:
    
    	Download IBM Java 8 SDK binary from [IBM Java 8](https://developer.ibm.com/javasdk/downloads/sdk8/) and follow the instructions as per given in the link.
	
    *   With OpenJDK:  
        ```shell
        sudo yum install -y java-1.8.0-openjdk
        ```
	
*   SLES (12 SP4, 15, 15 SP1)

    *   With IBM SDK:
        ```shell
        sudo zypper install --auto-agree-with-licenses -y java-1_8_0-ibm
        ```

    *	With OpenJDK: 
        ```shell
        sudo zypper install -y java-1_8_0-openjdk
        ```

*   Ubuntu (16.04, 18.04, 19.04)

    *   With IBM SDK
 
        Download IBM Java 8 SDK binary from [IBM Java 8](https://developer.ibm.com/javasdk/downloads/sdk8/) and follow the instructions as per given in the link.  

    *	With OpenJDK
        ```shell
        sudo apt-get update
        sudo apt-get install -y openjdk-8-jdk
        ```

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
