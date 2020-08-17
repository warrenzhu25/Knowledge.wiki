```
$ hdfs dfs -ls -h hdfs://MTPrime-CO4-0/projects/MT/Reco/MSNFeedbackClick/checkpoint/
Found 5 items
permissions numberOfReplicas userId groupId sizeOfFile(in bytes) modificationDate(yyyy-MM-dd HH:mm) fileName
drwxrwxr-x   - zhonzh mtpsg          0 2020-07-08 19:46 hdfs://MTPrime-CO4-0/projects/MT/Reco/MSNFeedbackClick/checkpoint/commits
-rw-rw-r--   3 zhonzh mtpsg         45 2020-06-24 15:50 hdfs://MTPrime-CO4-0/projects/MT/Reco/MSNFeedbackClick/checkpoint/metadata
drwxrwxr-x   - zhonzh mtpsg          0 2020-07-08 19:46 hdfs://MTPrime-CO4-0/projects/MT/Reco/MSNFeedbackClick/checkpoint/offsets
drwxrwxr-x   - zhonzh mtpsg          0 2020-06-24 15:50 hdfs://MTPrime-CO4-0/projects/MT/Reco/MSNFeedbackClick/checkpoint/sources
drwxrwxr-x   - zhonzh mtpsg          0 2020-06-24 15:50 hdfs://MTPrime-CO4-0/projects/MT/Reco/MSNFeedbackClick/checkpoint/state
```

```
hdfs dfs -du -h hdfs://MTPrime-CO4-0/projects/MT/Reco/MSNFeedbackClick/checkpoint/
4.0 K    hdfs://MTPrime-CO4-0/projects/MT/Reco/MSNFeedbackClick/checkpoint/commits
45       hdfs://MTPrime-CO4-0/projects/MT/Reco/MSNFeedbackClick/checkpoint/metadata
246.3 K  hdfs://MTPrime-CO4-0/projects/MT/Reco/MSNFeedbackClick/checkpoint/offsets
523      hdfs://MTPrime-CO4-0/projects/MT/Reco/MSNFeedbackClick/checkpoint/sources
503.8 G  hdfs://MTPrime-CO4-0/projects/MT/Reco/MSNFeedbackClick/checkpoint/state
```

```
hdfs dfs -count -h hdfs://MTPrime-CO4-0/projects/MT/Reco/MSNFeedbackClick/checkpoint/state/
503       47.3 K            503.8 G hdfs://MTPrime-CO4-0/projects/MT/Reco/MSNFeedbackClick/checkpoint/state
```

```
hdfs dfs -ls -h hdfs://MTPrime-CO4-0/projects/MT/Reco/MSNFeedbackClick/checkpoint/state/
drwxrwxr-x   - zhonzh mtpsg          0 2020-06-24 15:50 hdfs://MTPrime-CO4-0/projects/MT/Reco/MSNFeedbackClick/checkpoint/state/0
drwxrwxr-x   - zhonzh mtpsg          0 2020-06-24 15:50 hdfs://MTPrime-CO4-0/projects/MT/Reco/MSNFeedbackClick/checkpoint/state/1
```

```
hdfs dfs -ls -h hdfs://MTPrime-CO4-0/projects/MT/Reco/MSNFeedbackClick/checkpoint/state/0/0
drwxrwxr-x   - zhonzh mtpsg          0 2020-07-29 20:48 hdfs://MTPrime-CO4-0/projects/MT/Reco/MSNFeedbackClick/checkpoint/state/0/0/left-keyToNumValues
drwxrwxr-x   - zhonzh mtpsg          0 2020-07-29 20:48 hdfs://MTPrime-CO4-0/projects/MT/Reco/MSNFeedbackClick/checkpoint/state/0/0/left-keyWithIndexToValue
drwxrwxr-x   - zhonzh mtpsg          0 2020-07-29 20:48 hdfs://MTPrime-CO4-0/projects/MT/Reco/MSNFeedbackClick/checkpoint/state/0/0/right-keyToNumValues
drwxrwxr-x   - zhonzh mtpsg          0 2020-07-29 20:48 hdfs://MTPrime-CO4-0/projects/MT/Reco/MSNFeedbackClick/checkpoint/state/0/0/right-keyWithIndexToValue
```

