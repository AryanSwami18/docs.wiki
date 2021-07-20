# Building Jenkins

Latest builds for Ubuntu and RHEL are available [here](http://pkg.jenkins.io/).

_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified._

_**Note:** Jenkins(v2.289.2) was verified at the time of creation of these instructions_

Download binary for Jenkins latest version from [here](https://jenkins.io/download/). Following are the dependencies to be installed.

*	RHEL (7.8, 7.9, 8.2, 8.3, 8.4)

	* With IBM SDK 
		```
		sudo yum install -y java-1.8.0-ibm tar wget
		```

	* With AdoptOpenJDK8 (Eclipse OpenJ9)
		```
		sudo yum install -y tar wget curl fontconfig
		```

		* Download and install AdoptOpenJDK (OpenJDK8 with Eclipse OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk8&jvmVariant=openj9#s390x_linux).

	* With AdoptOpenJDK11 (Hotspot or Eclipse OpenJ9)
		```
		sudo yum install -y tar wget curl fontconfig
		```
		* Download and install AdoptOpenJDK (Hotspot or Eclipse OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk11&jvmVariant=hotspot#s390x_linux).

*	SLES (12 SP5, 15 SP2, 15SP3)

	* With IBM SDK

		```
		sudo zypper install -y java-1_8_0-ibm tar wget dejavu-fonts gawk
		```

	* With AdoptOpenJDK8 (Eclipse OpenJ9)

		```
		sudo zypper install -y curl tar wget dejavu-fonts gawk fontconfig gzip
		```
		* Download and install AdoptOpenJDK (OpenJDK8 with Eclipse OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk8&jvmVariant=openj9#s390x_linux).

	* With AdoptOpenJDK11 (Hotspot or Eclipse OpenJ9)

		```
		sudo zypper install -y curl tar wget dejavu-fonts gawk fontconfig gzip
		```
		* Download and install AdoptOpenJDK (Hotspot or Eclipse OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk11&jvmVariant=hotspot#s390x_linux).

*	Ubuntu (18.04, 20.04, 21.04)

	* With IBM SDK

		```
		sudo apt-get update
		sudo apt-get install -y wget
		```
		* Download and install IBM Java 8 from [here](https://developer.ibm.com/javasdk/downloads/sdk8/).

	* With AdoptOpenJDK8 (Eclipse OpenJ9)

		```
		sudo apt-get update
		sudo apt-get install -y tar wget libfontconfig1
		```
		* Download and install AdoptOpenJDK (OpenJDK8 with Eclipse OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk8&jvmVariant=openj9#s390x_linux).

	* With AdoptOpenJDK11 (Hotspot or Eclipse OpenJ9)

		```
		sudo apt-get update
		sudo apt-get install -y tar wget libfontconfig1
		```
		* Download and install AdoptOpenJDK (Hotspot or Eclipse OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk11&jvmVariant=hotspot#s390x_linux).

* #### Set environment variables
	```bash
    export JAVA_HOME=<path to Java installation directory>
    export PATH=$JAVA_HOME/bin:$PATH
	```

* #### Start Jenkins server
	```bash
    java -jar jenkins.war
	```


**_Note:_** _Open http://<ip_address>:8080 in your browser to access Web UI. Make sure firewall isn't blocking this port._


### References:
 - https://github.com/jenkinsci/jenkins.git
 - https://jenkins.io/doc/book/installing/#war-file
