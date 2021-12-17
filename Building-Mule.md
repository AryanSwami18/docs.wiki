# Building Mule ESB Standalone

**ATTENTION: Please note that the verified version of this package is currently using an older version of log4j which has the security vulnerabilities. Please see [here](https://logging.apache.org/log4j/2.x/security.html) for more details.**

The instructions provided below specify the steps to build Mule ESB Standalone version 3.9.4 on Linux on IBM Z for the following distributions:
* RHEL (7.7, 7.8)
* Ubuntu 18.04

_**General Notes:**_

* When following the steps below, please use a standard permission user unless otherwise specified.
* A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it.

## Step 1: Build and Install Mule

### 1.1) Install dependencies
```
export SOURCE_ROOT=/<source_root>/
```

* RHEL (7.7, 7.8)

  * With IBM SDK  
    ```bash
    sudo yum install -y wget tar unzip git make gcc java-1.8.0-ibm.s390x java-1.8.0-ibm-devel.s390x openssl ca-certificates
    ```

  * With OpenJDK
    ```bash
    sudo yum install -y wget tar unzip git make gcc java-1.8.0-openjdk.s390x java-1.8.0-openjdk-devel.s390x openssl ca-certificates
    ```

* Ubuntu 18.04

  * With IBM SDK
    ```bash
    sudo apt-get update
    sudo apt-get install -y wget tar unzip git make gcc maven openssl ca-certificates
    ```

      * Install IBM Java 8

        Download IBM Java 8 SDK binary from [IBM Java 8](https://developer.ibm.com/javasdk/downloads/sdk8/) and follow the instructions as per the given link.

  * With OpenJDK
    ```bash
    sudo apt-get update
    sudo apt-get install -y wget tar unzip git openjdk-8-jdk openjdk-8-jre make gcc maven openssl ca-certificates
    ```

### 1.2) Install Maven (RHEL)
  ```bash
    cd $SOURCE_ROOT
    wget https://archive.apache.org/dist/maven/maven-3/3.3.9/binaries/apache-maven-3.3.9-bin.tar.gz
    tar -xvzf apache-maven-3.3.9-bin.tar.gz
    export PATH=$SOURCE_ROOT/apache-maven-3.3.9/bin:$PATH
  ```

### 1.3) Set the environment variables

  ```bash
    export JAVA_HOME=<path to java installation directory>
    export PATH=$JAVA_HOME/bin:$PATH
  ```

### 1.4) Prepare the mule source

* Checkout the Mule ESB Standalone mule-3.9.4
 ```bash
    cd $SOURCE_ROOT
    git clone https://github.com/mulesoft/mule.git
    cd mule
    git checkout mule-3.9.4
``` 

* Create a patch file mule-patch.diff with the following contents:

```diff
diff --git a/core/pom.xml b/core/pom.xml
index 065722e453..77c00fa58c 100644
--- a/core/pom.xml
+++ b/core/pom.xml
@@ -188,7 +188,7 @@
         <dependency>
             <groupId>org.mule.common</groupId>
             <artifactId>mule-common</artifactId>
-            <version>${project.version}</version>
+            <version>3.9.0</version>
         </dependency>
         <dependency>
             <groupId>com.google.guava</groupId>
diff --git a/distributions/standalone/assembly-whitelist.txt b/distributions/standalone/assembly-whitelist.txt
index 1f3329c83d..054932a29a 100644
--- a/distributions/standalone/assembly-whitelist.txt
+++ b/distributions/standalone/assembly-whitelist.txt
@@ -114,14 +114,14 @@
 # /lib/mule
 #
 /mule-standalone-${productVersion}/lib/mule
-/mule-standalone-${productVersion}/lib/mule/mule-common-${productVersion}.jar
+/mule-standalone-${productVersion}/lib/mule/mule-common-3.9.0.jar
 /mule-standalone-${productVersion}/lib/mule/mule-core-${productVersion}-tests.jar
 /mule-standalone-${productVersion}/lib/mule/mule-core-${productVersion}.jar
 /mule-standalone-${productVersion}/lib/mule/mule-extensions-annotations-1.0.0-alpha-1.jar
 /mule-standalone-${productVersion}/lib/mule/mule-extensions-api-1.0.0-alpha-1.jar
 /mule-standalone-${productVersion}/lib/mule/mule-module-annotations-${productVersion}.jar
-/mule-standalone-${productVersion}/lib/mule/mule-module-apikit-3.9.4.jar
-/mule-standalone-${productVersion}/lib/mule/mule-module-apikit-spi-3.9.4.jar
+/mule-standalone-${productVersion}/lib/mule/mule-module-apikit-3.9.3.jar
+/mule-standalone-${productVersion}/lib/mule/mule-module-apikit-spi-3.9.3.jar
 /mule-standalone-${productVersion}/lib/mule/mule-module-atom-${productVersion}.jar
 /mule-standalone-${productVersion}/lib/mule/mule-module-bpm-${productVersion}.jar
 /mule-standalone-${productVersion}/lib/mule/mule-module-builders-${productVersion}.jar
@@ -298,6 +298,7 @@
 /mule-standalone-${productVersion}/lib/opt/javax.transaction-api-1.2.jar
 /mule-standalone-${productVersion}/lib/opt/javax.ws.rs-api-2.0.jar
 /mule-standalone-${productVersion}/lib/opt/jakarta.mail-1.6.4.jar
+/mule-standalone-${productVersion}/lib/opt/mailapi-1.5.4.jar
 /mule-standalone-${productVersion}/lib/opt/jaxb-runtime-2.3.1-MULE-001.jar
 /mule-standalone-${productVersion}/lib/opt/jaxb-xjc-2.3.1-MULE-001.jar
 /mule-standalone-${productVersion}/lib/opt/jaxb-core-2.3.0.1.jar
@@ -381,12 +382,12 @@
 /mule-standalone-${productVersion}/lib/opt/options-1.4.jar
 /mule-standalone-${productVersion}/lib/opt/oro-2.0.8.jar
 /mule-standalone-${productVersion}/lib/opt/osgi-resource-locator-1.0.1.jar
-/mule-standalone-${productVersion}/lib/opt/parser-interface-3.9.4.jar
-/mule-standalone-${productVersion}/lib/opt/parser-interface-impl-v1-3.9.4.jar
-/mule-standalone-${productVersion}/lib/opt/parser-interface-impl-v2-3.9.4.jar
+/mule-standalone-${productVersion}/lib/opt/parser-interface-3.9.3.jar
+/mule-standalone-${productVersion}/lib/opt/parser-interface-impl-v1-3.9.3.jar
+/mule-standalone-${productVersion}/lib/opt/parser-interface-impl-v2-3.9.3.jar
 /mule-standalone-${productVersion}/lib/opt/quartz-2.3.2.jar
-/mule-standalone-${productVersion}/lib/opt/raml-parser-0.8.33.jar
-/mule-standalone-${productVersion}/lib/opt/raml-parser-2-1.0.44.jar
+/mule-standalone-${productVersion}/lib/opt/raml-parser-0.8.29.jar
+/mule-standalone-${productVersion}/lib/opt/raml-parser-2-1.0.35.jar
 /mule-standalone-${productVersion}/lib/opt/reflections-0.9.9.jar
 /mule-standalone-${productVersion}/lib/opt/relaxngDatatype-20020414.jar
 /mule-standalone-${productVersion}/lib/opt/rhino-1.7.11.jar
@@ -398,7 +399,7 @@
 /mule-standalone-${productVersion}/lib/opt/signpost-core-1.2.1.2.jar
 /mule-standalone-${productVersion}/lib/opt/smack-3.4.1.jar
 /mule-standalone-${productVersion}/lib/opt/smackx-3.4.1.jar
-/mule-standalone-${productVersion}/lib/opt/snakeyaml-1.23.jar
+/mule-standalone-${productVersion}/lib/opt/snakeyaml-1.15.jar
 /mule-standalone-${productVersion}/lib/opt/spring-aop-4.3.25.RELEASE.jar
 /mule-standalone-${productVersion}/lib/opt/spring-beans-4.3.25.RELEASE.jar
 /mule-standalone-${productVersion}/lib/opt/spring-context-4.3.25.RELEASE.jar
@@ -441,7 +442,7 @@
 /mule-standalone-${productVersion}/lib/opt/xmltooling-1.4.1.jar
 /mule-standalone-${productVersion}/lib/opt/xpp3_min-1.1.4c.jar
 /mule-standalone-${productVersion}/lib/opt/xqj-api-1.0.jar
-/mule-standalone-${productVersion}/lib/opt/yagi-1.0.44.jar
+/mule-standalone-${productVersion}/lib/opt/yagi-1.0.35.jar
 /mule-standalone-${productVersion}/lib/opt/validation-api-1.1.0.Final.jar
 /mule-standalone-${productVersion}/lib/shared
 /mule-standalone-${productVersion}/lib/shared/README.txt
diff --git a/distributions/standalone/pom.xml b/distributions/standalone/pom.xml
index a2d41aa685..23fb814daa 100644
--- a/distributions/standalone/pom.xml
+++ b/distributions/standalone/pom.xml
@@ -16,7 +16,7 @@
     <description>Includes the Mule server with all of its modules and transports.</description>

     <properties>
-        <apikit.version>3.9.4</apikit.version>
+        <apikit.version>3.9.3</apikit.version>
     </properties>

     <build>
diff --git a/distributions/standalone/src/main/resources/bin/mule b/distributions/standalone/src/main/resources/bin/mule
index 559a748f41..6207146ec6 100755
--- a/distributions/standalone/src/main/resources/bin/mule
+++ b/distributions/standalone/src/main/resources/bin/mule
@@ -274,6 +274,9 @@ do
         '9000/800')
             DIST_ARCH="parisc"
             break;;
+       's390x')
+            DIST_ARCH="s390x"
+            break;;
         *)
             echo "Your machine's hardware type (uname $UNAME_PROC_OPTION) was not recognized by the Service Wrapper as a supported platform."
             echo "Please report this message along with your machine's processor/architecture."
diff --git a/modules/db/pom.xml b/modules/db/pom.xml
index efde9c3e98..a6b45bd59e 100644
--- a/modules/db/pom.xml
+++ b/modules/db/pom.xml
@@ -77,7 +77,7 @@
         <dependency>
             <groupId>org.mule.common</groupId>
             <artifactId>mule-common</artifactId>
-            <version>${project.version}</version>
+            <version>3.9.0</version>
         </dependency>

         <dependency>
```
Apply patch using command mention below:
```
cd $SOURCE_ROOT/mule/
git apply mule-patch.diff
```

### 1.5) Build the code
  ```bash
    cd $SOURCE_ROOT/mule/
    mvn clean install -Pdistributions -DskipTests -fn
  ```

_**Note:**_ 
* _On successfull build `mule-standalone-3.9.4.tar.gz` file will be created in the path `$SOURCE_ROOT/mule/distributions/standalone/target/`._

### 1.6) Extract the mule-standalone-3.9.4 tar file and add to the path
  ```bash
    tar xzvf $SOURCE_ROOT/mule/distributions/standalone/target/mule-standalone-3.9.4.tar.gz -C $SOURCE_ROOT
    export PATH=$PATH:$SOURCE_ROOT/mule-standalone-3.9.4/bin
  ```

### 1.7) Mule requires Java Service Wrapper.

The Wrapper is available at http://wrapper.tanukisoftware.com/doc/english/download.jsp in standard and professional editions. 
Copy the wrapper binary to mule
  ```bash
    cd $SOURCE_ROOT
    wget http://wrapper.tanukisoftware.com/download/3.5.35/wrapper-linux-390-64-3.5.35-*.tar.gz
    tar -zxvf wrapper-linux-390-64-3.5.35-*.tar.gz
    cp $SOURCE_ROOT/wrapper-linux-390-64-3.5.35-*/bin/wrapper $SOURCE_ROOT/mule-standalone-3.9.4/lib/boot/exec
    cp $SOURCE_ROOT/wrapper-linux-390-64-3.5.35-pro/lib/libwrapper.so $SOURCE_ROOT/mule-standalone-3.9.4/lib/boot
    cp $SOURCE_ROOT/wrapper-linux-390-64-3.5.35-pro/conf/wrapper-license.conf $SOURCE_ROOT/mule-standalone-3.9.4/conf/
    sed -i '6i #include %MULE_HOME%/conf/wrapper-license.conf' $SOURCE_ROOT/mule-standalone-3.9.4/conf/wrapper.conf 
  ```

_**Note:** The `*` in the above links refer to Standard/Professional editions of the Java Service Wrapper_

## Step 2: Testing (Optional)
  ```bash
    cd $SOURCE_ROOT/mule/
    mvn clean install -Pdistributions -fn 
  ```
  * _Note: There are some intermittent test cases failutes, for timeout related testcases append `-Dmule.test.timeoutSecs=180` to increase timeout to 180 seconds._

  
## Step 3: Start mule server
  ```bash
    mule
  ```

_**Note:** The server starts with the below output_
  ```bash
    INFO  2020-08-30 14:28:08,863 [WrapperListener_start_runner] org.mule.module.launcher.DeploymentDirectoryWatcher:
    ++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
    + Mule is up and kicking (every 5000ms)                    +
    ++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
  ```

## Reference:
[How to deploy Mule Applications](https://docs.mulesoft.com/mule-fundamentals/v/3.9/deploying-mule-applications)
