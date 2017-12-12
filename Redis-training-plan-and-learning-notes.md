
Please refer (https://redis.io/documentation)

| Topic | Reference | Time spent | Question |
| ----- | --------- | ---------- | -------- |
| Pipeline| | 1 hour ||
| Eviction policy || 1 hour|
| Partition | | 1 hour |
| Transaction | ||
| Persistence | ||
| Memory optimization | ||
| Publish/Subscribe | ||
| Replication | ||
| Connection handling | ||
| High Availability | ||
| Benchmark | ||
| Internal | ||
| Troubleshooting | ||  

### 1. When to use pipeline?

Pipelining is primarily a network optimization. It essentially means the client buffers up a bunch of commands and ships them to the server in one go. The benefit here is saving network round trip time and combining multiple write() or read() system call for every command.

### 2. Partiton

Main goals: allows for much larger databases, using the sum of the memory of many computers
allows scaling computational power to multiple cores and network throughpht

types: client side, consistent hash, proxy, query,

redis cluster recommended way

### 3. Persistence

RDB: point-in-time snapshots of dataset at specified interval
AOF: logs every write operation, that will be played again at server startup

Pros of RDB: compact, good for disaster recovery, little performance overhead, faster restarts
Cons of RDB: certain data loss, fork() often. (AOF can tune rewrite fork frequency)

Pros of AOF: 
more durable, control fsync policy
append-only file, no seek, no corruption, could be fixed
rewrite big AOF in background

Cons of AOF
bigger than RDB
slower
less robust

What should I use


  

