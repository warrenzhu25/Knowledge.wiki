* Set `spark.shuffle.server.chunkFetchHandlerThreadsPercent=200`. This will use a separate thread pool to handle shuffle fetch request, instead of sharing one thread pool with all rpc and shuffle fetch requests. This will solve the `TimeoutException`

* Set `spark.shuffle.mapOutput.minSizeForBroadcast=10m`. This will solve `org.apache.spark.shuffle.MetadataFetchFailedException: Unable to deserialize broadcasted map statuses for shuffle`. Details please refer [SPARK-38101](https://issues.apache.org/jira/browse/SPARK-38101)

* Set `spark.decommission.maxRatio=0.2`. Decommissioning too many executors at the same time with shuffle or rdd migration could severely hurt performance of shuffle fetch. Decommissioned executors try to migrate shuffle or rdd as soon as possible, this will compete network and disk IO with shuffle fetch in the target executor. This will reduce performance regression caused by decommission.

Please let cx understand the [shuffle refetch feature](https://cloud.google.com/dataproc-serverless/docs/concepts/autoscaling#spark_dynamic_allocation_issues_and_solutions) is newly introduced by this May to solve spark decommission issue. In the coming months, there'll be more smooth user experience of autoscaling with better performance and lower tuning effort.

This issue is from design. Spark has 2 ways to share shuffle metadata about shuffle file location.

1. Executor request shuffle metadata from driver in RPC. This is used when total shuffle metadata size is smaller than `spark.shuffle.mapOutput.minSizeForBroadcast` with default value 512K. 

2. When exceeding the threshold, spark will use torrent broadcast to share metadata. Executor could read such metadata from peer executors or driver. This can help reduce the RPC load in driver.

But when decommission happen, there'll be frequent shuffle data metadata update as shuffle file moved from one executor to another. Every update of metadata will cause driver to clear old broadcast and generate new broadcast. When old one is cleared and new one is not ready, if executor try to read such metadata, metadata serialization error happen.

One workaround could be increase the config value, but perf benchmark needed to avoid perf regression.  