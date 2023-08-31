# Building Jenkins

Latest installers for Ubuntu and RHEL are available [here](https://www.jenkins.io/doc/book/installing/linux/). Also .deb and .rpm available through [release page](https://github.com/jenkinsci/jenkins/releases/tag/jenkins-2.414.1)

_**General Notes:**_
* _When following the steps below please use a standard permission user unless otherwise specified._

_**Note:** Jenkins(v2.414.1) was verified at the time of creation of these instructions_

Download binary(.war) for Jenkins latest version from [here](https://jenkins.io/download/). Following are the dependencies to be installed.

*	RHEL (7.8, 7.9, 8.6, 8.8, 9.0, 9.2)

	* With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9)
		```
		sudo yum install -y tar wget curl fontconfig
		```
		* Download and install IBM Semeru Runtime (Java 11 or 17) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).

	* With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)
		```
		sudo yum install -y tar wget curl fontconfig
		```
		* Download and install Eclipse Adoptium Temurin Runtime (Java 11 or 17) from [here](https://adoptium.net/releases.html?variant=openjdk11&jvmVariant=hotspot).

	* With OpenJDK11
		```
		sudo yum install -y java-11-openjdk
		```

	* With OpenJDK17 (Only for RHEL 8.x, 9.x)
		```
		sudo yum install -y java-17-openjdk
		```


*	SLES (12 SP5, 15 SP4, 15 SP5)

	* With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9)
		```
		sudo zypper install -y curl tar wget dejavu-fonts gawk fontconfig gzip
		```
		* Download and install IBM Semeru Runtime (Java 11 or 17) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).

	* With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)
		```
		sudo zypper install -y curl tar wget dejavu-fonts gawk fontconfig gzip
		```
		* Download and install Eclipse Adoptium Temurin Runtime (Java 11 or 17) from [here](https://adoptium.net/releases.html?variant=openjdk11&jvmVariant=hotspot).

	* With OpenJDK11
		```
		sudo zypper install -y java-11-openjdk
		```

	* With OpenJDK17 (Only for SLES 15 SP4 and SLES 15 SP5)
		```
		sudo zypper install -y java-17-openjdk
		```

*	Ubuntu (20.04, 22.04, 23.04)

	* With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9)
		```
		 sudo apt-get update
		 sudo apt-get install -y tar wget libfontconfig1
		```
		* Download and install IBM Semeru Runtime (Java 11 or 17) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).

	* With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)
		```
		 sudo apt-get update
		 sudo apt-get install -y tar wget libfontconfig1
		```
		* Download and install Eclipse Adoptium Temurin Runtime (Java 11 or 17) from [here](https://adoptium.net/releases.html?variant=openjdk11&jvmVariant=hotspot).

	* With OpenJDK11
		```
		sudo apt-get install -y openjdk-11-jre
		```

	* With OpenJDK17
		```
		sudo apt-get install -y openjdk-17-jre
		```
_**Note:** Versions (v11.0.19 and v17.0.7) of IBM Semeru Runtime and (v11.0.19 and v17.0.7) of Adoptium Temurin Runtime were used at the time of creation of these instructions_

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
