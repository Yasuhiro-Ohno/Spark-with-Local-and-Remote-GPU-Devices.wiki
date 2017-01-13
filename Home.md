Welcome to the Spark-with-Local-and-Remote-GPU-Devices wiki!

This work is based on **_Apache Spark 1.6.0_**
# Environment
* Spark version...1.6.0
* Scala version...2.10
* CUDA version...7.5
* jcuda version...0.7.5

# Modified Point
### Modified Spark Source Code
* spark-1.6.0/core/src/main/scala/org/apache/spark/SparkContext.scala
* spark-1.6.0/core/src/main/scala/org/apache/spark/rdd/RDD.scala
* spark-1.6.0/core/src/main/scala/org/apache/spark/samplejava/

### Add Some Application
* spark-1.6.0/examples/src/main/scala/org/apache/spark/examples/ohno/

### Remove Files
Due to the size limitation, some files was already removed.
* examples/target/scala-2.10/spark-examples-1.6.0-hadoop2.6.0.jar
* assembly/target/scala-2.10/spark-assembly-1.6.0-hadoop2.6.0.jar
* external/kafka-assembly/target/scala-2.10/spark-streaming-kafka-assembly-1.6.0.jar
* external/mqtt/target/scala-2.10/spark-streaming-mqtt-test-1.6.0.jar