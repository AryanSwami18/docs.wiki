# Building TensorFlow Serving

The instructions provided here specify the steps to build TensorFlow Serving version 2.2.0 on Linux on IBM Z for the following distributions:

* Ubuntu (18.04, 20.04)

### _**General Notes:**_ 
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._


## Step 1: Build and Install TensorFlow-Serving

#### 1.1) Build using script

TensorFlow-Serving can be built manually using STEP 1.2.

Use the following commands to build TensorFlow-Serving using the build [script](https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/TensorflowServing). Please ensure `wget` is installed.

```
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/TensorflowServing/2.2.0/build_tensorflow_serving.sh

bash build_tensorflow_serving.sh    [Provide -t option for executing build with tests]
```

If the build completes successfully, go to STEP 2. In case of error, check `logs` for more details or go to STEP 1.2 to follow manual build steps.
 
#### 1.2) Install the dependencies

 ```shell  
 export SOURCE_ROOT=/<source_root>/
 ```  
 
  * Ubuntu (18.04)
 ```shell
  sudo apt-get update
  sudo apt-get install sudo wget libhdf5-dev python3-dev python3-pip pkg-config unzip openjdk-11-jdk zip libssl-dev git python3-numpy libblas-dev liblapack-dev python3-scipy gfortran swig cython3 automake libtool -y
  sudo ldconfig
  sudo pip3 install --no-cache-dir numpy==1.16.2 future wheel backports.weakref portpicker futures h5py==2.10.0 setuptools pybind11
 ```
 
   * Ubuntu (20.04)
 ```shell
  sudo apt-get update
  sudo apt-get install sudo wget libhdf5-dev python3-dev python3-pip pkg-config unzip openjdk-11-jdk zip libssl-dev git python3-numpy libblas-dev liblapack-dev python3-scipy gfortran swig cython3 automake libtool -y
  sudo ldconfig
  sudo pip3 install --no-cache-dir numpy==1.16.2 future wheel backports.weakref portpicker futures h5py setuptools pybind11
 ```
 
  * Ensure `/usr/bin/python` points to Python3 to build TensorFlow in a Python3 environment
 ```shell  
   sudo ln -sf /usr/bin/python3 /usr/bin/python
 ```  
  
 
  * Install grpcio   
 ```shell  
  export GRPC_PYTHON_BUILD_SYSTEM_OPENSSL=True
  sudo -E pip3 install grpcio
  ```  
   
  * Build Bazel -- Instructions for building Bazel can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Bazel).
  * Build TensorFlow -- Instructions for building Tensorflow can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Tensorflow).

#### 1.3)  Install BoringSSL
* Download source code and apply patch for s390x support

  ```shell
  wget https://github.com/google/boringssl/archive/7f634429a04abc48e2eb041c81c5235816c96514.tar.gz
  tar -zxvf 7f634429a04abc48e2eb041c81c5235816c96514.tar.gz
  mv boringssl-7f634429a04abc48e2eb041c81c5235816c96514/ boringssl/
  cd boringssl/
  sed -i '/set(ARCH "ppc64le")/a \elseif (${CMAKE_SYSTEM_PROCESSOR} STREQUAL "s390x")\n\ set(ARCH "s390x")' src/CMakeLists.txt
  sed -i '/OPENSSL_PNACL/a \#elif defined(__s390x__)\n\#define OPENSSL_64_BIT' src/include/openssl/base.h
  ```


#### 1.4)  Build TensorFlow-Serving

* Download source code
  ```shell
  cd $SOURCE_ROOT
  git clone https://github.com/tensorflow/serving
  cd serving
  git checkout 2.2.0
  ```  

* Apply patches

  ```shell
  export PATCH_URL="https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/TensorflowServing/2.2.0/patch"
  wget -O tfs_patch.diff $PATCH_URL/tfs_patch.diff
  sed -i "s?source_root?$SOURCE_ROOT?" tfs_patch.diff
  git apply tfs_patch.diff
  cd $SOURCE_ROOT/tensorflow
  wget -O tf_patch.diff $PATCH_URL/tf_patch.diff
  git apply tf_patch.diff
  ```

