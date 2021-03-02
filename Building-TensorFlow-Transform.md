# Building TensorFlow Transform

The instructions provided below specify the steps to build TensorFlow Transform version 0.26.0 on Linux on IBM Z for the following distributions:

* Ubuntu (18.04, 20.04)

### _**General Notes:**_ 
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._


## Step 1: Build and Install TensorFlow Transform v0.26.0

#### 1.1) Build using script

If you want to build TensorFlow Transform using manual steps, go to STEP 1.2.

Use the following commands to build TensorFlow Transform using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/TensorflowTransform/0.26.0/build_tensorflow_transform.sh). Please make sure you have wget installed.

```
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/TensorflowTransform/0.26.0/build_tensorflow_transform.sh

# Build TensorFlow Transform
bash build_tensorflow_transform.sh    [Provide -t option for executing build with tests]
```

If the build completes successfully, go to STEP 2. In case of error, check `logs` for more details or go to STEP 1.2 to follow manual build steps.
 
#### 1.2) Install the dependencies

 ```bash
 export SOURCE_ROOT=/<source_root>/
 ```

  * Ubuntu (18.04)
 ```shell
  sudo apt-get update
  sudo apt-get install -y wget build-essential libffi-dev libjemalloc-dev libboost-dev libboost-filesystem-dev libboost-system-dev libboost-regex-dev autoconf automake libtool make unzip python3 python3-pip flex bison
 ```
 
  * Ubuntu (20.04)
 ```shell
  sudo apt-get update
  sudo apt-get install -y wget build-essential cmake libffi-dev libjemalloc-dev libboost-dev libboost-filesystem-dev libboost-system-dev libboost-regex-dev autoconf automake libtool make unzip python3 python3-pip flex bison
 ```

#### 1.3)  Build and Install TensorFlow

  * Instructions for building TensorFlow can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-TensorFlow/70fbb3034b6e2fec86f728b8294b4b8aa1e53e71).
  
    _**Note:** numpy 1.19.5 version is needed to build Tensorflow v2.3.1, if you are following the Build Instructions please run `sudo pip3 install numpy==1.19.5` in step 1.2 Install the dependencies._

#### 1.4)  Build and Install Apache Arrow 0.17.0

  * Build CMake 3.19.2 (for 18.04 only)
  ```bash
   cd $SOURCE_ROOT
   wget https://cmake.org/files/v3.19/cmake-3.19.2.tar.gz
   tar -xzf cmake-3.19.2.tar.gz
   cd cmake-3.19.2
   ./bootstrap --prefix=/usr
   make
   sudo make install
  ```

  * Download source code
  ```bash
   cd $SOURCE_ROOT
   git clone https://github.com/apache/arrow.git
   cd arrow
   git checkout apache-arrow-0.17.0
  ```
  * Apply the following patch
  ```bash
  export PATCH_URL="https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/TensorflowTransform/0.26.0/patch/arrow.patch"
  curl -o arrow.patch $PATCH_URL
  git apply --ignore-whitespace arrow.patch
  ```
  * Build and install Arrow C++ library
  ```bash
   cd $SOURCE_ROOT/arrow/cpp
   mkdir release
   cd release
   export LD_LIBRARY_PATH=/usr/local/lib:$LD_LIBRARY_PATH
   cmake -DCMAKE_INSTALL_PREFIX=/usr/local \
      -DCMAKE_INSTALL_LIBDIR=lib \
      -DARROW_PARQUET=ON \
      -DARROW_PYTHON=ON \
      -DCMAKE_BUILD_TYPE=Release \
      ..
   make -j4
   sudo make install
  ```

  * Install/Update python packages version
  ```bash
   sudo apt remove --purge cython3 -y
   sudo pip3 install 'avro-python3==1.9.1' 'setuptools>=41.0.0' 'Cython>=0.29' 'httplib2<0.18.0,>=0.8'
  ```

  * Build and install pyarrow library
  ```bash
   cd $SOURCE_ROOT/arrow/python
   export ARROW_BUILD_TYPE='release' && export PYARROW_WITH_PARQUET=1
   python setup.py build_ext --build-type=$ARROW_BUILD_TYPE --bundle-arrow-cpp bdist_wheel
   sudo pip3 install dist/*.whl
  ```

#### 1.5)  Build and Install Protobuf 3.14.0
  * Build and install Protobuf
  ```bash
   sudo pip3 install pip --upgrade
   sudo pip3 uninstall protobuf -y
   cd $SOURCE_ROOT
   git clone https://github.com/protocolbuffers/protobuf.git
   cd protobuf/
   git submodule update --init --recursive
   git checkout v3.14.0
   ./autogen.sh
   CXXFLAGS="-fPIC -g -O2" ./configure --prefix=/usr
   make; sudo make install
   sudo ldconfig
   cd python/
   sudo python3 setup.py bdist_wheel --cpp_implementation --compile_static_extension
   sudo pip3 install dist/*.whl
  ```