```
hdfs dfs -ls -h hdfs://MTPrime-CO4-0/projects/MT/Reco/MSNFeedbackClick/checkpoint/state/0/0/left-keyToNumValues
Found 115 items
-rw-rw-r--   3 zhonzh mtpsg   1020.0 K 2020-07-08 04:19 hdfs://MTPrime-CO4-0/projects/MT/Reco/MSNFeedbackClick/checkpoint/state/0/0/left-keyToNumValues/9934.snapshot
...
-rw-rw-r--   3 zhonzh mtpsg      1.0 M 2020-07-08 04:53 hdfs://MTPrime-CO4-0/projects/MT/Reco/MSNFeedbackClick/checkpoint/state/0/0/left-keyToNumValues/9945.snapshot
-rw-rw-r--   3 zhonzh mtpsg     30.9 K 2020-07-08 04:55 hdfs://MTPrime-CO4-0/projects/MT/Reco/MSNFeedbackClick/checkpoint/state/0/0/left-keyToNumValues/9946.delta
-rw-rw-r--   3 zhonzh mtpsg     34.9 K 2020-07-08 05:00 hdfs://MTPrime-CO4-0/projects/MT/Reco/MSNFeedbackClick/checkpoint/state/0/0/left-keyToNumValues/9947.delta
-rw-rw-r--   3 zhonzh mtpsg     36.2 K 2020-07-08 05:03 hdfs://MTPrime-CO4-0/projects/MT/Reco/MSNFeedbackClick/checkpoint/state/0/0/left-keyToNumValues/9948.delta
-rw-rw-r--   3 zhonzh mtpsg     32.7 K 2020-07-08 05:06 hdfs://MTPrime-CO4-0/projects/MT/Reco/MSNFeedbackClick/checkpoint/state/0/0/left-keyToNumValues/9949.delta
-rw-rw-r--   3 zhonzh mtpsg     32.3 K 2020-07-08 05:09 hdfs://MTPrime-CO4-0/projects/MT/Reco/MSNFeedbackClick/checkpoint/state/0/0/left-keyToNumValues/9950.delta
-rw-rw-r--   3 zhonzh mtpsg     30.1 K 2020-07-08 05:13 hdfs://MTPrime-CO4-0/projects/MT/Reco/MSNFeedbackClick/checkpoint/state/0/0/left-keyToNumValues/9951.delta
-rw-rw-r--   3 zhonzh mtpsg     30.6 K 2020-07-08 05:15 hdfs://MTPrime-CO4-0/projects/MT/Reco/MSNFeedbackClick/checkpoint/state/0/0/left-keyToNumValues/9952.delta
-rw-rw-r--   3 zhonzh mtpsg     38.2 K 2020-07-08 05:19 hdfs://MTPrime-CO4-0/projects/MT/Reco/MSNFeedbackClick/checkpoint/state/0/0/left-keyToNumValues/9953.delta
-rw-rw-r--   3 zhonzh mtpsg     33.7 K 2020-07-08 05:22 hdfs://MTPrime-CO4-0/projects/MT/Reco/MSNFeedbackClick/checkpoint/state/0/0/left-keyToNumValues/9954.delta
-rw-rw-r--   3 zhonzh mtpsg     30.2 K 2020-07-08 05:25 hdfs://MTPrime-CO4-0/projects/MT/Reco/MSNFeedbackClick/checkpoint/state/0/0/left-keyToNumValues/9955.delta
-rw-rw-r--   3 zhonzh mtpsg     31.8 K 2020-07-08 05:29 hdfs://MTPrime-CO4-0/projects/MT/Reco/MSNFeedbackClick/checkpoint/state/0/0/left-keyToNumValues/9956.delta
-rw-rw-r--   3 zhonzh mtpsg      1.1 M 2020-07-08 05:29 hdfs://MTPrime-CO4-0/projects/MT/Reco/MSNFeedbackClick/checkpoint/state/0/0/left-keyToNumValues/9956.snapshot
-rw-rw-r--   3 zhonzh mtpsg     45.6 K 2020-07-08 18:17 hdfs://MTPrime-CO4-0/projects/MT/Reco/MSNFeedbackClick/checkpoint/state/0/0/left-keyToNumValues/9957.delta
-rw-rw-r--   3 zhonzh mtpsg      4.4 M 2020-07-08 19:39 hdfs://MTPrime-CO4-0/projects/MT/Reco/MSNFeedbackClick/checkpoint/state/0/0/left-keyToNumValues/9958.delta
-rw-rw-r--   3 zhonzh mtpsg      2.0 M 2020-07-29 20:48 hdfs://MTPrime-CO4-0/projects/MT/Reco/MSNFeedbackClick/checkpoint/state/0/0/left-keyToNumValues/9959.delta
```

$operatorId/$partitionId/$storeName/

```
snapshot and delta file * 4(left 2 + right 2) * partitions * operators
```

spark.sql.streaming.minBatchesToRetain 100
spark.sql.streaming.stateStore.minDeltasForSnapshot 10

```
$ hdfs dfs -count -h hdfs://MTPrime-CO4-0/projects/MT/Reco/MSNFeedbackClick/checkpoint/*
           1          100              4.0 K hdfs://MTPrime-CO4-0/projects/MT/Reco/MSNFeedbackClick/checkpoint/commits
           0            1                 45 hdfs://MTPrime-CO4-0/projects/MT/Reco/MSNFeedbackClick/checkpoint/metadata
           1          101            246.3 K hdfs://MTPrime-CO4-0/projects/MT/Reco/MSNFeedbackClick/checkpoint/offsets
           2            1                523 hdfs://MTPrime-CO4-0/projects/MT/Reco/MSNFeedbackClick/checkpoint/sources
         503       47.3 K            503.8 G hdfs://MTPrime-CO4-0/projects/MT/Reco/MSNFeedbackClick/checkpoint/state
```