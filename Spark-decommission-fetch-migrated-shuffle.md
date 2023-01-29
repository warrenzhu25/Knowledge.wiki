## Spark shuffle background

1. One shuffle contains map stage (shuffle write) and reduce stage(shuffle read)
2. When map stage finished, all ShuffleStatus (metadata about shuffle file location and size) are stored in
MapOutputTracker (driver process)
3. When reduce task starts on one executor, reduce task will fetch ShuffleStatus from MapOutputTracker (driver process).
4. When failed to fetch shuffle blocks from dead executor ExecuterDeadException will be thrown, current stage will be marked as failed, then trigger next retry.

## Spark Decommission Background
1. When an executor is decommissioned. it won't accept new tasks. 
2. When shuffle migration is enabled, shuffle file will be uploaded to other alive executors, then update ShuffleStatus in MapOutputTracker (driver process). 
3. After no running tasks and all shuffle files migrated executor will self-exit.

## Problems
1. Executors only do map output location fetch in the beginning of the reduce stage, so any shuffle output location change and self-exit of decommissioned executor in the middle of reduce will cause FetchFailed(ExecutorDeadException) as reducer fetch from old location. Even stage retries could solve this, this still cause lots of resource waste as all shuffle read and compute happened before FetchFailed in this reduce task will be wasted.
2. During stage retries, precious stage re-computation is skipped as shuffle file exists on other alive executors. But as only some reduce tasks needs to be rerun, Spark dynamic allocation will trigger another round of executor decommission and shuffle data location movement. In the worst case, stage could need lots of retries, further breaking SLA.

## Solution
Support refetch map output location during reduce phase if shuffle migration is enabled and FetchFailed is caused by a decommissioned dead executor. The detailed steps as below:

1. When fetch blocks failed from a decommissioned dead executor, ExecutorDeadException(isDecommission as true) will be thrown.
2. If dead executor is caused by decommission, reduce task will refetch latest output from MapOutputTrackerMaster(driver process). 
3. For all the shuffle blocks on this decommissioned executors, there should be a new location on another executor. If not, throw exception as current. If yes, create new local and remote requests to fetch these migrated shuffle blocks. The flow will be similar as fallback fetch when push merged fetch failed.