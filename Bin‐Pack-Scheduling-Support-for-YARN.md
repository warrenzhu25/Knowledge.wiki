## Hadoop YARN Bin-Pack Scheduling Support

This design proposes two approaches for YARN resource manager (RM) to incorporate bin-pack scheduling with Capacity Scheduler and Fair Scheduler. The goal is to improve resource utilization by scaling down idle nodes while maintaining balanced resource usage across nodes.

**Challenges:**

Current Yarn Scheduler implementation is not optimized for scaling down support. It tries to allocate contains on nodes with most availalbe resources, this leads to a cluster with low usage but no idle nodes could be removed immediately to save cost.


**Approach 1: Prioritize Non-Idle Nodes with Most Available Resources**

1. **Container Submission:** When a container is submitted:
    * The RM identifies containers currently running on each node and calculates available resources.
    * The RM sorts all non-idle nodes by available resources (descending order) and appends all idle nodes at the end. 
2. **Scheduling:** 
    * The RM iterates through the sorted list of nodes.
        * If a node has sufficient resources to fit the container, the container is scheduled to that node.
    * If no node has enough resources, the container goes into a waiting queue.

**Benefits:**

* Maximizes resource utilization by prioritizing nodes with higher available resources while keep idle nodes.

**Approach 2: Schedule on Middle Resource Tier**

1. **Node Grouping:** The RM divides all nodes into three groups based on available resources:
    * Group 1: Nodes with the least available resources (potentially overloaded)
    * Group 2: Nodes with moderate available resources (target group)
    * Group 3: Nodes with the most available resources (potentially underutilized)
2. **Scheduling:**
    * The RM prioritizes scheduling containers on Group 2 nodes.
    * If no Group 2 node has enough resources, the RM considers Group 1 (overloaded) and Group 3 (underutilized) in a pre-defined order (e.g., try Group 1 first).

**Benefits:**

* Ensures some containers are scheduled on overloaded and underutilized nodes for overall balance.
* Reduces the risk of starving idle nodes completely.

**Challenges:**

* Requires careful tuning of group boundaries to avoid neglecting overloaded or underutilized nodes.
* Might lead to slightly less efficient packing compared to Approach 1.

**Implementation Considerations:**

* Both approaches require modifications to the YARN scheduler code to incorporate resource awareness and container sorting.
* Configuration options should be provided to enable/disable bin-pack scheduling and adjust parameters like group boundaries (Approach 2).
* Existing YARN features like queueing and preemption (if enabled) can be integrated with bin-pack scheduling.

**Conclusion**

These approaches offer a way to improve resource utilization in YARN by leveraging bin-pack scheduling within the limitations of non-preemptive scheduling. Choosing the best approach depends on specific cluster characteristics and workload patterns. 