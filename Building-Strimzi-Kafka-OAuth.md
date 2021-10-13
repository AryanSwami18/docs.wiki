## Building Strimzi Kafka OAuth

These instructions specify steps to build [Strimzi Kafka OAuth](https://github.com/strimzi/strimzi-kafka-oauth) version 0.8.1 on Linux on IBM Z for the following distributions:

- RHEL (7.8, 7.9, 8.2, 8.4)
- SLES (12 SP5, 15 SP2, 15 SP3)
- Ubuntu (18.04, 20.04, 21.04)

_**General Notes:**_

- _When following the steps below please use a standard permission user unless otherwise specified._

- _A directory `/<SOURCE_ROOT>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Install dependencies

- RHEL (7.8, 7.9, 8.2, 8.4)

  ```shell
  sudo yum install -y gcc make wget git java-1.8.0-openjdk-devel java-11-openjdk java-11-openjdk-devel clang ant curl
  ```

- SLES (12 SP5, 15 SP2, 15 SP3)

  ```shell
  sudo zypper install -y gcc make wget git java-1_8_0-openjdk-devel java-11-openjdk java-11-openjdk-devel ant curl
  ```

- Ubuntu (18.04, 20.04, 21.04)
  ```shell
  sudo apt-get update -y
  sudo apt-get install -y gcc make wget git openjdk-11-jdk-headless openjdk-8-jdk-headless maven libjffi-jni clang curl
  ```
- Install `Maven` (RHEL and SLES only)
  ```
  cd "$SOURCE_ROOT"
  wget https://repo.maven.apache.org/maven2/org/apache/maven/apache-maven/3.8.1/apache-maven-3.8.1-bin.tar.gz
  tar -xvzf apache-maven-3.8.1-bin.tar.gz
  rm apache-maven-3.8.1-bin.tar.gz
  export M2_HOME=$SOURCE_ROOT/apache-maven-3.8.1
  export PATH=$M2_HOME/bin:$PATH
  ```
- Install `jffi` library (RHEL and SLES only)
  ```
  cd "$SOURCE_ROOT"
  wget https://github.com/jnr/jffi/archive/jffi-1.2.23.tar.gz
  tar -xzvf jffi-1.2.23.tar.gz
  cd jffi-jffi-1.2.23
  export JAVA_HOME="/usr/lib64/jvm/java-1.8.0-openjdk-1.8.0" (SLES only)
  export PATH=$JAVA_HOME/bin:$PATH (SLES only)
  ant
  rm "$SOURCE_ROOT"/jffi-1.2.23.tar.gz
  export LD_LIBRARY_PATH=${SOURCE_ROOT}/jffi-jffi-1.2.23/build/jni/${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
  sudo ln /usr/bin/gcc /usr/bin/s390x-linux-gnu-gcc
  ```
- Install `AdoptOpenJDK 11` (With OpenJ9) on all distros
  ```
  cd "$SOURCE_ROOT"
  sudo mkdir -p /opt/adopt/java
  curl -SL -o adoptjdk.tar.gz https://github.com/AdoptOpenJDK/openjdk11-binaries/releases/download/jdk-11.0.8%2B10_openj9-0.21.0/OpenJDK11U-jdk_s390x_linux_openj9_11.0.8_10_openj9-0.21.0.tar.gz
  sudo tar -zxvf adoptjdk.tar.gz -C /opt/adopt/java --strip-components 1
  export JAVA_HOME=/opt/adopt/java
  ```

## Step 2: Build `Strimzi Kafka OAuth`

- Build using `AdoptOpenJDK 11`
  ```shell
  cd $SOURCE_ROOT
  export JAVA_HOME=/opt/adopt/java
  export PATH=$JAVA_HOME/bin:$PATH:/usr/local/bin
  git clone -b 0.8.1 https://github.com/strimzi/strimzi-kafka-oauth.git
  cd strimzi-kafka-oauth
  mvn clean install
  ```
- Verify `Strimzi Kafka OAuth` jars are generated in the following folders
  ```shell
  cd $SOURCE_ROOT/strimzi-kafka-oauth
  ls oauth-common/target/kafka-oauth-common-*.jar
  ls oauth-server/target/kafka-oauth-server-*.jar
  ls oauth-server-plain/target/kafka-oauth-server-plain-*.jar
  ls oauth-keycloak-authorizer/target/kafka-oauth-keycloak-authorizer-*.jar
  ls oauth-client/target/kafka-oauth-client-*.jar
  ls oauth-common/target/lib/nimbus-jose-jwt-*.jar
  ```

## Step 3: Execute `Strimzi Kafka OAuth` testcases (Optional)

_**Note:** Ensure Docker is present prior to running integration test._

- Make sure `strimzi/kafka:0.23.0-kafka-2.8.0` container is present before running the test suites. Follow these [instructions](https://ibm.ent.box.com/file/847680789196) to build the container.

- Install Go

  ```shell
  cd $SOURCE_ROOT
  wget https://golang.org/dl/go1.16.5.linux-s390x.tar.gz
  sudo tar -C /usr/local -xzf go1.16.5.linux-s390x.tar.gz
  rm go1.16.5.linux-s390x.tar.gz
  export PATH=/usr/local/go/bin:$PATH
  export PATH=$PATH:/usr/local/bin
  export GOPATH=$SOURCE_ROOT/go
  ```

- Setup `JAVA_HOME` as per `Strimzi Kafka OAuth` [CI](https://github.com/strimzi/strimzi-kafka-oauth/blob/main/.travis/build.sh)

  ```
  export JAVA_HOME="/usr/lib/jvm/java-1.8.0-openjdk-1.8.0.302.b08-0.el7_9.s390x" (RHEL 7.8, 7.9)
  export JAVA_HOME="/usr/lib/jvm/java-1.8.0-openjdk-1.8.0.302.b08-0.el8_4.s390x" (RHEL 8.2, 8.4)
  export JAVA_HOME="/usr/lib64/jvm/java-1.8.0-openjdk-1.8.0" (SLES 12.5, 15.2, 15.3)
  export JAVA_HOME="/usr/lib/jvm/java-8-openjdk-s390x" (Ubuntu 18.04, 20.04, 21.04)
  ```

- Run unit test
  ```
  export PATH=$JAVA_HOME/bin:$PATH:/usr/local/bin
  cd "$SOURCE_ROOT/strimzi-kafka-oauth"
  mvn test
  ```
- Run integration test

  - Build s390x compatible quay.io/keycloak/keycloak container

    ```
    cd "$SOURCE_ROOT"
    git clone -b 13.0.1 https://github.com/keycloak/keycloak-containers.git
    cd keycloak-containers/server/
    docker build -t quay.io/keycloak/keycloak:13.0.1 .
    ```

  - Build s390x compatible oryd/hydra container

    ```
    cd "$SOURCE_ROOT"
    git clone -b v1.8.5 https://github.com/ory/hydra.git
    cd hydra/
    GO111MODULE=on make install-stable
    docker build -t oryd/hydra:v1.8.5 -f .docker/Dockerfile-build .
    ```

  - Build arquillian-cube
    ```
    cd "$SOURCE_ROOT"
    git clone -b 1.18.2 https://github.com/arquillian/arquillian-cube.git
    cd arquillian-cube/
    ```
    Create a patch file `arquillian.patch` with following contents

```diff
index 14905994..da327480 100644
--- a/docker/docker/src/main/java/org/arquillian/cube/docker/impl/docker/DockerClientExecutor.java
+++ b/docker/docker/src/main/java/org/arquillian/cube/docker/impl/docker/DockerClientExecutor.java
@@ -394,7 +394,7 @@ public class DockerClientExecutor {
             }

             if (containerConfiguration.getCpuQuota() != null) {
-                createContainerCmd.getHostConfig().withCpuQuota(containerConfiguration.getCpuQuota());
+                createContainerCmd.getHostConfig().withCpuQuota(containerConfiguration.getCpuQuota().longValue());
             }

             if (containerConfiguration.getAttachStdin() != null) {
diff --git a/docker/ftest-container-star-operator/pom.xml b/docker/ftest-container-star-operator/pom.xml
index 0b05349a..15e81825 100644
--- a/docker/ftest-container-star-operator/pom.xml
+++ b/docker/ftest-container-star-operator/pom.xml
@@ -68,6 +68,12 @@
       <artifactId>wildfly-arquillian-container-remote</artifactId>
       <version>${version.wildfly}</version>
       <scope>test</scope>
+      <exclusions>
+        <exclusion>
+          <artifactId>jconsole</artifactId>
+          <groupId>sun.jdk</groupId>
+        </exclusion>
+      </exclusions>
     </dependency>
   </dependencies>

diff --git a/docker/reporter/src/main/java/org/arquillian/cube/docker/impl/client/reporter/ContainerStatsBuilder.java b/docker/reporter/src/main/java/org/arquillian/cube/docker/impl/client/reporter/ContainerStatsBuilder.java
index ec7e9b01..248a8c85 100644
--- a/docker/reporter/src/main/java/org/arquillian/cube/docker/impl/client/reporter/ContainerStatsBuilder.java
+++ b/docker/reporter/src/main/java/org/arquillian/cube/docker/impl/client/reporter/ContainerStatsBuilder.java
@@ -1,9 +1,11 @@
 package org.arquillian.cube.docker.impl.client.reporter;

+import com.github.dockerjava.api.model.BlkioStatEntry;
+import com.github.dockerjava.api.model.BlkioStatsConfig;
+import com.github.dockerjava.api.model.MemoryStatsConfig;
+import com.github.dockerjava.api.model.StatisticNetworksConfig;
 import com.github.dockerjava.api.model.Statistics;
-import org.arquillian.cube.docker.impl.client.utils.NumberConversion;

-import java.util.ArrayList;
 import java.util.LinkedHashMap;
 import java.util.List;
 import java.util.Map;
@@ -15,42 +17,38 @@ public class ContainerStatsBuilder {
         CubeStatistics stats = new CubeStatistics();

         Map<String, Long> blkio = extractIORW(statistics.getBlkioStats());
-        Map<String, Long> memory = extractMemoryStats(statistics.getMemoryStats(), "usage", "max_usage", "limit");
-
         stats.setIoBytesRead(blkio.get("io_bytes_read"));
         stats.setIoBytesWrite(blkio.get("io_bytes_write"));
-        stats.setMaxUsage(memory.get("max_usage"));
-        stats.setUsage(memory.get("usage"));
-        stats.setLimit(memory.get("limit"));

-        stats.setNetworks(extractNetworksStats(statistics.getNetworks()));
+        MemoryStatsConfig memoryStats = statistics.getMemoryStats();
+        stats.setMaxUsage(memoryStats.getMaxUsage());
+        stats.setUsage(memoryStats.getUsage());
+        stats.setLimit(memoryStats.getLimit());

+        stats.setNetworks(extractNetworksStats(statistics.getNetworks()));

         return stats;
     }

-    private static Map<String, Map<String, Long>> extractNetworksStats(Map<String, Object> map) {
+    private static Map<String, Map<String, Long>> extractNetworksStats(Map<String, StatisticNetworksConfig> map) {
         Map<String, Map<String, Long>> nwStatsForEachNICAndTotal = new LinkedHashMap<>();
         if (map != null) {
             long totalRxBytes = 0, totalTxBytes = 0;

-            for (Map.Entry<String, Object> entry: map.entrySet()) {
+            for (Map.Entry<String, StatisticNetworksConfig> entry: map.entrySet()) {
                 Map<String, Long> nwStats = new LinkedHashMap<>();
                 String adapterName = entry.getKey();
-                if (entry.getValue() instanceof LinkedHashMap) {
+                StatisticNetworksConfig adapter = entry.getValue();

-                    Map<String, ?> adapter = (LinkedHashMap) entry.getValue();
+                long rxBytes = adapter.getRxBytes();
+                long txBytes = adapter.getTxBytes();

-                    long rxBytes = NumberConversion.convertToLong(adapter.get("rx_bytes"));
-                    long txBytes = NumberConversion.convertToLong(adapter.get("tx_bytes"));
+                nwStats.put("rx_bytes", rxBytes);
+                nwStats.put("tx_bytes", txBytes);
+                nwStatsForEachNICAndTotal.put(adapterName, nwStats);

-                    nwStats.put("rx_bytes", rxBytes);
-                    nwStats.put("tx_bytes", txBytes);
-                    nwStatsForEachNICAndTotal.put(adapterName, nwStats);
-
-                    totalRxBytes += rxBytes;
-                    totalTxBytes += txBytes;
-                }
+                totalRxBytes += rxBytes;
+                totalTxBytes += txBytes;
             }

             Map<String, Long> total = new LinkedHashMap<>();
@@ -62,20 +60,20 @@ public class ContainerStatsBuilder {
         return nwStatsForEachNICAndTotal;
     }

-    private static Map<String, Long> extractIORW(Map<String, Object> blkioStats) {
+    private static Map<String, Long> extractIORW(BlkioStatsConfig blkioStats) {
         Map<String, Long> blkrwStats = new LinkedHashMap<>();
-        if (blkioStats != null && !blkioStats.isEmpty()) {
-            List<LinkedHashMap> bios = (ArrayList<LinkedHashMap>) blkioStats.get("io_service_bytes_recursive");
+        if (blkioStats != null) {
+            List<BlkioStatEntry> bios = blkioStats.getIoServiceBytesRecursive();
             long read = 0, write = 0;
             if (bios != null) {
-                for (Map<String, ?> io : bios) {
-                    if (io != null) {
-                        switch ((String) io.get("op")) {
+                for (BlkioStatEntry blkioStatEntry : bios) {
+                    if (blkioStatEntry != null) {
+                        switch (blkioStatEntry.getOp()) {
                             case "Read":
-                                read = NumberConversion.convertToLong(io.get("value"));
+                                read =blkioStatEntry.getValue();
                                 break;
                             case "Write":
-                                write = NumberConversion.convertToLong(io.get("value"));
+                                write = blkioStatEntry.getValue();
                                 break;
                         }
                     }
@@ -86,15 +84,4 @@ public class ContainerStatsBuilder {
         }
         return blkrwStats;
     }
-
-    private static Map<String, Long> extractMemoryStats(Map<String, Object> map, String... fields) {
-        Map<String, Long> memory = new LinkedHashMap<>();
-        if (map != null) {
-            for (String field: fields) {
-                long usage = NumberConversion.convertToLong(map.get(field));
-                memory.put(field, usage);
-            }
-        }
-        return memory;
-    }
 }
diff --git a/pom.xml b/pom.xml
index 24a886c1..6aadc407 100644
--- a/pom.xml
+++ b/pom.xml
@@ -71,7 +71,7 @@
     <version.arquillian_core>1.4.0.Final</version.arquillian_core>
     <version.junit>4.12</version.junit>
     <version.hamcrest>1.3</version.hamcrest>
-    <version.docker-java>3.0.14</version.docker-java>
+    <version.docker-java>3.2.11</version.docker-java>
     <version.kubernetes_client>4.0.3</version.kubernetes_client>
     <version.snakeyaml>1.19</version.snakeyaml>
     <version.shrinkwrap_resolver>3.0.1</version.shrinkwrap_resolver>
```

- Apply the patch and install Arquillian cube
  ```
  git apply arquillian.patch --ignore-whitespace
  mvn clean install -Dmaven.test.skip=true
  ```
- Backup `/etc/hosts` file
  ```
  sudo cp /etc/hosts /etc/hosts.original
  ```
- Add following entries to `/etc/hosts` file

  ```
  127.0.0.1            keycloak
  127.0.0.1            hydra
  127.0.0.1            hydra-jwt
  127.0.0.1            kafka
  ```

- Run the integration test
  ```
  cd $SOURCE_ROOT/strimzi-kafka-oauth
  ```
- Create a patch file `hydra.patch` with following contents

```diff
index 6d6e0f2..d675bee 100644
--- a/testsuite/docker/hydra-import/Dockerfile
+++ b/testsuite/docker/hydra-import/Dockerfile
@@ -1,10 +1,15 @@
-FROM alpine
+FROM alpine:3.13

-RUN apk add -U --no-cache bash ca-certificates curl \
-    && mkdir /tmp/hydra \
-    && cd /tmp/hydra \
-    && wget -q https://github.com/ory/hydra/releases/download/v1.0.0/hydra_1.0.0_Linux_32-bit.tar.gz \
-    && tar xvzf hydra_1.0.0_Linux_32-bit.tar.gz \
-    && cp hydra /usr/bin/ \
+COPY --from=golang:1.16-alpine /usr/local/go/ /usr/local/go/
+ENV PATH="/usr/local/go/bin:${PATH}" \
+    GODEBUG=x509ignoreCN=0
+
+RUN apk add -U --no-cache bash ca-certificates curl git make gcc musl-dev \
+    && cd /tmp \
+    && export GOPATH=/opt/go/ \
+    && git clone -b v1.8.5 https://github.com/ory/hydra.git \
+    && cd hydra \
+    && GO111MODULE=on make install-stable \
+    && cp $GOPATH/bin/hydra /usr/bin/ \
     && cd \
     && rm -rf /tmp/hydra
```

- Apply the patch and continue with integration test

```
docker tag strimzi/kafka:0.23.0-kafka-2.8.0 quay.io/strimzi/kafka:0.23.0-kafka-2.8.0
git apply hydra.patch --ignore-whitespace
mvn -e -V -B clean install -f testsuite -Pcustom -Dkafka.docker.image=strimzi-oauth-testsuite/kafka:2.8.0 -Ddockerfile.build.pullNewerImage=false
```

- All testcases should pass
  ```
  ...
  kafka-oauth-testsuite .............................. SUCCESS [ 10.890 s]
  kafka-oauth-testsuite-docker-pom ................... SUCCESS [  1.667 s]
  kafka-oauth-testsuite-docker-kafka-pom ............. SUCCESS [ 10.036 s]
  kafka-oauth-testsuite-docker-hydra-import-pom ...... SUCCESS [  2.316 s]
  keycloak-auth-tests ................................ SUCCESS [02:33 min]
  keycloak-authz-tests ............................... SUCCESS [02:38 min]
  keycloak-errors-tests .............................. SUCCESS [01:30 min]
  hydra-test ......................................... SUCCESS [01:25 min]
  ```

## References

- https://github.com/strimzi/strimzi-kafka-oauth
- https://github.com/strimzi/strimzi-kafka-oauth#building
- https://github.com/strimzi/strimzi-kafka-oauth/tree/main/testsuite
