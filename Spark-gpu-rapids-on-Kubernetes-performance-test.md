
## How to submit spark cpu join

```
bin/spark-submit \
    --master k8s://http://localhost:8080 \
    --deploy-mode cluster \
    --name cpu-join \
    --class com.warren.GpuJoin \
    --conf spark.executor.instances=1 \
    --conf spark.driver.memory=4g \
    --conf spark.kubernetes.container.image=warrenzhu/spark-kubernetes:gpu-join2 \
    --conf spark.sql.shuffle.partitions=4 \
    --conf spark.kubernetes.container.image.pullPolicy=Always \
    local:///opt/spark/gpu-join.jar 10000000
```
## How to submit spark gpu join

```
bin/spark-submit \
    --master k8s://http://localhost:8080 \
    --deploy-mode cluster \
    --name gpu-join \
    --class com.warren.GpuJoin \
    --conf spark.sql.extensions=ai.rapids.spark.Plugin \
    --conf spark.plugins=ai.rapids.spark.RapidsSparkPlugin \
    --conf spark.executor.instances=1 \
    --conf spark.driver.memory=4g \
    --conf spark.executor.memory=4g \
    --conf spark.kubernetes.container.image=warrenzhu/spark-kubernetes:gpu-join2 \
    --conf spark.kubernetes.container.image=warrenzhu/spark-kubernetes:gpu-join2 \
    --conf spark.kubernetes.container.image.pullPolicy=Always \
    --conf spark.task.resource.gpu.amount=1 \
    --conf spark.executor.resource.gpu.vendor=nvidia.com \
    --conf spark.driver.resource.gpu.vendor=nvidia.com \
    --conf spark.executor.resource.gpu.amount=1 \
    --conf spark.driver.resource.gpu.amount=1 \
    --conf spark.executor.resource.gpu.discoveryScript=/opt/spark/examples/src/main/scripts/getGpusResources.sh \
    --conf spark.driver.resource.gpu.discoveryScript=/opt/spark/examples/src/main/scripts/getGpusResources.sh \
    --conf spark.sql.shuffle.partitions=4 \
    local:///opt/spark/gpu-join.jar 10000000
```

```
bin/spark-submit \
    --master k8s://http://localhost:8080 \
    --deploy-mode cluster \
    --name cpu-tpcds-join \
    --class com.warren.GpuTpcdsJoin \
    --conf spark.executor.instances=4 \
    --conf spark.executor.memory=4g \
    --conf spark.driver.memory=8g \
    --conf spark.kubernetes.memoryOverheadFactor=0.4 \
    --conf spark.kubernetes.container.image=warrenzhu/spark-kubernetes:gpu-join-3 \
    --conf spark.sql.shuffle.partitions=4 \
    --conf spark.kubernetes.container.image.pullPolicy=Always \
    --conf spark.kubernetes.driver.volumes.hostPath.data.mount.path=/data \
    --conf spark.kubernetes.executor.volumes.hostPath.data.mount.path=/data \
    --conf spark.kubernetes.driver.volumes.hostPath.data.options.path=/dlwsdata/storage/users/zhonzh/ \
    --conf spark.kubernetes.executor.volumes.hostPath.data.options.path=/dlwsdata/storage/users/zhonzh/ \
    local:///opt/spark/gpu-join.jar /data
```

```
kubectl logs cpu-join-284113707dd5e3bb-driver | grep -i finish
20/02/25 19:32:30 INFO TaskSetManager: Finished task 0.0 in stage 0.0 (TID 0) in 2086 ms on 10.40.0.6 (executor 1) (1/2)
20/02/25 19:32:31 INFO TaskSetManager: Finished task 1.0 in stage 0.0 (TID 1) in 919 ms on 10.40.0.6 (executor 1) (2/2)
20/02/25 19:32:32 INFO DAGScheduler: ShuffleMapStage 0 (collect at GpuJoin.scala:20) finished in 3.128 s
20/02/25 19:32:32 INFO TaskSetManager: Finished task 0.0 in stage 1.0 (TID 2) in 993 ms on 10.40.0.6 (executor 1) (1/2)
20/02/25 19:32:33 INFO TaskSetManager: Finished task 1.0 in stage 1.0 (TID 3) in 833 ms on 10.40.0.6 (executor 1) (2/2)
20/02/25 19:32:33 INFO DAGScheduler: ShuffleMapStage 1 (collect at GpuJoin.scala:20) finished in 4.827 s
20/02/25 19:32:37 INFO TaskSetManager: Finished task 0.0 in stage 2.0 (TID 4) in 3358 ms on 10.40.0.6 (executor 1) (1/4)
20/02/25 19:32:39 INFO TaskSetManager: Finished task 1.0 in stage 2.0 (TID 5) in 2571 ms on 10.40.0.6 (executor 1) (2/4)
20/02/25 19:32:41 INFO TaskSetManager: Finished task 2.0 in stage 2.0 (TID 6) in 2264 ms on 10.40.0.6 (executor 1) (3/4)
20/02/25 19:32:43 INFO TaskSetManager: Finished task 3.0 in stage 2.0 (TID 7) in 2334 ms on 10.40.0.6 (executor 1) (4/4)
20/02/25 19:32:43 INFO DAGScheduler: ResultStage 2 (collect at GpuJoin.scala:20) finished in 9.946 s
20/02/25 19:32:43 INFO DAGScheduler: Job 0 is finished. Cancelling potential speculative or zombie tasks for this job
20/02/25 19:32:43 INFO TaskSchedulerImpl: Killing all running tasks in stage 2: Stage finished
20/02/25 19:32:43 INFO DAGScheduler: Job 0 finished: collect at GpuJoin.scala:20, took 14.960684 s
```