* Build TensorFlow-Serving
  
  Tensorflow-serving can be built as follows:
  
  * _To build entire tree:_

  ```shell
  cd $SOURCE_ROOT/serving
  bazel --host_jvm_args="-Xms1024m" --host_jvm_args="-Xmx2048m" build  --local_resources 5000,1.0,1.0 --verbose_failures --host_javabase="@local_jdk//:jdk" -c opt tensorflow_serving/...
  ``` 
  
  * _To build tensorflow_model_server target:_
  
  ```shell
  cd $SOURCE_ROOT/serving
  bazel --host_jvm_args="-Xms1024m" --host_jvm_args="-Xmx2048m" build  --local_resources 5000,1.0,1.0 --verbose_failures --host_javabase="@local_jdk//:jdk" -c opt tensorflow_serving/model_servers:tensorflow_model_server
  ``` 
   **Note:** TensorFlow-Serving build is resource intensive operation. If build continues to fail try increasing the swap space and reduce the number of concurrent jobs by specifying `--jobs=n` in the build command above, where `n` is the number of concurrent jobs.

  
  Copy binary to access it from anywhere, make sure /usr/local/bin is in $PATH. Run command:
  
  ```bash
  cp bazel-bin/tensorflow_serving/model_servers/tensorflow_model_server /usr/local/bin/.
  tensorflow_model_server --version
  ```
   
#### 1.5)  Build and Install TensorFlow-Serving API

   There are two ways of installing TensorFlow-Serving API:
   
  * _Using the compiled source tree from above:_
 
  ```shell  
  cd $SOURCE_ROOT/serving
  bazel --host_jvm_args="-Xms1024m" --host_jvm_args="-Xmx2048m" build  --verbose_failures //tensorflow_serving/tools/pip_package:build_pip_package
  bazel-bin/tensorflow_serving/tools/pip_package/build_pip_package /tmp/tfserving_wheel
  sudo pip3 --no-cache-dir install --upgrade /tmp/tfserving_wheel/tensorflow_serving_api-*.whl
  ```  

  * _Using the Python Package Index:_
  ```bash
 sudo pip3 install tensorflow-serving-api==2.2.0
 ```
 
  **Note:** In case an error is observed during install, you can
 * _Upgrade cython and uninstall enum34:_
  
 ```bash
 sudo pip3 install --upgrade cython && sudo pip3 uninstall -y enum34
 ```
 
 * _Reinstall:_
 ```bash
 sudo pip3 --no-cache-dir install --upgrade /tmp/tfserving_wheel/tensorflow_serving_api-*.whl
 ```
   
## Step 2: Verify TensorFlow-Serving (Optional)  
* Run TensorFlow serving from command Line

```bash
   tensorflow_model_server --rest_api_port=8501 --model_name=<model_name> --model_base_path=<model_path> &
   curl -d '{"instances": [1.0, 2.0, 5.0]}'     -X POST http://localhost:8501/v1/models/<model_name>:predict
   ```
   
   * _For example:_
  ```bash
   export TESTDATA="$SOURCE_ROOT/serving/tensorflow_serving/servables/tensorflow/testdata"
   tensorflow_model_server --rest_api_port=8501 --model_name=half_plus_two --model_base_path=$TESTDATA/saved_model_half_plus_two_cpu &
   curl -d '{"instances": [1.0, 2.0, 5.0]}'     -X POST http://localhost:8501/v1/models/half_plus_two:predict
   ```
  Output should look like:
  ```
  {
      "predictions": [2.5, 3.0, 4.5]
  }
  ```

## Step 3: Execute Test Suite (Optional)  

* Run complete testsuite  

  ```shell  
  cd $SOURCE_ROOT/serving
   bazel --host_jvm_args="-Xms1024m" --host_jvm_args="-Xmx2048m" test --host_javabase="@local_jdk//:jdk" --test_tag_filters=-gpu,-benchmark-test -k --build_tests_only --test_output=errors --verbose_failures -c opt tensorflow_serving/...
  ```  
  **Note:** `tensorflow_model_server_test`, `tflite_session_test` and `saved_model_bundle_factory_test` testcases require model files to be regenerated on s390x.  For `tflite`, create and use a new model file using:
  ```bash
  sudo rm -rf /tmp/saved_model_half_plus_two*
  sudo python $SOURCE_ROOT/serving/tensorflow_serving/servables/tensorflow/testdata/saved_model_half_plus_two.py
  sudo cp /tmp/saved_model_half_plus_two_tflite/model.tflite $SOURCE_ROOT/serving/tensorflow_serving/servables/tensorflow/testdata/saved_model_half_plus_two_tflite/00000123/
  ```
  Saved model used by  `tensorflow_model_server_test` can be regenerated using [this](https://github.com/tensorflow/text/blob/master/oss_scripts/model_server/save_models.py) script.  A known [issue](https://github.com/tensorflow/tensorflow/issues/41652) exists which outlines the underline cause of this testcase failure.
  
## References:
   https://www.tensorflow.org/tfx/guide/serving
   https://github.com/tensorflow/serving
