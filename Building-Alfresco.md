<!---PACKAGE:Alfresco--->
<!---DISTRO:SLES 12.x:5.2--->
<!---DISTRO:SLES 11.x:5.2--->
<!---DISTRO:RHEL 7.x:5.2--->
<!---DISTRO:RHEL 6.x:5.2--->
<!---DISTRO:Ubuntu 16.x:5.2--->

### Building Alfresco

The instructions provided below specify the steps to build [Alfresco](https://www.alfresco.com/) version 5.2  on the IBM z Systems for following distributions:  
*	RHEL (6.8, 7.1, 7.2, 7.3)  
*	SLES (11 SP4, 12, 12 SP1, 12 SP2)  
*	Ubuntu (16.04, 16.10)  

_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Building and Installing Alfresco
#### 1) Install dependencies  

  * RHEL 6.8
  
	With IBM SDK:
		
			sudo yum install -y wget tar subversion  java-1.8.0-ibm.s390x  java-1.8.0-ibm-devel.s390x

  * RHEL (7.1, 7.2, 7.3)
  
    With IBM SDK:
		
			sudo yum install -y wget tar subversion java-1.8.0-ibm-devel.s390x java-1.8.0-ibm.s390x
			
    With Open JDK:
		
			sudo yum install -y wget tar subversion java-1.8.0-openjdk.s390x java-1.8.0-openjdk-devel.s390x java-1.8.0-openjdk-headless.s390x	
  
  * SLES 11 SP4
  
	With IBM SDK:
			
			sudo zypper install -y wget tar subversion
			
	*  Download IBM Java 8 sdk binary from [IBM Java 8](http://www.ibm.com/developerworks/java/jdk/linux/download.html) and follow the instructions as per given in the link.
	
	_**Note:** Set JAVA_HOME to your defined java path. Also set JAVA_HOME/bin to PATH variable properly._
	
  * SLES 12
  
	With IBM SDK:
			
			sudo zypper install -y wget tar subversion
			
	*  Download IBM Java 8 sdk binary from [IBM Java 8](http://www.ibm.com/developerworks/java/jdk/linux/download.html) and follow the instructions as per given in the link.
	
	_**Note:** Set JAVA_HOME to your defined java path. Also set JAVA_HOME/bin to PATH variable properly._
  
  * SLES (12 SP1, 12 SP2)
  
	With IBM SDK:
			
			sudo zypper install -y wget tar subversion java-1_8_0-ibm java-1_8_0-ibm-devel
			
	With Open JDK:
		
			sudo zypper install -y wget tar subversion java-1_8_0-openjdk java-1_8_0-openjdk-devel java-1_8_0-openjdk-headless
		
  * Ubuntu (16.04, 16.10)
  
	With IBM SDK:
			
			sudo apt-get update
			sudo apt-get install -y wget tar subversion
	
	*  Download IBM Java 8 sdk binary from [IBM Java 8](http://www.ibm.com/developerworks/java/jdk/linux/download.html) and follow the instructions as per given in the link.
	
	_**Note:** Set JAVA_HOME to your defined java path. Also set JAVA_HOME/bin to PATH variable properly._

	With Open JDK:
		
			sudo apt-get update
			sudo apt-get install -y wget tar subversion openjdk-8-jdk
			


      **Note**: if there is no IBM java 8 in the repositories of the above distros, download IBM Java 8 sdk binary from [IBM Java 8](http://www.ibm.com/developerworks/java/jdk/linux/download.html) and follow the instructions as per given in the link.

   
#### 2)  Install Maven

	wget https://archive.apache.org/dist/maven/maven-3/3.3.9/binaries/apache-maven-3.3.9-bin.tar.gz
	tar -xvzf apache-maven-3.3.9-bin.tar.gz

#### 3) Get Alfresco Source code
    
	cd  /<source_root>/
	svn co https://svn.alfresco.com/repos/alfresco-open-mirror/alfresco/COMMUNITYTAGS/5.2.f/
	
#### 4)  Remove or comment on the line 31 of the file:	./5.2.f/root/projects/solr4/source/java/org/alfresco/solr/AlfrescoSolrCloseHook.java

		File is shown as:
        ......
	29 import java.util.Set;
 	30
        31 //import com.sun.org.apache.xpath.internal.operations.Bool;
     	32 import org.alfresco.solr.tracker.ModelTracker;
        ......


#### 5) Set Environment Variables
 
	export M2_HOME=<path to apache-maven>
	export JAVA_HOME=<path to java>
	export PATH=$M2_HOME/bin:$JAVA_HOME/bin:$PATH
	export MAVEN_OPTS="-Xmx1024m "

#### 6) Build and Install Alfresco (Skipping Test cases)
		
	cd /<source_root>/5.2.f/root/
	mvn clean install -DskipTests -fn		
        
   On successful build following wars will be created on the below mentioned paths

 *  `/<source_root>/5.2.f/root/projects/web-client/target/alfresco.war`
 *  `/<source_root>/5.2.f/root/projects/server-root/target/ROOT.war`
 *  `/<source_root>/5.2.f/root/projects/solr4/target/solr4.war`
 *  `/<source_root>/5.2.f/root/projects/solr/source/solr/instance/apache-solr-1.4.1.war`
 *  `/<source_root>/5.2.f/root/projects/solr/target/solr.war`
		
	

## Step 2 Testing ( Optional )

		cd /<source_root>/5.2.f/root/
		mvn clean install -fn
		
It was observed that some test cases failed when executed from top of the source tree.
All these test cases passed when executed individually.
	
Note:
If you are using IBM JDK following test case failures will be seen. These are not related to IBM z Systems.
	
 * EncryptorTest
 * KeyStoreKeyProviderTest
 * MLAnalayserTest
 * AlfrescoFTSQParserPluginTest
	
### Reference:

https://www.alfresco.com/	