```
kubectl logs gpu-join-16f9d3707dd3b308-driver | grep -i finish
20/02/25 19:30:14 INFO TaskSetManager: Finished task 0.0 in stage 0.0 (TID 0) in 2331 ms on 10.40.0.6 (executor 1) (1/2)
20/02/25 19:30:15 INFO TaskSetManager: Finished task 1.0 in stage 0.0 (TID 1) in 542 ms on 10.40.0.6 (executor 1) (2/2)
20/02/25 19:30:15 INFO DAGScheduler: ShuffleMapStage 0 (mapPartitions at GpuShuffleExchangeExec.scala:146) finished in 9.369 s 
20/02/25 19:30:15 INFO TaskSetManager: Finished task 0.0 in stage 1.0 (TID 2) in 524 ms on 10.40.0.6 (executor 1) (1/2)
20/02/25 19:30:16 INFO TaskSetManager: Finished task 1.0 in stage 1.0 (TID 3) in 457 ms on 10.40.0.6 (executor 1) (2/2)
20/02/25 19:30:16 INFO DAGScheduler: ShuffleMapStage 1 (mapPartitions at GpuShuffleExchangeExec.scala:146) finished in 10.233 s
20/02/25 19:30:17 INFO TaskSetManager: Finished task 0.0 in stage 2.0 (TID 4) in 1141 ms on 10.40.0.6 (executor 1) (1/4)
20/02/25 19:30:18 INFO TaskSetManager: Finished task 1.0 in stage 2.0 (TID 5) in 778 ms on 10.40.0.6 (executor 1) (2/4)
20/02/25 19:30:18 INFO TaskSetManager: Finished task 2.0 in stage 2.0 (TID 6) in 722 ms on 10.40.0.6 (executor 1) (3/4)
20/02/25 19:30:18 INFO TaskSetManager: Finished task 3.0 in stage 2.0 (TID 7) in 555 ms on 10.40.0.6 (executor 1) (4/4)
20/02/25 19:30:18 INFO DAGScheduler: ResultStage 2 (collect at GpuJoin.scala:20) finished in 2.578 s
20/02/25 19:30:18 INFO DAGScheduler: Job 0 is finished. Cancelling potential speculative or zombie tasks for this job
20/02/25 19:30:18 INFO TaskSchedulerImpl: Killing all running tasks in stage 2: Stage finished
20/02/25 19:30:18 INFO DAGScheduler: Job 0 finished: collect at GpuJoin.scala:20, took 12.993531 s
```

```
== Parsed Logical Plan ==
Join Inner, (a#12L = b#14L)
:- Project [value#2L AS a#12L]
:  +- SerializeFromObject [input[0, bigint, false] AS value#2L]
:     +- ExternalRDD [obj#1L]
+- Project [value#8L AS b#14L]
   +- SerializeFromObject [input[0, bigint, false] AS value#8L]
      +- ExternalRDD [obj#7L]

== Analyzed Logical Plan ==
a: bigint, b: bigint
Join Inner, (a#12L = b#14L)
:- Project [value#2L AS a#12L]
:  +- SerializeFromObject [input[0, bigint, false] AS value#2L]
:     +- ExternalRDD [obj#1L]
+- Project [value#8L AS b#14L]
   +- SerializeFromObject [input[0, bigint, false] AS value#8L]
      +- ExternalRDD [obj#7L]

== Optimized Logical Plan ==
Join Inner, (a#12L = b#14L)
:- Project [value#2L AS a#12L]
:  +- SerializeFromObject [input[0, bigint, false] AS value#2L]
:     +- ExternalRDD [obj#1L]
+- Project [value#8L AS b#14L]
   +- SerializeFromObject [input[0, bigint, false] AS value#8L]
      +- ExternalRDD [obj#7L]

== Physical Plan ==
*(5) SortMergeJoin [a#12L], [b#14L], Inner, false
:- *(2) Sort [a#12L ASC NULLS FIRST], false, 0
:  +- Exchange hashpartitioning(a#12L, 4), true, [id=#37]
:     +- *(1) Project [value#2L AS a#12L]
:        +- *(1) SerializeFromObject [input[0, bigint, false] AS value#2L]
:           +- Scan[obj#1L]
+- *(4) Sort [b#14L ASC NULLS FIRST], false, 0
   +- Exchange hashpartitioning(b#14L, 4), true, [id=#46]
      +- *(3) Project [value#8L AS b#14L]
         +- *(3) SerializeFromObject [input[0, bigint, false] AS value#8L]
            +- Scan[obj#7L]
```

```
== Parsed Logical Plan ==
Join Inner, (a#12L = b#14L)
:- Project [value#2L AS a#12L]
:  +- SerializeFromObject [input[0, bigint, false] AS value#2L]
:     +- ExternalRDD [obj#1L]
+- Project [value#8L AS b#14L]
   +- SerializeFromObject [input[0, bigint, false] AS value#8L]
      +- ExternalRDD [obj#7L]

== Analyzed Logical Plan ==
a: bigint, b: bigint
Join Inner, (a#12L = b#14L)
:- Project [value#2L AS a#12L]
:  +- SerializeFromObject [input[0, bigint, false] AS value#2L]
:     +- ExternalRDD [obj#1L]
+- Project [value#8L AS b#14L]
   +- SerializeFromObject [input[0, bigint, false] AS value#8L]
      +- ExternalRDD [obj#7L]

== Optimized Logical Plan ==
Join Inner, (a#12L = b#14L)
:- Project [value#2L AS a#12L]
:  +- SerializeFromObject [input[0, bigint, false] AS value#2L]
:     +- ExternalRDD [obj#1L]
+- Project [value#8L AS b#14L]
   +- SerializeFromObject [input[0, bigint, false] AS value#8L]
      +- ExternalRDD [obj#7L]

== Physical Plan ==
*(3) GpuColumnarToRow false
+- !GpuShuffledHashJoin [a#12L], [b#14L], Inner, BuildRight
   :- GpuCoalesceBatches TargetSize(1000000)
   :  +- !GpuColumnarExchange gpuhashpartitioning(a#12L, 4), true, [id=#80]
   :     +- !GpuProject [value#2L AS a#12L]
   :        +- GpuRowToColumnar TargetSize(1000000)
   :           +- *(1) SerializeFromObject [input[0, bigint, false] AS value#2L]
   :              +- Scan[obj#1L]
   +- GpuCoalesceBatches ai.rapids.spark.RequireSingleBatch$@61ad30f6
      +- !GpuColumnarExchange gpuhashpartitioning(b#14L, 4), true, [id=#87]
         +- !GpuProject [value#8L AS b#14L]
            +- GpuRowToColumnar TargetSize(1000000)
               +- *(2) SerializeFromObject [input[0, bigint, false] AS value#8L]
                  +- Scan[obj#7L]
```

