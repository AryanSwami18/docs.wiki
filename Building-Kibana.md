# Building Kibana

The instructions provided below specify the steps to install [Kibana](https://www.elastic.co/products/kibana) 7.6.1 on Linux on IBM Z for following distributions:

* RHEL (7.5, 7.6, 7.7)
* SLES (12 SP4, 12 SP5)
* Ubuntu (16.04, 18.04)

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Building and Installing Kibana

### 1) Build using script

If you want to build Kibana using manual steps, go to STEP 2.

Use the following commands to build Kibana using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Kibana). Please make sure you have wget installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Kibana/7.6.1/build_kibana.sh

# Build Kibana
bash build_kibana.sh
```

If the build completes successfully, go to STEP 7. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

### 2) Install build dependencies

```bash
export SOURCE_ROOT=/<source_root>/
```

* RHEL (7.5, 7.6, 7.7)

  ```bash
  sudo yum install -y autoconf automake bzip2 gcc-c++ git gzip libtool make openssl-devel python tar wget zlib-devel patch
  ```

  * Install GCC 4.9.4 for Node.js

    ```bash
    cd $SOURCE_ROOT
    wget http://ftp.gnu.org/gnu/gcc/gcc-4.9.4/gcc-4.9.4.tar.gz
    tar xzf gcc-4.9.4.tar.gz
    cd gcc-4.9.4/
    ./contrib/download_prerequisites
    mkdir build
    cd build/
    ../configure --enable-shared --disable-multilib --enable-threads=posix --with-system-zlib --enable-languages=c,c++
    make
    sudo make install
    export PATH=/usr/local/bin:$PATH
    export LD_LIBRARY_PATH=/usr/local/lib64:$LD_LIBRARY_PATH
    rm -rf $SOURCE_ROOT/gcc-4.9.4
    ```

* SLES (12 SP4, 12 SP5)

  ```bash
  sudo zypper install -y curl git gcc-c++ gzip libopenssl-devel make python tar wget patch
  ```

* Ubuntu (16.04, 18.04)

  ```bash
  sudo apt-get update
  sudo apt-get install -y curl git g++ gzip libssl-dev make python tar wget patch
  ```

#### 3) Install Node.js 10.15.2

```bash
cd $SOURCE_ROOT
sudo mkdir -p /usr/local/lib/nodejs
wget https://nodejs.org/dist/v10.15.2/node-v10.15.2-linux-s390x.tar.gz
sudo tar xzvf node-v10.15.2-linux-s390x.tar.gz -C /usr/local/lib/nodejs
sudo ln -s /usr/local/lib/nodejs/node-v10.15.2-linux-s390x/bin/* /usr/bin/
```

#### 4) Install Yarn

```bash
cd $SOURCE_ROOT
curl -o- -L https://yarnpkg.com/install.sh | bash
export PATH="$HOME/.yarn/bin:$HOME/.config/yarn/global/node_modules/.bin:$PATH"
```

#### 5) Installing Kibana

* Download Kibana

  ```bash
  cd $SOURCE_ROOT
  git clone https://github.com/elastic/kibana.git
  cd kibana
  git checkout v7.6.1
  ```

* Apply source code patch:

 
  ```bash
  wget https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Kibana/7.6.1/patch/kibana_patch.diff
  git apply kibana_patch.diff
  ```

* Apply `register_git_hook.diff` (Only for RHEL)

 ```bash
  wget https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Kibana/7.6.1/patch/register_git_hook.diff
  git apply register_git_hook.diff
  ```

* Bootstrap Kibana

  ```bash
  yarn kbn bootstrap --oss
  ```

* Build Kibana

  ```bash
  cd $SOURCE_ROOT/kibana
  yarn build --skip-os-packages --oss
  ```

#### 6) Install Kibana

```bash
cd $SOURCE_ROOT/kibana
sudo mkdir /usr/share/kibana/
sudo tar -xzf target/kibana-oss-7.6.1-SNAPSHOT-linux-x86_64.tar.gz -C /usr/share/kibana --strip-components 1
sudo ln -sf /usr/share/kibana/bin/* /usr/bin/

sudo groupadd [username]
sudo chown [username]:[username] -R /usr/share/kibana/
```

#### 7) Start Kibana

Kibana requires an Elasticsearch instance to be running.

Set Kibana home directory `export KIBANA_HOME=/usr/share/kibana/`. You may start Kibana and also update the Kibana configuration file `$KIBANA_HOME/config/kibana.yml`.

```bash
kibana
```

Open your browser and go to `https://<HOST_IP>:5601` to make sure the Kibana installation works.


_**Note:**_

* _In order to access Kibana server through web browser, you might need to change `server.host` field in `$KIBANA_HOME/config/kibana.yml` to `0.0.0.0`. See [here](https://discuss.elastic.co/t/how-to-access-kibana-from-remote-machines/98487/10) for more information_
* _For more information regarding configuring Kibana, please visit [here](https://www.elastic.co/guide/en/kibana/7.6/settings.html)_

## References

<https://www.elastic.co/products/kibana>  
