# Serverless Remote Shuffle Service Proposal

## Executive Summary

This proposal outlines a serverless Remote Shuffle Service (RSS) solution based on Apache Celeborn to address the limitations of current Spark Shuffle implementations and the challenges introduced by the Spark External Shuffle Service (ESS). The proposed serverless RSS design decouples storage and compute, enabling independent scaling and improved resource efficiency. By leveraging Apache Celeborn's mature features and flexible deployment options, this solution aims to enhance the stability, performance, and cost-effectiveness of Spark shuffle operations in multiple environments.

## Key Benefits

* **Improved Resource Efficiency:** The decoupling of storage and compute allows for independent scaling of RSS clusters and application clusters , optimizing resource utilization and reducing costs.  
* **Enhanced Stability:** Celeborn's credit-based flow control, congestion management, and load balancing mechanisms improve the stability of shuffle operations, minimizing disruptions and failures.  
* **Increased Performance:** Push shuffle, partition data aggregation, Spark AQE, columnar shuffle, and multi-tier storage in Celeborn contribute to faster shuffle operations and overall job performance.  
* **Seamless Integration:** The proposed solution integrates smoothly with serverless Spark jobs and can be extended to support Dataproc GCE and GKE Spark jobs, streamlining adoption and minimizing disruptions.  
* **Reduced implementation effort:** By leveraging open source project Apache Celeborn, existing Dataproc serverless infrastructure and autoscaling capabilities, the solution offers a cost-effective alternative to traditional shuffle service deployments.

## Problems with Spark Shuffle

During the Spark Shuffle process, each Mapper sorts the Shuffle Output data by Partition ID, writing the sorted data and indices to the local disk. In the Shuffle Read phase, Reducers retrieve their respective Partition data from all Mapper Shuffle files. However, this implementation has notable drawbacks:

1. **Shuffle Read Network Overhead:** Shuffle Read can establish a large number of network connections (m x n, where 'm' is the mapper count and 'n' is the reducer count).  
1. **Random Read Bottlenecks:** With a large number of random reads, disk I/O performance suffers. For example, if a Mapper's shuffle data is 128MB and there are 2000 concurrent Reducers, each file is read 2000 times, with only 64KB read randomly each time, easily reaching disk IOPS limits.

To address this, Spark introduced push-based shuffle on the Spark External Shuffle Service (ESS). However, ESS introduces new challenges:

* **Resource Inefficiency:** The tight coupling of storage and compute prevents the removal of ESS nodes holding shuffle data until the application completes. While Spark's shuffle migration (easily adaptable for ESS) can move data between executors, it introduces network and disk contention during shuffle fetch, potentially worsening data skew issues.  
* **Instability:** Large shuffle write/fetch requests to ESS can cause response latency, crashes, or out-of-memory (OOM) errors. Since ESS often runs within YARN Node Manager, a Node Manager restart (due to ESS issues) marks all shuffle files on that node as lost, leading to unnecessary recomputation.  
* **Performance Bottlenecks:** The lack of quota management means a job with a large shuffle on one node can negatively impact the shuffle fetch/write latency for all other jobs, even those with smaller shuffles.

## Market Solutions