## Performance test code
```
    val max = if(arg.isEmpty) 100000000 else arg(0).toLong
    val df = spark.sparkContext.makeRDD(1L to max).toDF
    val df2 = spark.sparkContext.makeRDD(1L to max).toDF

    val result = df.select( $"value" as "a").join(df2.select($"value" as "b"), $"a" === $"b")
    result.explain(true)

    result.collect()
```

```
20/03/14 21:28:04 INFO TaskSetManager: Finished task 0.0 in stage 0.0 (TID 0) in 24006 ms on 10.36.0.6 (executor
 1) (1/4)                                                                                                       
20/03/14 21:28:12 INFO TaskSetManager: Finished task 1.0 in stage 0.0 (TID 1) in 23877 ms on 10.36.0.9 (executor
 3) (2/4)                                                                                                       
20/03/14 21:28:13 INFO TaskSetManager: Finished task 3.0 in stage 0.0 (TID 3) in 24302 ms on 10.36.0.7 (executor
 2) (3/4)                                                                                                       
20/03/14 21:28:13 INFO TaskSetManager: Finished task 2.0 in stage 0.0 (TID 2) in 24376 ms on 10.36.0.11 (executo
r 4) (4/4)                                                                                                      
20/03/14 21:28:13 INFO DAGScheduler: ShuffleMapStage 0 (mapPartitions at GpuShuffleExchangeExec.scala:146) finis
hed in 39.920 s                                                                                                 
20/03/14 21:28:24 INFO TaskSetManager: Finished task 0.0 in stage 1.0 (TID 4) in 20054 ms on 10.36.0.6 (executor
 1) (1/4)                                                                                                       
20/03/14 21:28:32 INFO TaskSetManager: Finished task 1.0 in stage 1.0 (TID 5) in 20026 ms on 10.36.0.9 (executor
 3) (2/4)                                                                                                       
20/03/14 21:28:33 INFO TaskSetManager: Finished task 3.0 in stage 1.0 (TID 7) in 20356 ms on 10.36.0.11 (executo
r 4) (3/4)                                                                                                      
20/03/14 21:28:34 INFO TaskSetManager: Finished task 2.0 in stage 1.0 (TID 6) in 20429 ms on 10.36.0.7 (executor
 2) (4/4)                                                                                                       
20/03/14 21:28:34 INFO DAGScheduler: ShuffleMapStage 1 (mapPartitions at GpuShuffleExchangeExec.scala:146) finis
hed in 60.196 s                                                                                                 
20/03/14 21:39:33 INFO TaskSetManager: Finished task 1.0 in stage 2.0 (TID 9) in 659379 ms on 10.36.0.9 (executo
r 3) (1/4)                                                                                                      
20/03/14 21:40:41 INFO TaskSetManager: Finished task 0.0 in stage 2.0 (TID 8) in 727785 ms on 10.36.0.11 (execut
or 4) (2/4)                                                                                                     
20/03/14 21:40:42 INFO TaskSetManager: Finished task 2.0 in stage 2.0 (TID 10) in 728093 ms on 10.36.0.7 (execut
or 2) (3/4)                                                                                                     
20/03/14 21:41:18 INFO TaskSetManager: Finished task 3.0 in stage 2.0 (TID 11) in 764417 ms on 10.36.0.6 (execut
or 1) (4/4)                                                                                                     
20/03/14 21:41:18 INFO DAGScheduler: ResultStage 2 (foreach at GpuJoin.scala:20) finished in 764.438 s          
20/03/14 21:41:18 INFO DAGScheduler: Job 0 is finished. Cancelling potential speculative or zombie tasks for thi
s job                                                                                                           
20/03/14 21:41:18 INFO TaskSchedulerImpl: Killing all running tasks in stage 2: Stage finished                  
20/03/14 21:41:18 INFO DAGScheduler: Job 0 finished: foreach at GpuJoin.scala:20, took 824.924622 s             
```

