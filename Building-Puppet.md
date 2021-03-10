# Building Puppet

Below versions of Puppet are available in respective distributions at the time of creation of these build instructions:

* RHEL (7.8, 7.9) has `3.6.2`
* RHEL (8.1, 8.2, 8.3) has `6.19.0`
* Ubuntu 18.04 has `5.4.0`
* Ubuntu 20.04 has `5.5.10`
* Ubuntu 20.10 has `5.5.19`

Open source Puppet is made up of `puppet-agent` and `puppetserver`.  Latest Puppet version, `7.4.1`, includes Puppet Server version `7.0.3` and Puppet Agent version `7.4.1`.  For details, see [Puppet packages and versions](https://puppet.com/docs/puppet/latest/about_agent.html).

The instructions provided below specify the steps to build Puppet Server 7.0.3 on Linux on IBM Z for the following distributions
* RHEL (7.8, 7.9)
* Ubuntu 18.04

The instructions provided in [Step 3](https://github.com/linux-on-ibm-z/docs/wiki/Building-Puppet#step-3-install-puppet-agent) specify the steps to build Puppet Agent 7.4.1 on Linux on IBM Z for the following distributions
* RHEL (7.8, 7.9, 8.1, 8.2, 8.3)
* Ubuntu (18.04, 20.04)
* SLES (12 SP5, 15 SP2)

_**General Notes:**_
 * _When following the steps below please use a standard permission user unless otherwise specified._

 * _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Build using script

If you want to build Puppet Server using manual steps, go to STEP 2. If you want to build Puppet Agent using manual steps, go to STEP 3.

Use the following commands to build Puppet using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Puppet). Please make sure you have wget installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Puppet/7.4.1/build_puppet.sh

# Build Puppet Server
bash build_puppet.sh -s server [-j Java to be used from {AdoptJDK11_hotspot, OpenJDK11}]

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

  * Ubuntu 18.04
    ```bash
    sudo apt-get update
    sudo apt-get install -y g++ tar git make wget locales locales-all unzip ruby-dev ant zip
    ```

#### 2.2) Install Java
* RHEL (7.8, 7.9)
  * With AdoptOpenJDK 11
    * Download and install AdoptOpenJDK 11 (Hotspot) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk11).

  * With OpenJDK 11
    ```bash
    sudo yum install java-11-openjdk-devel
    ```

