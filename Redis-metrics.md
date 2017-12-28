### Memory

* **used_memory**: total number of bytes allocated by Redis using its allocator (either standard libc, jemalloc, or an alternative allocator such as tcmalloc
* **used_memory_human**: Human readable representation of previous value
* **used_memory_rss**: Number of bytes that Redis allocated as seen by the operating system (a.k.a resident set size). This is the number reported by tools such as top(1) and ps(1). 
  - rss >> used means fragmentation.
  - used >> rss means part of memory swapped, expect significant latency
  - Redis will not always free up (return) memory to the OS when keys are removed. So **maxmemory** should be based on peak memory usage. However allocators are abke to reuse free memory. Because of all this, fragmentation ratio is not reliable when peak memory >>> currently used memory.
* **used_memory_peak**: Peak memory consumed by Redis (in bytes)
* **used_memory_peak_human**: Human readable representation of previous value
* **used_memory_lua**: Number of bytes used by the Lua engine
* **mem_fragmentation_ratio**: Ratio between used_memory_rss and used_memory
* **mem_allocator**: Memory allocator, chosen at compile time