# Data Serialization
 
* By default, Spark serializes by Java ObjectOutputStream framework, which works with any class that implements `java.io.Serializable` interface. 
* Java internal Serializer is flexible but is often slow and produces large serialized objects.
* Switch to Kyro Serializer with SparkConf, which is faster and is more compact.
* You can register your own custom classes with Kyro. Kyro will still work without registering custom classes, but it will be wasteful.
* You may need to increase `spark.kyroserializer.buffer` to hold the large objects you will serialize.
 
# Garbage Collection

* When Java evicts old objects to make room for new ones, it needs to trace through all objects and discard the old ones. Thus, the cost of JVM GC is proportional to the number of Java objects.
* Data structures with fewer objects will lower this cost (Array of Int vs. LinkedList).
* Persist objects in serialized form so that there is only one object (byte array) per RDD.
* You can measure GC frequency and time spent by adding -verbose:gc -XX:+PrintGCDetails and -XX:+PrintGCTimeStamps to Java options.
* Too many or long lasting GCs implies that there isn’t enough memory left for the execution of GC. For efficient memory usage, you can clean up cached/persisted collections after they are no longer needed.
* Advanced: adjust JVM Young (Eden, Survivor1, Survivor2) and Old Heap spaces.

# Memory Management

* Execution memory is used for computation (e.g., shuffles, joins, sorts, and aggregation).
* Storage memory is used for caching and propagating internal data.
* Jobs that do not use cache can use all space for execution, and avoid disk spills.
* Applications that use caching reserve minimum storage space where the data cannot be evicted by execution requirements.
* Set spark.memory.fraction to determine what fraction of the JVM heap space is used for Spark execution/storage memory. The default is 60%.
* Set JVM flag -XX:+UseCompressedOops if you have less than 32 GB of RAM to make pointers be four bytes instead of eight. Suggest to set this JVM flag and make executor memory smaller than 32GB.
* Avoid giving executors with too much memory as it would delay the JVM garbage collection process.
* Avoid using a lot of very small executors to be able to still benefit from running multiple tasks in a single JVM.
* Set larger `spark.executor.memoryOverhead` if you encounter container killed by killed by YARN for exceeding memory limits. This might also cause `MetadataFetchFailedException: Missing an output location for shuffle 0` or `FetchFailedException`. Suggested value is 20% of executor memory.
* Most MT nodes has 128GB memory and 48 cores. 
* Suggested spark.executor.extraJavaOptions is `-Xms18G -XX:+UseCompressedOops -XX:ParallelGCThreads=4 -verbose:gc -XX:+PrintGCDetails -XX:+PrintGCTimeStamps -XX:MaxGCPauseMillis=2000 -XX:CompressedClassSpaceSize=100m -XX:GCTimeRatio=19 -XX:+PrintTenuringDistribution -XX:NativeMemoryTracking=summary`

# Partitioning and Parallelism

* Recommended to have 2-3 tasks per CPU core in your cluster if your task is not CPU-intensive.
* Even though Spark attempts to infer a sensible number of partitions for your collections, sometimes you may need to tune the level of parallelism by optimizing the number of partitions.
* RDDs produced by textFile or jsonFile are partitioned based on by the underlying MapReduce InputFormat that’s used. HDFS input RDDs are typically partitioned based on the number of HDFS blocks the data resides on.
* RDDs that are derived from other collections simply inherit the number of partitions from the parent collection.
* Minimize the number of shuffles by using partitioning mechanisms that would allow the program to know that a set of keys will appear together on the same node.
* Hash partitioning: the keys that have the same hash value will appear on the same node.
* Range partitioning: the keys within same range appear on the same node.
* Spark operations that involves shuffling data by key benefit from partitioning: cogroup(), groupWith(), join(), groupByKey(), combineByKey(), reduceByKey(), and lookup()).
* Repartitioning (repartition()) is an expensive task because it moves the data around, but you can use coalesce() instead only of you are decreasing the number of partitions.
* If a collection is used once there is no point in repartitioning it, but repartitioning is useful only if it is used multiple times in key-oriented operations.
 
# Action/Transformation Selection and Optimization

