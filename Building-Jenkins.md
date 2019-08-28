# Building Jenkins

Below versions of Jenkins are available in respective distributions at the time of creation of these build instructions:   

* Ubuntu (16.04, 18.04, 19.04) have `2.176.2`

_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified._

Download binary for Jenkins latest version from [here](https://jenkins.io/download/). Following are the dependencies to be installed.

*	RHEL 6.10
	
	* With IBM SDK
		```
		sudo yum install -y java-1.8.0-ibm java-1.8.0-ibm-devel tar wget
		```

*	RHEL (7.5, 7.6, 7.7)

	* With IBM SDK
		```
		sudo yum install -y java-1.8.0-ibm java-1.8.0-ibm-devel tar wget
		```

	* With OpenJDK
		```
		sudo yum install -y java-1.8.0-openjdk-devel tar wget
		```

	* With AdoptOpenJDK (OpenJDK8 with Eclipse OpenJ9)
		```
		sudo yum install -y tar wget curl fontconfig
		```

		* Download and install AdoptOpenJDK (OpenJDK8 with Eclipse OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk8-openj9#s390x_linux).

*   RHEL 8.0
    * With IBM SDK

		```
		sudo yum install -y tar wget gzip
		```
        * Download and install IBM Java 8 from [here](https://developer.ibm.com/javasdk/downloads/sdk8/).

	* WIth OpenJDK

		```
		sudo yum install -y java-1.8.0-openjdk-devel tar wget gzip
		```

	* WIth AdoptOpenJDK (OpenJDK8 with Eclipse OpenJ9)

		```
		sudo yum install -y tar wget curl fontconfig fontconfig-devel.s390x gzip
		```
		* Download and install AdoptOpenJDK (OpenJDK8 with Eclipse OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk8-openj9#s390x_linux).

*	SLES (15, 15 SP1)

	* With IBM SDK

		```
		sudo zypper install -y java-1_8_0-ibm java-1_8_0-ibm-devel tar wget dejavu-fonts awk
		```

	* WIth OpenJDK

		```
		sudo zypper install -y java-1_8_0-openjdk-devel java-1_8_0-openjdk tar wget dejavu-fonts awk
		```

	* WIth AdoptOpenJDK (OpenJDK8 with Eclipse OpenJ9)

		```
		sudo zypper install -y curl tar wget dejavu-fonts awk fontconfig
		```
		* Download and install AdoptOpenJDK (OpenJDK8 with Eclipse OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk8-openj9#s390x_linux).

*	Ubuntu (16.04, 18.04, 19.04)

	* With IBM SDK

		```
		sudo apt-get update
		sudo apt-get install -y wget
		```
		* Download and install IBM Java 8 from [here](https://developer.ibm.com/javasdk/downloads/sdk8/).

	* WIth OpenJDK

		```
		sudo apt-get update
		sudo apt-get install -y wget openjdk-8-jdk
		```

	* WIth AdoptOpenJDK (OpenJDK8 with Eclipse OpenJ9)

		```
		sudo apt-get update
		sudo apt-get install -y tar wget libfontconfig1
		```
		* Download and install AdoptOpenJDK (OpenJDK8 with Eclipse OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk8-openj9#s390x_linux).

* #### Set environment variables
	```bash
    export JAVA_HOME=<path to Java installation directory>
    export PATH=$JAVA_HOME/bin:$PATH
	```

* #### Start Jenkins server
	```bash
    java -jar jenkins.war
	```


**_Note:_** _Open http://<ip_address>:8080 in your browser to access Web UI._


### References:
https://github.com/jenkinsci/jenkins.git

https://jenkins.io/doc/book/installing/#war-file
