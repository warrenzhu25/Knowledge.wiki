## Proposal: Enhanced Autoscaling for Dataproc Clusters

This proposal outlines the implementation of schedule-based autoscaling and custom metrics-based autoscaling for Dataproc clusters, along with a competitive analysis of similar offerings from Azure HDInsight, Alibaba EMR on ECS, and AWS EMR.

### Current Limitations

Dataproc allows autoscaling based on cluster [Hadoop YARN metrics](https://cloud.google.com/dataproc/docs/concepts/configuring-clusters/autoscaling#hadoop_yarn_metrics) as each "cooldown" period elapses to make autoscaling decision. However, it lacks:

* **Schedule-based autoscaling:** Inability to automatically scale clusters based on pre-defined schedules (e.g., scale up before daily batch jobs and down after completion).
* **Custom metrics-based autoscaling:** Limited ability to scale based on user-defined metrics or evaluation conditions((e.g., scale down if both cpu and memory usage below 50% for 10mins).

### Proposed Enhancements

1. **Schedule-based Autoscaling:**
    * Introduce functionality to define scaling schedules within Dataproc clusters.
    * Users can specify desired cluster size (number of nodes) for specific time windows.
    * Dataproc will automatically scale the cluster up/down based on the defined schedule.

2. **Custom Metrics-based Autoscaling:**
    * Allow users to define custom metrics (e.g., job queue length, HDFS storage usage), evaluation condition and period for autoscaling decisions.
    * Integrate with Cloud Monitoring to collect and monitor these custom metrics.
    * Develop custom autoscaling policies that trigger scaling actions based on user-defined thresholds for the chosen metric.

### Benefits

* **Improved Resource Efficiency:** Schedule-based autoscaling prevents underutilization during off-peak hours and optimizes costs.
* **Enhanced Job Performance:** Custom metric scaling ensures sufficient resources are available for peak workloads, leading to faster job completion times.
* **Increased Operational Flexibility:** Users gain greater control over cluster scaling behavior for diverse workload patterns.
* **Competitive Advantage:** Dataproc will match and potentially exceed competitor offerings in autoscaling capabilities.

### Implementation Plan

1. Develop a scheduling framework within Dataproc to manage user-defined scaling schedules.
2. Integrate with Cloud Monitoring to collect and expose custom metrics for autoscaling policies.
3. Design and implement custom autoscaling policy language to allow users to define scaling actions based on chosen custom metrics and thresholds.
4. Develop a user interface for defining schedule-based and custom metrics-based autoscaling policies within the Dataproc console or through Cloud SDK commands.
5. Extensive testing and validation of the new features.

### Conclusion

Implementing schedule-based and custom metrics-based autoscaling will significantly enhance Dataproc's capabilities, bringing it on par with and potentially surpassing competitor offerings. This will improve resource efficiency, job performance, and user experience with Dataproc clusters.