#### 1.6)  Build and Install Apache Beam 2.25.0
  * Build and install Apache Beam
  ```bash
   cd $SOURCE_ROOT
   git clone https://github.com/apache/beam.git
   cd beam
   git checkout v2.25.0
   cd sdks/python/
   sudo pip3 install -r build-requirements.txt
   sudo pip3 install -e .
  ```

#### 1.7)  Build and Install tfx-bsl 0.26.0
  
  * Download source code
  ```bash
   cd $SOURCE_ROOT
   git clone https://github.com/tensorflow/tfx-bsl.git
   cd tfx-bsl
   git checkout v0.26.0
  ```

  * Build and install
  ```bash
   export JAVA_HOME=/usr/lib/jvm/java-11-openjdk-s390x
   export PATH=$JAVA_HOME/bin:$PATH:$SOURCE_ROOT/bazel-s390x/output
   sudo env "PATH=${PATH}" python3 setup.py bdist_wheel
   sudo pip3 install dist/*.whl
  ```
  _**Note:** If wheel install fails with `ERROR: Cannot uninstall 'PyYAML'...`, please run `sudo -H pip3 install --ignore-installed PyYAML'` and reinstall the wheel._

#### 1.8) Install TensorFlow Transform from binary

  ```shell
    sudo pip3 install tensorflow-transform==0.26.0
  ```

#### 1.9)  Install TensorFlow Transform from source (optional)
It is also possible to build and install TensorFlow Transform manually. This step is required if you intend to run the test cases as in Step 3.

  * Download source code
  ```bash
   cd $SOURCE_ROOT
   git clone https://github.com/tensorflow/transform.git
   cd transform
   git checkout v0.26.0
  ```  

  * Apply the following patch
  ```bash
  export PATCH_URL="https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/TensorflowTransform/0.26.0/patch/tft.patch"
  curl -o tft.patch $PATCH_URL
  git apply --ignore-whitespace tft.patch
  ```

  * Build and install
  ```shell
   sudo python3 setup.py install
  ```

  _**Note:** If any other particular version of a python package is required during installation, please run `sudo pip3 install '<package-name>==<version>'` to install it:_

## Step 2: Verify TensorFlow Transform (Optional)  
* Run TensorFlow Transform from command Line

  ```bash
   $ cd $SOURCE_ROOT
   $ /usr/bin/python3
    >>> import tensorflow as tf
    >>> import tensorflow_transform as tft
    >>> tft.version.__version__
    '0.26.0'
    >>>
  ```  

## Step 3: Execute Test Suite (Optional)  

* Run complete testsuite  

  ```bash  
  python3 -m unittest discover -v -p '*_test.py'
  ```  

* Following four test cases fail on s390x due to tolerance [issue](https://github.com/tensorflow/transform/issues/213):
 1. testTukeyHHAnalyzersWithDenseInputstukey_float32in_reduce(tensorflow_transform.beam.tukey_hh_params_integration_test.TukeyHHParamsIntegrationTest)
 2. testTukeyHHAnalyzersWithDenseInputstukey_float32in_reduce(tensorflow_transform.beam.tukey_hh_params_integration_v2_test.TukeyHHParamsIntegrationV2Test)
 3. testTukeyHHAnalyzersWithSparseInputs_float32in_reduce(tensorflow_transform.beam.tukey_hh_params_integration_test.TukeyHHParamsIntegrationTest)
 4. testTukeyHHAnalyzersWithSparseInputs_float32in_reduce(tensorflow_transform.beam.tukey_hh_params_integration_v2_test.TukeyHHParamsIntegrationV2Test)

* Tolerance can be adjusted by applying the following patch:
```diff --git a/tensorflow_transform/test_case.py b/tensorflow_transform/test_case.py
index 936481a..a2afddb 100644
--- a/tensorflow_transform/test_case.py
+++ b/tensorflow_transform/test_case.py
@@ -291,7 +291,7 @@ class TransformTestCase(parameterized.TestCase, tf.test.TestCase):
         isinstance(a_value, np.ndarray) and a_value.dtype == np.object):
       self.assertAllEqual(a_value, b_value)
     else:
-      self.assertAllClose(a_value, b_value)
+      self.assertAllClose(a_value, b_value, rtol=7.8e-06, atol=7.8e-06)

   def AssertVocabularyContents(self, vocab_file_path, file_contents):
     if vocab_file_path.endswith('.tfrecord.gz'):
```
## References:
   https://www.tensorflow.org/tfx/transform/api_docs/python/tft 
   https://github.com/tensorflow/transform
