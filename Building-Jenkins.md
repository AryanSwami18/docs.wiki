# Building Jenkins

Below versions of Jenkins are available in respective distributions at the time of creation of these build instructions:   
* Ubuntu (16.04, 18.04) have `2.107.3`

The instructions provided below specify the steps to build/install Jenkins version 2.107.3 on Linux on IBM Z for
* RHEL (6.9, 7.3, 7.4, 7.5)
* SLES (11 SP4, 12 SP2, 12 SP3)
* Ubuntu (16.04, 18.04)

_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Building and Installing the Jenkins
#### 1.1) Install  the dependencies

*	RHEL 6.9
	
	* With IBM SDK 
		```
		sudo yum install -y git java-1.8.0-ibm java-1.8.0-ibm-devel tar wget 
		```
	
*	RHEL (7.3, 7.4, 7.5)
	
	* With IBM SDK 
		```
		sudo yum install -y git java-1.8.0-ibm java-1.8.0-ibm-devel tar wget 
		```
		
	* With OpenJDK 
		```
		sudo yum install -y git java-1.8.0-openjdk-devel tar wget 
		```
		
	* With AdoptOpenJDK (OpenJDK8 with Eclipse OpenJ9) 
		```
		sudo yum install -y git tar wget curl 
		```
		
		* Download and install AdoptOpenJDK (OpenJDK8 with Eclipse OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk8-openj9#s390x_linux).
		
*	SLES 11 SP4
	
	* With IBM SDK 
		``` 
		sudo zypper install -y tar wget git-core awk dejavu gcc5 gcc5-c++ wget-openssl1
		sudo ln -s /usr/bin/gcc-5 /usr/bin/gcc
		sudo ln -s /usr/bin/g++-5 /usr/bin/g++
		sudo ln -s /usr/bin/gcc /usr/bin/cc
		```
        
        * To install IBM Java 8, download IBM Java 8 sdk binary from [IBM Java 8](https://developer.ibm.com/javasdk/downloads/sdk8/) and follow the instructions as per given in the link.

	
*	SLES (12 SP2, 12 SP3)
	
	* With IBM SDK 
	
		```
		sudo zypper install -y java-1_8_0-ibm java-1_8_0-ibm-devel tar wget git-core awk wget tar dejavu-fonts 
		```
		
	* WIth OpenJDK 
	
		```
		sudo zypper install -y java-1_8_0-openjdk-devel java-1_8_0-openjdk tar wget git-core awk wget tar dejavu-fonts 
		```
		
	* WIth AdoptOpenJDK (OpenJDK8 with Eclipse OpenJ9)
	
		```
		sudo zypper install -y curl tar wget git-core awk wget tar dejavu-fonts 
		```	
		* Download and install AdoptOpenJDK (OpenJDK8 with Eclipse OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk8-openj9#s390x_linux).

*	Ubuntu (16.04, 18.04)
	
	```
    sudo apt-get update && sudo apt-get install -y wget texinfo make autoconf ant openjdk-8-jdk git libtool autogen zip
	sudo wget -q -O - https://pkg.jenkins.io/debian/jenkins-ci.org.key | apt-key add -
	sudo sh -c 'echo deb http://pkg.jenkins.io/debian-stable binary/ > /etc/apt/sources.list.d/jenkins.list'
	```

		
#### 1.2) Set JAVA_HOME

	export JAVA_HOME=<path to Java installation directory>
	export PATH=$JAVA_HOME/bin:$PATH
	
#### 1.3) Install Maven
 
*   RHEL and SLES 
	
	```shell	
	cd /<source_root>/
	wget http://www.eu.apache.org/dist/maven/maven-3/3.3.9/binaries/apache-maven-3.3.9-bin.tar.gz
	tar -xvzf apache-maven-3.3.9-bin.tar.gz
	export PATH=$PATH:/<source_root>/apache-maven-3.3.9/bin/
	export MAVEN_OPTS="-Xms1024m -Xmx1024m" 
	export _JAVA_OPTIONS="-Xmx1024m"
	```

#### 1.4) Install nodejs and npm

*	RHEL 6.9

	Node.js requires GCC 4.8 or newer. RHEL 6.9 ships older version of GCC, so it is necessary to build and install a newer GCC. Refer the "Building and Installing GCC" part of the  [GCCGO](https://github.com/linux-on-ibm-z/docs/wiki/Building-gccgo) recipe and then install Node.js .


*   RHEL and SLES 
 
 
	Download the IBM Node.js SDK for Linux on System z 64-bit binary from [here](https://developer.ibm.com/node/sdk/#v4) and use the command below to install Node.js
	
		chmod +x ibm-6.12.0.0-node-v6.12.0-linux-s390x.bin
		./ibm-6.12.0.0-node-v6.12.0-linux-s390x.bin
	
	Follow screen instruction to install `Node.js` to a folder (for example, `IBM_NODE_HOME`) and set PATH
	
		export PATH=$PATH:<IBM_NODE_HOME>/ibm/node/bin

_**Note:** Ensure that `/usr/local/lib` has sufficient user permissions._


## Step  2: Build/Install Jenkins
#### 2.1) Install Jenkins (For Ubuntu)
	
Install Jenkins and update JNA library for s390x. Also update the Manifest file to prevent Signature Exception arising due to modification of JNA jar in the war file.

	sudo apt-get update && apt-get install -y jenkins 
	service jenkins stop
	rm -rf /var/cache/jenkins/war
	cp /usr/share/jenkins/jenkins.war /tmp/
	cd /tmp
	jar -xvf jenkins.war WEB-INF/lib/jna-4.2.1.jar
	wget  http://repo1.maven.org/maven2/net/java/dev/jna/jna/4.5.0/jna-4.5.0.jar -O WEB-INF/lib/jna-4.5.0.jar
	jar -uvf jenkins.war WEB-INF/lib/jna-4.5.0.jar
	jar -xvf jenkins.war META-INF/MANIFEST.MF

Modify the META-INF/MANIFEST.MF and remove all the lines after the Main class. 
Contents of the MANIFEST.MF should look like below after deletion of the JAR signature data

	  Manifest-Version: 1.0
      Hudson-Version: 1.395
      Remoting-Minimum-Supported-Version: 2.60
      Implementation-Version: 2.107.3
      Built-By: kohsuke
      Remoting-Embedded-Version: 3.17
      Jenkins-Version: 2.107.3
      Created-By: Apache Maven 3.5.3
      Build-Jdk: 1.8.0_144
	  Main-Class: Main


Update the MANIFEST.MF in the jenkins.war
	
	jar -uvf jenkins.war META-INF/MANIFEST.MF  
	jar -uvfm jenkins.war META-INF/MANIFEST.MF
	zip -d jenkins.war META-INF/JENKINS.SF
	zip -d jenkins.war META-INF/JENKINS.RSA
    zip -d jenkins.war WEB-INF/lib/jna-4.2.1.jar
	cp jenkins.war /usr/share/jenkins/jenkins.war  
	
	service jenkins start	
	
	
#### 2.2) Build Jenkins (For RHEL and SLES)

##### 2.2.1) Get the source code
		
	cd /<source_root>/
	git clone git://github.com/jenkinsci/jenkins.git
	cd /<source_root>/jenkins
	git checkout jenkins-2.107.3
	
##### 2.2.2) Build the gulp and node modules
	
	cd /<source_root>/jenkins/war
	npm install -g gulp gulp-cli
	npm install --save-dev gulp
	npm install handlebars jenkins-js-modules window-handle bootstrap-detached jenkins-handlebars-rt jenkins-js-test jquery-detached
	npm install jenkins-js-builder
	gulp bundle
	
##### 2.2.3) Build the source code using mvn command  
   
   Comment out the nodejs plugin download and installation section in `/<source_root>/jenkins/war/pom.xml` file as follows for jenkins war to build successfully. Nodejs has already been installed in the step above
							
 * Edit `/<source_root>/jenkins/war/pom.xml`

```diff
@@ -562,6 +562,7 @@ THE SOFTWARE.
         Hopefully we can push these profiles down into a parent pom.
         See https://github.com/tfennelly/jenkins-js-builder#maven-integration
     -->
+<!--
 
     <profile>
       <id>gulp-execution</id>
@@ -587,7 +588,6 @@ THE SOFTWARE.
                       <version>3.1.0</version>
                     </requireMavenVersion>
                     <requireJavaVersion>
-                      <!-- let's encrypt certs used for https://updates.jenkins.io -->
                       <version>[1.8.0-101,]</version>
                     </requireJavaVersion>
                   </rules>
@@ -611,7 +611,6 @@ THE SOFTWARE.
                   <nodeVersion>v${node.version}</nodeVersion>
                   <yarnVersion>v${yarn.version}</yarnVersion>
                   <nodeDownloadRoot>https://repo.jenkins-ci.org/nodejs-dist/</nodeDownloadRoot>
-                  <!-- tried to create a mirror for yarnDownloadRoot but it did not work -->
                 </configuration>
               </execution>
 
@@ -622,9 +621,6 @@ THE SOFTWARE.
                   <goal>yarn</goal>
                 </goals>
                 <configuration>
-                  <!-- ensure only one concurrent 'yarn install' -->
-                  <!-- when yarn cache is empty, multiple yarns performing network fetches frequently results in opaque errors -->
-                  <arguments>--mutex network</arguments>
                 </configuration>
               </execution>
 
@@ -688,5 +684,6 @@ THE SOFTWARE.
         </plugins>
       </build>
     </profile>
+-->
   </profiles>
 </project>
 
```
	
Build the source and update the war file with the JNA  for s390x. 


	cd /<source_root>/jenkins
	mvn clean install -pl war -am -DskipTests 
	
	cd /<source_root>/jenkins/war/target
	mkdir -p temp
	sudo cp jenkins.war temp/
	cd temp && sudo mkdir -p WEB-INF/lib
	wget  http://repo1.maven.org/maven2/net/java/dev/jna/jna/4.5.0/jna-4.5.0.jar -O WEB-INF/lib/jna-4.5.0.jar
	jar -uf jenkins.war WEB-INF/lib/jna-4.5.0.jar
	sudo cp jenkins.war /<source_root>/jenkins/war/target/
	cd /<source_root>/jenkins/war/target
	sudo rm -rf temp
		
	
**_Note:_** _If the build fails due to timeout, run the command with `-Dfindbugs.timeout=<milliseconds>` parameter.The default value of findbugs plugin is 10 minutes(600,000ms)._
	
##### 2.2.4) To execute test cases (Optional)

	mvn clean install -pl war -am -fn
	
**Notes:** 
1. User can ignore intermittent test-case failures as it does not affect the functionality (jenkins.security.DefaultConfidentialStoreTest, hudson.LauncherTest and hudson.util.io.TarArchiverTest are the test cases that fail due to wrongly set file path permissions).
2. Test failures due to `java.lang.OutOfMemoryError` can be resolved by increasing java heap space.
3. Increase `ulimit` value and run test suit if you observe " hudson.util.io.RewindableRotatingFileOutputStreamTest ", "hudson.model.LoadStatisticsTest" tests in error.
4. After building jenkins, a ``jenkins.war`` will be created in jenkins/war/target folder.

		   
### References:
https://github.com/jenkinsci/jenkins.git

