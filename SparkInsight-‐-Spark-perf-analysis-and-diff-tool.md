# **SparkInsight \- Spark perf analysis and diff tool**

## **Executive Summary**

SparkInsight is a powerful tool designed to address the common pain point of sudden performance degradation in Spark applications. By providing comprehensive performance insights, historical comparison, and root-cause analysis capabilities, SparkInsight empowers users to quickly diagnose and troubleshoot issues, streamline support interactions, and optimize their Spark jobs.

SparkInsight leverages Spark's event logs and other data sources to provide a multi-level view of performance metrics at the application, job, stage, and SQL levels. Its intuitive UI dashboard and flexible CLI tool allow users to easily compare runs, identify regressions, and pinpoint bottlenecks. Additionally, SparkInsight's ability to generate detailed performance reports facilitates faster and more effective support interactions.

**Key benefits of SparkInsight include:**

* **Reduced Time to Resolution:** Quickly identify and diagnose performance issues.  
* **Improved Productivity:** Empower users to self-troubleshoot and optimize Spark jobs.  
* **Enhanced Support Experience:** Streamline support interactions with detailed reports.  
* **Proactive Optimization:** Identify regressions and potential areas for improvement.

SparkInsight is a valuable asset for any organization relying on Spark for data processing, enabling them to maximize the efficiency and reliability of their Spark workloads.

## **Introduction**

Spark is a powerful distributed data processing engine, but performance issues can be difficult to diagnose and resolve. A common customer pain point is the sudden degradation of Spark job performance: "My Spark job worked before, but it suddenly fails or runs slow today. What should I do?" SparkInsight is designed to address this pain point by providing comprehensive performance insights, historical comparison, and root-cause analysis.

## **Goals**

1. **Empower Users:** Enable users to quickly diagnose and troubleshoot performance issues independently.  
1. **Streamline Support:** Provide a structured way for users to submit support tickets with detailed performance reports, easing the burden on support engineers.  
1. **Drive Optimization:** Help users identify bottlenecks and potential areas for optimization in their Spark applications.  
1. **Detect Regressions:** Automatically identify performance regressions across different versions of Spark or application code changes.

## **Addressing the Customer Pain Point**

SparkInsight is designed to be the first line of defense for users facing sudden performance degradations. Here's how:

* **Rapid Initial Analysis:** Users can quickly load historical runs of their Spark application into SparkInsight. The tool's summary reports and side-by-side comparisons make it easy to spot differences in key metrics like data input/output, shuffle behavior, runtime breakdown, and executor usage.  
* **Configuration Drift Detection:** SparkInsight's configuration summary can highlight changes in Spark settings, cluster setup, or even machine types (for serverless) that could explain the performance degradation.  
* **Generating Diff Reports:** Users can easily export comparison reports from SparkInsight. These reports provide a structured summary of the changes between successful and problematic runs.  
* **Empowering Support Interactions:** Armed with these reports, users can submit support tickets with a clear picture of the performance changes. This greatly streamlines the support process, as engineers can dive right into the analysis without spending time gathering the initial data.

## **Example User Scenario**

A data engineer named Alice notices that her critical Spark ETL job, which has been running smoothly for weeks, is suddenly taking twice as long to complete. Concerned about missing her SLA, Alice opens SparkInsight and loads the recent runs of her job.

Using SparkInsight's side-by-side comparison, Alice quickly identifies a significant increase in shuffle write time in the problematic run. She drills down into the stage details and discovers a skew issue that wasn't present in earlier runs. Alice suspects a recent change in the input data distribution may be the cause.

Armed with a detailed report from SparkInsight highlighting the specific stage and task where the skew is occurring, Alice submits a support ticket. The support engineer, equipped with this information, can quickly reproduce the issue and provide a solution, minimizing downtime and ensuring Alice meets her SLA.

## **Architecture Overview**

1. **Data Sources:**  
   * Spark Event Logs  
   * Spark History Server REST API  
   * Spark driver and executor Logs (optional)  
1. **Spark History Server Plugin:**   
   * Reuse existing logic to parses and aggregates data from event logs  
   * Performs analysis and generates insights  
   * Caching result for faster access  
   * New SparkInsight Tab for app summary and diff view  
1. **CLI Tool:**  
   * Batch processing  
   * Integration with gcloud command

## **Core Features**

1. **Application Summary Report:**  
   * Job, Stage, and SQL Level Summary:  
     * Data input/output size  
     * Shuffle read/write metrics  
     * Runtime breakdown (execution, IO, scheduling)  
     * SQL execution plans (before and after AQE)  
     * Task and executor failure summary  
   * Autoscaling Summary:  
     * Timeline of executor additions/removals  
     * Correlation with job/stage performance  
   * Configuration Summary:  
     * User-provided settings  
     * Platform default config changes  
     * Spark version differences  
     * Machine type  
1. **Side-by-Side Comparison:**  
   * Multi-Level: Application vs. application, job vs. job, stage vs. stage, SQL vs. SQL  
   * Interactive: Select entities to compare  
   * Metric Focus: Highlight key differences  
   * Diff View (SQL): Show changes in execution plans

## **Implementation**

* **Spark History Server Plugin:** Enables seamless integration with existing infrastructure.  
* **Command Line Tool:** For environments without a Spark History Server.

## **Future Enhancements**

* Integration with Dr Proc.  
* Integration with Auto Tuning.

