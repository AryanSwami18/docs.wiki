# Building SonarQube

The instructions provided below specify the steps to run [SonarQube](https://docs.sonarqube.org/display/SONAR/Documentation) 9.0 on Linux on IBM Z for the following distributions:

* RHEL (7.8, 7.9, 8.2, 8.4)
* SLES (12 SP5, 15 SP2, 15 SP3)
* Ubuntu (18.04, 20.04, 21.04)

_**General Notes:**_  
*  _When following the steps below please use a standard permission user unless otherwise specified._

*  _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._


### Step 1: Build and Install SonarQube


#### 1.1) Build using script

   If you want to build SonarQube using manual steps, go to STEP 1.2.

   Use the following commands to build sonarqube using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/SonarQube). Please make sure you have wget installed.

   ```
   wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/SonarQube/9.0/build_sonarqube.sh

   # Build sonarqube
   bash build_sonarqube.sh   [Provide -t option for executing build with tests, -j OpenJDK to build with OpenJDK]
   ```

If the build completes successfully, go to STEP 3. In case of error, check `logs` for more details or go to STEP 1.2 to follow manual build steps.

#### 1.2) Install dependencies
  ```bash
  export SOURCE_ROOT=/<source_root>/
  ```
*	RHEL (7.8, 7.9, 8.2, 8.4)

	* With OpenJDK
		```
		sudo yum install -y git wget unzip java-11-openjdk-devel which net-tools
		```

     * With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9) 
		```
		sudo yum install -y wget git unzip tar which net-tools
		```
       *  Download and install IBM Semeru Runtime (Java 11) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).

 *	SLES (12 SP5, 15 SP2, 15 SP3)

	* With OpenJDK
		```
    		sudo zypper install -y git wget unzip java-11-openjdk-devel which gzip tar curl xz net-tools
		```
    * With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9) 
		```
    		sudo zypper install -y git wget unzip tar which gzip tar curl xz net-tools
		```
       *  Download and install IBM Semeru Runtime (Java 11) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).

*	Ubuntu (18.04, 20.04, 21.04)
	
	* With OpenJDK
		```
    		sudo apt-get update
    		sudo apt-get install -y wget git openjdk-11-jdk unzip tar curl net-tools
		```
	* With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9) 
		```
    		sudo apt-get update
    		sudo apt-get install -y wget git unzip tar curl net-tools
		```
       *  Download and install IBM Semeru Runtime (Java 11) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).

_**Note:**_
* _Environment variable JAVA_HOME and PATH needs to be updated for the installed Java version._
* _At the time of creating these build instructions, SonarQube was verified with: IBM Semeru Runtime Open Edition 11.0.12.0 (build 11.0.12+7)._

### Step 2: Download and extract SonarQube 9.0.0.45539 and sonar-scanner-cli 4.6.2.2472
```bash
cd $SOURCE_ROOT
wget https://binaries.sonarsource.com/Distribution/sonarqube/sonarqube-9.0.0.45539.zip
unzip sonarqube-9.0.0.45539.zip
wget https://binaries.sonarsource.com/Distribution/sonar-scanner-cli/sonar-scanner-cli-4.6.2.2472-linux.zip
unzip sonar-scanner-cli-4.6.2.2472-linux.zip
```

### Step 3: Run SonarQube
```bash
sudo groupadd sonarqube      # If group is not already created
sudo usermod -aG sonarqube $(whoami)
sudo chown [username]:sonarqube -R $SOURCE_ROOT/sonarqube-9.0.0.45539
cd $SOURCE_ROOT/sonarqube-9.0.0.45539/lib/
java -jar sonar-application-9.0.0.45539.jar
```
_**Note:**_ SonarQube cannot be run as root on Unix-based systems, so create a dedicated user account to use for SonarQube if necessary which has standard permission rights, hence we have changed the owner in the above step. Click [here](https://docs.sonarqube.org/latest/setup/install-server/) to know more about configuration.

### Step 4: Run Testcases which cover Java, JavaScript, Python, PHP and more (Optional)

Modify `$SOURCE_ROOT/sonar-scanner-4.6.2.2472-linux/bin/sonar-scanner` to use system JVM.
```bash
use_embedded_jre=false
```

Clone sample test cases
```bash
cd $SOURCE_ROOT/
git clone https://github.com/SonarSource/sonar-scanning-examples.git
```

Scanner for java using gradle only needs sonarqube, The default username and password for sonarqube is admin and admin:
```
cd $SOURCE_ROOT/sonar-scanning-examples/sonarqube-scanner-gradle/gradle-basic
./gradlew -Dsonar.host.url=http://localhost:9000 -Dsonar.login=<username> -Dsonar.password=<password> sonarqube
```

For other languages, you can follow the following. For instance, for python, you can do:
```bash
cd $SOURCE_ROOT/sonar-scanning-examples/sonarqube-scanner/src/python
$SOURCE_ROOT/sonar-scanner-4.6.2.2472-linux/bin/sonar-scanner -Dsonar.projectKey=myproject -Dsonar.sources=. -Dsonar.login=<username> -Dsonar.password=<password>
```

Once the scanner completes, its analysis results will be posted to SonarQube server for viewing. Results can be accessed by pointing a supported browser to `http://<HOST_IP>:9000/`.

_**Note:**_
* _You can run scanner for JavaScript, Python, PHP in the same way as above. Just make sure you are in the appropriate base directory of the project you are testing._
* _`nodejs` is required to run scanner for JavaScript, Download latest stable Node.js from [here](https://nodejs.org/dist/latest-v10.x/). make sure that GCC  > 4.9.4 is installed to use Node.js_

## References:
- https://docs.sonarqube.org/display/SONAR/Documentation
- https://docs.sonarqube.org/latest/analysis/scan/sonarscanner/                                       
- https://docs.sonarqube.org/latest/analysis/scan/sonarscanner-for-gradle/
