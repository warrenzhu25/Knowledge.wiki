### Redis cluster 101
* automatically split your dataset among multiple nodes.
* continue operations when a subset of the nodes are experiencing failures

### Data sharding

* 16384 total hash slots
* hash slot = CRC16(key) % 16384
* Every node is responsible subset of hash slots. Need manually assign.
* Use **hash tag** to keys to be the same hash slot. For example, **this{foo}key** and **another{foo}key**

### Master slave model

Slave will be promoted to the master if one master is down to keep cluster running.

### Consistency guarantee

* **No strong consistency**. Cluster may lose writes acknowledged.
* Due to asynchronous replication, the slave which behind master might be promoted to be new master

### How to config

```
port 7000
cluster-enabled yes
cluster-config-file nodes.conf
cluster-node-timeout 5000
appendonly yes
```

### Design goals

1. High performance and linear scalability up to 1000 nodes
2. Acceptable degree of write safety: the system tries (in a best-effort way) to retain all the writes originating from clients connected with the majority of the master nodes.
3. Availability: Redis Cluster is able to survive partitions where the majority of the master nodes are reachable and there is at least one reachable slave for every master node that is no longer reachable.


