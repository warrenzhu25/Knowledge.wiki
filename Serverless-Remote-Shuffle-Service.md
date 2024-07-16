# Dataproc Serverless Remote Shuffle Service

Author: [Warren Zhu](mailto:warrenzhu@google.com)  
Last Date Modified: Jul 10, 2024  
Self-link: [go/sparkinsight](http://goto.google.com/sparkinsight) 

**Executive Summary**

This proposal outlines a serverless Remote Shuffle Service (RSS) solution based on Apache Celeborn to address the limitations of current Spark Shuffle implementations and the challenges introduced by the Spark External Shuffle Service (ESS). The proposed serverless RSS design decouples storage and compute, enabling independent scaling and improved resource efficiency. By leveraging Apache Celeborn's mature features and flexible deployment options, this solution aims to enhance the stability, performance, and cost-effectiveness of Spark shuffle operations in multiple environments.

**Key Benefits**

* **Improved Resource Efficiency:** The decoupling of storage and compute allows for independent scaling of RSS clusters and application clusters , optimizing resource utilization and reducing costs.  
* **Enhanced Stability:** Celeborn's credit-based flow control, congestion management, and load balancing mechanisms improve the stability of shuffle operations, minimizing disruptions and failures.  
* **Increased Performance:** Push shuffle, partition data aggregation, Spark AQE, columnar shuffle, and multi-tier storage in Celeborn contribute to faster shuffle operations and overall job performance.  
* **Seamless Integration:** The proposed solution integrates smoothly with serverless Spark jobs and can be extended to support Dataproc GCE and GKE Spark jobs, streamlining adoption and minimizing disruptions.  
* **Reduced implementation effort:** By leveraging open source project Apache Celeborn, existing Dataproc serverless infrastructure and autoscaling capabilities, the solution offers a cost-effective alternative to traditional shuffle service deployments.

**1\. Problems with Spark Shuffle**

During the Spark Shuffle process, each Mapper sorts the Shuffle Output data by Partition ID, writing the sorted data and indices to the local disk. In the Shuffle Read phase, Reducers retrieve their respective Partition data from all Mapper Shuffle files. However, this implementation has notable drawbacks:

1. **Shuffle Read Network Overhead:** Shuffle Read can establish a large number of network connections (m x n, where 'm' is the mapper count and 'n' is the reducer count).  
1. **Random Read Bottlenecks:** With a large number of random reads, disk I/O performance suffers. For example, if a Mapper's shuffle data is 128MB and there are 2000 concurrent Reducers, each file is read 2000 times, with only 64KB read randomly each time, easily reaching disk IOPS limits.

To address this, Spark introduced push-based shuffle on the Spark External Shuffle Service (ESS). However, ESS introduces new challenges:

* **Resource Inefficiency:** The tight coupling of storage and compute prevents the removal of ESS nodes holding shuffle data until the application completes. While Spark's shuffle migration (easily adaptable for ESS) can move data between executors, it introduces network and disk contention during shuffle fetch, potentially worsening data skew issues.  
* **Instability:** Large shuffle write/fetch requests to ESS can cause response latency, crashes, or out-of-memory (OOM) errors. Since ESS often runs within YARN Node Manager, a Node Manager restart (due to ESS issues) marks all shuffle files on that node as lost, leading to unnecessary recomputation.  
* **Performance Bottlenecks:** The lack of quota management means a job with a large shuffle on one node can negatively impact the shuffle fetch/write latency for all other jobs, even those with smaller shuffles.

**Introducing Serverless Remote Shuffle Service (RSS)**

To overcome these limitations and enhance resource efficiency, we propose a serverless multi-tenancy RSS solution based on Apache Celeborn. This approach decouples storage and compute, enabling independent scaling.

**Why Apache Celeborn?**

**![][image1]**

* **Apache Top-Level Project:** Mature and actively developed.  
* **Flexible Deployment:** Supports standalone, YARN, and Kubernetes environments.  
* **Wide Compatibility:** Integrates seamlessly with Flink, Spark, and MapReduce jobs.  
* **Clean Codebase:** Aligns with Spark code principles for maintainability.  
* **Improved Stability:**   
  * **Congestion control.** In order to avoid overwhelming the Worker memory due to large instantaneous jobs, Celeborn refers to the TCP congestion control mechanism, including slow start, congestion avoidance, and congestion control.  
  * **Credit Based flow control**. Application needs to request credit before pushing data to the worker. This mechanism can ensure precise control of memory, avoiding overwhelming worker processes.  
* **Improved Performance:** Leverages push shuffle, partition data aggregation, Spark AQE, columnar shuffle, and multi-tier storage.

**Dataproc Serverless RSS Deployment mode**

We will utilize a standalone deployment mode, akin to a serverless Spark standalone cluster. This allows us to reuse existing serverless infrastructure and capitalize on current auto scaling capabilities.

**Key Features**

* **P0 (Essential):**  
  * CRD of serverless RSS clusters.  
  * Seamless integration with serverless Spark jobs.  
  * Comprehensive logging and metrics for monitoring and debugging.  
* **P1 (Important):**  
  * On-demand RSS cluster scaling up.   
  * Intelligent RSS cluster scaling down based on cluster workload. When cluster usage is low, the RSS worker with less shuffle than others will be selected for decommission (not accepting new shuffle write). After decommission and all applications with shuffle on that node are finished, it’ll be removed to save cost.  
* **P2 (Future Enhancement):**  
  * Job Quota based RSS cluster scaling up. Every time a new job is submitted, a certain amount of shuffle quota will be requested. If not enough quota available in the RSS cluster, RSS cluster will scale up to meet all quota requirements. Job shuffle quota could be estimated by current spark job resource allocations(when dynamic allocation is disabled) or shuffle metrics such as size, read/write speed from historic runs.  
  * Seamless integration with Dataproc GCE and GKE Spark jobs.

**Alternative Solutions Considered**

* **RSS within Dataproc Cluster:**  
  * **Pros:** Easier implementation as an optional component, easily adopted by existing Dataproc jobs.  
  * **Cons:** Difficult to scale down due to co-deployment with HDFS/YARN NodeManager and RSS worker.  
* **RSS in GKE Cluster:**  
  * **Pros:** Celeborn has Helm charts for Kubernetes, can utilize Kubernetes Horizontal Pod Autoscaler.  
  * **Cons:** Limited to Spark on Kubernetes jobs, exposing all worker nodes externally is an anti-pattern in Kubernetes.

**References**

[https://celeborn.apache.org/](https://celeborn.apache.org/)

[https://github.com/apache/celeborn](https://github.com/apache/celeborn)

[https://www.alibabacloud.com/blog/emr-remote-shuffle-service-a-powerful-elastic-tool-of-serverless-spark\_597728](https://www.alibabacloud.com/blog/emr-remote-shuffle-service-a-powerful-elastic-tool-of-serverless-spark\_597728)

[https://www.alibabacloud.com/en/developer/a/bigdata/spark-celeborn-faster-more-stable?\_p\_lc=1](https://www.alibabacloud.com/en/developer/a/bigdata/spark-celeborn-faster-more-stable?\_p\_lc=1)

[https://www.alibabacloud.com/blog/new-features-of-alibaba-cloud-remote-shuffle-service-aqe-and-throttling\_599150](https://www.alibabacloud.com/blog/new-features-of-alibaba-cloud-remote-shuffle-service-aqe-and-throttling\_599150)

[https://www.youtube.com/watch?v=s5xOtG6Venw](https://www.youtube.com/watch?v=s5xOtG6Venw)