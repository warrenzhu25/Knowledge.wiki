## Current Challenges

1. Spark has too many config to set, wrong config could cause poor performance, resource waste and job failure
2. Educating users are infeasible as Spark is really complicated and different user may experience different issue only related with his data load.
3. Expert review is really time-consuming, and platform engineers only have limited effort. Each platform engineer might have different understanding on different area. 

## Current Solutions

### Dr Elephant. 

Performance monitoring and tuning tool for Hadoop and Spark. It automatically gathers all the metrics, runs analysis on them, and presents them in a simple way for easy consumption. Cons are:
   a. Fetch metrics from History server REST API, might cause history server down.
   b. Open source version has limited heuristic compared with LinkedIn's internal version relies on it internal history server.
   c. All official doc are based on Linux. Big migration effort into Windows.
   d. Relies Play framework to do fronted. 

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