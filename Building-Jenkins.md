# Building Jenkins

Latest installers for Ubuntu and RHEL are available [here](https://www.jenkins.io/doc/book/installing/linux/). Also .deb and .rpm available through [release page](https://github.com/jenkinsci/jenkins/releases/tag/jenkins-2.346.1)

_**General Notes:**_
* _When following the steps below please use a standard permission user unless otherwise specified._

_**Note:** Jenkins(v2.346.1) was verified at the time of creation of these instructions_

Download binary(.war) for Jenkins latest version from [here](https://jenkins.io/download/). Following are the dependencies to be installed.

*	RHEL (7.8, 7.9, 8.4, 8.6, 9.0)

	* With IBM SDK
		```
		sudo yum install -y tar wget
		```
		* RHEL (7.8, 7.9, 8.4, 8.6):
		  ```
		  sudo yum install -y java-1.8.0-ibm
		  ```
		* RHEL 9.0:  
		Download and install IBM SDK Version 8 from [here](https://www.ibm.com/support/pages/java-sdk-downloads-version-80).


	* With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9)
		```
		sudo yum install -y tar wget curl fontconfig
		```
		* Download and install IBM Semeru Runtime (Java 8 or 11) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).

	* With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)
		```
		sudo yum install -y tar wget curl fontconfig
		```
		* Download and install Eclipse Adoptium Temurin Runtime (Java 11) from [here](https://adoptium.net/releases.html?variant=openjdk11&jvmVariant=hotspot).


*	SLES (12 SP5, 15 SP3, 15 SP4)

	* With IBM SDK

		```
		sudo zypper install -y java-1_8_0-ibm tar wget dejavu-fonts gawk
		```

	* With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9)
		```
		sudo zypper install -y curl tar wget dejavu-fonts gawk fontconfig gzip
		```
		* Download and install IBM Semeru Runtime (Java 8 or 11) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).

	* With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)
		```
		sudo zypper install -y curl tar wget dejavu-fonts gawk fontconfig gzip
		```
		* Download and install Eclipse Adoptium Temurin Runtime (Java 11) from [here](https://adoptium.net/releases.html?variant=openjdk11&jvmVariant=hotspot).

*	Ubuntu (18.04, 20.04, 22.04)

	* With IBM SDK

		```
		sudo apt-get update
		sudo apt-get install -y wget
		```
		* Download and install IBM Java 8 from [here](https://developer.ibm.com/javasdk/downloads/sdk8/).

	* With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9)
		```
		 sudo apt-get update
		 sudo apt-get install -y tar wget libfontconfig1
		```
		* Download and install IBM Semeru Runtime (Java 8 or 11) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).

	* With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)
		```
		 sudo apt-get update
		 sudo apt-get install -y tar wget libfontconfig1
		```
		* Download and install Eclipse Adoptium Temurin Runtime (Java 11) from [here](https://adoptium.net/releases.html?variant=openjdk11&jvmVariant=hotspot).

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