```
20/03/15 00:50:44 INFO TaskSetManager: Finished task 2.0 in stage 0.0 (TID 2) in 28315 ms on 10.36.0.12 (executor 3) (1/4)
20/03/15 00:50:44 INFO TaskSetManager: Finished task 0.0 in stage 0.0 (TID 0) in 35930 ms on 10.36.0.9 (executor 1) (2/4)
20/03/15 00:50:44 INFO TaskSetManager: Finished task 1.0 in stage 0.0 (TID 1) in 28685 ms on 10.36.0.10 (executor 4) (3/4)
20/03/15 00:50:44 INFO TaskSetManager: Finished task 3.0 in stage 0.0 (TID 3) in 28414 ms on 10.36.0.11 (executor 2) (4/4)
20/03/15 00:50:44 INFO DAGScheduler: ShuffleMapStage 0 (mapPartitions at GpuShuffleExchangeExec.scala:146) finished in 44.066 s
20/03/15 00:51:04 INFO TaskSetManager: Finished task 2.0 in stage 1.0 (TID 6) in 20471 ms on 10.36.0.10 (executor 4) (1/4)
20/03/15 00:51:04 INFO TaskSetManager: Finished task 3.0 in stage 1.0 (TID 7) in 20544 ms on 10.36.0.11 (executor 2) (2/4)
20/03/15 00:51:04 INFO TaskSetManager: Finished task 1.0 in stage 1.0 (TID 5) in 20775 ms on 10.36.0.9 (executor 1) (3/4)
20/03/15 00:51:05 INFO TaskSetManager: Finished task 0.0 in stage 1.0 (TID 4) in 20915 ms on 10.36.0.12 (executor 3) (4/4)
20/03/15 00:51:05 INFO DAGScheduler: ShuffleMapStage 1 (mapPartitions at GpuShuffleExchangeExec.scala:146) finished in 64.664 s
20/03/15 01:04:57 INFO TaskSetManager: Finished task 0.0 in stage 2.0 (TID 8) in 832524 ms on 10.36.0.11 (executor 2) (1/4)
20/03/15 01:05:03 INFO TaskSetManager: Finished task 1.0 in stage 2.0 (TID 9) in 838813 ms on 10.36.0.9 (executor 1) (2/4)
20/03/15 01:05:23 INFO TaskSetManager: Finished task 3.0 in stage 2.0 (TID 11) in 858458 ms on 10.36.0.10 (executor 4) (3/4)
20/03/15 01:08:29 INFO TaskSetManager: Finished task 2.0 in stage 2.0 (TID 10) in 1044803 ms on 10.36.0.12 (executor 3) (4/4)
20/03/15 01:08:29 INFO DAGScheduler: ResultStage 2 (foreach at GpuJoin.scala:20) finished in 1044.823 s
20/03/15 01:08:29 INFO DAGScheduler: Job 0 is finished. Cancelling potential speculative or zombie tasks for this job
20/03/15 01:08:29 INFO TaskSchedulerImpl: Killing all running tasks in stage 2: Stage finished
20/03/15 01:08:29 INFO DAGScheduler: Job 0 finished: foreach at GpuJoin.scala:20, took 1109.773870 s
```

```
20/03/15 01:22:10 INFO TaskSetManager: Finished task 0.0 in stage 0.0 (TID 0) in 49659 ms on 10.36.0.5 (executor 2) (1/4)
20/03/15 01:22:11 INFO TaskSetManager: Finished task 1.0 in stage 0.0 (TID 1) in 49503 ms on 10.36.0.7 (executor 3) (2/4)
20/03/15 01:22:11 INFO TaskSetManager: Finished task 3.0 in stage 0.0 (TID 3) in 49543 ms on 10.36.0.6 (executor 1) (3/4)
20/03/15 01:22:11 INFO TaskSetManager: Finished task 2.0 in stage 0.0 (TID 2) in 49658 ms on 10.36.0.8 (executor 4) (4/4)
20/03/15 01:22:11 INFO DAGScheduler: ShuffleMapStage 0 (foreach at GpuJoin.scala:20) finished in 50.001 s
20/03/15 01:22:51 INFO TaskSetManager: Finished task 1.0 in stage 1.0 (TID 5) in 40768 ms on 10.36.0.7 (executor 3) (1/4)
20/03/15 01:22:52 INFO TaskSetManager: Finished task 3.0 in stage 1.0 (TID 7) in 41069 ms on 10.36.0.8 (executor 4) (2/4)
20/03/15 01:22:52 INFO TaskSetManager: Finished task 2.0 in stage 1.0 (TID 6) in 41579 ms on 10.36.0.6 (executor 1) (3/4)
20/03/15 01:25:08 INFO TaskSetManager: Finished task 0.0 in stage 1.0 (TID 4) in 177985 ms on 10.36.0.5 (executor 2) (4/4)
20/03/15 01:25:08 INFO DAGScheduler: ShuffleMapStage 1 (foreach at GpuJoin.scala:20) finished in 227.645 s
20/03/15 01:47:18 INFO TaskSetManager: Finished task 3.0 in stage 2.0 (TID 11) in 1329461 ms on 10.36.0.5 (executor 2) (1/4)
20/03/15 01:47:30 INFO TaskSetManager: Finished task 1.0 in stage 2.0 (TID 9) in 1341336 ms on 10.36.0.6 (executor 1) (2/4)
20/03/15 01:47:32 INFO TaskSetManager: Finished task 0.0 in stage 2.0 (TID 8) in 1343323 ms on 10.36.0.8 (executor 4) (3/4)
20/03/15 01:47:45 INFO TaskSetManager: Finished task 2.0 in stage 2.0 (TID 10) in 1356182 ms on 10.36.0.7 (executor 3) (4/4)
20/03/15 01:47:45 INFO DAGScheduler: ResultStage 2 (foreach at GpuJoin.scala:20) finished in 1356.213 s
20/03/15 01:47:45 INFO DAGScheduler: Job 0 is finished. Cancelling potential speculative or zombie tasks for this job
20/03/15 01:47:45 INFO TaskSchedulerImpl: Killing all running tasks in stage 2: Stage finished
20/03/15 01:47:45 INFO DAGScheduler: Job 0 finished: foreach at GpuJoin.scala:20, took 1584.048306 s
```

