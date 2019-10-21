# Goal

Setup a performance benchmark on spark cluster to achieve:
1. Measure performance difference between our modified version vs open source version on the same hardware and OS.
2. Measure performance difference between our cluster on windows vs Linux.
3. Enable A/B testing when do cluster level configuration change and version upgrade.

# Characteristics of our cluster
1. Running on windows.
2. Highly depends on HDFS and Yarn. So we might need separate tests to separate performance gaps caused by spark, HDFS or Yarn. 

# Open source choices

## [Spark-sql-perf](https://github.com/databricks/spark-sql-perf)

Developed for Spark SQL in Apache Spark 2.2+ by Databricks. 

| Benchmark Type | Description |
| -- | -- |
| DataSetPerformance | Compares RDD vs DataFrame and DataSet API. Run in local mode |
| JoinPerformance | Compares joining different table sizes with different join types. Local mode |
| AggregatePerformance | Compares aggregating different table sizes using different aggregation types |
| MLlib | |
| TPC-DS | Run TPC-DS benchmark |

### Anatomy of TPC-DS benchmark

1. Generate TPC-DS dataset. Spark-sql-perf uses a modified version of data generation tool [here](https://github.com/databricks/tpcds-kit). This version includes changes to generate TPC-DS data to stdout, so that this library can pipe them directly to Spark, without intermediate files. Since the generation is done by executor, this tool needs to be installed on all cluster executor nodes under the same path.
2. Build dataset schema. Since dataset generated is in csv format. So we need to build schema manually.
3. Load dataset in csv and schema.
4. Save these dataset as Spark table in parquet format.
5. (Optional) Analyze these tables if you rely on cost based optimizer
6. Run benchmark. TPC-DS contains well-defined 99 sql queries.
7. Collect statistics and test result. 

### Known issues and possible solutions
1. Modified TPC-DS generation tool doesn't have windows version.
   1. Generate data in linux machine in csv, then upload in HDFS. But we still need to extract manual schema building part.
   2. Generate data in linux machine in csv, then run spark-sql-perf to convert into parquet, finally upload parquet in HDFS.
2. Spark-sql-perf has no support of loading data from HDFS.
   1. Change this part in Spark-sql-perf. Need deep understanding of whole code base.
   2. Write benchmark part by ourselves. Still lots of efforts.
   3. Extract benchmark part into separate library. On this way now.
3. Need isolated and separate environment to make comparison
   1. If we would say our windows cluster is better or worse than Linux version, we should use same hardware and configuration to run benchmark tests with or without HDFS dependency. Even we have some results, it's still not solid enough, we might need to tune some configuration after understanding which queries have gaps.

### TODO

1. Figure out how to upload data into HDFS. (Parquet format preferred)
2. Extract Spark-sql-perf benchmark part into separate Spark application.
3. Run benchmark part in MT cluster.
4. Setup dedicated Windows and Linux Spark cluster to run benchmark, then get results.
5. Analyze results to understand root cause of performance gaps, configuration tuning might be needed.
6. Finalized benchmark results as a baseline. 

## [HiBench](https://github.com/Intel-bigdata/HiBench)

HiBench is a big data benchmark suite that helps evaluate different big data frameworks in terms of speed, throughput and system resource utilizations. It contains a set of Hadoop, Spark and streaming workloads, including Sort, WordCount, TeraSort, Sleep, SQL, PageRank, Nutch indexing, Bayes, Kmeans, NWeight and enhanced DFSIO, etc. It also contains several streaming workloads for Spark Streaming, Flink, Storm and Gearpump.

| Benchmark Type | Description |
| -- | -- |
| Micro | Sort, WordCount, TeraSort, Sleep, enhanced DFSIO |
| Machine Learning | Bayesian, Kmean, LR, ALS, GBT, Linearm LDA, PCA, RF, SVM, SVD |
| SQL | Scan, Join, Aggregation |
| Web Search | PageRank, Nutch index |
| Graph | NWeight |
| Streaming | Identity, Repartiton, Stateful wordcount, Fix window |

## [Spark-bench](https://github.com/CODAIT/spark-bench)

Spark-Bench is a flexible system for benchmarking and simulating Spark jobs.

Feature included:
1. Traditional benchmarking 
2. Stress test your cluster
3. Simulate multiple users hitting a cluster at the same time
4. Same benchmarks against two different clusters
5. Same Algorithm, Different Spark Settings

### TODO
1. Figure out how data is generated.
2. This could be used for testing when changing cluster configuration.