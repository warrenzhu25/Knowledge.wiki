## Garbage Collector

GC tuning is probably the second most important thing after tuning your algorithm.

GC performance is dominated by three basic operations:

* Find unused objects.
* Make memory available.
* Compact the heap.

Normal workload might be interrupted when GC is moving objects around
(i.e., doing above three operations).
It is called a stop-the-world pause.
Minimizing these pauses is the key consideration when tuning GC.

### Generation

All GCs are generational (splitting the heap into generations):

* Old/tenured generation.
* Young generation (smaller portion of the heap).
  - Eden space (most of the young generation).
  - Survivor space.

**Minor GC** is when GC is processing the eden space.
Unused objects are discarded and live objects are moved to either
the survivor space (and thus the young generation is compacted) or the old generation.
Application threads are stopped during a minor GC.
Minor GCs are fast (good) and frequent (bad) because the young generation is smaller.
You generally prefer frequent small pauses than rare long pauses.

**Full GC** is when GC is processing the old generation (long pauses).
Simple GCs stop application threads, but complex GCs (CMS and G1) don't.

### four garbage collectors:

* The serial collector (used for single-CPU machines).
  - Default collector on client-class machine(32bit JVM or single processor).
  - The only single-threaded GC.
  - Stop the world during both minor and full GCs.
  - Fully compact the old generation during full GCs.
* The throughput (parallel) collector.
  - Default collector for server-class machine (64bit JVM and mutli-CPU machine)
  - Stop the world during both minor and full GCs using multiple threads.
  - Fully compact the old generation during full GCs.
* The concurrent (CMS) collector.
  - Designed to eliminate long pauses associated with full GC cycles
  - Stop the world during only minor GCs using multiple threads.
  - Process the old generation in background. So need extra CPU usage.
  - Revert to Stop-The-World `single-thread` Full GC when heap becomes fragmented or GC thread don't get enough CPU.
* The G1 (Garbage First) collector.
  - Designed for large heaps (greater than 4 GB).
  - It divides the heap into multiple regions.
    When copying live objects to another region (in background GC threads), it also compacts the target region.

## Choosing GC:

* When measuring response time or throughput, the choice between throughput and concurrent collectors is dependent on the
* amount of CPU available for the background concurrent threads to run.
* The throughput collector will frequently have a lower average response time than a concurrent collector, but the concurrent
* collector will often have a lower 90th% or 99th% response time.
* When the throughput collector performs excessive full GCs, a concurrent collector will often have lower average response
* times.

* Do you have extra CPU for background GC threads (of CMS and G1)?
* Do you care response time or throughput?
* Do you care average response time or 90th% or 99th% response time?

## Basic Tuning

* Rule of thumb: Heap size should be 30% occupied after a full gc.
* Smaller heap means smaller throughput, smaller pause and more frequent.
* Make sure heap size are smaller than physical memory, to avoid swapping into virtual memory.
* Young Gen Size = Heap Size / (1 + NewRatio (Defaults: 2)). 
* `-XmnN` setting both `NewSize` and `MaxNewSize`
* The number of gc threads is controlled by `-XX:ParallelGCThreads=N`. It affects young gc when using `-XX:+UseParallelGC`, `-XX:+UseParNewGC` and `-XX:+UseG1GC`, old gc when using `-XX:+UseParalledOldGC`, Stop-the-world phases of CMS, G1 (not full gc). Default is 8 + ((N - 8) * 5 / 8)

Some tips:

* Understand the trade-off among parameters (heap sizes, etc.)
* Understand the characteristics of a GC algorithm.
* Try adaptive tuning first (you set a goal and JVM adjusts parameters to meet the goal).