* Ubuntu 18.04
  * With AdoptOpenJDK 11
    * Download and install AdoptOpenJDK 11 (Hotspot) from [here](https://adoptopenjdk.net/releases.html?variant=openjdk11).

  * With OpenJDK 11
    ```bash
    sudo apt-get update
    sudo apt-get install -y openjdk-11-jdk
    ```
_**Note:**_ AdoptOpenJDK 11 version `jdk-11.0.10+10` was used while verifying these instructions.

#### 2.3) Set Environment Variables

```bash
export JAVA_HOME=<path to java>
export PATH=$JAVA_HOME/bin:$PATH
```

#### 2.4) Install Ant (For RHEL 7.x only)

```bash
cd $SOURCE_ROOT
wget http://archive.apache.org/dist/ant/binaries/apache-ant-1.10.5-bin.tar.gz
tar -xvf apache-ant-1.10.5-bin.tar.gz
export ANT_HOME=$SOURCE_ROOT/apache-ant-1.10.5
export PATH=$ANT_HOME/bin:$PATH
```

#### 2.5) Download and install Ruby (For RHEL 7.x only)

```bash
cd $SOURCE_ROOT
wget https://cache.ruby-lang.org/pub/ruby/2.7/ruby-2.7.1.tar.gz
tar -xzf ruby-2.7.1.tar.gz
cd ruby-2.7.1
./configure && make && sudo -E env PATH="$PATH" make install
```

#### 2.6) Install `bundler`

```bash
sudo -E env PATH="$PATH" gem install bundler rake-compiler
```

#### 2.7) Build `jffi`

```bash
cd $SOURCE_ROOT
wget https://github.com/jnr/jffi/archive/jffi-1.3.1.tar.gz
tar -xzf jffi-1.3.1.tar.gz
cd jffi-jffi-1.3.1
ant jar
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
git clone --recursive --branch 7.0.3 git://github.com/puppetlabs/puppetserver
cd puppetserver
```

#### 2.10) Set up Config Files

 * Run `dev-setup`
    ```bash
    export LANG="en_US.UTF-8"
    ./dev-setup
    ```

    Apply the following fix and re-run the script.

    ```bash
    cp $SOURCE_ROOT/jffi-jffi-1.3.1/build/native.jar ~/.m2/repository/com/github/jnr/jffi/1.3.1/jffi-1.3.1-native.jar
    rm ~/.puppetlabs/opt/server/data/puppetserver/vendored-jruby-gems/cache/*.gem  # remove any invalid gems
    ./dev-setup
    ```

 * Update `jruby-stdlib`
   ```bash
   cd $SOURCE_ROOT
   unzip -q ~/.m2/repository/org/jruby/jruby-stdlib/9.2.14.0/jruby-stdlib-9.2.14.0.jar
   cp META-INF/jruby.home/lib/ruby/stdlib/ffi/platform/powerpc-aix/*.rb META-INF/jruby.home/lib/ruby/stdlib/ffi/platform/s390x-linux/
   cp META-INF/jruby.home/lib/ruby/stdlib/ffi/platform/powerpc-aix/platform.conf META-INF/jruby.home/lib/ruby/stdlib/ffi/platform/s390x-linux/
   zip -qr jruby-stdlib.jar META-INF
   cp jruby-stdlib.jar ~/.m2/repository/org/jruby/jruby-stdlib/9.2.14.0/jruby-stdlib-9.2.14.0.jar
   ```

#### 2.11) Test Puppet Server (Optional)

```bash
cd $SOURCE_ROOT/puppetserver
 RUBYOPT='-W0' PUPPETSERVER_HEAP_SIZE=6G lein test # to run the clojure test suite
```

**_Note:_** *This command uses a heap size of 6GB. Please ensure that adequate system memory is available. See https://puppet.com/docs/puppet/7.4/server/dev_running_from_source.html#running-tests for more information about running the tests.*

All tests should pass.

#### 2.12) Firewall configuration

The Puppet server runs on TCP port 8140. This port needs to be open on your server firewall (and any intervening firewalls and network devices), and your agent must be able to route and connect to the server.

#### 2.13) Run Puppet Server

Start puppet server using the development configuration file.

```bash
cd $SOURCE_ROOT/puppetserver
RUBYOPT='-W0' lein run -c dev/puppetserver.conf
```

See https://puppet.com/docs/puppet/7.4/server/configuration.html for more information about configuration options.

**_Note:_** *You can set the autosign option to `true` (`puppet config set autosign true`) to allow the server to sign incoming certificates for testing purposes. This option should not be set to `true` in production environments. See https://puppet.com/docs/puppet/7.4/configuration.html#autosign for more details.*

## Step 3: Install Puppet Agent

#### 3.1) Install the following dependencies

  * RHEL (7.8, 7.9)
    ```bash
    sudo yum install -y gcc-c++ tar openssl-devel make wget
    ```

  * RHEL (8.1, 8.2, 8.3)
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

  * SLES 15 SP2
    ```bash
    sudo zypper install -y gcc-c++ tar make wget ruby-devel
    ```

#### 3.2) Download and install Ruby (Only for SLES 12 SP5 and RHEL 7.x )

```bash
cd $SOURCE_ROOT
wget https://cache.ruby-lang.org/pub/ruby/2.7/ruby-2.7.1.tar.gz
tar -xzf ruby-2.7.1.tar.gz
cd ruby-2.7.1
./configure && make && sudo -E env PATH="$PATH" make install
```

#### 3.3) Install Puppet Agent

```bash
sudo -E env PATH="$PATH" gem install bundler rake-compiler
sudo -E env PATH="$PATH" gem install puppet -v 7.4.1
```

#### 3.4) Configure Puppet Agent

In order to connect Puppet agent to the server it may be necessary to configure Puppet agent.

If you are running the server and agent separately, you may need to edit the `puppet.conf` file on both nodes. In general, value of the `server` attribute on the Puppet agent node should match either the `certname` attribute or the `dns_alt_names` attribute on the Puppet server node. It may also be necessary to generate and sign a certificate for the Puppet agent. See https://puppet.com/docs/puppet/7.4/install_agents.html#configure_server_setting and https://puppet.com/docs/puppet/7.4/config_file_main.html for instructions for how to do this.

If you are running both the server and agent on the same host for testing you may be able to skip this step. The server and agent should use the same certificate automatically.

#### 3.5) Run Puppet Agent

The following command will run Puppet agent in test mode using the default configuration file. This test requires a Puppet server to connect to.

```bash
puppet agent -t
```

**_Note:_** *You may encounter a `puppet: command not found` error message on SLES 15 SP2, run the following command to manually link the executable to the system `PATH`: `sudo ln -s /usr/lib64/ruby/gems/2.5.0/gems/puppet-7.4.1/bin/puppet /usr/local/bin/puppet`*

## References:

- [https://puppetlabs.com/](https://puppetlabs.com/)
- [Run Puppet Server from source](https://puppet.com/docs/puppetserver/latest/dev_running_from_source.html#running-the-agent)
- [Puppet packages and versions](https://puppet.com/docs/puppet/latest/about_agent.html)