* Minimize shuffles on join() by either broadcasting the smaller collection or by hash partitioning both RDDs by keys.
* Use narrow transformations instead of the wide ones as much as possible. In narrow transformations (e.g., map()and filter()), the data required to be processed resides on one partition, whereas in wide transformation (e.g, groupByKey(), reduceByKey(), and join()), the data to be processed resides on multiple partitions and so needs to be shuffled.
* Avoid using GroupByKey() for associative reductive operations. Always use the ReduceByKey() instead. With the ReduceByKey, Spark combines output with common keys on each partition before shuffling the data.
* To join two grouped datasets and keep them grouped, use cogroup() rather than the flatMap-join-groupBy pattern.
* To repartition the data and have you records sorted in each partition, use repartitionAndSortWithinPartitions() instead of calling repartition and then sorting within each partition because it can push the sorting down into the shuffle machinery.

# Caching and Persisting

* Persist or cache collections that will be used more than once.
* Persist collections after re-partitioning.
* If you need to cache large amounts of processed data, change Spark’s default cache operation:
* By default, Spark caches data in MEMORY_ONLY, so if there is not enough memory, Spark will just drop the old RDD partitions and recalculate them if they are needed. Instead, use MEMORY_AND_DISK storage level which drops the extra partitions into the disk and simply re-read them again if they needed.
* Cache serialized objects instead of the raw ones (via MEMORY_ONLY_SER or MEMORY_AND_DISK_SER). Even though it slows down the caching process because of the serialization cost, it substantially reduces the time spent on garbage collection.

# Network

* Increase `spark.network.timeout` and `spark.executor.heartbeatInterval` together if suffering from bad network. The former should be at least 10 or 20 times of later.

# Shuffle

* Decrease `spark.reducer.maxReqsInFlight` if you have large number of hosts (over 1000) in your cluster and suffer from `FetchFailedException` during shuffle fetching. Suggested value is between 10 and 100
* Increase `spark.shuffle.io.maxRetries` in the same scenario above. This retry logic helps stabilize large shuffles in the face of long GC pauses or transient network connectivity issues. Suggested value is between 5 and 10.
* Increase `spark.shuffle.io.retryWait` in the same scenario above. This can mitigate issues caused by busy executor. Suggested value is between 10s and 1min. The side effect is the maximum delay caused by retrying is bigger, calculated as maxRetries * retryWait.

# Cost Based Optimization

* Enable `spark.sql.cbo.enabled` and `spark.sql.cbo.joinReorder.enabled`. The former will collect table statistics and then choose best plan based on this. The later will reorder join order when you have multiple joins.
* Make sure run `ANALYSIS table` before query

# Adaptive execution


# Streaming

* Stability of a long running streaming job translates into two factors:
  * **Have the batch processing time less than the batch interval**: or else input data will keep getting queued up in the WAL, making the recovery from checkpoint on a restart extremely slow. And if there’s a code change needed in this period, you will have to throw away the checkpoint data and recover this hole in data by some other way.
  * **Handle failures**: catch all exceptions in receivers and output operations, retry sufficient number of times and if still failing, give up deterministically and page somebody (or move on, but still page somebody).

* Enable `backpressure`. Then Spark Streaming controls the receiving rate based on the current batch scheduling delays and processing times so that the system receives only as fast as the system can process. Internally, this dynamically sets the maximum receiving rate of receivers. You should also set `spark.streaming.receiver.maxRate` and `spark.streaming.kafka.maxRatePerPartition` based on your real production processing speed.

* Increase `spark.task.maxFailures`.

* Increase `spark.yarn.maxAppAttempts=4` and set `spark.yarn.am.attemptFailuresValidityInterval=1h`

# Other
 
* OutofMemoryError due to operations: Increase parallelism so each task input is smaller. Since Spark reuses executor JVM for many tasks, increase parallelism to more than the number of cores.
* Spark schedules tasks at best locality possible. If there is data waiting to be processed, Spark will wait for a local CPU to free up. If that takes too long, then Spark will move the data to a free CPU far away. You can configure how long spark waits for a CPU to free up if your tasks are long and you have poor locality.

# Reference
* https://zerogravitylabs.ca/spark-performance-tuning-checklist/
* https://venkateshiyer.net/production-ready-spark-streaming-a8d85b7d66be
* https://databricks.com/session/experience-of-optimizing-spark-sql-when-migrating-from-mpp-database