# Building Kibana

The instructions provided below specify the steps to install [Kibana](https://www.elastic.co/products/kibana) 7.11.2 on Linux on IBM Z for following distributions:

* RHEL (7.8, 7.9, 8.1, 8.2, 8.3)
* SLES 15 SP2
* Ubuntu (18.04, 20.04)

_**General Notes:**_

* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Build and Install Kibana

### 1) Build using script

If you want to build Kibana using manual steps, go to STEP 2.

Use the following commands to build Kibana using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Kibana). Please make sure you have wget installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Kibana/7.11.2/build_kibana.sh

# Build Kibana
bash build_kibana.sh
```

If the build completes successfully, go to STEP 8. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

### 2) Install build dependencies

```bash
export SOURCE_ROOT=/<source_root>/
```

* RHEL (7.8, 7.9)

  ```bash
  sudo yum install -y autoconf automake bzip2 gcc-c++ git gzip libtool make openssl-devel python tar wget zlib-devel patch curl pixman-devel.s390x cairo cairo-devel cairomm-devel libjpeg-turbo-devel pango pango-devel pangomm pangomm-devel giflib-devel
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

* RHEL (8.1, 8.2, 8.3)

  ```bash
  sudo yum install -y autoconf automake bzip2 gcc-c++ git gzip libtool make openssl-devel python2 tar wget zlib-devel curl pkgconf-pkg-config pixman-devel.s390x cairo cairo-devel cairomm-devel libjpeg-turbo-devel pango pango-devel pangomm pangomm-devel giflib-devel xz
  ```

* SLES 15 SP2

  ```bash
  sudo zypper install -y autoconf automake bzip2 gcc-c++ git gzip libtool make openssl-devel python2 tar wget zlib-devel curl libjpeg8-devel libpixman-1-0-devel cairomm1_0-devel pangomm1_4-devel pkg-config giflib-devel xz
  ```

 * Ubuntu (18.04, 20.04)

   ```bash
   sudo apt-get update
   sudo apt-get install -y curl git g++ gzip libssl-dev make python tar wget patch pkg-config libpixman-1-dev libcairo2-dev libpangocairo-1.0-0 libpango1.0-dev libjpeg-dev libre2-dev xz-utils
   ```

#### 3) Install Node.js

```bash
cd $SOURCE_ROOT
sudo mkdir -p /usr/local/lib/nodejs
wget https://nodejs.org/dist/v14.16.0/node-v14.16.0-linux-s390x.tar.xz
sudo tar xf node-v14.16.0-linux-s390x.tar.xz -C /usr/local/lib/nodejs
sudo ln -sf /usr/local/lib/nodejs/node-v14.16.0-linux-s390x/bin/* /usr/bin/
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
  git checkout v7.11.2
  ```

* Build `re2`

  ```bash
  cd $SOURCE_ROOT
  git clone https://github.com/uhop/node-re2.git
  cd node-re2 && git checkout 1.15.4
  git submodule update --init --recursive
  npm install
  gzip -c build/Release/re2.node > $SOURCE_ROOT/linux-s390x-83.gz
  mkdir -p $SOURCE_ROOT/kibana/.native_modules/re2/
  cp $SOURCE_ROOT/linux-s390x-83.gz $SOURCE_ROOT/kibana/.native_modules/re2/
  ```

* Apply source code patch:

  ```bash
  cd $SOURCE_ROOT/kibana
  wget https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Kibana/7.11.2/patch/kibana_patch.diff
  git apply kibana_patch.diff
  ```

* Apply `register_git_hook.diff` (Only for RHEL 7.x)

  ```bash
  cd $SOURCE_ROOT/kibana
  wget https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Kibana/7.11.2/patch/register_git_hook.diff
  git apply register_git_hook.diff
  ```

* Bootstrap Kibana

  ```bash
  yarn kbn bootstrap --oss
  ```

* Build Kibana

  ```bash
  cd $SOURCE_ROOT/kibana
  export NODE_OPTIONS="--max_old_space_size=4096"
  yarn build --skip-os-packages --oss
  ```

#### 6) Test (Optional)
```bash
cd $SOURCE_ROOT/kibana
yarn test:jest
```
_**Note:**_

_Some test case failures can be ignored as they are seen on x86 also._

_Tests case failures `lib/config.test.ts`, `verify_existing_node_builds_task.test.ts`, `install/zip.test.js`, `download_node_builds_task.test.ts` and `extract_node_builds_task.test.ts` are not related to functionality and can be safely ignored._

#### 7) Install Kibana

```bash
cd $SOURCE_ROOT/kibana
sudo mkdir /usr/share/kibana/
sudo tar -xzf target/kibana-oss-7.11.2-SNAPSHOT-linux-s390x.tar.gz -C /usr/share/kibana --strip-components 1
sudo ln -sf /usr/share/kibana/bin/* /usr/bin/

sudo groupadd [username]
sudo chown [username]:[username] -R /usr/share/kibana/
```

#### 8) Start Kibana

Kibana requires an Elasticsearch instance to be running.

Set Kibana home directory `export KIBANA_HOME=/usr/share/kibana/`. You may start Kibana and also update the Kibana configuration file `$KIBANA_HOME/config/kibana.yml`.

```bash
kibana
```

Open your browser and go to `https://<HOST_IP>:5601` to make sure the Kibana installation works.


_**Note:**_

* _In order to access Kibana server through web browser, you might need to change `server.host` field in `$KIBANA_HOME/config/kibana.yml` to `0.0.0.0`. See [here](https://discuss.elastic.co/t/how-to-access-kibana-from-remote-machines/98487/10) for more information_
* _For more information regarding configuring Kibana, please visit [here](https://www.elastic.co/guide/en/kibana/7.8/settings.html)_

## References

<https://www.elastic.co/products/kibana>  
