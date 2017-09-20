# Building SonarQube

[SonarQube](https://docs.sonarqube.org/display/SONAR/Documentation) is an open source quality management platform, dedicated to continuously analyze and measure technical quality, from project portfolio to method.

The instructions provided below specify the steps to run SonarQube 6.5 on Linux on IBM Z for the following distributions:

* RHEL (7.1, 7.2, 7.3, 7.4)
* SLES (12, 12 SP1, 12 SP2)
* Ubuntu (16.04, 16.10, 17.04)

_**General Notes:**_  
*  _When following the steps below please use a standard permission user unless otherwise specified._

*  _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

### Step 1: Building and Installing SonarQube

* RHEL 7.1, 7.2, 7.3, 7.4
		
    With IBM SDK:

        sudo yum install -y git wget java-1.8.0-ibm java-1.8.0-ibm-devel unzip which
			
    With Open JDK:
		
		sudo yum install -y wget git java-1.8.0-openjdk unzip which
		
*	SLES 12  
 
    With IBM SDK:

        sudo zypper install -y perl git wget unzip 

       *  Download IBM Java 8 sdk binary from [IBM Java 8](https://developer.ibm.com/javasdk/downloads/sdk8) and follow the instructions as per given in the link

 *	SLES 12 SP1, 12 SP2  
 
    With IBM SDK:

        sudo zypper install -y perl git wget unzip which java-1_8_0-ibm java-1_8_0-ibm-devel

    With Open JDK:
	
		sudo zypper install -y perl git wget unzip java-1_8_0-openjdk which

*	Ubuntu 16.04, 16.10, 17.04
     
	With IBM SDK:

		sudo apt-get update
        sudo apt-get install -y wget git unzip

	*  Download IBM Java 8 sdk binary from [IBM Java 8](https://developer.ibm.com/javasdk/downloads/sdk8) and follow the instructions as per given in the link
			
    With Open JDK:

		sudo apt-get update
		sudo apt-get install -y wget git openjdk-8-jdk unzip

### Step 2: Download and extract SonarQube 6.5 and sonar-scanner-cli 3.0.3

  ```bash
		cd /<source_root>/
		wget https://sonarsource.bintray.com/Distribution/sonarqube/sonarqube-6.5.zip
		unzip sonarqube-6.5.zip
		wget https://sonarsource.bintray.com/Distribution/sonar-scanner-cli/sonar-scanner-cli-3.0.3.778-linux.zip
		unzip sonar-scanner-cli-3.0.3.778-linux.zip
  ```

### Step 3: Running SonarQube

  ```bash
		cd /<source_root>/sonarqube-6.5/lib/
		java -jar sonar-application-6.5.jar
  ```

### Step 4: Run Testcases which cover Java, JavaScript, Python, PHP and more (Optional)

Clone sample test cases
  ```bash
		cd /<source_root>/
		git clone https://github.com/khatilov/sonar-examples.git
  ```
Modify `/<source_root>/sonar-scanner-3.0.3.778-linux/bin/sonar-scanner` to use system JVM
  ```bash
		use_embedded_jre=false
  ```
Run scanner for Java
  ```bash
		cd /<source_root>/sonar-examples/projects/languages/java/sonar-runner/java-sonar-runner-simple/
		/<source_root>/sonar-scanner-3.0.3.778-linux/bin/sonar-scanner
  ```
Once the scanner completes its analysis results will be posted to SonarQube server for viewing. Results can be accessed by pointing a supported browser to http://your.sonarqube.server:9000/

_**Note:** You can run scanner for JavaScript, Python, PHP in the same way as above. Just make sure you are in the appropriate base directory of the project you are testing_
	
## References:
* https://docs.sonarqube.org/display/SONAR/Documentation
