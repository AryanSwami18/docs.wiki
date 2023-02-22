# Building WildFly

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

WildFly binaries are available and can be downloaded from [here](https://wildfly.org/downloads/). To use these binaries, different Java flavors can be installed on mentioned distributions.

_**Note:**_ WildFly(v27.0.1) was verified at the time of creation of these instructions
## Step 1: Install Java

```bash
export SOURCE_ROOT=/<source_root>/
```

*   RHEL (7.8, 7.9, 8.4, 8.6, 8.7, 9.0, 9.1)

    *   With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9)
        ```
        sudo yum install -y tar wget
        ```
        * Download and install IBM Semeru Runtime (Java 11) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).
        * Download and install IBM Semeru Runtime (Java 17) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).
	
    *   With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)
        ```
        sudo yum install -y tar wget
        ```
        * Download and install Eclipse Adoptium Temurin Runtime (Java 11) from [here](https://adoptium.net/releases.html?variant=openjdk11&jvmVariant=hotspot).
        * Download and install Eclipse Adoptium Temurin Runtime (Java 17) from [here](https://adoptium.net/releases.html?variant=openjdk11&jvmVariant=hotspot).
	
    *   With OpenJDK 11
        ```
        sudo yum install -y java-11-openjdk-devel
        ```
    *   With OpenJDK 17 (8.4, 8.6, 8.7, 9.0, 9.1)
        ```
        sudo yum install -y java-17-openjdk-devel
        ```

  
*   SLES (12 SP5, 15 SP4)

    *   With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9)
        ```
        sudo zypper install -y tar wget
        ```
        * Download and install IBM Semeru Runtime (Java 11) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).
        * Download and install IBM Semeru Runtime (Java 17) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).
	
    *   With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)
        ```
        sudo zypper install -y tar wget
        ```
        * Download and install Eclipse Adoptium Temurin Runtime (Java 11) from [here](https://adoptium.net/releases.html?variant=openjdk11&jvmVariant=hotspot).
        * Download and install Eclipse Adoptium Temurin Runtime (Java 17) from [here](https://adoptium.net/releases.html?variant=openjdk11&jvmVariant=hotspot).
		
    * With OpenJDK 11
        ```
        sudo zypper install -y java-11-openjdk java-11-openjdk-devel
        ```
    * With OpenJDK 17 (15.4)
        ```
        sudo zypper install -y java-17-openjdk java-17-openjdk-devel
        ```	
	
*   Ubuntu (18.04, 20.04, 22.04, 22.10)

    *   With IBM Semeru Runtime (previously known as AdoptOpenJDK openj9)
        ```
        sudo apt-get update
        sudo apt-get install -y tar wget
        ```
        * Download and install IBM Semeru Runtime (Java 11) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).
        * Download and install IBM Semeru Runtime (Java 17) from [here](https://developer.ibm.com/languages/java/semeru-runtimes/downloads).
	
    *   With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)
        ```
        sudo apt-get update
        sudo apt-get install -y tar wget
        ```
        * Download and install Eclipse Adoptium Temurin Runtime (Java 11) from [here](https://adoptium.net/releases.html?variant=openjdk11&jvmVariant=hotspot).
        * Download and install Eclipse Adoptium Temurin Runtime (Java 17) from [here](https://adoptium.net/releases.html?variant=openjdk11&jvmVariant=hotspot).
		
    * With OpenJDK 11
        ```
        sudo apt-get update
        sudo apt-get install -y openjdk-11-jdk
        ```
    * With OpenJDK 17
        ```
        sudo apt-get update
        sudo apt-get install -y openjdk-17-jdk
        ```

## Step 2: Set Environment Variables

```bash
export JAVA_HOME=<path to java>
export PATH=$JAVA_HOME/bin:$PATH
```

## Step 3: Run the server

To start the server, extract binary tar to /<source_root>/ and follow steps given below

```bash
export SOURCE_ROOT=/<source_root>/
```

* Standalone Mode

```bash
sh $SOURCE_ROOT/<wildfly-<version>_binary_folder>/bin/standalone.sh -b 0.0.0.0 -bmanagement 0.0.0.0
```

* Domain Mode

```bash
sh $SOURCE_ROOT/<wildfly-<version>_binary_folder>/bin/domain.sh -b 0.0.0.0 -bmanagement 0.0.0.0
```

_**Note:**_ If the server fails to start on with the error `WFLYCTL0113: '' is an invalid value for parameter instance-id. Values must have a minimum length of 1 characters`, make sure the `hostname` command is installed and the environment variable is set via ```export HOSTNAME=`hostname` ```

Open `http://<ip_address>:8080/` in your browser to access Web UI.
## References:
- <https://wildfly.org>
- <https://github.com/wildfly/wildfly>