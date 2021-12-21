## 1. How to identify Kafka errors

The below patterns usually mean issue inside Kakfa, please contact Kafak team. 

This error won't cause task fail, only increase task duration.
```
[Executor task launch worker for task 46796] clients.FetchSessionHandler: [Consumer clientId=BingDMStreaming, groupId=spark-kafka-source-035cf3d7-45fa-4e59-a082-ddb3a443d84a--1274212355-executor] 

Node 2047 was unable to process the fetch request with (sessionId=1973728454, epoch=712): FETCH_SESSION_ID_NOT_FOUND.
```

This error will fail task.
```
Caused by: org.apache.spark.SparkException: Job aborted due to stage failure: Task 374 in stage 0.0 failed 4 times, most recent failure: Lost task 374.3 in stage 0.0 (TID 730, CO4AAP10890DF01, executor 146): java.lang.IllegalStateException: Unexpected error code 2 while fetching data
at org.apache.kafka.clients.consumer.internals.Fetcher.parseCompletedFetch(Fetcher.java:995)
at org.apache.kafka.clients.consumer.internals.Fetcher.fetchedRecords(Fetcher.java:490)
at org.apache.kafka.clients.consumer.KafkaConsumer.pollForFetches(KafkaConsumer.java:1256)
at org.apache.kafka.clients.consumer.KafkaConsumer.poll(KafkaConsumer.java:1188)
at org.apache.kafka.clients.consumer.KafkaConsumer.poll(KafkaConsumer.java:1123)
at org.apache.spark.sql.kafka010.InternalKafkaConsumer.fetchData(KafkaDataConsumer.scala:470)
at org.apache.spark.sql.kafka010.InternalKafkaConsumer.org$apache$spark$sql$kafka010$InternalKafkaConsumer$$fetchRecord(KafkaDataConsumer.scala:361)
at org.apache.spark.sql.kafka010.InternalKafkaConsumer$$anonfun$get$1.apply(KafkaDataConsumer.scala:251)
at org.apache.spark.sql.kafka010.InternalKafkaConsumer$$anonfun$get$1.apply(KafkaDataConsumer.scala:234)
at org.apache.spark.util.UninterruptibleThread.runUninterruptibly(UninterruptibleThread.scala:77)
at org.apache.spark.sql.kafka010.InternalKafkaConsumer.runUninterruptiblyIfPossible(KafkaDataConsumer.scala:209)
at org.apache.spark.sql.kafka010.InternalKafkaConsumer.get(KafkaDataConsumer.scala:234)
at org.apache.spark.sql.kafka010.KafkaDataConsumer$class.get(KafkaDataConsumer.scala:64)
at org.apache.spark.sql.kafka010.KafkaDataConsumer$NonCachedKafkaDataConsumer.get(KafkaDataConsumer.scala:506)
at org.apache.spark.sql.kafka010.KafkaMicroBatchInputPartitionReader.next(KafkaMicroBatchReader.scala:357)
at org.apache.spark.sql.execution.datasources.v2.DataSourceRDD$$anon$1.hasNext(DataSourceRDD.scala:49)
at org.apache.spark.InterruptibleIterator.hasNext(InterruptibleIterator.scala:37)
at org.apache.spark.sql.catalyst.expressions.GeneratedClass$GeneratedIteratorForCodegenStage1.processNext(Unknown Source)
at org.apache.spark.sql.execution.BufferedRowIterator.hasNext(BufferedRowIterator.java:43)
at org.apache.spark.sql.execution.WholeStageCodegenExec$$anonfun$13$$anon$1.hasNext(WholeStageCodegenExec.scala:636)
at org.apache.spark.sql.execution.UnsafeExternalRowSorter.sort(UnsafeExternalRowSorter.java:216)
at org.apache.spark.sql.execution.exchange.ShuffleExchangeExec$$anonfun$2.apply(ShuffleExchangeExec.scala:297)
at org.apache.spark.sql.execution.exchange.ShuffleExchangeExec$$anonfun$2.apply(ShuffleExchangeExec.scala:266)
at org.apache.spark.rdd.RDD$$anonfun$mapPartitionsInternal$1$$anonfun$apply$24.apply(RDD.scala:836)
at org.apache.spark.rdd.RDD$$anonfun$mapPartitionsInternal$1$$anonfun$apply$24.apply(RDD.scala:836)
at org.apache.spark.rdd.MapPartitionsRDD.compute(MapPartitionsRDD.scala:52)
at org.apache.spark.rdd.RDD.computeOrReadCheckpoint(RDD.scala:324)
at org.apache.spark.rdd.RDD.iterator(RDD.scala:288)
at org.apache.spark.rdd.MapPartitionsRDD.compute(MapPartitionsRDD.scala:52)
at org.apache.spark.rdd.RDD.computeOrReadCheckpoint(RDD.scala:324)
at org.apache.spark.rdd.RDD.iterator(RDD.scala:288)
at org.apache.spark.scheduler.ShuffleMapTask.runTask(ShuffleMapTask.scala:99)
at org.apache.spark.scheduler.ShuffleMapTask.runTask(ShuffleMapTask.scala:55)
at org.apache.spark.scheduler.Task.run(Task.scala:123)
at org.apache.spark.executor.Executor$TaskRunner$$anonfun$10.apply(Executor.scala:408)
at org.apache.spark.util.Utils$.tryWithSafeFinally(Utils.scala:1381)
at org.apache.spark.executor.Executor$TaskRunner.run(Executor.scala:414)
at java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1142)
at java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:617)
at java.lang.Thread.run(Thread.java:745)
```