```
20/03/15 02:00:53 INFO TaskSetManager: Finished task 2.0 in stage 0.0 (TID 2) in 41493 ms on 10.36.0.8 (executor 4) (1/4)
20/03/15 02:01:33 INFO TaskSetManager: Finished task 0.0 in stage 1.0 (TID 4) in 40213 ms on 10.36.0.8 (executor 4) (1/4)
20/03/15 02:02:22 INFO TaskSetManager: Finished task 3.0 in stage 0.0 (TID 3) in 130645 ms on 10.36.0.7 (executor 2) (2/4)
20/03/15 02:02:22 INFO TaskSetManager: Finished task 0.0 in stage 0.0 (TID 0) in 130879 ms on 10.36.0.9 (executor 3) (3/4)
20/03/15 02:02:22 INFO TaskSetManager: Finished task 1.0 in stage 0.0 (TID 1) in 130653 ms on 10.36.0.6 (executor 1) (4/4)
20/03/15 02:02:22 INFO DAGScheduler: ShuffleMapStage 0 (foreach at GpuJoin.scala:20) finished in 131.007 s
20/03/15 02:02:52 INFO TaskSetManager: Finished task 1.0 in stage 1.0 (TID 5) in 79390 ms on 10.36.0.8 (executor 4) (2/4)
20/03/15 02:03:02 INFO TaskSetManager: Finished task 2.0 in stage 1.0 (TID 6) in 40581 ms on 10.36.0.7 (executor 2) (3/4)
20/03/15 02:03:03 INFO TaskSetManager: Finished task 3.0 in stage 1.0 (TID 7) in 41569 ms on 10.36.0.9 (executor 3) (4/4)
20/03/15 02:03:03 INFO DAGScheduler: ShuffleMapStage 1 (foreach at GpuJoin.scala:20) finished in 172.451 s
20/03/15 02:10:50 INFO TaskSetManager: Finished task 0.0 in stage 0.1 (TID 13) in 49038 ms on 10.36.0.8 (executor 5) (1/1)
20/03/15 02:10:50 INFO DAGScheduler: ShuffleMapStage 0 (foreach at GpuJoin.scala:20) finished in 49.046 s
20/03/15 02:11:31 INFO TaskSetManager: Finished task 1.0 in stage 1.1 (TID 15) in 41203 ms on 10.36.0.8 (executor 5) (1/2)
20/03/15 02:14:58 INFO TaskSetManager: Finished task 0.0 in stage 1.1 (TID 14) in 293412 ms on 10.36.0.6 (executor 1) (2/2)
20/03/15 02:14:58 INFO DAGScheduler: ShuffleMapStage 1 (foreach at GpuJoin.scala:20) finished in 297.150 s
20/03/15 02:35:16 INFO TaskSetManager: Finished task 1.0 in stage 2.1 (TID 17) in 1217674 ms on 10.36.0.6 (executor 1) (1/4)
20/03/15 02:35:17 INFO TaskSetManager: Finished task 0.0 in stage 2.1 (TID 16) in 1219064 ms on 10.36.0.8 (executor 5) (2/4)
20/03/15 02:35:42 INFO TaskSetManager: Finished task 2.0 in stage 2.1 (TID 18) in 965934 ms on 10.36.0.9 (executor 3) (3/4)
20/03/15 02:35:59 INFO TaskSetManager: Finished task 3.0 in stage 2.1 (TID 19) in 733635 ms on 10.36.0.7 (executor 2) (4/4)
20/03/15 02:35:59 INFO DAGScheduler: ResultStage 2 (foreach at GpuJoin.scala:20) finished in 1261.389 s
20/03/15 02:35:59 INFO DAGScheduler: Job 0 is finished. Cancelling potential speculative or zombie tasks for this job
20/03/15 02:35:59 INFO TaskSchedulerImpl: Killing all running tasks in stage 2: Stage finished
20/03/15 02:35:59 INFO DAGScheduler: Job 0 finished: foreach at GpuJoin.scala:20, took 2148.648704 s
```

