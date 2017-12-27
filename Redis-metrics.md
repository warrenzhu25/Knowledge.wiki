### Memory

* **used_memory**: total number of bytes allocated by Redis using its allocator (either standard libc, jemalloc, or an alternative allocator such as tcmalloc
* **used_memory_human**: Human readable representation of previous value
* **used_memory_rss**: Number of bytes that Redis allocated as seen by the operating system (a.k.a resident set size). This is the number reported by tools such as top(1) and ps(1)
* **used_memory_peak**: Peak memory consumed by Redis (in bytes)
* **used_memory_peak_human**: Human readable representation of previous value
* **used_memory_lua**: Number of bytes used by the Lua engine
* **mem_fragmentation_ratio**: Ratio between used_memory_rss and used_memory
* **mem_allocator**: Memory allocator, chosen at compile time