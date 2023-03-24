# Building SonarQube

The instructions provided below specify the steps to run [SonarQube](https://docs.sonarqube.org/latest/) 9.9 on Linux on IBM Z for the following distributions:

* RHEL (7.8, 7.9, 8.4, 8.6, 8.7, 9.0, 9.1)
* SLES (12 SP5, 15 SP4)
* Ubuntu (18.04, 20.04, 22.04, 22.10)

_**General Notes:**_  
*  _When following the steps below please use a standard permission user unless otherwise specified._

*  _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._


### Step 1: Build and Install SonarQube


#### 1.1) Build using script

   If you want to build SonarQube using manual steps, go to STEP 1.2.

   Use the following commands to build sonarqube using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/SonarQube). Please make sure you have wget installed.

   ```
   wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/SonarQube/9.9/build_sonarqube.sh

   # Build sonarqube
   bash build_sonarqube.sh  [Provide -t option for executing build with tests, -j option to use Java from (Semeru_17_openj9, Adoptium_17_hotspot, OpenJDK). If no -j specified, Semeru_17_openj9 will be installed]
   ```

If the build completes successfully, go to STEP 3. In case of error, check `logs` for more details or go to STEP 1.2 to follow manual build steps.

#### 1.2) Install dependencies
  ```bash
  export SOURCE_ROOT=/<source_root>/
  ```
*  RHEL (7.8, 7.9, 8.4, 8.6, 8.7, 9.0, 9.1)

	*  With OpenJDK(For 8.4, 8.6, 8.7, 9.0, 9.1 distro only):
        ```
        sudo yum install -y git wget unzip java-17-openjdk-devel which net-tools
        ```

	*  With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9):
        ```
        sudo yum install -y wget git unzip tar which net-tools
        ```
	    *  Download and install IBM Semeru Runtime (Java 17) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).
	
	*  With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot):
        ```
        sudo yum install -y wget git unzip tar which net-tools
        ```
	    *  Download and install Eclipse Adoptium Temurin Runtime (Java 17) from [here](https://adoptium.net/releases.html?variant=openjdk17&jvmVariant=hotspot).
	
*  SLES (12 SP5, 15 SP4)

	*  With OpenJDK(For 15 SP4 only):
        ```
        sudo zypper install -y git wget unzip java-17-openjdk-devel which gzip tar xz net-tools
        ```

	*  With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9):
        ```
        sudo zypper install -y git wget unzip tar which gzip tar xz net-tools
        ```
	    *  Download and install IBM Semeru Runtime (Java 17) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).
    
	*  With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot):
        ```
        sudo zypper install -y git wget unzip tar which gzip tar xz net-tools
        ```
	    *  Download and install Eclipse Adoptium Temurin Runtime (Java 17) from [here](https://adoptium.net/releases.html?variant=openjdk17&jvmVariant=hotspot).
    
*  Ubuntu (18.04, 20.04, 22.04, 22.10)

	*  With OpenJDK:
        ```
        sudo apt-get update
        sudo apt-get install -y wget git openjdk-17-jdk unzip tar net-tools xz-utils
        ```

 	*  With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9):
        ```
        sudo apt-get update
        sudo apt-get install -y wget git unzip tar net-tools xz-utils
        ```
	    *  Download and install IBM Semeru Runtime (Java 17) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).
    
	*  With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot):
        ```
        sudo apt-get update
        sudo apt-get install -y wget git unzip tar net-tools xz-utils
        ```
	    *  Download and install Eclipse Adoptium Temurin Runtime (Java 17) from [here](https://adoptium.net/releases.html?variant=openjdk17&jvmVariant=hotspot).
    

_**Note:**_
* _Environment variable JAVA_HOME and PATH needs to be updated for the installed Java version._
* _At the time of creating these build instructions, SonarQube was verified with: IBM Semeru Runtime (`build 17.0.6+10`) and Eclipse Adoptium Temurin Runtime (`build 17.0.6+10`)._

### Step 2: Download and extract SonarQube 9.9.0.65466 and sonar-scanner-cli 4.7.0.2747
```bash
cd $SOURCE_ROOT
wget https://binaries.sonarsource.com/Distribution/sonarqube/sonarqube-9.9.0.65466.zip
unzip sonarqube-9.9.0.65466.zip
wget https://binaries.sonarsource.com/Distribution/sonar-scanner-cli/sonar-scanner-cli-4.7.0.2747-linux.zip
unzip sonar-scanner-cli-4.7.0.2747-linux.zip
```

### Step 3: Run SonarQube
```bash
sudo groupadd sonarqube      # If group is not already created
sudo usermod -aG sonarqube $(whoami)
sudo chown $(whoami):sonarqube -R $SOURCE_ROOT/sonarqube-9.9.0.65466
cd $SOURCE_ROOT/sonarqube-9.9.0.65466/lib/
java -jar sonar-application-9.9.0.65466.jar
```
_**Note:**_ SonarQube cannot be run as root on Unix-based systems, so create a dedicated user account to use for SonarQube if necessary which has standard permission rights, hence we have changed the owner in the above step. Click [here](https://docs.sonarqube.org/latest/setup/install-server/) to know more about configuration.

### Step 4: Run Testcases which cover Java, JavaScript, Python, PHP and more (Optional)

Modify `$SOURCE_ROOT/sonar-scanner-4.7.0.2747-linux/bin/sonar-scanner` to use system JVM.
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

cd $SOURCE_ROOT/sonar-scanning-examples/sonarqube-scanner-gradle/gradle-multimodule
./gradlew -Dsonar.host.url=http://localhost:9000 -Dsonar.login=<username> -Dsonar.password=<password> sonarqube

cd $SOURCE_ROOT/sonar-scanning-examples/sonarqube-scanner-gradle/gradle-multimodule-coverage
./gradlew clean build codeCoverageReport -Dsonar.host.url=http://localhost:9000 -Dsonar.login=<username> -Dsonar.password=<password> sonarqube
```

For other languages, you can follow the following. For instance, for python, you can do:
```bash
cd $SOURCE_ROOT/sonar-scanning-examples/sonarqube-scanner/src/python
$SOURCE_ROOT/sonar-scanner-4.7.0.2747-linux/bin/sonar-scanner -Dsonar.projectKey=myproject -Dsonar.sources=. -Dsonar.login=<username> -Dsonar.password=<password>
```

Once the scanner completes, its analysis results will be posted to SonarQube server for viewing. Results can be accessed by pointing a supported browser to `http://<HOST_IP>:9000/`.

_**Note:**_
* _You can run scanner for JavaScript, PHP in the same way as above. Just make sure you are in the appropriate base directory of the project you are testing._
* _`nodejs` is required to run scanner for JavaScript, Download latest stable Node.js from [here](https://nodejs.org/en/download/current/)._

## References:
- https://docs.sonarqube.org/latest/
- https://docs.sonarqube.org/latest/analysis/scan/sonarscanner/                                       
- https://docs.sonarqube.org/latest/analysis/scan/sonarscanner-for-gradle/
- https://docs.sonarqube.org/latest/analysis/languages/javascript/