```
20/03/15 06:46:50 INFO TaskSetManager: Finished task 1.0 in stage 0.0 (TID 1) in 46809 ms on 10.36.0.6 (executor 2) (1/4)
20/03/15 06:46:50 INFO TaskSetManager: Finished task 0.0 in stage 0.0 (TID 0) in 47094 ms on 10.36.0.7 (executor 1) (2/4)
20/03/15 06:46:50 INFO TaskSetManager: Finished task 3.0 in stage 0.0 (TID 3) in 47304 ms on 10.36.0.9 (executor 3) (3/4)
20/03/15 06:46:50 INFO TaskSetManager: Finished task 2.0 in stage 0.0 (TID 2) in 47397 ms on 10.36.0.8 (executor 4) (4/4)
20/03/15 06:46:50 INFO DAGScheduler: ShuffleMapStage 0 (foreach at GpuJoin.scala:20) finished in 47.742 s
20/03/15 06:47:31 INFO TaskSetManager: Finished task 1.0 in stage 1.0 (TID 5) in 40734 ms on 10.36.0.7 (executor 1) (1/4)
20/03/15 06:47:31 INFO TaskSetManager: Finished task 0.0 in stage 1.0 (TID 4) in 41291 ms on 10.36.0.6 (executor 2) (2/4)
20/03/15 06:47:31 INFO TaskSetManager: Finished task 2.0 in stage 1.0 (TID 6) in 40979 ms on 10.36.0.9 (executor 3) (3/4)
20/03/15 06:47:32 INFO TaskSetManager: Finished task 3.0 in stage 1.0 (TID 7) in 41364 ms on 10.36.0.8 (executor 4) (4/4)
20/03/15 06:47:32 INFO DAGScheduler: ShuffleMapStage 1 (foreach at GpuJoin.scala:20) finished in 88.994 s
20/03/15 07:00:56 INFO TaskSetManager: Finished task 0.0 in stage 0.1 (TID 16) in 46510 ms on 10.36.0.6 (executor 5) (1/4)
20/03/15 07:01:26 INFO TaskSetManager: Finished task 2.0 in stage 0.1 (TID 18) in 46267 ms on 10.36.0.7 (executor 6) (2/4)
20/03/15 07:01:46 INFO TaskSetManager: Finished task 3.0 in stage 0.1 (TID 19) in 65030 ms on 10.36.0.8 (executor 7) (3/4)
20/03/15 07:01:47 INFO TaskSetManager: Finished task 1.0 in stage 0.1 (TID 17) in 81127 ms on 10.36.0.9 (executor 8) (4/4)
20/03/15 07:01:47 INFO DAGScheduler: ShuffleMapStage 0 (foreach at GpuJoin.scala:20) finished in 96.686 s
20/03/15 07:01:47 INFO TaskSetManager: Finished task 0.0 in stage 1.1 (TID 20) in 50348 ms on 10.36.0.6 (executor 5) (1/4)
20/03/15 07:02:26 INFO TaskSetManager: Finished task 2.0 in stage 1.1 (TID 22) in 40467 ms on 10.36.0.8 (executor 7) (2/4)
20/03/15 07:02:29 INFO TaskSetManager: Finished task 3.0 in stage 1.1 (TID 23) in 42182 ms on 10.36.0.9 (executor 8) (3/4)
20/03/15 07:05:42 INFO TaskSetManager: Finished task 1.0 in stage 1.1 (TID 21) in 256186 ms on 10.36.0.7 (executor 6) (4/4)
20/03/15 07:05:42 INFO DAGScheduler: ShuffleMapStage 1 (foreach at GpuJoin.scala:20) finished in 332.461 s
20/03/15 07:23:42 INFO TaskSetManager: Finished task 0.0 in stage 0.2 (TID 29) in 46173 ms on 10.38.128.6 (executor 10) (1/1)
20/03/15 07:23:42 INFO DAGScheduler: ShuffleMapStage 0 (foreach at GpuJoin.scala:20) finished in 46.180 s
20/03/15 07:24:23 INFO TaskSetManager: Finished task 0.0 in stage 1.2 (TID 30) in 40932 ms on 10.38.128.6 (executor 10) (1/1)
20/03/15 07:24:23 INFO DAGScheduler: ShuffleMapStage 1 (foreach at GpuJoin.scala:20) finished in 87.104 s
20/03/15 07:25:35 INFO TaskSetManager: Finished task 2.0 in stage 2.1 (TID 26) in 1192119 ms on 10.36.0.7 (executor 6) (3/4)
20/03/15 07:26:10 INFO TaskSetManager: Finished task 1.0 in stage 2.1 (TID 25) in 1227920 ms on 10.36.0.8 (executor 7) (4/4)
20/03/15 07:33:51 INFO TaskSetManager: Ignoring task-finished event for 1.0 in stage 2.2 because task 1 has already completed successfully
20/03/15 07:37:39 INFO TaskSetManager: Finished task 0.0 in stage 2.2 (TID 31) in 795779 ms on 10.36.0.6 (executor 5) (3/4)
20/03/15 07:37:58 INFO TaskSetManager: Finished task 3.0 in stage 2.2 (TID 34) in 708087 ms on 10.36.0.8 (executor 7) (4/4)
20/03/15 07:37:58 INFO DAGScheduler: ResultStage 2 (foreach at GpuJoin.scala:20) finished in 815.636 s
20/03/15 07:37:58 INFO DAGScheduler: Job 0 is finished. Cancelling potential speculative or zombie tasks for this job
20/03/15 07:37:58 INFO TaskSchedulerImpl: Killing all running tasks in stage 2: Stage finished
20/03/15 07:37:58 INFO DAGScheduler: Job 0 finished: foreach at GpuJoin.scala:20, took 3115.884655 s
```

