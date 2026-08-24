# Building TensorFlow Transform

The instructions provided below specify the steps to build [TensorFlow Transform](https://www.tensorflow.org/tfx/guide/tft) version 1.16.0 on Linux on IBM Z for the following distributions:

- Ubuntu (22.04, 24.04)

### _**General Notes:**_

- _When following the steps below please use a standard permission user unless otherwise specified._
- _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## 1. Build and Install TensorFlow Transform v1.16.0

### 1.1. Build using script

If you want to build TensorFlow Transform using manual steps, go to STEP 1.2.

Use the following commands to build TensorFlow Transform using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/TensorflowTransform). Please make sure you have wget installed.

```bash
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/TensorflowTransform/1.16.0/build_tensorflow_transform.sh

# Build TensorFlow Transform
bash build_tensorflow_transform.sh    [Provide -t option for executing build with tests, -p option for choosing the Python version from {3.9, 3.10, 3.11}, if not specified, the script will use the distro provided Python version (i.e., Python 3.11).]
```

If the build completes successfully, go to STEP 2. In case of error, check `logs` for more details or go to STEP 1.2 to follow manual build steps.

### 1.2. Install the dependencies

```bash
export SOURCE_ROOT=/<source_root>/
export PYTHON_VERSION=<python_version>  #Choose Python version from {3.9, 3.10, 3.11}
export PATCH_URL="https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/TensorflowTransform/1.16.0/patch"
```

- Ubuntu 22.04

  ```shell
  sudo apt-get update
  sudo apt-get install -y build-essential cargo curl git cmake libopenblas-dev libgeos-dev
  ```
- Ubuntu 24.04

  ```shell
  sudo apt-get update
  sudo apt-get install -y build-essential cargo curl git cmake gcc-11 g++-11 libopenblas-dev libgeos-dev
  sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-11 60
  sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-11 60
  ```

### 1.3. Build and Install TensorFlow 2.18.0

- The instructions for building TensorFlow 2.18.0 can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-TensorFlow).
- Use the following commands to build TensorFlow 2.18.0 with required python version:
  
  ```bash
  cd $SOURCE_ROOT
  wget -O build_tensorflow.sh https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Tensorflow/2.18.0/build_tensorflow.sh
  bash build_tensorflow.sh -p $PYTHON_VERSION -y
  ```

### 1.4. Build and Install Apache Arrow 10.0.1

- Download source code

  ```bash
  cd $SOURCE_ROOT
  git clone -b apache-arrow-10.0.1 --depth 1 https://github.com/apache/arrow.git
  ```

- Build and install Arrow C++ library

  ```bash
  cd $SOURCE_ROOT/arrow/cpp
  mkdir release
  cd release
  cmake -DCMAKE_INSTALL_PREFIX=/usr/local \
     -DARROW_PARQUET=ON \
     -DARROW_PYTHON=ON \
     -DCMAKE_BUILD_TYPE=Release \
     ..
  make -j$(nproc)
  sudo make install
  export LD_LIBRARY_PATH=/usr/local/lib${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
  ```

- Build and install pyarrow library

  ```bash
  cd $SOURCE_ROOT/arrow/python
  curl -o pyarrow.diff ${PATCH_URL}/pyarrow.diff
  git apply pyarrow.diff
  export PYARROW_WITH_PARQUET=1
  export PYARROW_PARALLEL=4
  sed -i '2d'  requirements-build.txt
  sed -i '2a oldest-supported-numpy>=0.14; python_version<'\''3.9'\''' requirements-build.txt
  sed -i '3a numpy<2.0.0,>=1.26.0; python_version>='\''3.9'\''' requirements-build.txt
  pip3 install -r requirements-build.txt
  python setup.py build_ext bdist_wheel
  pip3 install dist/*.whl
  ```

### 1.5. Build and Install Apache Beam 2.61.0

- Build and install Apache Beam

  ```bash
  cd $SOURCE_ROOT
  echo "setuptools==80.10.1" > constraints.txt
  echo "cryptography<47" >> constraints.txt
  echo "orjson==3.10.12" >> constraints.txt
  GRPC_PYTHON_BUILD_SYSTEM_OPENSSL=True PIP_CONSTRAINT=constraints.txt pip3 install 'apache-beam[gcp]'==2.61.0
  ```

### 1.6. Build and Install tfx-bsl 1.16.1

- Download source code

  ```bash
  cd $SOURCE_ROOT
  git clone -b v1.16.1 --depth 1 https://github.com/tensorflow/tfx-bsl.git
  ```

- Build and install tfx-bsl

  ```bash
  pip3 install --upgrade pip
  sudo update-alternatives --install /usr/local/bin/pip3 pip3 /usr/local/bin/pip${PYTHON_VERSION} 50
  curl -o tfx-bsl.diff ${PATCH_URL}/tfx-bsl.diff
  cd $SOURCE_ROOT/tfx-bsl
  git apply ../tfx-bsl.diff

  sudo touch /usr/local/include/immintrin.h
  sed -i "175s/.*/      'protobuf==4.25.6;python_version>=\"3.11\"',/" setup.py  #Required only for Python 3.11
  sed -i "179s/.*/            default=\'>=2.16,<2.19\',/" setup.py
  export BAZEL_HTTP_TIMEOUT=300
  python3 setup.py bdist_wheel
  echo "setuptools==59.2.0" > constraints.txt
  PIP_CONSTRAINT=constraints.txt PIP_BUILD_CONSTRAINT=constraints.txt pip3 install dist/*.whl
  ```

### 1.7. Install TensorFlow Transform 

It is also possible to build and install TensorFlow Transform manually. This step is required if you intend to run the test cases as in Step 3.
- Install Keras
  ```bash
  pip3 install tf-keras
  ```
  
- Download source code

  ```bash
  cd $SOURCE_ROOT
  git clone -b v1.16.0 --depth 1 https://github.com/tensorflow/transform.git
  ```
  
- Build and install

  ```shell
  cd $SOURCE_ROOT/transform
  sed -i "49s/.*/      'protobuf==4.25.6;python_version>=\"3.11\"',/" setup.py  #Required only for Python 3.11
  sed -i "55s/.*/            default=\'>=2.16,<2.19\',/" setup.py
  python3 setup.py install --user
  ```

_**Note:** If any other particular version of a python package is required during installation, please run `sudo pip3 install '<package-name>==<version>'` to install it:_

## 2. Verify TensorFlow Transform (Optional)
- Run TensorFlow Transform from command Line

   ```bash
   $ cd $SOURCE_ROOT
   $ python3
    >>> import tensorflow as tf
    >>> import tensorflow_transform as tft
    >>> tft.version.__version__
    '1.16.0'
    >>>
    ```

- Follow instructions in this [tutorial](https://www.tensorflow.org/tfx/tutorials/transform/simple) to use TensorFlow Transform to preprocess data.

## 3. Execute Test Suite (Optional)

- Run the complete testsuite

   ```bash
   cd $SOURCE_ROOT/transform
   python3 -m unittest discover -v -p '*_test.py'
   ```

- Run a single test case (for example `BeamImplTest.testHandleBatchError`)

   ```bash
   cd $SOURCE_ROOT/transform
   python3 -m unittest -v tensorflow_transform/beam/impl_test.py -k BeamImplTest.testHandleBatchError
   ```

_**Note:** Test case `BeamImplTest.testNumericAnalyzersWithCompositeInputssparse_elementwise_tf.float64` fails intermittently on both s390x and Intel but will pass after an individual rerun._

## References:

- https://www.tensorflow.org/tfx/transform/api_docs/python/tft
- https://github.com/tensorflow/transform
