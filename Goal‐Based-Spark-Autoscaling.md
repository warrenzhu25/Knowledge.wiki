Problem Statement:
Workload Variability:
Serverless Spark autoscaling often relies on realtime metrics (e.g., max needed executors) that fail to adapt effectively to diverse workload patterns (batch processing, data transformations, complex aggregations).
Customers struggle to achieve optimal performance and cost efficiency with default autoscaling configurations across varying workloads.
Configuration Complexity:
Manually tuning multiple Spark configurations for optimal autoscaling is time-consuming and requires deep expertise.
Customers find it difficult to understand and manage the impact of various configuration parameters.
Proposed Goal-Based Autoscaling Solution:
1. Goal Definition:
Simplified Goal Selection:
Instead of exposing numerous configuration parameters, provide users with high-level goals:
Performance-Optimized: Prioritize speed and minimize execution time.
Cost-Optimized: Minimize resource consumption and cost.
Balanced: Maintain a balance between performance and cost (similar to the current default to maintain compatibility).
2. Goal-Specific Configuration Profiles:
Predefined Configuration Sets:
Develop and maintain a set of pre-tuned Spark configurations for each goal.
These profiles will encapsulate best practices and optimize for the corresponding objective.
Behind the scenes configuration modification
The system will take the high level goal and modify the spark configurations to the optimal setting.
3. Performance-Optimized Profile:
Shuffle Optimization:
Shuffle-Aware Scheduling: Prioritize tasks that minimize data shuffling and reduce network I/O.
Shuffle Skew Mitigation: Implement mechanisms to detect and address shuffle skew, distributing data evenly across executors.
Avoid Shuffle Migration Competition: When possible avoid shuffle migration when other heavy IO operations such as shuffle fetch are happening.
Startup Optimization:
Target Initial Executors: Provision a sufficient number of executors at the start of the job to minimize startup latency.
Aggressive Scaling: Rapidly scale up executors to handle peak workloads.
Monitoring:
Deep monitoring of critical paths could affect performance such as data skewness, long shuffle fetch wait and task schedule delay.
4. Cost-Optimized Profile:
Resource Consolidation:
Bin Packing: Schedule tasks efficiently to maximize executor utilization and minimize idle time.
Aggressive Decommissioning: Rapidly decommission idle executors to reduce costs.
Shuffle Tracking Optimization:
Reduced Shuffle Tracking Timeout: Shorten the time executors retain shuffle data to enable faster decommissioning. (e.g., 1-2 minutes).
Shuffle Size Tracking: Track the size of shuffle data held by executors and prioritize decommissioning executors with minimal shuffle data.
Shuffle Migration Balancing:
Balanced Migration Targets: Distribute shuffle migration load evenly across remaining executors to prevent skew and ensure efficient resource utilization.
Monitoring:
Detailed monitoring of executor utilization, idle time, and shuffle migration metrics..
5. Balanced Profile:
Adaptive Scaling:
Maintain a balance between responsiveness and resource efficiency.
Default Configuration Enhancements:
Refine the current default autoscaling configuration based on best practices and performance analysis.
Key Metrics for Monitoring Autoscaling Efficiency
To ensure that the goal-based autoscaling system is working as intended, it is essential to closely monitor its performance.  Tracking these key metrics will allow for the evaluation of autoscaling efficiency.
Executor Utilization: Tracking the average CPU and memory use of active executors, as well as how executor utilization is distributed, will help to identify any imbalances and determine if executors are being used efficiently.
Idle Executor Count: The number of executors that are idle or underutilized for a set period can indicate potential over-provisioning and cost inefficiencies. The amount of time executors are idle before they are decommissioned should also be tracked.
Active Shuffle Size of Executors: Tracking the current amount of shuffle data stored on each executor, how that data is distributed, and how the size changes over time can help to identify shuffle skew and optimize executor decommissioning.
Shuffle Fetch Wait Time: This should be kept below 1 ~ 5 min by provisioning enough executors (with enough IO network bandwidth) serving map data. Also, this can help shuffle data skewness caused by spark scheduling policy and shuffle migration triggered by decommission.
Scheduler Delay: This helps identify extra job run time caused by not provisioning enough executors.
Shuffle migration size and time: This helps identify efficiency of decommission executor selection strategy and shuffle migration target executor strategy. Shuffle migration should finish within 2~5 mins without introducing extra shuffle fetch wait and shuffle skewness.  
Benefits:
Simplified User Experience: Users can focus on their business goals instead of complex configurations.
Improved Performance and Cost Efficiency: Goal-specific profiles optimize resource utilization and achieve desired performance targets.
Reduced Operational Overhead: Automated autoscaling eliminates the need for manual configuration tuning.
Increased Agility: Users can quickly adapt to changing workload requirements by selecting different goals.
