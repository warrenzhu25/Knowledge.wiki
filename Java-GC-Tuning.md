* Rule of thumb: Heap should be 30% occupied after a full gc.
* Young Gen Size = Heap Size / (1 + NewRatio (Defaults: 2)). 
* `-XmnN` setting both `NewSize` and `MaxNewSize`
* The number of gc threads is controlled by `-XX:ParallelGCThreads=N`. It affects young gc when using `-XX:+UseParallelGC`, `-XX:+UseParNewGC` and `-XX:+UseG1GC`, old gc when using `-XX:+UseParalledOldGC`, Stop-the-world phases of CMS, G1 (not full gc).