1. Alibaba cloud provides [managed remote shuffle service](https://www.alibabacloud.com/help/en/emr/emr-on-ecs/user-guide/ess) based on Apache Celeborn.   
1. AWS provides [guides](https://github.com/aws-samples/emr-remote-shuffle-service) about how to setup Apache Celeborn based on EMR on EKS and EMR on EC2

## Introducing Dataproc Serverless Remote Shuffle Service (RSS)

To overcome these limitations, we propose a managed serverless multi-tenancy RSS solution based on Apache Celeborn. This approach decouples storage and computation, enables independent scaling and enhances resource efficiency.

### Why [Apache Celeborn](https://celeborn.apache.org/)

Celeborn is an intermediate data service for Big Data compute engines (i.e. ETL, OLAP and Streaming engines) to boost performance, stability, and flexibility. Intermediate data typically include shuffle and spilled data.

#### Architecture

Celeborn has three primary components: Master, Worker, and Client. Master manages all resources and syncs shared states based on Raft. Worker processes read-write requests and merges data for each reducer. LifecycleManager maintains metadata of each shuffle and runs within the Spark driver.

#### Key features

* **Apache Top-Level Project:** Mature and actively developed.  
* **Flexible Deployment:** Supports standalone, YARN, and Kubernetes environments.  
* **Wide Compatibility:** Integrates seamlessly with Flink, Spark, and MapReduce jobs.  
* **Easy to maintain and contribute:** The source code reuses most Spark code, easy for Spark contributors to maintain and develop new features.  
* **Improved Stability:**   
  * **Congestion control.** In order to avoid overwhelming the Worker memory due to large instantaneous jobs, Celeborn refers to the TCP congestion control mechanism, including slow start, congestion avoidance, and congestion control.  
  * **Credit Based flow control**. Application needs to request credit before pushing data to the worker. This mechanism can ensure precise control of memory, avoiding overwhelming worker processes.  
* **Improved Performance:** Leverages push shuffle, partition data aggregation, Spark AQE, columnar shuffle, and multi-tier storage.

## Deployment mode

* **Standalone mode similar as Dataproc Serverless Spark Cluster (Preferred):**  
  * **Pros:** Support all kinds of spark jobs including serverless, GCE, GKE. Provide better isolation and scaling mode as a separate cluster  
  * **Cons:** Might need extra effort to integrate with current serverless resource manager based infrastructure to support efficient scaling.  
* **Hybrid mode (co-deployed with Yarn NodeManager) within Dataproc Cluster:**  
  * **Pros:** Easier implementation as an optional component, easily adopted by existing Dataproc GCE jobs.  
  * **Cons:** Difficult to scale down due to co-deployment with HDFS/YARN NodeManager and RSS worker.  
* **Kubernetes mode within Dataproc GKE Cluster:**  
  * **Pros:** Celeborn has Helm charts for Kubernetes, can utilize Kubernetes Horizontal Pod Autoscaler. Easily adopted by existing Dataproc GKE jobs.  
  * **Cons:** Limited to Spark on GKE jobs, exposing all worker nodes externally is an anti-pattern in Kubernetes.

## Key Features

* **P0 (Essential):**  
  * CRD of serverless RSS clusters.  
  * Run serverless Spark jobs with RSS clusters..  
  * RSS logging and metrics for monitoring and debugging.  
  * Run Dataproc GCE and GKE Spark jobs with RSS clusters.  
* **P1 (Important):**  
  * On-demand RSS cluster scaling up.   
  * Intelligent RSS cluster scaling down based on cluster workload. When cluster usage is low, the RSS worker with less shuffle than others will be selected for decommission (not accepting new shuffle write). After decommission and all applications with shuffle on that node are finished, it’ll be removed to save cost.  
* **P2 (Future Enhancement):**  
  * Job Quota based RSS cluster scaling up. Every time a new job is submitted, a certain amount of shuffle quota will be requested. If not enough quota available in the RSS cluster, RSS cluster will scale up to meet all quota requirements. Job shuffle quota could be estimated by current spark job resource allocations(when dynamic allocation is disabled) or shuffle metrics such as size, read/write speed from historic runs.

## References

[https://celeborn.apache.org/](https://celeborn.apache.org/)

[https://github.com/apache/celeborn](https://github.com/apache/celeborn)

[https://www.alibabacloud.com/blog/emr-remote-shuffle-service-a-powerful-elastic-tool-of-serverless-spark\_597728](https://www.alibabacloud.com/blog/emr-remote-shuffle-service-a-powerful-elastic-tool-of-serverless-spark\_597728)

[https://www.alibabacloud.com/en/developer/a/bigdata/spark-celeborn-faster-more-stable?\_p\_lc=1](https://www.alibabacloud.com/en/developer/a/bigdata/spark-celeborn-faster-more-stable?\_p\_lc=1)

[https://www.alibabacloud.com/blog/new-features-of-alibaba-cloud-remote-shuffle-service-aqe-and-throttling\_599150](https://www.alibabacloud.com/blog/new-features-of-alibaba-cloud-remote-shuffle-service-aqe-and-throttling\_599150)

[https://www.youtube.com/watch?v=s5xOtG6Venw](https://www.youtube.com/watch?v=s5xOtG6Venw)