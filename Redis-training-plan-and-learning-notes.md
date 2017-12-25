
Please refer (https://redis.io/documentation)

| Topic | Reference | Time spent | Question |
| ----- | --------- | ---------- | -------- |
| Pipeline| | 1 hour ||
| Eviction policy || 1 hour|
| Partition | | 1 hour |
| Transaction | ||
| Persistence | [notes](https://github.com/warrenzhu25/Knowledge/wiki/Redis-persistence-notes) | 2 hours |
| Memory optimization | ||
| Publish/Subscribe | ||
| Replication | [notes](https://github.com/warrenzhu25/Knowledge/wiki/Redis-replication-notes) | 2 hours |
| Cluster | [notes](https://github.com/warrenzhu25/Knowledge/wiki/Redis-cluster-notes) | 3 hours || 
| High Availability | ||
| Benchmark | ||
| Internal | ||
| Troubleshooting | ||  

### 1. When to use pipeline?

Pipelining is primarily a network optimization. It essentially means the client buffers up a bunch of commands and ships them to the server in one go. The benefit here is saving network round trip time and combining multiple write() or read() system call for every command.






