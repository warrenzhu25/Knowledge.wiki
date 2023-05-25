1. Keep `spark.dynamicAllocation.maxExecutors` same, remove `spark.dynamicAllocation.minExecutors` and `spark.executor.instances`. This will has initial clusters and min as default value `2`.
2. If there're stages failed due to `TimeoutException`, decrease `spark.decommission.maxRatio` to lower value such as `0.3` or `0.2`. Default is `0.5`.
