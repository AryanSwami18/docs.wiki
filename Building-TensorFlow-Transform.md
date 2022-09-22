# Building TensorFlow Transform

The instructions provided below specify the steps to build [TensorFlow Transform](https://www.tensorflow.org/tfx/guide/tft) version 1.10.1 on Linux on IBM Z for the following distributions:

- Ubuntu (18.04, 20.04, 22.04)

### _**General Notes:**_

- _When following the steps below please use a standard permission user unless otherwise specified._
- _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Build and Install TensorFlow Transform v1.10.1

#### 1.1) Build using script

If you want to build TensorFlow Transform using manual steps, go to STEP 1.2.

Use the following commands to build TensorFlow Transform using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/TensorflowTransform/1.10.1/build_tensorflow_transform.sh). Please make sure you have wget installed.

```
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/TensorflowTransform/1.10.1/build_tensorflow_transform.sh

# Build TensorFlow Transform
bash build_tensorflow_transform.sh    [Provide -t option for executing build with tests]
```

If the build completes successfully, go to STEP 2. In case of error, check `logs` for more details or go to STEP 1.2 to follow manual build steps.

#### 1.2) Install the dependencies

```bash
export SOURCE_ROOT=/<source_root>/
```

- Ubuntu (18.04, 20.04)

  ```shell
  sudo apt-get update
  sudo apt-get install -y build-essential cargo curl
  ```

- Ubuntu 22.04

  ```shell
  sudo apt-get update
  sudo apt-get install -y build-essential cargo curl cmake
  ```

#### 1.3) Build and Install TensorFlow 2.9.1

- For Ubuntu 20.04, instructions for building TensorFlow 2.9.1 can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-TensorFlow).
- For Ubuntu 18.04, use the following commands to build TensorFlow 2.9.1:
   ```bash
   cd $SOURCE_ROOT
   wget -O build_tensorflow.sh https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Tensorflow/2.9.1/build_tensorflow.sh
   # Change python version to 3.9.7
   sed -i "s#3.10.4#3.9.7#" build_tensorflow.sh
   bash build_tensorflow.sh -y
   ```
- For Ubuntu 22.04, use the following commands to build TensorFlow 2.9.1:
   ```bash
   cd $SOURCE_ROOT
   wget -O build_tensorflow.sh https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Tensorflow/2.9.1/build_tensorflow.sh
   # Build python v3.9.7 from source
   sed -i "271 i sudo apt-get install -y libblas-dev\n\twget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Python3/3.9.7/build_python3.sh\n\tsed -i 's/apt-get install/DEBIAN_FRONTEND=noninteractive apt-get install/g' build_python3.sh\n\tsed -i 's/ubuntu-21.04/ubuntu-22.04/g'  build_python3.sh\n\tbash build_python3.sh -y\n\tsudo update-alternatives --install /usr/local/bin/python python /usr/local/bin/python3 40\n\tsudo ldconfig" build_tensorflow.sh
   bash build_tensorflow.sh -y
   ```

#### 1.4) Build and Install Apache Arrow 6.0.0

- Install CMake on Ubuntu 22.04
  ```bash
  sudo apt-get install -y cmake
  ```

- Build CMake 3.21.2 (only on Ubuntu (18.04, 20.04))

  ```bash
  cd $SOURCE_ROOT
  wget https://github.com/Kitware/CMake/releases/download/v3.21.2/cmake-3.21.2.tar.gz
  tar -xzf cmake-3.21.2.tar.gz
  cd cmake-3.21.2
  ./bootstrap --prefix=/usr
  make
  sudo make install
  ```

- Download source code

  ```bash
  cd $SOURCE_ROOT
  git clone https://github.com/apache/arrow.git
  cd arrow
  git checkout apache-arrow-6.0.0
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
  make -j4
  sudo make install
  export LD_LIBRARY_PATH=/usr/local/lib${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
  ```
- Build and install pyarrow library

  ```bash
  cd $SOURCE_ROOT
  sudo pip3 install pyarrow==6.0.0
  ```
  
#### 1.5) Build and Install Protobuf 3.19.4

