# Building Kafka Exporter


The instructions provided below specify the steps to build [Kafka Exporter](https://github.com/danielqsj/kafka_exporter) latest version on Linux on IBM Z for the following distributions:
* RHEL (7.8, 7.9, 8.2, 8.4, 8.5)
* SLES (12 SP5, 15 SP2, 15 SP3)
* Ubuntu (18.04, 20.04, 21.04, 21.10)

### **_General Notes:_**

* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory /<source_root>/ will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._


Kafka Exporter binaries are available and can be downloaded from [here](https://github.com/danielqsj/kafka_exporter/releases).

_**Note:** Kafka Exporter(v1.4.2) was verified at the time of creation of these instructions_

## 1. Start Apache Kafka

* Build Apache Kafka 3.0.0 -- Instructions for building Apache Kafka can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Apache-Kafka/698543449974c5a433a7802f3abdb12bfb72caa6)

* Start Apache Kafka -- Follow official quickstart guide given [here](https://kafka.apache.org/quickstart#quickstart_startserver) to start Apache Kafka

## 2. Start Kafka Exporter

* To start the process, extract binary tarball to /<source_root>/ and follow steps given below
```bash
export SOURCE_ROOT=/<source_root>/
export PATH=$PATH:$SOURCE_ROOT/<kafka_exporter_binary_folder>/
kafka_exporter --kafka.server=<kafka_host_name>:9092 [--kafka.server=another-server ...]
```

## 3. Verification (Optional)

* After Kafka Exporter starts running, run the following command should return the exposed Prometheus metrics
```bash
curl http://localhost:9308/metrics
```

* When there is one Apache Kafka instance connected, part of the output should look like this
```
# HELP kafka_brokers Number of Brokers in the Kafka Cluster.
# TYPE kafka_brokers gauge
kafka_brokers 1
# HELP kafka_exporter_build_info A metric with a constant '1' value labeled by version, revision, branch, and goversion from which kafka_exporter was built.
# TYPE kafka_exporter_build_info gauge
kafka_exporter_build_info{branch="HEAD",goversion="go1.17.1",revision="0d5d4ac4ba63948748cc2c53b35ed95c310cd6f2",version="1.4.2"} 1
```

Please refer to the [official document](https://github.com/danielqsj/kafka_exporter#metrics) for the metrics output details.

## References:
- https://github.com/danielqsj/kafka_exporter#kafka_exporter
