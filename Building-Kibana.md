# Building Kibana

The instructions provided below specify the steps to install [Kibana](https://www.elastic.co/products/kibana) 7.3.0 on Linux on IBM Z for following distributions:

*   RHEL (7.5, 7.6, 7.7)
*   SLES 12 SP4
*   Ubuntu (16.04, 18.04)

_**General Notes:**_
*   _When following the steps below please use a standard permission user unless otherwise specified._
*   _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Building and Installing Kibana

#### 1) Build using script

If you want to build Kibana using manual steps, go to STEP 2.

Use the following commands to build Kibana using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Kibana). Please make sure you have wget installed.
```
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Kibana/7.3.0/build_kibana.sh

# Build Kibana
bash build_kibana.sh
```
If the build completes successfully, go to STEP 7. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.


#### 2) Install build dependencies
```bash
export SOURCE_ROOT=/<source_root>/
```

*   RHEL (7.5, 7.6, 7.7)
    ```sh
    sudo yum install -y autoconf automake bzip2 gcc-c++ git gzip libtool make openssl-devel python tar wget zlib-devel patch
    ```

    *   Install GCC 4.9.4 for Node.js

        ```sh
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
        ```

*   SLES 12 SP4
    ```sh
    sudo zypper install -y curl git gcc-c++ gzip libopenssl-devel make python tar wget patch
    ```

*   Ubuntu (16.04, 18.04)
    ```sh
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

```
cd $SOURCE_ROOT
curl -o- -L https://yarnpkg.com/install.sh | bash
export PATH="$HOME/.yarn/bin:$HOME/.config/yarn/global/node_modules/.bin:$PATH"
```

#### 5) Installing Kibana

*   Download Kibana
    ```bash
    cd $SOURCE_ROOT
    git clone https://github.com/elastic/kibana.git
    cd kibana
    git checkout v7.3.0
    ```

*   Create patch file `kibana_patch.diff`:
    ```diff
    diff --git a/bin/kibana b/bin/kibana
    index 39c6180..f53f866 100755
    --- a/bin/kibana
    +++ b/bin/kibana
    @@ -14,7 +14,7 @@ while [ -h "$SCRIPT" ] ; do
     done

     DIR="$(dirname "${SCRIPT}")/.."
    -NODE="${DIR}/node/bin/node"
    +NODE="/usr/bin/node"
     test -x "$NODE"
     if [ ! -x "$NODE" ]; then
       echo "unable to find usable node.js executable."
    diff --git a/package.json b/package.json
    index 375745e..e3b5e74 100644
    --- a/package.json
    +++ b/package.json
    @@ -350,7 +350,7 @@
         "chance": "1.0.18",
         "cheerio": "0.22.0",
         "chokidar": "3.0.1",
    -    "chromedriver": "^75.1.0",
    +    "chromedriver": "2.33.2",
         "classnames": "2.2.6",
         "dedent": "^0.7.0",
         "delete-empty": "^2.0.0",
    diff --git a/x-pack/package.json b/x-pack/package.json
    index 15a326b..6dad136 100644
    --- a/x-pack/package.json
    +++ b/x-pack/package.json
    @@ -176,7 +176,6 @@
         "@elastic/javascript-typescript-langserver": "^0.2.1",
         "@elastic/lsp-extension": "^0.1.2",
         "@elastic/node-crypto": "^1.0.0",
    -    "@elastic/nodegit": "0.25.0-alpha.22",
         "@elastic/numeral": "2.3.3",
         "@elastic/request-crypto": "^1.0.2",
         "@kbn/babel-preset": "1.0.0",
    ```

    ```
    git apply kibana_patch.diff
    ```

*   Bootstrap Kibana
    ```
    yarn kbn bootstrap --oss
    ```

*   Install Elastic NodeGit
    ```
    cd node_modules/@elastic/
    git clone https://github.com/elastic/nodegit.git
    cd nodegit
    git checkout v0.25.0-alpha.22
    ```

*   Create patch file `nodegit_patch.diff`:
    ```diff
    diff --git a/generate/templates/templates/binding.gyp b/generate/templates/templates/binding.gyp
    index e663e3c..bf28f6c 100644
    --- a/generate/templates/templates/binding.gyp
    +++ b/generate/templates/templates/binding.gyp
    @@ -173,14 +173,8 @@
             ],
             [
               "OS=='linux'", {
    -          "libraries": [
    -            "/usr/local/lib/libcurl.a",
    -            "/usr/local/ssl/lib/libssl.a",
    -            "/usr/local/ssl/lib/libcrypto.a"
    -          ],
    -          "defines": ["_FIND_ROOT_CERTS=1"],
    -          "ldflags": [
    -            "-static-libstdc++"
    +          "cflags": [
    +            "-std=c++11",
               ],
             }
             ],
    ```
    ```
    git apply nodegit_patch.diff
    ```

*   Building NodeGit
    ```
    npm install
    ```

*   Build Kibana
    ```
    cd $SOURCE_ROOT/kibana
    yarn build --skip-os-packages --oss
    ```

#### 6) Install Kibana

```
cd $SOURCE_ROOT/kibana
sudo mkdir /usr/share/kibana/
sudo tar -xzf target/kibana-oss-7.3.0-SNAPSHOT-linux-x86_64.tar.gz -C /usr/share/kibana --strip-components 1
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

**Note:** For more information regarding configuring Kibana, please visit [here](https://www.elastic.co/guide/en/kibana/7.3/settings.html).

## References
[https://www.elastic.co/products/kibana](https://www.elastic.co/products/kibana)