- Build and install Protobuf

  ```bash
  sudo pip3 uninstall protobuf -y
  cd $SOURCE_ROOT
  git clone https://github.com/protocolbuffers/protobuf.git
  cd protobuf/
  git submodule update --init --recursive
  git checkout v3.19.4
  ./autogen.sh
  CXXFLAGS="-fPIC -g -O2" ./configure --prefix=/usr
  make; sudo make install
  sudo ldconfig
  cd python/
  sudo python3 setup.py bdist_wheel --cpp_implementation --compile_static_extension
  sudo pip3 install dist/*.whl
  ```

#### 1.6) Build and Install Apache Beam 2.40.0

- Build and install Apache Beam

  ```bash
  cd $SOURCE_ROOT
  sudo pip3 install maturin                           # Only on Ubuntu 22.04
  sudo GRPC_PYTHON_BUILD_SYSTEM_OPENSSL=True pip3 install testresources protobuf==3.19.4 'apache-beam[gcp]'==2.40.0
  ```

#### 1.7) Build and Install tfx-bsl 1.10.1

- Download source code

  ```bash
  cd $SOURCE_ROOT
  git clone https://github.com/tensorflow/tfx-bsl.git
  cd tfx-bsl
  git checkout v1.10.1
  ```

- Build and install Bazel 4.2.2

  ```bash
  cd $SOURCE_ROOT
  mkdir bazel-4.2.2
  cd bazel-4.2.2
  wget https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Bazel/4.2.2/build_bazel.sh
  sed -i "s/\"ubuntu-20.04\"/\"ubuntu-20.04\" | \"ubuntu-22.04\"/g" build_bazel.sh  # Only on Ubuntu 22.04
  sed -i '80 a \\tcurl -sSL https://github.com/netty/netty-tcnative/commit/05718d27977c6a8865a00c3b0a994331c7963128.patch | git apply || error "Patch netty tcnative openssl 3"' build_bazel.sh  # Only on Ubuntu 22.04
  bash build_bazel.sh -y
  ```

- Build and install tfx-bsl

  ```bash
  export JAVA_HOME=/usr/lib/jvm/java-11-openjdk-s390x
  export PATH=$JAVA_HOME/bin:$SOURCE_ROOT/bazel-4.2.2/bazel/output:$PATH

  cd $SOURCE_ROOT
  curl -o tfx-bsl.diff https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/Tensorflow-Transform/1.10.1/patch/tfx-bsl.diff
  cd tfx-bsl
  patch -p1 < ../tfx-bsl.diff

  sudo touch /usr/local/include/immintrin.h
 
  python3 setup.py bdist_wheel
  sudo pip3 install dist/*.whl
  ```

#### 1.8) Install TensorFlow Transform from binary

  ```shell
  cd $SOURCE_ROOT
  sudo pip3 install tensorflow-transform==1.10.1
  ```

#### 1.9) Install TensorFlow Transform from source (optional)

It is also possible to build and install TensorFlow Transform manually. This step is required if you intend to run the test cases as in Step 3.

- Download source code

  ```bash
  cd $SOURCE_ROOT
  git clone https://github.com/tensorflow/transform.git
  cd transform
  git checkout v1.10.1
  ```

- Apply the following patch to fix the enviroment setup issue mentioned [here](https://github.com/tensorflow/transform/issues/193).

  ```bash
  sed -i '352,355d' tensorflow_transform/coders/example_proto_coder_test.py
  ```

- Build and install

  ```shell
  sudo python3 setup.py install
  ```

_**Note:** If any other particular version of a python package is required during installation, please run `sudo pip3 install '<package-name>==<version>'` to install it:_

## Step 2: Verify TensorFlow Transform (Optional)

- Run TensorFlow Transform from command Line

   ```bash
   $ cd $SOURCE_ROOT
   $ python3
    >>> import tensorflow as tf
    >>> import tensorflow_transform as tft
    >>> tft.version.__version__
    '1.10.1'
    >>>
    ```
- Follow instructions in this [tutorial](https://www.tensorflow.org/tfx/tutorials/transform/simple) to use TensorFlow Transform to preprocess data.

## Step 3: Execute Test Suite (Optional)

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