```
20/03/15 02:59:38 INFO TaskSetManager: Finished task 3.0 in stage 0.0 (TID 3) in 46467 ms on 10.36.0.9 (executor
 4) (1/4)                                                                                                       
20/03/15 02:59:39 INFO TaskSetManager: Finished task 0.0 in stage 0.0 (TID 0) in 46935 ms on 10.36.0.7 (executor
 2) (2/4)                                                                                                       
20/03/15 02:59:39 INFO TaskSetManager: Finished task 1.0 in stage 0.0 (TID 1) in 47089 ms on 10.36.0.6 (executor
 1) (3/4)                                                                                                       
20/03/15 02:59:39 INFO TaskSetManager: Finished task 2.0 in stage 0.0 (TID 2) in 47185 ms on 10.36.0.8 (executor
 3) (4/4)                                                                                                       
20/03/15 02:59:39 INFO DAGScheduler: ShuffleMapStage 0 (foreach at GpuJoin.scala:20) finished in 47.396 s       
20/03/15 03:00:19 INFO TaskSetManager: Finished task 0.0 in stage 1.0 (TID 4) in 40225 ms on 10.36.0.9 (executor
 4) (1/4)                                                                                                       
20/03/15 03:00:19 INFO TaskSetManager: Finished task 1.0 in stage 1.0 (TID 5) in 40274 ms on 10.36.0.7 (executor
 2) (2/4)                                                                                                       
20/03/15 03:00:20 INFO TaskSetManager: Finished task 3.0 in stage 1.0 (TID 7) in 40656 ms on 10.36.0.8 (executor
 3) (3/4)                                                                                                       
20/03/15 03:00:20 INFO TaskSetManager: Finished task 2.0 in stage 1.0 (TID 6) in 41072 ms on 10.36.0.6 (executor
 1) (4/4)                                                                                                       
20/03/15 03:00:20 INFO DAGScheduler: ShuffleMapStage 1 (foreach at GpuJoin.scala:20) finished in 88.262 s       
20/03/15 03:11:30 INFO TaskSetManager: Finished task 0.0 in stage 1.1 (TID 12) in 41291 ms on 10.36.0.7 (executo
r 2) (1/1)                                                                                                      
20/03/15 03:11:30 INFO DAGScheduler: ShuffleMapStage 1 (foreach at GpuJoin.scala:20) finished in 41.301 s       
20/03/15 03:14:24 INFO TaskSetManager: Finished task 0.0 in stage 1.2 (TID 14) in 41062 ms on 10.36.0.9 (executo
r 4) (1/2)                                                                                                      
20/03/15 03:15:15 INFO TaskSetManager: Finished task 1.0 in stage 1.2 (TID 15) in 69709 ms on 10.36.0.7 (executo
r 5) (2/2)                                                                                                      
20/03/15 03:15:15 INFO DAGScheduler: ShuffleMapStage 1 (foreach at GpuJoin.scala:20) finished in 92.504 s       
20/03/15 03:15:25 INFO TaskSetManager: Finished task 0.1 in stage 0.1 (TID 16) in 41588 ms on 10.36.0.9 (executo
r 4) (1/1)                                                                                                      
20/03/15 03:15:25 INFO DAGScheduler: ShuffleMapStage 0 (foreach at GpuJoin.scala:20) finished in 276.464 s      
20/03/15 03:20:07 INFO TaskSetManager: Finished task 0.0 in stage 0.2 (TID 17) in 281968 ms on 10.36.0.9 (execut
or 4) (1/1)                                                                                                     
20/03/15 03:20:07 INFO DAGScheduler: ShuffleMapStage 0 (foreach at GpuJoin.scala:20) finished in 281.975 s      
20/03/15 03:32:21 INFO TaskSetManager: Finished task 0.0 in stage 1.3 (TID 23) in 67376 ms on 10.38.128.6 (execu
tor 6) (1/2)                                                                                                    
20/03/15 03:33:01 INFO TaskSetManager: Finished task 1.0 in stage 0.3 (TID 25) in 40044 ms on 10.38.128.6 (execu
tor 6) (1/3)                                                                                                    
20/03/15 03:33:25 INFO TaskSetManager: Finished task 0.0 in stage 0.3 (TID 24) in 63277 ms on 10.36.0.6 (executo
r 1) (2/3)                                                                                                      
20/03/15 03:33:42 INFO TaskSetManager: Finished task 2.0 in stage 0.3 (TID 26) in 40700 ms on 10.38.128.6 (execu
tor 6) (3/3)                                                                                                    
20/03/15 03:33:42 INFO DAGScheduler: ShuffleMapStage 0 (foreach at GpuJoin.scala:20) finished in 148.119 s      
20/03/15 03:34:06 INFO TaskSetManager: Finished task 1.0 in stage 1.3 (TID 27) in 41386 ms on 10.36.0.6 (executo
r 1) (2/2)                                                                                                      
20/03/15 03:34:06 INFO DAGScheduler: ShuffleMapStage 1 (foreach at GpuJoin.scala:20) finished in 171.988 s      
20/03/15 03:37:55 INFO TaskSetManager: Finished task 0.0 in stage 2.1 (TID 18) in 1067655 ms on 10.36.0.8 (execu
tor 3) (3/4)                                                                                                    
20/03/15 03:37:55 INFO TaskSetManager: Finished task 1.0 in stage 2.1 (TID 19) in 1067940 ms on 10.36.0.7 (execu
tor 5) (4/4)                                                                                                    
20/03/15 03:42:42 INFO TaskSetManager: Ignoring task-finished event for 1.0 in stage 2.2 because task 1 has alre
ady completed successfully                                                                                      
20/03/15 03:48:08 INFO TaskSetManager: Ignoring task-finished event for 0.0 in stage 2.2 because task 0 has alre
ady completed successfully                                                                                      
20/03/15 03:48:50 INFO TaskSetManager: Finished task 3.0 in stage 2.2 (TID 31) in 654788 ms on 10.36.0.7 (execut
or 5) (3/4)                                                                                                     
20/03/15 03:49:49 INFO TaskSetManager: Finished task 2.0 in stage 2.2 (TID 30) in 714144 ms on 10.36.0.8 (execut
or 3) (4/4)                                                                                                     
20/03/15 03:49:49 INFO DAGScheduler: ResultStage 2 (foreach at GpuJoin.scala:20) finished in 943.176 s          
20/03/15 03:49:49 INFO DAGScheduler: Job 0 is finished. Cancelling potential speculative or zombie tasks for thi
s job                                                                                                           
20/03/15 03:49:49 INFO TaskSchedulerImpl: Killing all running tasks in stage 2: Stage finished                  
20/03/15 03:49:49 INFO DAGScheduler: Job 0 finished: foreach at GpuJoin.scala:20, took 3057.345740 s
```

