# Building SonarQube

[SonarQube](https://docs.sonarqube.org/display/SONAR/Documentation) is an open source quality management platform, dedicated to continuously analyse and measure technical quality, from project portfolio to method.

The instructions provided below specify the steps to run SonarQube 8.2 on Linux on IBM Z for the following distributions:

* RHEL (7.6, 7.7, 7.8, 8.0, 8.1)
* SLES (12 SP4, 12 SP5, 15 SP1)
* Ubuntu (16.04, 18.04, 19.10)

_**General Notes:**_  
*  _When following the steps below please use a standard permission user unless otherwise specified._

*  _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._


### Step 1: Building and Installing SonarQube


#### 1.1) Build using script

   If you want to build SonarQube using manual steps, go to STEP 1.2.

   Use the following commands to build sonarqube using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/SonarQube). Please make sure you have wget installed.

   ```
   wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/SonarQube/8.2/build_sonarqube.sh

   # Build sonarqube
   bash build_sonarqube.sh   [Provide -t option for executing build with tests]
   ```

If the build completes successfully, go to STEP 3. In case of error, check `logs` for more details or go to STEP 1.2 to follow manual build steps.

#### 1.2) Install dependencies
  ```bash
  export SOURCE_ROOT=/<source_root>/
  ```  
*	RHEL (7.6, 7.7, 7.8, 8.0, 8.1)

    With OpenJDK:
	```
	sudo yum install -y git wget unzip java-11-openjdk-devel which
	```

    With AdoptOpenJDK 11 with OpenJ9:
	```
	sudo yum install -y wget git unzip tar which
	```
	*  Download and install AdoptOpenJDK 11 (With OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk11&jvmVariant=openj9#s390x_linux).

 *	SLES (12 SP4, 12 SP5, 15 SP1)

    With OpenJDK (except SLES 12 SP4):
	```
    sudo zypper install -y git wget unzip java-11-openjdk-devel which gzip
	```    

    With AdoptOpenJDK 11 with OpenJ9:
	```
    sudo zypper install -y git wget unzip tar which gzip
	```
    *  Download and install AdoptOpenJDK 11 (With OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk11&jvmVariant=openj9#s390x_linux).

*	Ubuntu (16.04, 18.04, 19.10)

    With OpenJDK (except Ubuntu 16.04):
	```
    sudo apt-get update
    sudo apt-get install -y wget git openjdk-11-jdk unzip
	```

    With AdoptOpenJDK 11 with OpenJ9:
	```
    sudo apt-get update
    sudo apt-get install -y wget git unzip tar
	```
    *  Download and install AdoptOpenJDK 11 (With OpenJ9) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk11&jvmVariant=openj9#s390x_linux).

_**Note:**_
* _Environment variable JAVA_HOME and PATH needs to be update for the installed Java version._
* _At the time of creating these build instructions, SonarQube was verified with: AdoptOpenJDK 11.0.4_11 OpenJ9 (build openj9-0.15.1)._

### Step 2: Download and extract SonarQube 8.2.0.32929 and sonar-scanner-cli 4.2.0
```bash
cd $SOURCE_ROOT
wget https://binaries.sonarsource.com/Distribution/sonarqube/sonarqube-8.2.0.32929.zip
unzip sonarqube-8.2.0.32929.zip
wget https://binaries.sonarsource.com/Distribution/sonar-scanner-cli/sonar-scanner-cli-4.2.0.1873-linux.zip
unzip sonar-scanner-cli-4.2.0.1873-linux.zip
```

### Step 3: Running SonarQube
```bash
sudo groupadd sonarqube      # If group is not already created
sudo useradd -r -g sonarqube [username]
sudo chown [username]:sonarqube -R $SOURCE_ROOT/sonarqube-8.2.0.32929
cd $SOURCE_ROOT/sonarqube-8.2.0.32929/lib/
java -jar sonar-application-8.2.0.32929.jar
```
_**Note:**_ SonarQube cannot be run as root on Unix-based systems, so create a dedicated user account to use for SonarQube if necessary which has standard permission rights, hence we have changed the owner in the above step. Click [here](https://docs.sonarqube.org/latest/setup/install-server/) to know more about configuration.

### Step 4: Run Testcases which cover Java, JavaScript, Python, PHP and more (Optional)

Modify `$SOURCE_ROOT/sonar-scanner-4.2.0.1873-linux/bin/sonar-scanner` to use system JVM.
```bash
use_embedded_jre=false
```

Clone sample test cases
```bash
cd $SOURCE_ROOT/
git clone https://github.com/khatilov/sonar-examples.git
```

Run scanner for Java
```bash
cd $SOURCE_ROOT/sonar-examples/projects/languages/java/sonar-runner/java-sonar-runner-simple/
$SOURCE_ROOT/sonar-scanner-4.2.0.1873-linux/bin/sonar-scanner
```

Once the scanner completes, its analysis results will be posted to SonarQube server for viewing. Results can be accessed by pointing a supported browser to `http://<HOST_IP>:9000/`.

_**Note:**_
* _You can run scanner for JavaScript, Python, PHP in the same way as above. Just make sure you are in the appropriate base directory of the project you are testing._
* _`nodejs` is required to run scanner for JavaScript, Download latest stable Node.js from [here](https://nodejs.org/dist/latest-v10.x/). make sure that GCC  > 4.9.4 is installed to use Node.js_

## References:
* https://docs.sonarqube.org/display/SONAR/Documentation
* https://docs.sonarqube.org/latest/analysis/scan/sonarscanner/
