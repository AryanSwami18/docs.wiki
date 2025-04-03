# Building Kibana

The instructions provided below specify the steps to install [Kibana](https://www.elastic.co/products/kibana) 8.17.3 on Linux on IBM Z for following distributions:

* RHEL (8.8, 8.10, 9.2, 9.4, 9.5)
* SLES 15 SP6
* Ubuntu (22.04, 24.04)

### **_General Notes:_**

* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## 1. Build using script

If you want to build Kibana using manual steps, go to STEP 2.

Use the following commands to build Kibana using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/Kibana). Please make sure you have wget installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Kibana/8.17.3/build_kibana.sh

# Build Kibana
bash build_kibana.sh
```

If the build completes successfully, go to STEP 6. In case of error, check `logs` for more details or go to STEP 2 to follow manual build steps.

## 2. Install Dependencies

```bash
export SOURCE_ROOT=/<source_root>/
export PATCH_URL="https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Kibana/8.17.3/patch"
```

### 2.1. Install Basic Dependencies

* RHEL (8.8, 8.10, 9.2, 9.4, 9.5)

  ```bash
  sudo yum install -y --allowerasing curl git gcc-c++ gzip make python3 java-11-openjdk-devel unzip zip tar wget patch xz pkg-config expat-devel glib2-devel meson ninja-build brotli gobject-introspection-devel coreutils ed expect file gnupg2 iproute iproute-devel iputils less openssl-devel python3-devel python3-pip python3-requests python3-setuptools python3-six python3-wheel python3-pyyaml zlib-devel
  ```
  
* SLES 15 SP6

  ```bash
  sudo zypper addrepo --priority 199 http://download.opensuse.org/distribution/leap/15.6/repo/oss/ oss
  sudo zypper --gpg-auto-import-keys refresh -r oss
  sudo zypper install -y curl git gcc-c++ gcc11-c++ gzip make python3 java-11-openjdk-devel unzip zip tar wget patch xz which gawk pkg-config glib2-devel libexpat-devel cmake meson ninja gobject-introspection-devel coreutils ed expect file iproute2 iputils lcov less libopenssl-devel python3-devel python3-pip python3-requests python3-setuptools python3-six python3-wheel unzip zlib-devel python3-python-gnupg python3-PyYAML
  ```

* Ubuntu (22.04, 24.04)

    ```bash
    sudo apt-get update
    sudo apt-get install -y curl git g++-11 gzip make python3 python-is-python3 openjdk-11-jdk unzip zip tar wget patch xz-utils build-essential pkg-config libglib2.0-dev libexpat1-dev meson ninja-build brotli libgirepository1.0-dev
    ```

### 2.2. Set JAVA_HOME environment variable

```bash
export JAVA_HOME=<path to java>
export PATH=$JAVA_HOME/bin:$PATH
```

### 2.3. Install Bazel

  ```bash
  mkdir bazel && cd bazel
  wget https://github.com/bazelbuild/bazel/releases/download/5.1.1/bazel-5.1.1-dist.zip
  mkdir -p dist/bazel && cd dist/bazel
  unzip ../../bazel-5.1.1-dist.zip
  chmod -R +w .
  curl -sSL https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Bazel/5.1.1/patch/dist-md5.patch | git apply
  env EXTRA_BAZEL_ARGS="--tool_java_runtime_version=local_jdk" bash ./compile.sh
  cd $SOURCE_ROOT/bazel
  git --depth 1 -b 5.1.1 clone https://github.com/bazelbuild/bazel.git
  cd bazel
  curl -sSL https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Bazel/5.1.1/patch/bazel.patch | git apply
  cd $SOURCE_ROOT/bazel/bazel
  $SOURCE_ROOT/bazel/dist/bazel/output/bazel build -c opt --stamp --embed_label "5.1.1" //src:bazel //src:bazel_jdk_minimal //src:test_repos
  mkdir output
  cp bazel-bin/src/bazel output/bazel
  ./output/bazel build  -c opt --stamp --embed_label "5.1.1" //src:bazel //src:bazel_jdk_minimal //src:test_repos
  export PATH=$PATH:$SOURCE_ROOT/bazel/output/
  export USE_BAZEL_VERSION=$SOURCE_ROOT/bazel/output/bazel
  ```

### 2.4. Install Node.js

```bash
cd $SOURCE_ROOT
export NODE_JS_VERSION="20.18.2"
sudo mkdir -p /usr/local/lib/nodejs
wget https://nodejs.org/dist/v$NODE_JS_VERSION/node-v$NODE_JS_VERSION-linux-s390x.tar.xz
sudo tar xf node-v$NODE_JS_VERSION-linux-s390x.tar.xz -C /usr/local/lib/nodejs
export PATH=/usr/local/lib/nodejs/node-v$NODE_JS_VERSION-linux-s390x/bin:$PATH
```

### 2.5. Install Yarn

```bash
sudo chmod ugo+w -R /usr/local/lib/nodejs/node-v${NODE_JS_VERSION}-linux-s390x
npm install -g yarn
```

### 2.6. Install brotli (Only on SLES 15-SP6)

  ```bash
  cd $SOURCE_ROOT
  git clone --depth 1 -b v1.1.0 https://github.com/google/brotli.git
  cd brotli
  mkdir out && cd out
  cmake -DCMAKE_BUILD_TYPE=Release .. #need cmake 3.15+
  sudo cmake --build . --config Release --target install
  export LD_LIBRARY_PATH=/usr/local/lib64:$LD_LIBRARY_PATH
  ```

## 3. Build and Install Kibana

* Download Kibana

  ```bash
  cd $SOURCE_ROOT
  git clone --depth 1 -b v8.17.3 https://github.com/elastic/kibana.git
  cd kibana
  ```

* Apply source code patch:

  ```bash
  cd $SOURCE_ROOT/kibana
  curl -sSL $PATCH_URL/kibana_patch.diff | git apply
  ```

* Bootstrap Kibana

  ```bash
  export PLAYWRIGHT_SKIP_BROWSER_DOWNLOAD=1
  yarn kbn bootstrap
  # If build fail on this then use `yarn kbn bootstrap --force-install` or yarn config set network-timeout 600000
  ```

* Build Kibana

  ```bash
  cd $SOURCE_ROOT/kibana
  export NODE_OPTIONS="--max_old_space_size=4096"
  node scripts/build --release --skip-os-packages
  ```

## 4. Test (Optional)

* Unit tests

  ```bash
  cd $SOURCE_ROOT/kibana
  wget $PATCH_URL/unittest.sh
  bash unittest.sh
  ```

* Integration tests

  ```bash
  cd $SOURCE_ROOT/kibana
  wget $PATCH_URL/integrationtest.sh
  bash integrationtest.sh
  ```
  
* Functional tests

  ```bash
  export LD_LIBRARY_PATH=/usr/local/lib:$LD_LIBRARY_PATH
  sudo ldconfig

  cd $SOURCE_ROOT/kibana
  wget $PATCH_URL/functionaltest.sh
  bash functionaltest.sh
  ```

_**Notes:**_

* _The following test case failures can be ignored as they are seen on x86 also:_

  `packages/kbn-es/src/utils/docker.test.ts`</br>
  `packages/kbn-es/src/utils/wait_until_cluster_ready.test.ts`</br>
  `packages/kbn-alerts-grouping/src/components/alerts_grouping.test.tsx`</br>
  `packages/kbn-alerts-ui-shared/src/common/hooks/use_update_rule.test.tsx`</br>
  `packages/kbn-alerts-ui-shared/src/common/hooks/use_create_rule.test.tsx`</br>
  `packages/kbn-alerts-ui-shared/src/common/hooks/use_get_alerts_group_aggregations_query.test.tsx`</br>
  `packages/kbn-unified-data-table/src/components/data_table.test.tsx`</br>
  `packages/shared-ux/chrome/navigation/__jest__/build_nav_tree.test.tsx`</br>
  `src/dev/build/tasks/nodejs/extract_node_builds_task.test.ts`</br>
  `src/plugins/links/public/components/dashboard_link/dashboard_link_component.test.tsx`</br>
  `src/plugins/links/public/components/external_link/external_link_component.test.tsx`</br>
  `src/plugins/vis_types/vega/public/vega_visualization.test.tsx`</br>
  `node_modules/@elastic/ecs/jest.config.js`</br>
  `node_modules/@elastic/ems-client/jest.config.js`</br>
  `node_modules/@elastic/node-crypto/jest.config.js`</br>
  `node_modules/@searchkit/sdk/jest.config.js`</br>
  `node_modules/@storybook/addon-knobs/jest.config.js`</br>
  `node_modules/redux-saga-testing/jest.config.js`</br>

* _The following test case failures are not related to functionality and can be safely ignored:_

  `src/dev/build/tasks/nodejs/verify_existing_node_builds_task.test.ts`</br>
  `src/dev/build/tasks/nodejs/extract_node_builds_task.test.ts`</br>
  `src/dev/build/lib/config.test.ts`</br>
  
* _Some tests pass with below flags:_

  `TEST_BROWSER_HEADLESS=1`</br>
  `FORCE_COLOR=1`</br>
  `DISABLE_BOOTSTRAP_VALIDATION=true`</br>
  `BROWSERSLIST_IGNORE_OLD_DATA=true`</br>
  
* _Some integration/functional tests fail as they download and start Intel specific ElasticSearch binary_

* _Some X-Pack test cases will fail as X-Pack plugins are not supported on s390x_

* _Some failing test cases pass when executed individually._

## 5. Install Kibana

```bash
cd $SOURCE_ROOT/kibana
sudo mkdir /usr/share/kibana/
sudo tar -xzf target/kibana-8.17.3-linux-s390x.tar.gz -C /usr/share/kibana --strip-components 1
sudo ln -sf /usr/share/kibana/bin/* /usr/bin/

sudo groupadd [username]
sudo chown [username]:elastic -R /usr/share/kibana/
```

## 6. Start Kibana

Kibana requires an Elasticsearch instance to be running.

Set Kibana home directory `export KIBANA_HOME=/usr/share/kibana/`. You may start Kibana and also update the Kibana configuration file `$KIBANA_HOME/config/kibana.yml`.

```bash
kibana
```

Open your browser and go to `https://<HOST_IP>:5601` to make sure the Kibana installation works.


_**Note:**_

* _When Kibana is run for the first time, it generates a unique link in your terminal which can be used to enroll your Kibana instance with Elasticsearch. See [here](https://www.elastic.co/guide/en/kibana/8.17/start-stop.html) for more information on starting Kibana._
* _In order to access Kibana server through web browser, you might need to change `server.host` field in `$KIBANA_HOME/config/kibana.yml` to `0.0.0.0`. See [here](https://discuss.elastic.co/t/how-to-access-kibana-from-remote-machines/98487/10) for more information._
* _For more information regarding configuring Kibana, please visit [here](https://www.elastic.co/guide/en/kibana/8.17/settings.html)._

## References

- https://www.elastic.co/products/kibana
