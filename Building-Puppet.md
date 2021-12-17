# Building Puppet

**ATTENTION: Please note that the verified version of this package is currently using an older version of log4j which has the security vulnerabilities. Please see [here](https://logging.apache.org/log4j/2.x/security.html) for more details.**

Below versions of Puppet are available in respective distributions at the time of creation of these build instructions:

* RHEL (7.8, 7.9) has `3.6.2`
* RHEL (8.2, 8.4, 8.5) has `6.19.0`
* Ubuntu 18.04 has `5.4.0`
* Ubuntu 20.04 has `5.5.10`

Open source Puppet is made up of `puppet-agent` and `puppetserver`.  Latest Puppet version, `7.12.0`, includes Puppet Server version `7.4.1` and Puppet Agent version `7.12.0`.  For details, see [Puppet packages and versions](https://puppet.com/docs/puppet/latest/about_agent.html).

The instructions provided below specify the steps to build Puppet Server 7.4.1 on Linux on IBM Z for the following distributions
* RHEL (7.8, 7.9, 8.2, 8.4, 8.5)
* Ubuntu (18.04, 20.04)

The instructions provided in [Step 3](https://github.com/linux-on-ibm-z/docs/wiki/Building-Puppet#step-3-install-puppet-agent) specify the steps to build Puppet Agent 7.12.0 on Linux on IBM Z for the following distributions
* RHEL (7.8, 7.9, 8.2, 8.4, 8.5)
* Ubuntu (18.04, 20.04)
* SLES (12 SP5, 15 SP2, 15 SP3)

_**General Notes:**_
 * _When following the steps below please use a standard permission user unless otherwise specified._

 * _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Build using script

If you want to build Puppet Server using manual steps, go to STEP 2. If you want to build Puppet Agent using manual steps, go to STEP 3.

Use the following commands to build Puppet using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Puppet). Please make sure you have wget installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Puppet/7.12.0/build_puppet.sh

# Build Puppet Server
bash build_puppet.sh -s server [-j Java to be used from {Eclipse_Adoptium_Temurin_runtime_11, OpenJDK11}]

# Build Puppet Agent
bash build_puppet.sh -s agent
```
If the build completes successfully for server installation, continue to STEP 2.10 and update `puppet.conf`. In case of error, check logs for more details or go to STEP 2 to follow manual build steps.

If the build completes successfully for agent installation, continue to STEP 3.4 and update `puppet.conf`. In case of error, check logs for more details or go to STEP 3 to follow manual build steps.

## Step 2: Build Puppet Server

#### 2.1) Install the following dependencies

```bash
export SOURCE_ROOT=/<source_root>/
```

  * RHEL (7.8, 7.9)
    ```bash
    sudo yum install -y gcc-c++ tar unzip openssl-devel make git wget zip
    ```

  * RHEL (8.2, 8.4, 8.5)
    ```bash
    sudo yum install -y gcc-c++ tar unzip openssl-devel make git wget zip ant ruby
    ```

  * Ubuntu (18.04, 20.04)
    ```bash
    sudo apt-get update
    sudo apt-get install -y g++ tar git make wget locales locales-all unzip ruby-dev ant zip libjffi-jni

    export LD_LIBRARY_PATH=/usr/lib/s390x-linux-gnu/jni/${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
    ```

#### 2.2) Install Java
* RHEL (7.8, 7.9, 8.2, 8.4, 8.5)
  * With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)
    * Download and install Eclipse Adoptium Temurin Runtime (Java 11) from [here](https://adoptium.net/releases.html?variant=openjdk11&jvmVariant=hotspot).

  * With OpenJDK 11
    ```bash
    sudo yum install -y java-11-openjdk-devel
    ```

* Ubuntu (18.04, 20.04)
  * With Eclipse Adoptium Temurin Runtime (previously known as AdoptOpenJDK hotspot)
    * Download and install Eclipse Adoptium Temurin Runtime (Java 11) from [here](https://adoptium.net/releases.html?variant=openjdk11&jvmVariant=hotspot).

  * With OpenJDK 11
    ```bash
    sudo apt-get update
    sudo apt-get install -y openjdk-11-jdk
    ```
_**Note:**_ Eclipse Adoptium Temurin Runtime 11 version `jdk-11.0.13+8` was used while verifying these instructions.

#### 2.3) Set Environment Variables for JAVA

```bash
export JAVA_HOME=<path to java>
export PATH=$JAVA_HOME/bin:$PATH
```

#### 2.4) Install Ant (For RHEL 7.x only)

```bash
cd $SOURCE_ROOT
wget http://archive.apache.org/dist/ant/binaries/apache-ant-1.10.9-bin.tar.gz
tar -xvf apache-ant-1.10.9-bin.tar.gz
export ANT_HOME=$SOURCE_ROOT/apache-ant-1.10.9
export PATH=$ANT_HOME/bin:$PATH
```

#### 2.5) Download and install Ruby (For RHEL 7.x only)

```bash
cd $SOURCE_ROOT
wget https://cache.ruby-lang.org/pub/ruby/2.7/ruby-2.7.2.tar.gz
tar -xzf ruby-2.7.2.tar.gz
cd ruby-2.7.2
./configure && make && sudo -E env PATH="$PATH" make install
```

#### 2.6) Install `bundler`

```bash
sudo -E env PATH="$PATH" gem install bundler rake-compiler
```

#### 2.7) Build `jffi` (For RHEL only)

```bash
cd $SOURCE_ROOT
wget https://github.com/jnr/jffi/archive/jffi-1.3.1.tar.gz
tar -xzf jffi-1.3.1.tar.gz
cd jffi-jffi-1.3.1
ant jar

export LD_LIBRARY_PATH=$SOURCE_ROOT/jffi-jffi-1.3.1/build/jni/:$SOURCE_ROOT/jffi-jffi-1.3.1/build/jni/libffi-s390x-linux/.libs${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
```

#### 2.8) Install `lein`

```bash
cd $SOURCE_ROOT
wget https://raw.githubusercontent.com/technomancy/leiningen/stable/bin/lein
chmod +x lein
sudo mv lein /usr/bin/
```

#### 2.9) Clone `puppetserver` Git repository

```bash
cd $SOURCE_ROOT
git clone --recursive --branch 7.4.1 git://github.com/puppetlabs/puppetserver
cd puppetserver
```

#### 2.10) Set up Config Files

 * Run `dev-setup`
    ```bash
    export LANG="en_US.UTF-8"
    ./dev-setup
    ```

 * Update `jruby-stdlib`
   ```bash
   cd $SOURCE_ROOT
   unzip -q ~/.m2/repository/org/jruby/jruby-stdlib/9.2.17.0/jruby-stdlib-9.2.17.0.jar
   cp META-INF/jruby.home/lib/ruby/stdlib/ffi/platform/powerpc-aix/syslog.rb META-INF/jruby.home/lib/ruby/stdlib/ffi/platform/s390x-linux/
   zip -qr jruby-stdlib.jar META-INF
   cp jruby-stdlib.jar ~/.m2/repository/org/jruby/jruby-stdlib/9.2.17.0/jruby-stdlib-9.2.17.0.jar
   ```

#### 2.11) Test Puppet Server (Optional)

```bash
cd $SOURCE_ROOT/puppetserver
RUBYOPT='-W0' PUPPETSERVER_HEAP_SIZE=6G lein test # to run the clojure test suite
```

**_Note:_** *This command uses a heap size of 6GB. Please ensure that adequate system memory is available. See https://puppet.com/docs/puppet/7.6/server/dev_running_from_source.html#running-tests for more information about running the tests.*

_**Note:** Following test case errors are observed both on s390x and amd64_
* Tests which are failing on RHEL (8.2, 8.4, 8.5) with OpenJDK 11 consistently

  * `puppetlabs.puppetserver.ruby.http-client-test/https-tls-defaults`: This test case error is similar to a [known issue](https://puppet.com/docs/puppetserver/5.3/ssl_server_certificate_change_and_virtual_ips.html) which occurs when Puppet server makes multiple outbound HTTPS requests.

  * `puppetlabs.services.certificate-authority.certificate-authority-int-test/double-encoded-request-not-allowed`: This test case error is realted to using an untrusted SSL certificate.

_**Note:** In some cases (especially for RHEL 7 installations) you might see massive errors in the log similar to `Failed to load feature test for posix: can't find user for 0` or `Puppet::Error: Cannot determine basic system flavour`, this is a [known issue](https://puppet.com/docs/pe/2021.0/osp/server/known_issues.html#tmp-directory-mounted-noexec) caused by `JRuby`. To work around this issue, you can either mount the `/tmp` directory without `noexec`, or choose a different temporary directory, as indicated in the issue link._
#### 2.12) Firewall configuration

The Puppet server runs on TCP port 8140. This port needs to be open on your server firewall (and any intervening firewalls and network devices), and your agent must be able to route and connect to the server.

#### 2.13) Run Puppet Server

Start puppet server using the development configuration file.

```bash
cd $SOURCE_ROOT/puppetserver
RUBYOPT='-W0' lein run -c dev/puppetserver.conf
```
The output should contain logs similar to:
```bash
12:03:40  2021-11-09 06:31:16,373 INFO  [async-dispatch-2] [p.t.s.s.status-service] Registering status callback function for service 'master', version 7.4.1
12:03:40  2021-11-09 06:31:16,373 INFO  [async-dispatch-2] [p.t.s.s.status-service] Registering status callback function for service 'server', version 7.4.1
```

See https://puppet.com/docs/puppet/7.6/server/configuration.html for more information about configuration options.

**_Note:_** *You can set the autosign option to `true` (`puppet config set autosign true`) to allow the server to sign incoming certificates for testing purposes. This option should not be set to `true` in production environments. See https://puppet.com/docs/puppet/7/configuration.html#autosign for more details.*

## Step 3: Install Puppet Agent

#### 3.1) Install the following dependencies

  * RHEL (7.8, 7.9)
    ```bash
    sudo yum install -y gcc-c++ tar openssl-devel make wget
    ```

  * RHEL (8.2, 8.4, 8.5)
    ```bash
    sudo yum install -y gcc-c++ tar make wget ruby-devel
    ```

  * Ubuntu (18.04, 20.04)
    ```bash
    sudo apt-get update
    sudo apt-get install -y g++ tar make wget ruby-dev
    ```

  * SLES 12 SP5
    ```bash
    sudo zypper install -y gcc-c++ tar openssl-devel make wget gzip awk gzip
    ```

  * SLES (15 SP2, 15 SP3)
    ```bash
    sudo zypper install -y gcc-c++ tar make wget ruby-devel
    ```

#### 3.2) Download and install Ruby (Only for SLES 12 SP5 and RHEL 7.x )

```bash
cd $SOURCE_ROOT
wget https://cache.ruby-lang.org/pub/ruby/2.7/ruby-2.7.2.tar.gz
tar -xzf ruby-2.7.2.tar.gz
cd ruby-2.7.2
./configure && make && sudo -E env PATH="$PATH" make install
```

#### 3.3) Install Puppet Agent

```bash
sudo -E env PATH="$PATH" gem install bundler rake-compiler
sudo -E env PATH="$PATH" gem install puppet -v 7.12.0
```

#### 3.4) Configure Puppet Agent

In order to connect Puppet agent to the server it may be necessary to configure Puppet agent.

If you are running the server and agent separately, you may need to edit the `puppet.conf` file on both nodes. In general, value of the `server` attribute on the Puppet agent node should match either the `certname` attribute or the `dns_alt_names` attribute on the Puppet server node, value of the `certname` attribute on the Puppet agent node is usually set to the node's fully-qualified domain name. It may also be necessary to generate and sign a certificate for the Puppet agent. See https://puppet.com/docs/puppet/7/install_agents.html#configure_server_setting, https://puppet.com/docs/puppet/7/config_file_main.html and https://puppet.com/docs/puppet/7/man/agent.html for instructions for how to do this.

If you are running both the server and agent on the same host for testing you may be able to skip this step. The server and agent should use the same certificate automatically.

#### 3.5) Run Puppet Agent

Verify Puppet agent installation:
```bash
puppet agent --version
```
The output should be:  `7.12.0`

The following command will run Puppet agent in test mode using the default configuration file. This test requires a Puppet server to connect to.

```bash
puppet agent -t
```

**_Note:_** *You may encounter a `puppet: command not found` error message on SLES (15 SP2, 15 SP3), run the following command to manually link the executable to the system `PATH`: `sudo ln -s /usr/lib64/ruby/gems/2.5.0/gems/puppet-7.12.0/bin/puppet /usr/local/bin/puppet`*

## References:

* [https://puppetlabs.com/](https://puppetlabs.com/)
* [Run Puppet Server from source](https://puppet.com/docs/puppetserver/latest/dev_running_from_source.html#running-the-agent)
* [Puppet packages and versions](https://puppet.com/docs/puppet/latest/about_agent.html)
