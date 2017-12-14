# Building SonarQube

[SonarQube](https://docs.sonarqube.org/display/SONAR/Documentation) is an open source quality management platform, dedicated to continuously analyse and measure technical quality, from project portfolio to method.

The instructions provided below specify the steps to run SonarQube 6.7 on Linux on IBM Z for the following distributions:

* RHEL (7.1, 7.2, 7.3, 7.4)
* SLES (12, 12 SP1, 12 SP2, 12 SP3)
* Ubuntu (16.04, 17.04, 17.10)

_**General Notes:**_  
*  _When following the steps below please use a standard permission user unless otherwise specified._

*  _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

### Step 1: Building and Installing SonarQube

*	RHEL 7.1, 7.2, 7.3, 7.4
		
    With IBM SDK:

        sudo yum install -y git wget java-1.8.0-ibm java-1.8.0-ibm-devel unzip which
			
    With OpenJDK:
		
	    sudo yum install -y wget git java-1.8.0-openjdk unzip which

    With AdoptOpenJDK 9:
		
	    sudo yum install -y wget git unzip which tar

       *  Download and Install AdoptOpenJDK 9 from [here](https://adoptopenjdk.net/releases.html?variant=openjdk9#s390x_linux)

		
*	SLES 12  
 
    With IBM SDK:

        sudo zypper install -y perl git wget unzip 

       *  Download and install IBM Java 8 from [here](https://developer.ibm.com/javasdk/downloads/sdk8/)

 *	SLES 12 SP1, 12 SP2, 12 SP3  
 
    With IBM SDK:

        sudo zypper install -y perl git wget unzip which java-1_8_0-ibm java-1_8_0-ibm-devel

    With OpenJDK:
	
        sudo zypper install -y perl git wget unzip java-1_8_0-openjdk which

    With AdoptOpenJDK 9:

        sudo zypper install -y perl git wget unzip tar which

       *  Download and Install AdoptOpenJDK 9 from [here](https://adoptopenjdk.net/releases.html?variant=openjdk9#s390x_linux)

*	Ubuntu 16.04, 17.04, 17.10
     
    With IBM SDK:

        sudo apt-get update
        sudo apt-get install -y wget git unzip

       *  Download and install IBM Java 8 from [here](https://developer.ibm.com/javasdk/downloads/sdk8/)
			
    With OpenJDK:

        sudo apt-get update
        sudo apt-get install -y wget git openjdk-8-jdk unzip

    With AdoptOpenJDK 9:

        sudo apt-get update
        sudo apt-get install -y wget git unzip tar

       *  Download and Install AdoptOpenJDK 9 from [here](https://adoptopenjdk.net/releases.html?variant=openjdk9#s390x_linux)

### Step 2: Download and extract SonarQube 6.7 and sonar-scanner-cli 3.0.3

  ```bash
	cd /<source_root>/
	wget https://sonarsource.bintray.com/Distribution/sonarqube/sonarqube-6.7.zip
	unzip sonarqube-6.7.zip
	wget https://sonarsource.bintray.com/Distribution/sonar-scanner-cli/sonar-scanner-cli-3.0.3.778-linux.zip
	unzip sonar-scanner-cli-3.0.3.778-linux.zip
  ```

### Step 3: Running SonarQube

  ```bash
	cd /<source_root>/sonarqube-6.7/lib/
	java -jar sonar-application-6.7.jar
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