```
20/03/15 18:12:27 INFO TaskSetManager: Finished task 0.0 in stage 0.0 (TID 0) in 1421 ms on 10.36.0.8 (executor 
4) (1/1)                                                                                                        
20/03/15 18:12:27 INFO DAGScheduler: ResultStage 0 (parquet at GpuTpcdsJoin.scala:14) finished in 1.564 s       
20/03/15 18:12:27 INFO DAGScheduler: Job 0 is finished. Cancelling potential speculative or zombie tasks for thi
s job                                                                                                           
20/03/15 18:12:27 INFO TaskSchedulerImpl: Killing all running tasks in stage 0: Stage finished                  
20/03/15 18:12:27 INFO DAGScheduler: Job 0 finished: parquet at GpuTpcdsJoin.scala:14, took 1.605348 s          
20/03/15 18:12:29 INFO TaskSetManager: Finished task 0.0 in stage 1.0 (TID 1) in 961 ms on 10.36.0.9 (executor 3
) (1/1)                                                                                                         
20/03/15 18:12:29 INFO DAGScheduler: ResultStage 1 (parquet at GpuTpcdsJoin.scala:15) finished in 0.974 s       
20/03/15 18:12:29 INFO DAGScheduler: Job 1 is finished. Cancelling potential speculative or zombie tasks for ths
 job                                                                                                            
20/03/15 18:12:29 INFO TaskSchedulerImpl: Killing all running tasks in stage 1: Stage finished                  
20/03/15 18:12:29 INFO DAGScheduler: Job 1 finished: parquet at GpuTpcdsJoin.scala:15, took 0.979497 s          
20/03/15 18:12:43 INFO TaskSetManager: Finished task 3.0 in stage 2.0 (TID 5) in 12294 ms on 10.36.0.7 (executor
 2) (1/10)                                                                                                      
20/03/15 18:12:43 INFO TaskSetManager: Finished task 2.0 in stage 2.0 (TID 4) in 12434 ms on 10.36.0.9 (executor
 3) (2/10)                                                                                                      
20/03/15 18:12:44 INFO TaskSetManager: Finished task 1.0 in stage 2.0 (TID 3) in 13022 ms on 10.36.0.8 (executor
 4) (3/10)                                                                                                      
20/03/15 18:12:44 INFO TaskSetManager: Finished task 0.0 in stage 2.0 (TID 2) in 13302 ms on 10.36.0.6 (executor
 1) (4/10)                                                                                                      
20/03/15 18:12:49 INFO TaskSetManager: Finished task 5.0 in stage 2.0 (TID 7) in 5713 ms on 10.36.0.9 (executor 
3) (5/10)                                                                                                       
20/03/15 18:12:49 INFO TaskSetManager: Finished task 6.0 in stage 2.0 (TID 8) in 5578 ms on 10.36.0.8 (executor 
4) (6/10)                                                                                                       
20/03/15 18:12:50 INFO TaskSetManager: Finished task 4.0 in stage 2.0 (TID 6) in 7185 ms on 10.36.0.7 (executor 
2) (7/10)                                                                                                       
20/03/15 18:12:53 INFO TaskSetManager: Finished task 9.0 in stage 2.0 (TID 11) in 3334 ms on 10.36.0.8 (executor
 4) (8/10)                                                                                                      
20/03/15 18:12:54 INFO TaskSetManager: Finished task 7.0 in stage 2.0 (TID 9) in 10268 ms on 10.36.0.6 (executor
 1) (9/10)                                                                                                      
20/03/15 18:12:57 INFO TaskSetManager: Finished task 8.0 in stage 2.0 (TID 10) in 8581 ms on 10.36.0.9 (executor
 3) (10/10)                                                                                                     
20/03/15 18:12:57 INFO DAGScheduler: ShuffleMapStage 2 (foreach at GpuTpcdsJoin.scala:17) finished in 26.742 s  
20/03/15 18:13:01 INFO TaskSetManager: Finished task 0.0 in stage 3.0 (TID 12) in 10922 ms on 10.36.0.7 (executo
r 2) (1/12)                                                                                                     
20/03/15 18:13:04 INFO TaskSetManager: Finished task 1.0 in stage 3.0 (TID 13) in 11007 ms on 10.36.0.8 (executo
r 4) (2/12)                                                                                                     
20/03/15 18:13:06 INFO TaskSetManager: Finished task 2.0 in stage 3.0 (TID 14) in 11402 ms on 10.36.0.6 (executo
r 1) (3/12)                                                                                                     
20/03/15 18:13:08 INFO TaskSetManager: Finished task 3.0 in stage 3.0 (TID 15) in 10735 ms on 10.36.0.9 (executo
r 3) (4/12)                                                                                                     
20/03/15 18:13:11 INFO TaskSetManager: Finished task 4.0 in stage 3.0 (TID 16) in 10093 ms on 10.36.0.7 (executo
r 2) (5/12)                                                                                                     
20/03/15 18:13:12 INFO TaskSetManager: Finished task 5.0 in stage 3.0 (TID 17) in 7961 ms on 10.36.0.8 (executor
 4) (6/12)                                                                                                      
20/03/15 18:13:12 INFO TaskSetManager: Finished task 6.0 in stage 3.0 (TID 18) in 6584 ms on 10.36.0.6 (executor
 1) (7/12)                                                                                                      
20/03/15 18:13:13 INFO TaskSetManager: Finished task 7.0 in stage 3.0 (TID 19) in 5230 ms on 10.36.0.9 (executor
 3) (8/12)                                                                                                      
20/03/15 18:13:17 INFO TaskSetManager: Finished task 8.0 in stage 3.0 (TID 20) in 6223 ms on 10.36.0.7 (executor
 2) (9/12)                                                                                                      
20/03/15 18:13:18 INFO TaskSetManager: Finished task 9.0 in stage 3.0 (TID 21) in 6211 ms on 10.36.0.8 (executor
 4) (10/12)                                                                                                     
20/03/15 18:13:18 INFO TaskSetManager: Finished task 10.0 in stage 3.0 (TID 22) in 5660 ms on 10.36.0.6 (executo
r 1) (11/12)                                                                                                    
20/03/15 18:13:21 INFO TaskSetManager: Finished task 11.0 in stage 3.0 (TID 23) in 8114 ms on 10.36.0.9 (executo
r 3) (12/12)                                                                                                    
20/03/15 18:13:21 INFO DAGScheduler: ShuffleMapStage 3 (foreach at GpuTpcdsJoin.scala:17) finished in 50.805 s  
20/03/15 18:40:22 INFO TaskSetManager: Finished task 1.0 in stage 4.0 (TID 25) in 1620898 ms on 10.36.0.9 (execu
tor 3) (1/4)                                                                                                    
20/03/15 18:40:23 INFO TaskSetManager: Finished task 0.0 in stage 4.0 (TID 24) in 1621203 ms on 10.36.0.6 (execu
tor 1) (2/4)                                                                                                    
20/03/15 18:41:09 INFO TaskSetManager: Finished task 2.0 in stage 4.0 (TID 26) in 1667640 ms on 10.36.0.8 (execu
tor 4) (3/4)                                                                                                    
20/03/15 18:42:27 INFO TaskSetManager: Finished task 3.0 in stage 4.0 (TID 27) in 1742049 ms on 10.36.0.7 (execu
tor 2) (4/4)                                                                                                    
20/03/15 18:42:27 INFO DAGScheduler: ResultStage 4 (foreach at GpuTpcdsJoin.scala:17) finished in 1745.778 s    
20/03/15 18:42:27 INFO DAGScheduler: Job 2 is finished. Cancelling potential speculative or zombie tasks for thi
s job                                                                                                           
20/03/15 18:42:27 INFO TaskSchedulerImpl: Killing all running tasks in stage 4: Stage finished                  
20/03/15 18:42:27 INFO DAGScheduler: Job 2 finished: foreach at GpuTpcdsJoin.scala:17, took 1796.620620 s       
```

