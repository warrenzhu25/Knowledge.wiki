## Current Challenges

1. Spark has too many config to set, wrong config could cause poor performance, resource waste and job failure
2. Educating users are infeasible as Spark is really complicated and different user may experience different issue only related with his data load.
3. Expert review is really time-consuming, and platform engineers only have limited effort. Each platform engineer might have different understanding on different area. 

## Current Solutions

### Dr Elephant. 

Performance monitoring and tuning tool for Hadoop and Spark. It automatically gathers all the metrics, runs analysis on them, and presents them in a simple way for easy consumption. Cons are:
1. Fetch metrics from History server REST API, might cause history server down.
2. Open source version has limited heuristic compared with LinkedIn's internal version relies on it internal history server.
3. All official doc are based on Linux. Big migration effort into Windows.
4. Relies Play framework to do fronted. 

## Motivation

* Easy to implement and integrated with current spark framework
* Identifies common config or performance issues based on best practices and run time metrics data
* Identifies resource waste by comparing real resource usage with resource allocation
* Provides job performance analysis by comparing current run with historic run   
* Gives actionable advice such as suggested config value
* Help expert(platform engineer) to ease troubleshooting process by automating repeated steps 
* Help platform understand resource usage statistics and job failure reason 

## Our solution

* Migrated Dr Elephant analysis logic into Spark history server.
* Use Spark Web UI or MT Web portal for frontend.

## Use cases (Heuristics)

### Basic config analysis (no runtime metrics considered)

* Executor memory per core check. This should match 1 token as 3GB per core to avoid waste
* Kryo serilization
* External shuffle service must be enabled when enable dynamic allocation
* Executor cores should be between 2 and 4. Too few have higher scheduling overhead, too many have HDFS concurrent read issues.
* Executor memory should be between 6G and 12G. Similar as above, too many have longer gc pauses.
* Jvm compressed oops should be used when executor and driver memory is smaller than 32GB 
* Jvm parallel Gc Threads should be equal to sum of cores and coresOverhead. Otherwise too many gc threads compete with few cpu.
* Dynamic allocation min and max executor instances and idle timeout check
* Sql shuffle partition check. Should be 1.5 or 3 times of (executor num * cores) 

### Task analysis

1. Memory Spill analysis to compute how much memory needed to avoid spill.
1. Task actual used resource analysis including peak memory, total memory * time, total cpu * time
1. Task retry analysis including failure reason summary and total task duration including retry.
1. Task time distribution analysis such as gc time, shuffle reading block time.

### Stage analysis

Detect data skew based on task summary before. Suggest enabling speculation.

### Executor analysis

1. Memory real usage compared with allocate. This includes storage, executor, offheap. Then provide config suggestion.
1. Efficiency analysis by computing total task time / sum(executor running time * cores). Suggest to decrease num of executors.
1. Dead executor analysis. Suggest to enable blacklist 
1. Executor resource skew analysis by comparing read input or other metrics
1. Slow or problematic executor analysis by higher failure rate. This may happen on same bad node.

### App analysis

1. Find historical run of same app by find recent 3 apps by same app name.
2. App config diff
3. Side by side app analysis by comparing current app run with baseline run. Many issues are reported by current run is slower than previous run.
   - Find out which stage or task contributed most on performance change.
   - For sql job, compare physical plan
   - Compare input data size for stage or task to confirm whether input data size changed.
   - Identify root cause of performance change 

4. App failure analysis by finding root cause exception.