## 2. When should I use Continuous Processing mode

Use Continuous Processing mode only when all below conditions meet:
* Want to keep end-to-end latency **strictly** below 100ms
* At least once processing is acceptable, which means message could be processed multiple times
* Could tolerate manually resubmit job when any task or executor failed since cp mode does not support task retry

Our suggestions is not use cp mode unless you really need such low latency as cp mode is still **experimental**. More details please refer https://spark.apache.org/docs/latest/structured-streaming-programming-guide.html#continuous-processing


## 3. No offsets generated under checkpoint offsets folder in cp mode

This is usually caused by total number of cores is smaller than total kafka partition number. Please increase total cores.

## 4. How to handle ContinuousTaskRetryException in cp mode

If you see this exception, it's not root cause of job failure. You should check other task failure reason. You can try `spark.task.maxFailures=1`, this will depress ContinuousTaskRetryException, it's easier to identify real root cause.

## 5. When should I delete checkpoint file then restart
* If you restart job several times, but every time 1st micro batch can't finish. There could be two causes: too many messages or checkpoint file corrupted. Deletion checkpoint files can solve both.
* You can set `spark.readStream.format("kafka").option("maxOffsetsPerTrigger", ...)` to limit max number of messages in one micro batch.
* If you changed code or kafka topic partition number, you should delete. For more details, please refer https://spark.apache.org/docs/latest/structured-streaming-programming-guide.html#recovering-from-failures-with-checkpointing

## 6. How to reduce the number of checkpoint files in spark streaming job

If all are default, one spark streaming app will generate 80 k files. This will casue high qps and latency for hdfs. Better change below configs to reduce checkpoint files.

| Config | Default | Suggested |
|--| -- | -- |
|spark.sql.streaming.minBatchesToRetain | 100 | 30|
|spark.sql.streaming.stateStore.minDeltasForSnapshot | 10 | 5
|spark.sql.shuffle.partitions | 200 | Depends on micro batch size, 50 or 100 |

So, total number of files = minBatchesToRetain * 4 (left 2 + right 2) * partitions * operators(each join or aggregation)
If all config are default, it will be 100 * 4 * 200 * 1 = 80 K

## 7. How to investigate some microbatch took longer than others

    1. Check kafka counter like MessagesInPerSec and BytesInPerSec, if there're spikes, microbatch duration will be impacted.
    2. Check microbtach number input rows from driver log as below:
```
20/08/25 10:09:09 INFO [stream execution thread for FlightAgg_SnRHomePage_Prod2 [id = 61b7479b-70be-4fe1-88b6-1ed0004ae297, runId = 8292d2fe-6b79-4a14-b9f7-c4fd41dac855]] streaming.MicroBatchExecution: Streaming query made progress: {
  "id": "61b7479b-70be-4fe1-88b6-1ed0004ae297",
  "runId": "8292d2fe-6b79-4a14-b9f7-c4fd41dac855",
  "name": "FlightAgg_SnRHomePage_Prod2",
  "timestamp": "2020-08-25T17:08:00.001Z",
  "batchId": 123,
  "numInputRows": 1438727,
  "inputRowsPerSecond": 11989.391666666666,
  "processedRowsPerSecond": 20603.574446147017,
  "durationMs": {
    "addBatch": 69454,
    "getBatch": 1,
    "getEndOffset": 1,
    "queryPlanning": 171,
    "setOffsetRange": 29,
    "triggerExecution": 69829,
    "walCommit": 94
  },
  "eventTime": {
    "avg": "2020-08-25T17:06:14.224Z",
    "max": "2020-08-25T17:07:00.000Z",
    "min": "2020-08-25T16:43:00.000Z",
    "watermark": "2020-08-25T16:35:00.000Z"
  },
  "stateOperators": [
    {
      "numRowsTotal": 65201,
      "numRowsUpdated": 10280,
      "memoryUsedBytes": 6936128223,
      "customMetrics": {
        "loadedMapCacheHitCount": 13520,
        "loadedMapCacheMissCount": 372,
        "stateOnCurrentVersionSizeBytes": 5732792175
      }
    },
    {
      "numRowsTotal": 20496039,
      "numRowsUpdated": 1265734,
      "memoryUsedBytes": 5215012535,
      "customMetrics": {
        "loadedMapCacheHitCount": 13734,
        "loadedMapCacheMissCount": 200,
        "stateOnCurrentVersionSizeBytes": 4192322159
      }
    }
  ],
  "sources": [
    {
      "description": "KafkaV2[Subscribe[SnRHomePageMetrics_2_Unified_Prod2]]",
      "startOffset": {
        "SnRHomePageMetrics_2_Unified_Prod2": {
          "23": 5328803246
        }
      },
      "endOffset": {
        "SnRHomePageMetrics_2_Unified_Prod2": {
          "23": 5328826314
        }
      },
      "numInputRows": 1438727,
      "inputRowsPerSecond": 11989.391666666666,
      "processedRowsPerSecond": 20603.574446147017
    }
  ],
  "sink": {
    "description": "ForeachBatchSink"
  }
}
```
Page Owner: Warren Zhu (<Zhongwei.Zhu@microsoft.com>)
    
