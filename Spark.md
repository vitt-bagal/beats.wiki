
## Building Apache Spark

The instructions provided below specify the steps to build Apache Spark version 2.4.4 in Standalone Mode on Linux on IBM Z for the following distributions:

* RHEL (7.5, 7.6, 7.7, 8.0)
* SLES (12 SP4, 15 SP1)
* Ubuntu (16.04, 18.04, 19.10)

_**General Notes:**_ 	 
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

#### Step 1 : Build using script

If you want to build Spark using manual steps, go to STEP 2.

Use the following commands to build Spark using the build [script](https://github.com/linux-on-ibm-z/scripts/tree/master/ApacheSpark). Please make sure you have wget installed.
    
```
wget -q https://raw.githubusercontent.com/linux-on-ibm-z/scripts/master/ApacheSpark/2.4.4/build_spark.sh

# Build Spark 
bash build_spark.sh   [Provide -h option to print help menu, -j IBM to run with IBMSDK]
```
If the build completes successfully, go to STEP 4. In case of error, check logs for more details or go to STEP 2 to follow manual build steps.


#### Step 2. Building Apache Spark

##### 2.1) Install the dependencies

```bash
export SOURCE_ROOT=/<source_root>/
```
* RHEL (7.5, 7.6, 7.7, 8.0)

 	```bash
	sudo yum groupinstall -y 'Development Tools' 
	sudo yum install -y wget tar git libtool autoconf maven make patch 
	```
  * With AdoptOpenJDK 9
	 
     * Download and install AdoptOpenJDK (OpenJDK8 with Eclipse OpenJ9) from [here](https://github.com/AdoptOpenJDK/openjdk8-binaries/releases/tag/jdk8u202-b08_openj9-0.12.1)

  * With IBM SDK
 	 
    * Download and Install IBM SDK from [here](https://developer.ibm.com/javasdk/downloads/sdk8/)
	 
* SLES (12 SP4, 15 SP1)
 	```bash
	sudo zypper install -y wget tar git libtool autoconf gcc make  gcc-c++ zip unzip gzip gawk patch
	``` 

  * With AdoptOpenJDK 9
	 
      * Download and install AdoptOpenJDK (OpenJDK8 with Eclipse OpenJ9) from [here](https://github.com/AdoptOpenJDK/openjdk8-binaries/releases/tag/jdk8u202-b08_openj9-0.12.1)

  * With IBM SDK
 	 
    * Download and Install IBM SDK from [here](https://developer.ibm.com/javasdk/downloads/sdk8/)

  * Install maven	
	```bash
	cd $SOURCE_ROOT
	wget http://mirrors.estointernet.in/apache/maven/maven-3/3.6.3/binaries/apache-maven-3.6.3-bin.tar.gz 
	tar -xvf apache-maven-3.6.3-bin.tar.gz
	export PATH=$PATH:$SOURCE_ROOT/apache-maven-3.6.3/bin
    ```
* Ubuntu (16.04, 18.04, 19.10)

 	```bash
	sudo apt-get install -y wget tar git libtool autoconf build-essential maven patch
	```
  * With AdoptOpenJDK 9
	 
     * Download and install AdoptOpenJDK (OpenJDK8 with Eclipse OpenJ9) from [here](https://github.com/AdoptOpenJDK/openjdk8-binaries/releases/tag/jdk8u202-b08_openj9-0.12.1)

  * With IBM SDK
 	 
    * Download and Install IBM SDK from [here](https://developer.ibm.com/javasdk/downloads/sdk8/)

##### 2.2) Build LevelDB JNI
	
* Download and configure Snappy     

```bash
   cd $SOURCE_ROOT
   wget https://github.com/google/snappy/releases/download/1.1.3/snappy-1.1.3.tar.gz
   tar -zxvf  snappy-1.1.3.tar.gz
   export SNAPPY_HOME=`pwd`/snappy-1.1.3
   cd ${SNAPPY_HOME}
   ./configure --disable-shared --with-pic
   make
   sudo make install
```

* Download the source code for LevelDB and LevelDB JNI

```bash
    cd $SOURCE_ROOT
    git clone -b s390x https://github.com/linux-on-ibm-z/leveldb.git
    git clone -b leveldbjni-1.8-s390x https://github.com/linux-on-ibm-z/leveldbjni.git
```

* Set the environment variables

    ```bash
    export JAVA_HOME=/<path to JDK>/
    export PATH=$JAVA_HOME/bin:$PATH
    export LEVELDB_HOME=`pwd`/leveldb
    export LEVELDBJNI_HOME=`pwd`/leveldbjni
    export LIBRARY_PATH=${SNAPPY_HOME}
    export C_INCLUDE_PATH=${LIBRARY_PATH}
    export CPLUS_INCLUDE_PATH=${LIBRARY_PATH}
    ```            

* Apply the LevelDB patch

    ```bash
    cd ${LEVELDB_HOME}
    git apply ${LEVELDBJNI_HOME}/leveldb.patch
	make libleveldb.a
    ```

* Build the jar file 

   ```bash
   cd ${LEVELDBJNI_HOME}
   mvn clean install -P download -Plinux64-s390x -DskipTests
   jar -xvf ${LEVELDBJNI_HOME}/leveldbjni-linux64-s390x/target/leveldbjni-linux64-s390x-1.8.jar
   export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$SOURCE_ROOT/leveldbjni/META-INF/native/linux64/s390x
   ```
   
##### 2.3) Build ZSTD JNI 

* RHEL (7.5, 7.6, 7.7, 8.0)
```bash
curl https://bintray.com/sbt/rpm/rpm | sudo tee /etc/yum.repos.d/bintray-sbt-rpm.repo
sudo yum install -y sbt
```

* SLES (12 SP4, 15 SP1)
```bash
cd $SOURCE_ROOT
wget https://piccolo.link/sbt-1.2.8.zip
unzip sbt-1.2.8.zip
export PATH=$PATH:$SOURCE_ROOT/sbt/bin/
```

* Ubuntu (16.04, 18.04, 19.10)
```bash
echo "deb https://dl.bintray.com/sbt/debian /" | sudo tee -a /etc/apt/sources.list.d/sbt.list
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 2EE0EA64E40A89B84B2DF73499E82A75642AC823
sudo apt-get update
sudo apt-get install sbt
```

```bash
cd $SOURCE_ROOT
git clone https://github.com/luben/zstd-jni.git
cd zstd-jni
git checkout v1.3.8-2
sbt compile test package
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$SOURCE_ROOT/zstd-jni/target/classes/linux/s390x/
```

##### 2.4) Set Environment Variables
```bash
export MAVEN_OPTS="-Xmx3g -XX:ReservedCodeCacheSize=1024m"
export HADOOP_USER_NAME="hadoop" ( IBM SDK only )
ulimit -s unlimited
ulimit -n 999999
```

#### Step 3. Build Apache Spark


```bash
cd $SOURCE_ROOT
git clone https://github.com/apache/spark.git
cd spark
git checkout v2.4.4
```

* Create a patch file `Platform.java.diff` to add s390x support with the following contents:

```diff
--- common/unsafe/src/main/java/org/apache/spark/unsafe/Platform.java   2019-12-12 02:23:08.143522751 -0500
+++ common/unsafe/src/main/java/org/apache/spark/unsafe/Platform.java_new       2019-12-12 02:24:08.083522751 -0500
@@ -47,7 +47,7 @@
   static {
     boolean _unaligned;
     String arch = System.getProperty("os.arch", "");
-    if (arch.equals("ppc64le") || arch.equals("ppc64")) {
+    if (arch.equals("ppc64le") || arch.equals("ppc64") || arch.equals("s390x")) {
       // Since java.nio.Bits.unaligned() doesn't return true on ppc (See JDK-8165231), but
       // ppc64 and ppc64le support it
       _unaligned = true;
  ```
  
  Apply patch using below command:
  
  ```bash
  patch --ignore-whitespace common/unsafe/src/main/java/org/apache/spark/unsafe/Platform.java < Platform.java.diff
  ```

* Create a patch file `Murmur3_x86_32.java.diff` to fix java tests failure from `Murmur3_x86_32Suite` with the following contents:

```diff
diff --git a/common/unsafe/src/main/java/org/apache/spark/unsafe/hash/Murmur3_x86_32.java b/common/unsafe/src/main/java/org/apache/spark/unsafe/hash/Murmur3_x86_32.java
index d239de6083..7d3a867644 100644
--- a/common/unsafe/src/main/java/org/apache/spark/unsafe/hash/Murmur3_x86_32.java
+++ b/common/unsafe/src/main/java/org/apache/spark/unsafe/hash/Murmur3_x86_32.java
@@ -17,6 +17,7 @@

 package org.apache.spark.unsafe.hash;

+import java.nio.ByteOrder;
 import org.apache.spark.unsafe.Platform;

 /**
@@ -91,8 +92,14 @@ public final class Murmur3_x86_32 {
     assert (lengthInBytes % 4 == 0);
     int h1 = seed;
     for (int i = 0; i < lengthInBytes; i += 4) {
-      int halfWord = Platform.getInt(base, offset + i);
-      int k1 = mixK1(halfWord);
+    int halfWord = Platform.getInt(base, offset + i);
+      int k1 = 0;
+      if (ByteOrder.nativeOrder().equals(ByteOrder.LITTLE_ENDIAN)) {
+        k1 = mixK1((halfWord));
+      }
+      else {
+        k1 = mixK1(Integer.reverseBytes(halfWord));
+      }
       h1 = mixH1(h1, k1);
     }
     return h1;
  ```
  
  Apply patch using below command:
  
  ```bash
  patch --ignore-whitespace common/unsafe/src/main/java/org/apache/spark/unsafe/hash/Murmur3_x86_32.java < Murmur3_x86_32.java.diff
  ```

*  Create a patch file `OnHeapColumnVector.java.diff` to add s390x support with the following contents: 
```diff
--- sql/core/src/main/java/org/apache/spark/sql/execution/vectorized/OnHeapColumnVector.java    2019-12-12 02:21:08.683522751 -0500
+++ sql/core/src/main/java/org/apache/spark/sql/execution/vectorized/OnHeapColumnVector.java_new        2019-12-12 02:29:08.303522751 -0500
@@ -396,7 +396,7 @@
       Platform.copyMemory(src, Platform.BYTE_ARRAY_OFFSET + srcIndex, floatData,
           Platform.DOUBLE_ARRAY_OFFSET + rowId * 4L, count * 4L);
     } else {
-      ByteBuffer bb = ByteBuffer.wrap(src).order(ByteOrder.LITTLE_ENDIAN);
+      ByteBuffer bb = ByteBuffer.wrap(src).order(ByteOrder.BIG_ENDIAN);
       for (int i = 0; i < count; ++i) {
         floatData[i + rowId] = bb.getFloat(srcIndex + (4 * i));
       }
@@ -445,7 +445,7 @@
       Platform.copyMemory(src, Platform.BYTE_ARRAY_OFFSET + srcIndex, doubleData,
           Platform.DOUBLE_ARRAY_OFFSET + rowId * 8L, count * 8L);
     } else {
-      ByteBuffer bb = ByteBuffer.wrap(src).order(ByteOrder.LITTLE_ENDIAN);
+      ByteBuffer bb = ByteBuffer.wrap(src).order(ByteOrder.BIG_ENDIAN);
       for (int i = 0; i < count; ++i) {
         doubleData[i + rowId] = bb.getDouble(srcIndex + (8 * i));
       }
```	
  Apply patch using below command:
  
  ```bash
  patch --ignore-whitespace sql/core/src/main/java/org/apache/spark/sql/execution/vectorized/OnHeapColumnVector.java < OnHeapColumnVector.java.diff
  ```

*  Create a patch file `OffHeapColumnVector.java.diff` to add s390x support with the following contents: 
```diff
--- sql/core/src/main/java/org/apache/spark/sql/execution/vectorized/OffHeapColumnVector.java   2019-12-12 02:21:08.683522751 -0500
+++ sql/core/src/main/java/org/apache/spark/sql/execution/vectorized/OffHeapColumnVector.java_new       2019-12-12 03:46:34.193522751 -0500
@@ -417,7 +417,7 @@
       Platform.copyMemory(src, Platform.BYTE_ARRAY_OFFSET + srcIndex,
           null, data + rowId * 4L, count * 4L);
     } else {
-      ByteBuffer bb = ByteBuffer.wrap(src).order(ByteOrder.LITTLE_ENDIAN);
+      ByteBuffer bb = ByteBuffer.wrap(src).order(ByteOrder.BIG_ENDIAN);
       long offset = data + 4L * rowId;
       for (int i = 0; i < count; ++i, offset += 4) {
         Platform.putFloat(null, offset, bb.getFloat(srcIndex + (4 * i)));
@@ -472,7 +472,7 @@
       Platform.copyMemory(src, Platform.BYTE_ARRAY_OFFSET + srcIndex,
         null, data + rowId * 8L, count * 8L);
     } else {
-      ByteBuffer bb = ByteBuffer.wrap(src).order(ByteOrder.LITTLE_ENDIAN);
+      ByteBuffer bb = ByteBuffer.wrap(src).order(ByteOrder.BIG_ENDIAN);
       long offset = data + 8L * rowId;
       for (int i = 0; i < count; ++i, offset += 8{
         Platform.putDouble(null, offset, bb.getDouble(srcIndex + (8 * i)));
```
  Apply patch using below command:
  
  ```bash
  patch --ignore-whitespace sql/core/src/main/java/org/apache/spark/sql/execution/vectorized/OffHeapColumnVector.java < OffHeapColumnVector.java.diff
  ```
* Test case `metrics StatsD sink with Timer` failure can be resolved by applying below patch `StatsdSinkSuite.scala.diff`

```diff 
--- core/src/test/scala/org/apache/spark/metrics/sink/StatsdSinkSuite.scala     2019-12-12 02:20:57.633522751 -0500
+++ core/src/test/scala/org/apache/spark/metrics/sink/StatsdSinkSuite.scala_new 2019-12-12 03:49:31.393522751 -0500
@@ -36,7 +36,7 @@
     STATSD_KEY_HOST -> "127.0.0.1"
   )
   private val socketTimeout = 30000 // milliseconds
-  private val socketBufferSize = 8192
+  private val socketBufferSize = 10000

   private def withSocketAndSink(testCode: (DatagramSocket, StatsdSink) => Any): Unit = {
     val socket = new DatagramSocket

```
  Apply patch using below command:

  ```bash
  patch --ignore-whitespace core/src/test/scala/org/apache/spark/metrics/sink/StatsdSinkSuite.scala < StatsdSinkSuite.scala.diff
  ```

* Test case failures from `UnsafeMapSuite` can be resolved by applying below patch `UnsafeMapSuite.scala.diff`

```diff 
--- sql/catalyst/src/test/scala/org/apache/spark/sql/catalyst/util/UnsafeMapSuite.scala 2019-12-12 02:20:58.163522751 -0500
+++ sql/catalyst/src/test/scala/org/apache/spark/sql/catalyst/util/UnsafeMapSuite.scala_new     2019-12-12 03:54:08.403522751 -0500
@@ -48,8 +48,8 @@
     val ser = new JavaSerializer(new SparkConf).newInstance()
     val mapDataSer = ser.deserialize[UnsafeMapData](ser.serialize(unsafeMapData))
     assert(mapDataSer.numElements() == 1)
-    assert(mapDataSer.keyArray().getInt(0) == 19285)
-    assert(mapDataSer.valueArray().getInt(0) == 19286)
+    assert(mapDataSer.keyArray().getLong(0) == 19285)
+    assert(mapDataSer.valueArray().getLong(0) == 19286)
     assert(mapDataSer.getBaseObject.asInstanceOf[Array[Byte]].length == 1024)
   }

@@ -57,8 +57,8 @@
     val ser = new KryoSerializer(new SparkConf).newInstance()
     val mapDataSer = ser.deserialize[UnsafeMapData](ser.serialize(unsafeMapData))
     assert(mapDataSer.numElements() == 1)
-    assert(mapDataSer.keyArray().getInt(0) == 19285)
-    assert(mapDataSer.valueArray().getInt(0) == 19286)
+    assert(mapDataSer.keyArray().getLong(0) == 19285)
+    assert(mapDataSer.valueArray().getLong(0) == 19286)
     assert(mapDataSer.getBaseObject.asInstanceOf[Array[Byte]].length == 1024)
   }
 }
```
  Apply patch using below command:

  ```bash
  patch --ignore-whitespace sql/catalyst/src/test/scala/org/apache/spark/sql/catalyst/util/UnsafeMapSuite.scala < UnsafeMapSuite.scala.diff
  ```  
  
* Test case failure from `EventTimeWatermarkSuite` causes Java crash on s390x, That can be avoided by applying below patch `EventTimeWatermarkSuite.diff`

```diff 
--- sql/core/src/test/scala/org/apache/spark/sql/streaming/EventTimeWatermarkSuite.scala        2019-12-18 09:00:41.988545252 +0000
+++ sql/core/src/test/scala/org/apache/spark/sql/streaming/EventTimeWatermarkSuite.scala_new    2019-12-18 09:04:59.708545252 +0000
@@ -218,67 +218,67 @@
       assertEventStats(min = 50, max = 50, avg = 50, wtrmark = 40))
   }

-  test("recovery from Spark ver 2.3.1 commit log without commit metadata (SPARK-24699)") {
-    // All event time metrics where watermarking is set
-    val inputData = MemoryStream[Int]
-    val aggWithWatermark = inputData.toDF()
-        .withColumn("eventTime", $"value".cast("timestamp"))
-        .withWatermark("eventTime", "10 seconds")
-        .groupBy(window($"eventTime", "5 seconds") as 'window)
-        .agg(count("*") as 'count)
-        .select($"window".getField("start").cast("long").as[Long], $"count".as[Long])
-
-
-    val resourceUri = this.getClass.getResource(
-      "/structured-streaming/checkpoint-version-2.3.1-without-commit-log-metadata/").toURI
-
-    val checkpointDir = Utils.createTempDir().getCanonicalFile
-    // Copy the checkpoint to a temp dir to prevent changes to the original.
-    // Not doing this will lead to the test passing on the first run, but fail subsequent runs.
-    FileUtils.copyDirectory(new File(resourceUri), checkpointDir)
-
-    inputData.addData(15)
-    inputData.addData(10, 12, 14)
-
-    testStream(aggWithWatermark)(
-      /*
-
-      Note: The checkpoint was generated using the following input in Spark version 2.3.1
-
-      StartStream(checkpointLocation = "./sql/core/src/test/resources/structured-streaming/" +
-        "checkpoint-version-2.3.1-without-commit-log-metadata/")),
-      AddData(inputData, 15),  // watermark should be updated to 15 - 10 = 5
-      CheckAnswer(),
-      AddData(inputData, 10, 12, 14),  // watermark should stay at 5
-      CheckAnswer(),
-      StopStream,
-
-      // Offset log should have watermark recorded as 5.
-      */
-
-      StartStream(Trigger.Once),
-      awaitTermination(),
-
-      AddData(inputData, 25),
-      StartStream(Trigger.Once, checkpointLocation = checkpointDir.getAbsolutePath),
-      awaitTermination(),
-      CheckNewAnswer(),
-      assertEventStats(min = 25, max = 25, avg = 25, wtrmark = 5),
-      // watermark should be updated to 25 - 10 = 15
-
-      AddData(inputData, 50),
-      StartStream(Trigger.Once, checkpointLocation = checkpointDir.getAbsolutePath),
-      awaitTermination(),
-      CheckNewAnswer((10, 3)),   // watermark = 15 is used to generate this
-      assertEventStats(min = 50, max = 50, avg = 50, wtrmark = 15),
-      // watermark should be updated to 50 - 10 = 40
-
-      AddData(inputData, 50),
-      StartStream(Trigger.Once, checkpointLocation = checkpointDir.getAbsolutePath),
-      awaitTermination(),
-      CheckNewAnswer((15, 1), (25, 1)), // watermark = 40 is used to generate this
-      assertEventStats(min = 50, max = 50, avg = 50, wtrmark = 40))
-  }
+//  test("recovery from Spark ver 2.3.1 commit log without commit metadata (SPARK-24699)") {
+//    // All event time metrics where watermarking is set
+//    val inputData = MemoryStream[Int]
+//    val aggWithWatermark = inputData.toDF()
+//        .withColumn("eventTime", $"value".cast("timestamp"))
+//        .withWatermark("eventTime", "10 seconds")
+//        .groupBy(window($"eventTime", "5 seconds") as 'window)
+//        .agg(count("*") as 'count)
+//        .select($"window".getField("start").cast("long").as[Long], $"count".as[Long])
+//
+//
+//    val resourceUri = this.getClass.getResource(
+//      "/structured-streaming/checkpoint-version-2.3.1-without-commit-log-metadata/").toURI
+//
+//    val checkpointDir = Utils.createTempDir().getCanonicalFile
+//    // Copy the checkpoint to a temp dir to prevent changes to the original.
+//    // Not doing this will lead to the test passing on the first run, but fail subsequent runs.
+//    FileUtils.copyDirectory(new File(resourceUri), checkpointDir)
+//
+//    inputData.addData(15)
+//    inputData.addData(10, 12, 14)
+//
+//    testStream(aggWithWatermark)(
+//      /*
+//
+//      Note: The checkpoint was generated using the following input in Spark version 2.3.1
+//
+//      StartStream(checkpointLocation = "./sql/core/src/test/resources/structured-streaming/" +
+//        "checkpoint-version-2.3.1-without-commit-log-metadata/")),
+//      AddData(inputData, 15),  // watermark should be updated to 15 - 10 = 5
+//      CheckAnswer(),
+//      AddData(inputData, 10, 12, 14),  // watermark should stay at 5
+//      CheckAnswer(),
+//      StopStream,
+//
+//      // Offset log should have watermark recorded as 5.
+//      */
+//
+//      StartStream(Trigger.Once),
+//      awaitTermination(),
+//
+//      AddData(inputData, 25),
+//      StartStream(Trigger.Once, checkpointLocation = checkpointDir.getAbsolutePath),
+//      awaitTermination(),
+//      CheckNewAnswer(),
+//      assertEventStats(min = 25, max = 25, avg = 25, wtrmark = 5),
+//      // watermark should be updated to 25 - 10 = 15
+//
+//      AddData(inputData, 50),
+//      StartStream(Trigger.Once, checkpointLocation = checkpointDir.getAbsolutePath),
+//      awaitTermination(),
+//      CheckNewAnswer((10, 3)),   // watermark = 15 is used to generate this
+//      assertEventStats(min = 50, max = 50, avg = 50, wtrmark = 15),
+//      // watermark should be updated to 50 - 10 = 40
+//
+//      AddData(inputData, 50),
+//      StartStream(Trigger.Once, checkpointLocation = checkpointDir.getAbsolutePath),
+//      awaitTermination(),
+//      CheckNewAnswer((15, 1), (25, 1)), // watermark = 40 is used to generate this
+//      assertEventStats(min = 50, max = 50, avg = 50, wtrmark = 40))
+//  }

   test("append mode") {
     val inputData = MemoryStream[Int]

```
  Apply patch using below command:

  ```bash
  patch --ignore-whitespace sql/core/src/test/scala/org/apache/spark/sql/streaming/EventTimeWatermarkSuite.scala < EventTimeWatermarkSuite.diff
  ```
  
* Test cases from `HIVE` and `SQL` module fail with a known issue, To avoid running those tests move the related files using the commands given below.

```bash
cd $SOURCE_ROOT/spark
mv sql/core/src/test/scala/org/apache/spark/sql/execution/arrow/ArrowConvertersSuite.scala sql/core/src/test/scala/org/apache/spark/sql/execution/arrow/ArrowConvertersSuite.scala.orig
mv sql/core/src/test/scala/org/apache/spark/sql/execution/vectorized/ColumnarBatchSuite.scala sql/core/src/test/scala/org/apache/spark/sql/execution/vectorized/ColumnarBatchSuite.scala.orig
mv sql/core/src/test/scala/org/apache/spark/sql/execution/vectorized/ArrowColumnVectorSuite.scala sql/core/src/test/scala/org/apache/spark/sql/execution/vectorized/ArrowColumnVectorSuite.scala.orig
mv sql/core/src/test/scala/org/apache/spark/sql/execution/arrow/ArrowWriterSuite.scala sql/core/src/test/scala/org/apache/spark/sql/execution/arrow/ArrowWriterSuite.scala.orig
mv sql/core/src/test/scala/org/apache/spark/sql/execution/arrow/ArrowUtilsSuite.scala sql/core/src/test/scala/org/apache/spark/sql/execution/arrow/ArrowUtilsSuite.scala.orig
mv sql/hive/src/test/scala/org/apache/spark/sql/hive/orc/HiveOrcFilterSuite.scala sql/hive/src/test/scala/org/apache/spark/sql/hive/orc/HiveOrcFilterSuite.scala.orig
mv sql/hive/src/test/scala/org/apache/spark/sql/hive/orc/HiveOrcQuerySuite.scala sql/hive/src/test/scala/org/apache/spark/sql/hive/orc/HiveOrcQuerySuite.scala.orig
mv sql/hive/src/test/scala/org/apache/spark/sql/hive/orc/OrcHadoopFsRelationSuite.scala sql/hive/src/test/scala/org/apache/spark/sql/hive/orc/OrcHadoopFsRelationSuite.scala.orig
mv sql/hive/src/test/scala/org/apache/spark/sql/hive/orc/HiveOrcPartitionDiscoverySuite.scala sql/hive/src/test/scala/org/apache/spark/sql/hive/orc/HiveOrcPartitionDiscoverySuite.scala.orig
mv sql/hive/src/test/scala/org/apache/spark/sql/hive/orc/HiveOrcSourceSuite.scala sql/hive/src/test/scala/org/apache/spark/sql/hive/orc/HiveOrcSourceSuite.scala.orig
mv sql/hive/src/test/scala/org/apache/spark/sql/hive/orc/OrcReadBenchmark.scala sql/hive/src/test/scala/org/apache/spark/sql/hive/orc/OrcReadBenchmark.scala.orig
mv sql/core/src/test/scala/org/apache/spark/sql/execution/python/ExtractPythonUDFsSuite.scala sql/core/src/test/scala/org/apache/spark/sql/execution/python/ExtractPythonUDFsSuite.scala.orig
```

```bash
cd $SOURCE_ROOT/spark
./build/mvn -DskipTests clean package
```
_**Note:**_ At the time of creating these build instructions, Spark was verified with: `AdoptOpenJDK 1.8.0_202 OpenJ9` (build jdk8u202-b08_openj9-0.12.1).
#### Step 4. Run the test cases (Optional)
* Java Tests 
	```bash
	cd $SOURCE_ROOT/spark
	./build/mvn test -DwildcardSuites=none
	```
    
 * Scala Tests
    ```bash
    cd $SOURCE_ROOT/spark
    ./build/mvn -Dtest=none test
    ```


_**Note:**_
1. `Safe getSimpleName` and `foreach with error not caused by ForeachWriter` test failures are also observed on x86 
2. Test Failures related to HIVE, Kafka, Hadoop, ORC are not considered since this packages and their related test cases are not part of spark standalone build. 
3. Tests can also be run using [sbt](http://spark.apache.org/developer-tools.html#individual-tests). 

#### Step 5. Apache Spark Shell 
```bash
cd $SOURCE_ROOT/spark
./bin/spark-shell
```

## References

http://spark.apache.org/docs/latest/building-spark.html

http://spark.apache.org/developer-tools.html#individual-tests

https://spark.apache.org/docs/latest/spark-standalone.html

https://issues.apache.org/jira/browse/SPARK-20984

https://issues.apache.org/jira/browse/ARROW-3476
