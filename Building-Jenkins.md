<!---PACKAGE:Jenkins--->
<!---DISTRO:SLES 12:2.32--->
<!---DISTRO:SLES 11:2.32--->
<!---DISTRO:RHEL 7.1:2.32--->
<!---DISTRO:RHEL 6.6:2.32--->
<!---DISTRO:Ubuntu 16.x:2.32--->

# Building Jenkins

Below versions of Jenkins are available in respective distributions at the time of this recipe creation:   
* Ubuntu (16.04, 16.10) have `2.32.3`

**_Note:_** For Ubuntu (16.04, 16.10) following are the steps to install Jenkins from repository:  
 ```
  sudo wget -q -O - https://pkg.jenkins.io/debian/jenkins-ci.org.key | apt-key add -
  sudo sh -c 'echo deb http://pkg.jenkins.io/debian-stable binary/ > /etc/apt/sources.list.d/jenkins.list'
  sudo apt-get update && sudo apt-get install -y jenkins 
```

The instructions provided below specify the steps to build Jenkins version 2.32.3 on IBM z Systems for
* RHEL (6.8, 7.1, 7.2, 7.3)
* SLES (11 SP4, 12, 12 SP1, 12 SP2)

_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

## Step 1: Building and Installing the Jenkins
#### 1.1) Install  the dependencies

*	RHEL 6.8
	
	* With IBM SDK 7
		```
		sudo yum install -y git java-1.7.1-ibm-devel java-1.7.1-ibm tar wget
		```
	
*	RHEL (7.1, 7.2, 7.3)
	
	* With IBM JDK 8
		```
		sudo yum install -y git java-1.8.0-ibm java-1.8.0-ibm-devel tar wget
		```
		
	* With Open JDK 8
		```
		sudo yum install -y git java-1.8.0-openjdk-devel tar wget
		```
*	SLES (11 SP4, SLES 12)
	
	* With IBM SDK 7
		```
		sudo zypper update 
		sudo zypper install -y java-1_7_0-ibm tar wget git-core awk wget tar
		```
		
*	SLES (12 SP1, 12 SP2)
	
	* With IBM SDK 8
	
		```
		sudo zypper update
        sudo zypper install -y java-1_8_0-ibm java-1_8_0-ibm-devel tar wget git-core awk wget tar
		```
		
	* WIth Open JDK 8
	
		```
		sudo zypper update
		sudo zypper install -y java-1_8_0-openjdk-devel java-1_8_0-openjdk tar wget git-core awk wget tar
		```
		
#### 1.2) Set JAVA_HOME
	export JAVA_HOME=/usr/lib/jvm/java-ibm (For RHEL with IBM SDK)
	export JAVA_HOME=/usr/lib/jvm/java (For RHEL with Open JDK 8 )
	export JAVA_HOME=/usr/lib/jvm64/java-ibm (For SLES with IBM SDK)
	export JAVA_HOME=/usr/lib64/jvm/java (For SLES with Open JDK 8 )
	export PATH=$JAVA_HOME/bin:$PATH
	
#### 1.3) Install Maven
 
*   RHEL (6.8, 7.1, 7.2, 7.3), SLES (11 SP4, 12, 12 SP1, 12 SP2)
	
        cd /<source_root>/
		wget http://www.eu.apache.org/dist/maven/maven-3/3.3.9/binaries/apache-maven-3.3.9-bin.tar.gz
		tar -xvzf apache-maven-3.3.9-bin.tar.gz
		export PATH=$PATH:/<source_root>/apache-maven-3.3.9/bin/
		export MAVEN_OPTS="-Xms1024m -Xmx1024m -XX:MaxPermSize=1024m" (For Open JDK 8)

#### 1.4) Install nodejs and npm

*	RHEL (6.8, 7.1, 7.2, 7.3), SLES (11 SP4, 12, 12 SP1, 12 SP2)
 
	Download the IBM Node.js SDK for Linux on System z 64-bit binary from [here](https://developer.ibm.com/node/sdk/#v4) and use the command below to install Node.js
	
		chmod +x ibm-4.4.7.0-node-v4.4.7-linux-s390x.bin
		./ibm-4.4.7.0-node-v4.4.7-linux-s390x.bin
	
	Follow screen instruction to install `Node.js` to a folder (for example, `IBM_NODE_HOME`) and set PATH
	
		export PATH=$PATH:<IBM_NODE_HOME>/ibm/node/bin

_**Note:** Ensure that `/usr/local/lib` has sufficient user permissions._

## Step  2: Build Jenkins
#### 2.1) Get the source code
		
	cd /<source_root>/
	git clone https://github.com/jenkinsci/jenkins.git
	cd /<source_root>/jenkins
	git checkout jenkins-2.32.3
	
	
#### 2.2) Nodejs requires GCC 4.8 or newer. RHEL 6.8 and SLES 11 SP4 ship older versions of GCC, so it is necessary to build and install a newer GCC. Refer the "Building and Installing GCC" part of the  [GCCGO](https://github.com/linux-on-ibm-z/docs/wiki/Building-gccgo) recipe.
  
#### 2.3) Build the gulp and node modules
	
	cd /<source_root>/jenkins/war
	npm install -g gulp gulp-cli
	npm install --save-dev gulp
	npm install handlebars jenkins-js-modules window-handle bootstrap-detached jenkins-handlebars-rt jenkins-js-test jquery-detached
	npm install jenkins-js-builder
	gulp bundle
	
#### 2.4) Build the source code using mvn command  
   
   Comment out the nodejs plugin download and installation section in `/<source_root>/jenkins/war/pom.xml` file as follows for jenkins war to build succesfully.Nodejs has already been installed in the step above
							
		<!--
		<profile>
		<id>node-classifier-linux</id>
		..................................
		..................................
		-->
		</profiles>
		</project>
	
Build the source

	cd /<source_root>/jenkins
	mvn clean install -pl war -am -DskipTests 
	
**_Note:_** _If the build fails due to timeout, run the command with `-Dfindbugs.timeout=<milliseconds>` parameter.The default value of findbugs plugin is 10 minutes(600,000ms)._
	
#### 2.5) To execute test cases (Optional)

	mvn clean install -pl war -am
	
_**Note:** User can ignore intermittent test-case failures as it does not affect the functionality (jenkins.security.DefaultConfidentialStoreTest, hudson.LauncherTest and hudson.util.io.TarArchiverTest are the test cases that fail due to wrongly set file path permissions)._
	
After building jenkins, a ``jenkins.war`` will be created in jenkins/war/target folder.
		   
### References:
https://github.com/jenkinsci/jenkins.git
