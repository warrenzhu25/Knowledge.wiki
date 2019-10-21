# Goal

Setup a performance benchmark on spark cluster to achieve:
1. Measure performance difference between our modified version vs open source version on the same hardware and OS.
2. Measure performance difference between our cluster on windows vs Linux.
3. Enable A/B testing when do cluster level configuration change and version upgrade.

## Characteristics of our cluster
1. Running on windows.
2. Highly depends on HDFS and Yarn. So we might need separate tests to separate performance gaps caused by spark, HDFS or Yarn. 

## Open source choices

1. [Spark-sql-perf](https://github.com/databricks/spark-sql-perf)

Developed for Spark SQL in Apache Spark 2.2+ by Databricks. 

|Benchmark Type | Description |
| -- | -- |
| DataSetPerformance | Compares RDD vs DataFrame and DataSet API. Run in local mode |
| JoinPerformance | Compares joining different table sizes with different join types. Local mode |
| AggregatePerformance | Compares aggregating different table sizes using different aggregation types |
| MLlib | |
| TPC-DS | Run TPC-DS benchmark |
